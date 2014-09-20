Expecting Arguments
-------------------

Stubs and expectations may have an additional `with()` clause:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add')->with(3, 5)->andReturn(8)
                       ->done();

$calculatorMock->add(3, 5); // returns 8
```

You may specify more than one `with()` condition to handle different scenarios:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add')->with(3, 5)->andReturn(8)
                                    ->with(2, 7)->andReturn(9)
                       ->done();
```

### Using expect()

When you are using `with()` you cannot specify the number of expected calls for a method, but rather you must specify the number of times for each `with()` condition:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->expects('add')->with(3, 5)->twice()
                                       ->with(2, 7)
                       ->done();
```

In the example above `add(3, 5)` must be invoked twice _and_ `add(2, 7)` must be invoked once (the `expects` clause will default to once).

### Ignoring Parameter Values

Sometimes you only need to restrict some of the incoming paramter values, in this case there is a `ANYTHING` constant
provided by `Concise\TestCase`:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->expects('add')->with(3, self::ANYTHING)
                       ->done();
```
