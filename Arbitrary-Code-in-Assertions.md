It is often nessesary and/or easier to use arbitrary code in the assertions themselfs. The following code is equivilent:

```php
public function _test_my_calculator()
{
	$this->calc = new Calculator();
	$this->answer = $self->calc->add(3, 5);
	return 'answer equals 8';
}
```

```php
public function _test_my_calculator()
{
	$this->calc = new Calculator();
	return '{$self->calc->add(3, 5)} equals 8';
}
```