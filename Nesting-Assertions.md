Example
-------

Since [[Antimatter (Release v1.5)]] some assertions can be nested, like:

```php
$data = array("abc" => 12.3);
$this->assert($this->assert($data, has_key, "abc"), equals, 12, within, 0.5);
```

This same example could be written more verbosely as:

```php
$data = array("abc" => 12.3);
$value = $this->assert($data, has_key, "abc");
$this->assert($value, equals, 12, within, 0.5);
```

How the Matcher Works
---------------------

Normally a matcher extends `Concise\Matcher\AbstractMatcher` and returns a boolean value from `match()`. This works well for simple matcher, but for a matcher to be nested it must extend `Concise\Matcher\AbstractNestedMatcher` which has slightly different requirements:

* A matcher is always successful regardless of the return value. This return value is passed back through the return value of `Concise\TestCase::assert`.
* For a failure, the matcher must throw a `Concise\Matcher\DidNotMatchException`. If it does not provide a specific message, then the normal rendered failure message will happen.