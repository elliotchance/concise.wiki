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
