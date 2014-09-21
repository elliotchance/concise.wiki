Exposing
--------

Exposing a method will simply make its visibility `public` this does not
interfere with any actions behavior of the method:

```php
class MyClass
{
    protected function foo()
    {
        return 'bar';
    }
}
```

```php
$mock = $this->niceMock('MyClass')
             ->expose('foo')
             ->done();
$mock->foo();
```

If you need to expose several methods there is also a variety of ways this can
be done:

```php
$mock = $this->niceMock('MyClass')
             ->expose('foo')
             ->expose('bar')
             ->done();
```

```php
$mock = $this->niceMock('MyClass')
             ->expose(['foo', 'bar'])
             ->done();
```

```php
$mock = $this->niceMock('MyClass')
             ->expose('foo', 'bar')
             ->done();
```

Some caveats:

 * The method you are exposing must exist, but it doesn't have to be
   `protected`. Exposing a `public` method is allowed but would have no effect.
 * You cannot expose a `private` method. If you try you will get an exception.


Exposing Properties
-------------------

In some case you may also want to get or set properties on an object that do not
have a public visibility.

```php
class MyClass
{
    protected $value = 'foo';
}
```

```php
public function testValueIsFoo()
{
    $myClass = new MyClass();
    $this->assert($this->getProperty($myClass, 'value'), equals, 'foo');
}
```

The above will work for all visibilities of a property.

Likewise you can use the `setProperty` method provided by `Concise\TestCase`:

```php
public function testValueIsBar()
{
    $myClass = new MyClass();
    $this->setProperty($myClass, 'value', 'bar');
    $this->assert($this->getProperty($myClass, 'value'), equals, 'bar');
}
```
