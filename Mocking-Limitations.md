Mocking Limitations
-------------------

### Traits & Interfaces

* A `trait` cannot be mocked: [Issue #66](https://github.com/elliotchance/concise/issues/66)
* An `interface` cannot be mocked: [Issue #84](https://github.com/elliotchance/concise/issues/84)

### Private & Final

A `private` method is unsafe to mock because my mocking the method you will actually create a new method in the child class which may or may not perform as expected.

Classes that are `final` will not be available to mock - an exception will be thrown if this is attempted. This also applies to `final` methods.

### Consecutive Method Calls

Each method may only have one rule attached (either a `stub` or `expect`) and so rules associated with calling the same method multiple times cannot be acheived.

 * [Issue #73](https://github.com/elliotchance/concise/issues/73)
 * [Issue #74](https://github.com/elliotchance/concise/issues/73)