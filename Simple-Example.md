The assertion "x is not null" is taken directly from the method name:

```php
class AttributeTest extends TestCase
{
	public function _test_x_is_not_null() {
		$this->x = 123;
	}
}
```

All _attributes_ are assigned to `$this` and can be used in assertions. More than likely you will want to be more descritive with your tests, even if it's only one assertions. You may name your testing method anything you want as long as it starts with `_test_` and returns a string that is the actual assertion:

```php
public function _test_XCantBeNull()
{
	$this->x = 123;
	return 'x is not null';
}
```

This principle can be extended further to use multiple assertions per test by returning an array of assertions:

```php
public function _test_XCantBeNull()
{
	$this->x = 123;
	return array(
		'x is not null',
		'x is an integer'
	);
}
```

The assertions will be be shown as separate test results and all assertions will executed regardless of the outcomes of other individual assertions in the same test.