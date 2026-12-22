# pytest-xfail

A pytest `xfail` decorator that uses lambda conditions to mark individual test cases as expected failures based on their arguments.

## Install

Requires Python 3.12 or newer.

```sh
pip install pytest-xfail
```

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

The condition runs with the test's arguments on each invocation. Here, only the case with `value=-1` is eligible for `XFAIL`. An unexpected pass fails the test by default. You can narrow which failures count with `raises=`, `match=`, and `check=`.

Use `with xfail(...)` to scope an expected failure to a block, or import `skipif` to skip individual cases based on their arguments.

## Development

```sh
uv run pytest
uv build
```
