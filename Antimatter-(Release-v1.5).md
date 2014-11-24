Changelog
---------

### CLI

* Added `--color-scheme` and `--list-color-schemes`.
* Will show estimated time after 5 second threshold.

### Matchers

* You are now able to nest (combine) some assertions.
* Improvement on data type checking to show more detailed input data.
* `? instance of ?` now supports string class names.
* Added URL matchers.
* Added date matchers.

### Mocking

* Improved `stub()` by allowing multiple arguments for multiple stubs in the same call.
* More information when `with()` fails by shows which calls were actually made.
* Manually verified mocks.