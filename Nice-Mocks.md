Nice mocks work like the original object where if you don't specify a given action for a method it will perform as if the mock didn't exist (pass through to the original method).

```php
$this->niceMock('\My\Class')
     ->...
     ->get();
```