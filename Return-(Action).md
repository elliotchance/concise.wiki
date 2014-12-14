Return `value` where `value` can be of of any type.

You may also provide more than one argument to specify multiple resturn values:

```php
$mock = $this->mock()
             ->stub('myMethod')->andReturn('foo', 123)
             ->done();
$mock->myMethod(); // 'foo'
$mock->myMethod(); // 123
```

When using multiple return values the method can not be called more times than you have return values for - othersise an
exception is thrown.