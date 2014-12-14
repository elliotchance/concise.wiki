You would have noticed that all mock definitions end with `get()` which compiles the rules into the
actual mock for use. If you try to use the object before then you will be talking to the
`MockBuilder` instance.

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
    return $mock->get();
}
```

Conversely, you may use `get()` multiple times to generate different classes with the same rules:

```php
$mockTemplate = $this->mock()
                     ->stub(['add' => 8]);
$mock1 = $mockTemplate->get();
$mock2 = $mockTemplate->get();

echo get_class($mock1) . " " . get_class($mock2); // stdClass_abd1240f stdClass_4432eba7
```