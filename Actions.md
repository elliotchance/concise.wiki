Actions
-------

Stubs (or expectations) can use one of the following actions:

 * [[andDo(callback)|Actions#anddocallback]]
 * [[andReturn(value)|Actions#andreturnvalue]]
 * [[andReturnCallback(callback)|Actions#andreturncallbackcallback]]
 * [[andReturnProperty()|Actions#andreturnproperty]]
 * [[andReturnSelf()|Actions#andreturnself]]
 * [[andThrow(exception)|Actions#andthrowexception]]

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

### andReturnCallback()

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

### andReturnProperty()

To return the value of a property (of any visibility) when a method is invoked you can use `andReturnProperty()`:

```php
class MyClass
{
    protected $hidden = 'foo';

    public function myMethod()
    {
        return 'bar';
    }
}

$mock = $this->mock()
             ->stub('myMethod')->andReturnProperty('hidden')
             ->done();
$mock->myMethod(); // foo
```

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