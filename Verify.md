A verification works the same way as an assertion. However, if a verify fails the test will not stop executing - it will record the error and continue. This is useful when writing assertions that will no cause future actions to fail more spectacularly.

```php
public function testArrayHasStuff()
{
    // If $a is not an array there is no need to continue, fail now.
    $this->assert($a, is_an_array);

    // For all of the future statements any may fail, but we want to
    // see all the failures at the end of the test.
    $this->verify(count($a), greater_than, 3);
    $this->verify($a['foo'], equals, 'bar');
}
```