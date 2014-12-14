The name of your class will be generated automatically to be unique, however if you want to name
your class something specific you can specify this:

```php
$mock = $this->mock('\My\Calculator')
             ->setCustomClassName('Calc')
             ->get();
echo get_class($mock);

// My\Calc
```

If the class name you specify does not contain a namespace then it will be placed into the same
namespace as the original class you are mocking. However, you can change the namespace completely by
specifying the fully-qualified class:

```php
$mock = $this->mock('\My\Calculator')
             ->setCustomClassName('Secret\Location\Calc')
             ->get();
echo get_class($mock);

// Secret\Location\Calc
```

Or even move the class into the global namespace by preceding the class name with a backslash:

```php
$mock = $this->mock('\My\Calculator')
             ->setCustomClassName('\Calculator')
             ->get();
echo get_class($mock);

// Calculator
```