Creating Mocks
--------------

_Normal mocks_ (or simply _mocks_) define the behavior for every method you expect to interact with. If you test interacts with any method other than what you have explicity stated an exception will be thrown.

```
$this->mock('\My\Class')
     ->expect('myMethod')->once()->andReturn(123)
     ->stub('myOtherMethod')->andThrow(new \Exception('Uh-oh!'));
     ->done();
```

### Nice Mocks

_Nice mocks_ work like the original object where if you don't specify a given action for a method it will perform as if the mock didn't exist (pass through to the original method).
 
```
$this->niceMock('\My\Class')
     ->...
     ->done();
```

Stubbing
--------

Stubbing is the act of changing the return value or associated action of a method. You are no specifing any expectation so the stub may be called zero or more times:

```
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add')->andReturn(8)
                       ->done();

$calculatorMock->add(); // returns 8
```

If you only want to stub a method to return a value you can use the array version to specify one or more stubs:

```
$calculatorMock = $this->mock('\Calculator')
                       ->stub(['add' => 8])
                       ->done();
```

Expectations
------------

Expectations require some criteria to be fulfilled during the test. This may be that a method is called a specified amount of times:

```
$calculatorMock = $this->mock('\Calculator')
                       ->expect('add')->once()->andReturn(8)
                       ->done();
```

The number of exptected times may be one of:

 * `never()` - fail if this method is called.
 * `once()` - must be exactly once.
 * `twice()` - must be called exactly twice.
 * `times(int)` - exact number of times.

All method expectations must have an action except in the case of `never()`.

Stubs and expectation share the same commonality when it comes to actions when the method is called.

For convenience there is also an `expects` method that performs exactly the same way.

Actions
-------

Stubs (or expectations) can use one of the following actions:

 * `andReturn(value)` - return the fixed `value` of any type.
 * `andThrow(exception)` - throw the `exception` when the method is called.

Arguments
---------

Stubs may have an additional `with()` clause:

```
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add')->with(3, 5)->andReturn(8)
                       ->done();

$calculatorMock->add(3, 5); // returns 8
```

It is important to note that you cannot specify multiple `with()` for each method so they are generally used more in with `expect()`.

Limitations
-----------

At this time there are several limitations to consider:

 * `abstract` classes and `traits` cannot be mocked.
 * `static` and `private` methods cannot be mocks (as per limitations with PHPUnit).
 * Properties cannot be mocked.
 * Each method may only have one rule attached (either a `stub` or `expect`) and so rules associated with calling the same method multiple times cannot be acheived.
 * The class you are mocking must exist. Either already loaded or able to be loaded through the class loader(s).
 * Constructors cannot be disabled or specified on mock creation.
