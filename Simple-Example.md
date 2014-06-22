Concise is unit test framework for using plain English and minimal code, built on PHPUnit.

Simple Example
--------------

The assertion "x is not null" is taken directly from the method name:

```php
class AttributeTest extends TestCase
{
	public function test_x_is_not_null() {
		$this->x = 123;
	}
}
```

All _attributes_ are assigned to `$this` and can be used in assertions.

### Arbitrary Code

It is often nessesary and/or easier to use arbitrary code in the assertions themselfs. The following code is equivilent:

```php
public function testMyCalculator()
{
	$this->calc = new Calculator();
	$this->answer = $self->calc->add(3, 5);
	$this->assert('answer equals 8');
}
```

```php
public function testMyCalculator()
{
	$this->calc = new Calculator();
	$this->assert('`$self->calc->add(3, 5)` equals 8');
}
```

Or, perhaps even more readable:

```php
public function setUp()
{
	parent::setUp();
	$this->calc = new Calculator();
}

public function test_adding3and5_equals_8()
{
	$this->adding3and5 = $this->calc->add(3, 5);
}
```