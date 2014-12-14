If you are mocking a class with a constructor you can provide the constructor arguments as a second
parameter:

```php
class MyClass
{
    public function __construct($number, $string) {}
}

$this->mock('\My\Class', array(123, 'foobar'))
     ->...
```

Or you can disable the original constructor:

```php
$this->mock('\My\Class')
     ->disableConstructor()
     ->...
```

**Note:** Constructors are always run by default, even in normal mocks (which have all methods
stubbed off). The reason for this is even in a normal mock you may want the constructor to set up
the state of the object, whilst leaving you with the ability to turn this off with
`disableConstructor()`.