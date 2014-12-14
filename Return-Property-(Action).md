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