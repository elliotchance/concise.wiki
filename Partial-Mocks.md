Partial mocks create a mock from an already existing object. This means you can add customer rules to an object that already contains some arbitrary state.

```php
$calculator = new Calculator();
$calculator->setMemory(10);

$mock = $this->partialMock($calculator)
             ->get();
     

$mock->addToMemory(20);
$mock->getMemory(); // 30
```