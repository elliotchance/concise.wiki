Return the value returned by a callback function.

```php
$mock = $this->mock()
             ->stub('myMethod')->andReturnCallback(function () {
                return 'foo';
             })
             ->done();
$mock->myMethod(); // 'foo'
```

The return value is evaluated when the invocation is made, so you can return different values for
each invocation.

An optional `Concise\Mock\InvocationInterface` is passed through as the first and only argument to
gain insight about the invocation:

```php
$mock = $this->mock()
             ->stub('myMethod')->andReturnCallback(function (InvocationInterface $invoke) {
                return $invoke->getInvokeCount();
             })
             ->done();
$mock->myMethod(); // 1
$mock->myMethod(); // 2
```

You can also access the invocation arguments:

```php
$mock = $this->mock()
             ->stub('myMethod')->andReturnCallback(function (InvocationInterface $invoke) {
                return $invoke->getArgument(1);
             })
             ->done();
$mock->myMethod('foo', 'bar'); // bar
```