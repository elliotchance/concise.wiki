```php
$this->mock('\My\Class')
     ->expect('myMethod')->once()->andReturn(123)
     ->stub('myOtherMethod')->andThrow(new \Exception('Uh-oh!'));
     ->get();
```

The class you are mocking must exist. Either already loaded or able to be loaded through the class
loader(s). This is not a limitation because concise does this for safety. If you want to create a
mock but you do not need to inherit from another class then you can leave the class name out and a
mock will be created from a `\stdClass`:

```php
$this->mock()
     ->expect('myMethod')->andReturn(123)
     ->get();
```