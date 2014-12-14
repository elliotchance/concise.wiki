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
     ->get();
$this->assert($calledOddTimes);
```

`andDo` will pass through arguments:

```php
$mock = $this->mock('MyClass')
             ->expect('foo')->andDo(function ($a, $b) {
                 echo $a + $b;
             })
             ->get();

$mock->foo(3, 5);

// prints:
// 8
```