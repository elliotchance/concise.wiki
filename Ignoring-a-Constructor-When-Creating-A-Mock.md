In some cases you will want to create a mock without the constructor, some cases include:

1. The constructor executes code that you want to avoid.
2. The constructor does not provide any meaningful setup to your mock.

This is quite simple, you can use the `disableConstructor` directive when creating the mock like:

```php
$mock = $this->mock('My\Class')
             ->disableConstructor()
             ->get();
```