Data sets allow you to generate many assertions from a set of values using a template. This works much the same as how PHPUnit uses data providers. Values are substituted into `?` placeholders like:

```php
class AdditionTest extends TestCase
{
	public function _test_adding_some_stuff()
	{
		$this->calc = new Calculator();
		$cases = array(
			array(1, 1, 2),
			array(3, 5, 8),
		);
		return $this->assertionsForDataSet(
			'`$self->calc->add(?, ?)` equals `?`',
			$cases
		);
	}
}
```

**Note: The placeholder `?` must be inside a back tick block, even if it is by itself. See [
Use bare ? in data set templates](https://github.com/elliotchance/concise/issues/1).**