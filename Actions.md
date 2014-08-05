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
