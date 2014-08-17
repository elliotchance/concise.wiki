Actions
-------

Stubs (or expectations) can use one of the following actions:

### andDo(callback)

```php
$this->mock()
     ->stub('myMethod')->andDo(function() {
         echo "myMethod() was called.";
     }))
     ->done();
```

This can also be used as a way to handle state that might be too complicated for the mocking engine:

```php
$calledOddTimes = false;
$this->mock()
     ->stub('myMethod')->andDo(function() use (&$calledOddTimes) {
         $calledOddTimes = !$calledOddTimes;
     }))
     ->done();
$this->assert($calledOddTimes);
```

### andReturn(value)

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

### andReturnSelf()

Return the mock instance (`return $this`). This is useful when you are mocking classes that using the chaining principle
with methods.

### andThrow(exception)

Throw the `exception` when the method is called.

```php
$this->mock()
     ->stub('myMethod')->andThrow(new \Exception('Uh-oh!'))
     ->done();
```
