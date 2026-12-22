# pytest-xfail

Mark individual pytest cases as expected failures with a lambda that checks the test arguments.

`@xfail(...)` is a near drop-in replacement for `@pytest.mark.xfail(...)` on test functions. It accepts a boolean or callable condition and supports `reason=`, `raises=`, `run=`, and `strict=`. [pytest marker reference](https://docs.pytest.org/en/stable/reference/reference.html#pytest-mark-xfail)

The project began with a prototype shared in pytest's discussion of callable conditions for `skipif` and `xfail`. [pytest issue #7395](https://github.com/pytest-dev/pytest/issues/7395)

Use `with xfail(...)` to scope an expected failure to a block of code, or `@skipif(...)` to skip cases based on their arguments.

## Usage

```python
import pytest
from pytest_xfail import xfail


def format_number(value: int) -> str:
    return str(abs(value))  # Known bug: drops the minus sign.


@xfail(lambda value: value < 0, reason="Known bug with negative inputs")
@pytest.mark.parametrize("value", [-1, 0, 1])
def test_format_number(value: int) -> None:
    assert format_number(value) == str(value)
```

`@xfail` evaluates the lambda with each case's arguments. The `-1` case reports `XFAIL`, and the `0` and `1` cases pass. If the `-1` case starts passing, the test fails by default. Use `raises=`, `match=`, or `check=` to narrow which exceptions count as expected failures.

## Install

Requires Python 3.12 or newer.

```sh
pip install pytest-xfail
```

## Documentation

### `xfail` signature

```python
class xfail(AbstractContextManager["xfail"]):
    def __init__(
        self,
        condition: Callable[..., bool] | bool = True,
        *,
        reason: str = "",
        strict: bool | on_pass | Literal["pass", "warn", "fail"] = True,
        raises: Sequence[type[BaseException]] | type[BaseException] = (
            Exception,
            pytest.fail.Exception,
        ),
        match: str | re.Pattern[str] | None = None,
        check: Callable[[BaseException], bool] | None = None,
        run: bool = True,
        defer: bool = False,
    ) -> None: ...
```

| Parameter | Behavior |
| --- | --- |
| `condition` | `True` enables expected-failure handling and `False` disables it. In decorator mode, a callable receives the wrapped test's arguments on each invocation and returns a boolean. |
| `reason` | Explanation included in `XFAIL` and `XPASS` messages. |
| `strict` | Controls what happens when the test succeeds while expected-failure handling is enabled. `True` and `"fail"` raise `AssertionError`. `False` and `"warn"` emit a `pytest.PytestWarning` with `[XPASS]`. `"pass"` allows an ordinary pass. |
| `raises` | Exception class or sequence of exception classes that count as expected failures. |
| `match` | A string or compiled regex applied with `re.search()` to the exception message and its `__notes__`, joined by newlines. For exception groups, the search uses the group's message and notes. |
| `check` | Predicate called with the exception after any type and regex filters match. It must return `True` for the exception to count as an expected failure. |
| `run` | When `False` and the condition is enabled, report `XFAIL` immediately, even with `defer=True`. Decorated tests check this flag after fixture setup. `--runxfail` forces execution. |
| `defer` | In context-manager mode, record matching failures and report them later with `any_failed()`. |

### Deferred reporting

Reuse a context manager sequentially and call `any_failed()` to report `XFAIL` if any block raised a matching exception. Set `strict="pass"` when some blocks are expected to succeed. Use a separate instance for each nested, recursive, or concurrent use.

```python
from pytest_xfail import xfail


def test_reciprocals() -> None:
    rule = xfail(
        reason="Zero denominator", raises=ZeroDivisionError, strict="pass", defer=True
    )
    for denominator in (2, 0, 4):
        with rule:
            assert 1 / denominator > 0

    rule.any_failed()
```

### Outcome counters

`num_entries` counts every entry, including entries where the condition is disabled. `num_matches` is the number of expected failures recorded. `outcomes` counts these results while expected-failure handling is enabled.

| Outcome | When it is counted |
| --- | --- |
| `passed` | The body succeeds with `strict="pass"`. |
| `xpassed` | The body succeeds in warn or fail mode. |
| `xfailed` | An exception matches the `raises`, `match`, and `check` filters. |
| `failed` | An exception fails an expected-failure filter and propagates. |
| `bypassed` | A skip or other pytest control-flow exception propagates, including the immediate `XFAIL` from `run=False`. |

### `skipif` signature

```python
def skipif(
    condition: Callable[..., bool],
    *,
    reason: str = "",
) -> _IdentityOnTestFn: ...
```

`skipif` returns a decorator that preserves the test's signature. After fixture setup, it calls `condition` with the test's arguments. If the condition returns `True`, pytest skips that case and reports `reason`. Otherwise, the test body runs as usual.

### `skipif` example

Stack two `parametrize` decorators to generate all nine row and column pairs. The lambda skips the three diagonal pairs where `row == column`.

```python
import pytest
from pytest_xfail import skipif


@skipif(lambda row, column: row == column, reason="Diagonal entry")
@pytest.mark.parametrize("row", [0, 1, 2])
@pytest.mark.parametrize("column", [0, 1, 2])
def test_off_diagonal_distance(row: int, column: int) -> None:
    assert abs(row - column) > 0
```
