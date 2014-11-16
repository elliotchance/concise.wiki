1.2.2
-----

* Fixed `$` not being escaped for `with()` expected parameters.

1.2.1
-----

* Fixed bug using `with()` with arguments not being escaped correctly.
* `setUp()` and `tearDown()` were not being run when using exclusively with an external library.

1.2
---

### General

* bin/concise is now installed with composer.
* Concise now works statically and so will work with any other framework.

### Matchers

* Added new matchers for substrings.
* Added matcher for "?:array does not have item"

### Mocking

* Mocks can now use `andReturnSelf()`
* Fixed bug when using `with()` and `expect()` when exact arguments are not called.
* Specify a the name of the mocked class.
* Multiple `with()` clauses for a single method are now supported.
* `expose()` for making `protected` functions easily accessible.