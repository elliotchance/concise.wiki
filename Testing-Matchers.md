Use the `Concise\Matcher\AbstractMatcherTestCase` when testing matchers:

```php
class IsAnIntegerTest extends AbstractMatcherTestCase
{
	public function setUp()
	{
		parent::setUp();
		$this->matcher = new IsAnInteger();
	}

	public function testIntegerIsAnInteger()
	{
		$this->assert('123 is an integer');
	}

	public function testFloatIsNotAnInteger()
	{
		$this->assertFailure('123.0 is an integer');
	}
}
```

`assertFailure()` is only provided though `Concise\Matcher\AbstractMatcherTestCase` and is not available through generate test cases.