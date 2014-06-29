## Create the Matcher Class

```php
class MyMatcher extends \Concise\Matcher\AbstractMatcher
{
	/**
	 * @return array All of the syntaxes this matcher will respond to.
	 */
	public function supportedSyntaxes()
	{
		return array(
			'? equals ?',
			'? is equal to ?'
		);
	}
	
	/**
	 * Perform the match.
	 * @param string $syntax The syntax that we are evaluating (like '? equals ?').
	 * @param array $data Placeholders are matched to indicies of $data.
	 * @return TRUE on success, FALSE for failure.
	 */
	public function match($syntax, array $data = array())
	{
		return ($data[0] == $data[1]);
	}
}
```

Somewhere in your test (or your bootstrap) you can get the default parser and register your class:

```php
$defaultParser = \Concise\Syntax\MatcherParser::getInstance();
$defaultParser->registerMatcher(new MyMatcher());
```

## Limiting Matchers to Data Types

You can alter the syntax of your matchers to only allow certain data types to be passed into arguments:

```
'?:array has at least ?:int items'
```

Your matcher can be guarenteed of these types so you need not do any further error checking. It may also serve as documentation to the person writing tests.

If a value is passed that is different from what is listed then the test will fail with an appropriate message like:

```
Argument 1 (abc) must be int.
```

You may also specify multiple accepted types like:

```
'?:array,object has at least ?:int properties'
```

Or even use a black list (any type except objects or arrays are allowed):

```
'?:!object,array has length of ?:int'
```

## Testing Your Matcher

See [Testing Matchers](Testing Matchers)