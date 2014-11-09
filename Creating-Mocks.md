Creating Mocks
--------------

_Normal mocks_ (or simply _mocks_) define the behavior for every method you expect to interact with. If you test interacts with any method other than what you have explicity stated an exception will be thrown.

```php
$this->mock('\My\Class')
     ->expect('myMethod')->once()->andReturn(123)
     ->stub('myOtherMethod')->andThrow(new \Exception('Uh-oh!'));
     ->done();
```

The class you are mocking must exist. Either already loaded or able to be loaded through the class loader(s). This is not a limitation because concise does this for safety. If you want to create a mock but you do not need to inherit from another class then you can leave the class name out and a mock will be created from a `\stdClass`:

```php
$this->mock()
     ->expect('myMethod')->andReturn(123)
     ->done();
```

### Nice Mocks

_Nice mocks_ work like the original object where if you don't specify a given action for a method it will perform as if the mock didn't exist (pass through to the original method).
 
```php
$this->niceMock('\My\Class')
     ->...
     ->done();
```

### Constructors

If you are mocking a class with a constructor you can provide the constructor arguments as a second parameter:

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

**Note:** Constructors are always run by default, even in normal mocks (which have all methods stubbed off). The reason for this is even in a normal mock you may want the constructor to set up the state of the object, whilst leaving you with the ability to turn this off with `disableConstructor()`.

### Programmatically Building Mocks

You would have noticed that all mock definitions end with `done()` which compiles the rules into the actual mock for use. If you try to use the object before then you will be talking to the `MockBuilder` instance.

This allows you to generate mocks programmatically:

```php
public function createMockForCalc($expectsAdd = false)
{
    $mock = $this->mock('\My\Calculator');
    if ($expectsAdd) {
        $mock->expects('add');
    }
    else {
        $mock->stub('add');
    }
    $mock->andReturn(8);
  	return $mock->done();
}
```

Conversely, you may use `done()` multiple times to generate different classes with the same rules:

```php
$mockTemplate = $this->mock()
                     ->stub(['add' => 8]);
$mock1 = $mockTemplate->done();
$mock2 = $mockTemplate->done();

echo get_class($mock1) . " " . get_class($mock2); // stdClass_abd1240f stdClass_4432eba7
```

### Changing the Class Name and Namespace

The name of your class will be generated automatically to be unique, however if you want to name your class something specific you can specify this:

```php
$mock = $this->mock('\My\Calculator')
             ->setCustomClassName('Calc')
             ->done();
echo get_class($mock);

// My\Calc
```

If the class name you specify does not contain a namespace then it will be placed into the same namespace as the original class you are mocking. However, you can change the namespace completely by specifying the fully-qualified class:

```php
$mock = $this->mock('\My\Calculator')
             ->setCustomClassName('Secret\Location\Calc')
             ->done();
echo get_class($mock);

// Secret\Location\Calc
```

Or even move the class into the global namespace by preceding the class name with a backslash:

```php
$mock = $this->mock('\My\Calculator')
             ->setCustomClassName('\Calculator')
             ->done();
echo get_class($mock);

// Calculator
```