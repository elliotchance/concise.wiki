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
