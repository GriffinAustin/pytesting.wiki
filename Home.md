Welcome to the `pytesting` wiki!

## Installing and getting started
**Install using pip:**
`$ pip install pytesting`

**Create and run a simple test suite**
```python3
from pytesting import testing

# Define test suite
class Testsuite(testing.Test):
    def test_foo(self):
        self.assert_equal("foo", 5)

    def test_bar(self):
        self.assert_equal(1, 1)

# Create and run test suite
test_suite = Testsuite()
test_suite.run_tests()
```
_Note: each test case MUST begin with `test_`_