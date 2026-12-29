# Using pytest

Let pytest collect the tests and report failures. Inside each test, use clintest
to say which models you want to check. Install both packages in the same environment:

```console
$ python -m pip install clintest pytest
```

## Write a test function

Save this as `test_program.py`. It checks the program from
[Getting Started](getting_started.md).

```python
from clintest.assertion import Contains
from clintest.quantifier import All
from clintest.solver import Clingo
from clintest.test import Assert


def test_a_is_required():
    solver = Clingo(["0"], program="a. {b}.")
    test = Assert(All(), Contains("a"))
    solver.solve(test)
    test.assert_()
```

Run `python -m pytest -q test_program.py` from the directory containing the file.
Both models contain `a`, so the test passes. Try replacing `"a"` with `"b"`:
pytest reports a failure because `{a}` does not contain `b`.

Keep the call to `test.assert_()`. Running the solver updates the test's outcome;
the assertion turns a failed or incomplete outcome into an exception pytest can report.

## Share a program between cases

Save the following program as `example.lp` next to `test_program.py`:

```text
a. {b}.
```

Replace the contents of `test_program.py` with this version:

```python
from pathlib import Path

import pytest

from clintest.assertion import Contains
from clintest.quantifier import Any
from clintest.solver import Clingo
from clintest.test import Assert


@pytest.fixture
def solver():
    program = Path(__file__).with_name("example.lp")
    return Clingo(["0"], files=[str(program)])


@pytest.mark.parametrize("atom", ["a", "b"])
def test_atom_is_possible(solver, atom):
    test = Assert(Any(), Contains(atom))
    solver.solve(test)
    test.assert_()
```

The fixture resolves the file relative to the test module, not the directory
from which you run pytest. Each case gets a fresh solver and assertion.
The argument `"0"` lets clingo look beyond the first model.

Run the same command again. This time pytest collects two cases. Both pass:
`Any()` only needs **one** model containing the requested atom, and
`{a, b}` contains `b`. Add `"c"` to the parameter list to see just that case fail.
