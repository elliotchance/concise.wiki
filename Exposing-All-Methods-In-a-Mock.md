In some cases you may want to expose all the non-public methods in a mock. This is generally unwise because your testing code should ideally only use the public API provided by the objects and services that you are testing.

```php
$mock = $this->niceMock('MyClass')
             ->exposeAll()
             ->get();

$mock->secretMethod();
```

`exposeAll()` will actually retrieve the methods available on the object and promote any method that is not `final` or `private` to a `public` visibility. See [[Mocking Final Classes and Methods]] for more information.