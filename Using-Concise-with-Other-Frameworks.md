Concise is designed to work perfectly over the top of PHPUnit. But it can also be used by any other framework by simply using the trait:

```php
class MyTinyTestSuite
{
    use \Concise;

    public function checkSomething()
    {
        $this->assert(3 + 5, equals, 8);
    }

    public function checkSomethingElse()
    {
        /**
         * This will throw a PHPUnit_Framework_AssertionFailedError
         * with the message: "8 equals 7"
         */
        $this->assert(3 + 5, equals, 7);
    }
}
```