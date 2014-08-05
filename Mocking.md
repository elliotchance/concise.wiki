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

Read more in the [[full documentation|Creating Mocks]].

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

Read more in the [[full documentation|Exposing]].

Stubbing
--------

_Stubbing_ is the act of changing the return value or associated action of a method when it is invoked (the basic principle of a mock). You are not specifing any expectation so the stubbed method may be called zero or more times:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add')->andReturn(8)
                       ->done();

$calculatorMock->add(); // returns 8
```

Read more in the [[full documentation|Stubbing]].

Expectations
------------

Expectations require some criteria to be fulfilled during the test. This may be that a method is called a specified amount of times:

```
$calculatorMock = $this->mock('\Calculator')
                       ->expect('add')->once()->andReturn(8)
                       ->done();
```

Read more in the [[full documentation|Expectations]].

Actions
-------

Read more in the [[full documentation|Actions]].

Expecting Arguments
-------------------

Stubs and expectations may have an additional `with()` clause:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add')->with(3, 5)->andReturn(8)
                       ->done();

$calculatorMock->add(3, 5); // returns 8
```

Read more in the [[full documentation|Expecting Arguments]].

Limitations
-----------

There are some limitations listed in the [[full documentation|Mocking Limitations]].