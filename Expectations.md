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

### Setting the Same Expectations on Multiple Methods

Like stubbing, you can set requirements on multiple methods at the same time by specifying them in the same clause like:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->expects('add', 'subtract')
                       ->done();
```

In the above example both `add` and `subtract` will be expected to be called, it is a shorter way of writing:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->expects('add')
                       ->expects('subtract')
                       ->done();
```

Likewise, an action or requirement will be applied to all of the methods in the clause like:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->expects('add', 'subtract')->twice()->andReturn(0)
                       ->done();
```

`add` and `subtract` will be each have to be called twice and will return `0`.