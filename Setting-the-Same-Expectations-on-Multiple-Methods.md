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