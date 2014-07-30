Concise is designed to work perfectly over the top of PHPUnit. But it can also be used by any other framework by simply using the trait:

```php
use \Concise\TestCase;

class MyTinyTestSuite
{
    protected $testCase;
 
    public function __construct()
    {
        $this->testCase = new TestCase();
    }
 
    public function checkSomething()
    {
        $this->testCase->assert(3 + 5, equals, 8);
    }
 
    public function checkSomethingElse()
    {
        $this->testCase->assert(3 + 5, equals, 7);
    }
 
    public function checkSomethingAgain()
    {
        $this->testCase->assert(3 + 5, equals, 8);
    }
}
```