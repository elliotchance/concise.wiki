v1.3.5
------

* Fixed bug where strings that were PHP function names would be mistaken for callable.

v1.3.4
------

* Fixed bug when concise would crash if a PHPUnit assertion failed without a comparison.

v1.3.3
------

* Fixed bug where PHPUnit assertions were not showing diffs.
* Fixed misleading error when mocking some abstract methods.
* Fixed bug when arrays could be mistaken for callables in `with()` clauses.
* Concise executable now respects verbosity.

v1.3.2
------

* Cosmetic fixes for concise executable.
* Bug fixed when using `%` character in `with()` expectations.

v1.3.1
------

* Added PHP 5.6 support.
* Some cosmetic fixes for the concise executable.
* Fixed issue with warning printed out if the `vendor/` folder cannot be found.

v1.3
----

### General

* Fixed bug where abstract methods would not allow the mock to be created in some cases.
* Executable has been given a makeover and will show errors in real time.

### Assertions

* Added an `on_error` clause for all assertions for custom failure messages.
* Remove `assert_that()`
* Remove inline code (with backticks)

### Mocking

* Mocking of interfaces in now supported.
* Stubs can have different return values when being called multiple times.
* Added `andDo()` to call custom code when methods are invoked.

### Matchers

* Comparing floating-point values that are not exactly equal.
* Matching strings against files.
* Matchers for testing object and class attributes and existence.