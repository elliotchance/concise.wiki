v1.4.4
------

* Fixed bug when multiple unsatisfied `with()` result in failure.

v1.4.3
------

### CLI

* Will automatically use CI mode if the terminal does not support colour.
* Will show elapsed run time.
* More graceful fatal errors by making sure the cursor is after the progress bar.

### Matchers

* Better loading of matcher classes based on the class extension instead of file name.

v1.4.2
------

* Fixed bug where assertion constants could not be used outside of the test methods.
* The assertion constants are now compiled into a file for IDE code-completion and better performance.
* JSON is now rendered in expanded view to make it easier to read.

v1.4.1
------

* Cosmetic fixes for the CI printer.
* Fixed bug in all printers where issue number may not start with 1 in non-verbose mode.

v1.4
----

### General

 * Added support for PHP 5.3.3.
 * Added support for PHPUnit 4.0 and 4.1.
 * Added `getProperty()` and `setProperty()` to `Concise\TestCase` to set/get
   non-public properties of classes and mocks.

### CLI

 * A new `--ci` option for running on CI servers.
 * CLI will now color values for expressions in error outputs.

### Mocking

 * Replaced `done()` to generate mocks with `get()`.
 * Added `andReturnProperty()` to return internal property values.
 * Added `andReturnCallback()` to return the value of a callback.
 * `Concise\TestCase::ANYTHING` can now be used as placeholders for `with()`
   conditions.

### Matchers

 * `? is falsy` and `? is truthy`
 * `? is a boolean`
 * Removed auto-assertions from test names.