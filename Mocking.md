Creating Mocks
--------------

_Normal mocks_ (or simply _mocks_) define the behavior for every method you expect to interact with. If you test interacts with any method other than what you have explicity stated an exception will be thrown.

```php
$this->mock('\My\Class')
     ->expect('myMethod')->once()->andReturn(123)
     ->stub('myOtherMethod')->andThrow(new \Exception('Uh-oh!'));
     ->done();
```

The class you are mocking must exist. Either already loaded or able to be loaded through the class loader(s). This is not a limitation because concise does this for safety. If you want to create a mock but you do not need to inherit from another class then you can leave the class name out and a mock will be created from a `\stdClass`:

```php
$this->mock()
     ->expect('myMethod')->andReturn(123)
     ->done();
```

### Nice Mocks

_Nice mocks_ work like the original object where if you don't specify a given action for a method it will perform as if the mock didn't exist (pass through to the original method).
 
```php
$this->niceMock('\My\Class')
     ->...
     ->done();
```

### Constructors

If you are mocking a class with a constructor you can provide the constructor arguments as a second parameter:

```php
class MyClass
{
    public function __construct($number, $string) {}
}

$this->mock('\My\Class', array(123, 'foobar'))
     ->...
```

Or you can disable the original constructor:

```php
$this->mock('\My\Class')
     ->disableConstructor()
     ->...
```

### Programmatically Building Mocks

You would have noticed that all mock definitions end with `done()` which compiles the rules into the actual mock for use. If you try to use the object before then you will be talking to the `MockBuilder` instance.

This allows you to generate mocks programmatically:

```php
public function createMockForCalc($expectsAdd = false)
{
    $mock = $this->mock('\My\Calculator');
    if ($expectsAdd) {
        $mock->expects('add');
    }
    else {
        $mock->stub('add');
    }
    $mock->andReturn(8);
  	return $mock->done();
}
```

Conversely, you may use `done()` multiple times to generate different classes with the same rules:

```php
$mockTemplate = $this->mock()
                     ->stub(['add' => 8]);
$mock1 = $mockTemplate->done();
$mock2 = $mockTemplate->done();

echo get_class($mock1) . " " . get_class($mock2); // stdClass_abd1240f stdClass_4432eba7
```

### Changing the Class Name and Namespace

The name of your class will be generated automatically to be unique, however if you want to name your class something specific you can specify this:

```php
$mock = $this->mock('\My\Calculator')
             ->setCustomClassName('Calc')
             ->done();
echo get_class($mock);

// My\Calc
```

If the class name you specify does not contain a namespace then it will be placed into the same namespace as the original class you are mocking. However, you can change the namespace completely by specifying the fully-qualified class:

```php
$mock = $this->mock('\My\Calculator')
             ->setCustomClassName('Secret\Location\Calc')
             ->done();
echo get_class($mock);

// Secret\Location\Calc
```

Or even move the class into the global namespace by preceding the class name with a backslash:

```php
$mock = $this->mock('\My\Calculator')
             ->setCustomClassName('\Calculator')
             ->done();
echo get_class($mock);

// Calculator
```

Exposing
--------

Exposing a method will simply make its visibility `public` this does not interfere with any actions behavior of the method:

```php
class MyClass
{
    protected function foo()
    {
        return 'bar';
    }
}
```

```php
$mock = $this->niceMock('MyClass')
             ->expose('foo')
             ->done();
$mock->foo();
```

If you need to expose several methods there is also a variety of ways this can be done:

```php
$mock = $this->niceMock('MyClass')
             ->expose('foo')
             ->expose('bar')
             ->done();
```

```php
$mock = $this->niceMock('MyClass')
             ->expose(['foo', 'bar'])
             ->done();
```

```php
$mock = $this->niceMock('MyClass')
             ->expose('foo', 'bar')
             ->done();
```

Some caveats:

 * The method you are exposing must exist, but it doesn't have to be `protected`. Exposing a `public` method is allowed but would have no effect.
 * You cannot expose a `private` method. If you try you will get an exception.

Stubbing
--------

_Stubbing_ is the act of changing the return value or associated action of a method when it is invoked (the basic principle of a mock). You are not specifing any expectation so the stubbed method may be called zero or more times:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add')->andReturn(8)
                       ->done();

$calculatorMock->add(); // returns 8
```

If you only want to stub a method to return a value then you can use the array version to specify one or more stubs:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->stub(['add' => 8])
                       ->done();
```

Concise allows for all the same rules with `static` methods with exactly the same syntax.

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

### andReturn(value)

Return `value` where `value` can be of of any type.

### andReturnSelf()

Return the mock instance (`return $this`). This is useful when you are mocking classes that using the chaining principle with methods.

### andThrow(exception)

Throw the `exception` when the method is called.

```php
$this->mock()
     ->stub('myMethod')->andThrow(new \Exception('Uh-oh!'))
     ->done();
```

Expected Arguments
------------------

Stubs and expectations may have an additional `with()` clause:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add')->with(3, 5)->andReturn(8)
                       ->done();

$calculatorMock->add(3, 5); // returns 8
```

It is important to note that you cannot specify more than one `with()` condition for each method so they are generally used more in with `expect()`.

Limitations
-----------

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