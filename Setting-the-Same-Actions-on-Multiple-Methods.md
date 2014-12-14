You can set actions on multiple methods at the same time by specifying them in the same clause like:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add', 'subtract')->andReturn(0)
                       ->done();
```

In the above example both `add` and `subtract` will return `0` when called. It is a shorter way of writing:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add')->andReturn(0)
                       ->stub('subtract')->andReturn(0)
                       ->done();
                       
// or

$calculatorMock = $this->mock('\Calculator')
                       ->stub(['add' => 0, 'subtract' => 0])
                       ->done();
```