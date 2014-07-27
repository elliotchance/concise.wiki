Overview
========

Concise will have equilivilents for most of the assertions in PHPUnit, and there is always more on the way. This page acts a cheat sheet.

PHPUnit allows all assertions to have a custom message on failure. Concise does not yet do this, but the functionality is on the way: https://github.com/elliotchance/concise/issues/83

assertArrayHasKey()
-------------------

PHPUnit:

```php
$this->assertArrayHasKey('foo', array('bar' => 'baz'));
```

Concise:

```php
$this->assert(array('bar' => 'baz'), has_key, 'foo');
```

assertClassHasAttribute()
-------------------------

PHPUnit:

```php
$this->assertClassHasAttribute('foo', 'stdClass');
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/88

assertClassHasStaticAttribute()
-------------------------------

PHPUnit:

```php
$this->assertClassHasStaticAttribute('foo', 'stdClass');
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/89

assertContains()
----------------

PHPUnit:

```php
$this->assertContains(4, array(1, 2, 3));
```

Concise:

```php
$this->assert(array(1, 2, 3), contains, 4);
$this->assert(array(1, 2, 3), has_value, 4);
```

PHPUnit also offers a string version of this (with the same name):

```php
$this->assertContains('baz', 'foobar');
```

In concise, you may use a regex:

```php
$this->assert('foobar', matches_regex, '/baz/');
```

Or there is a ticket open for more generic string matchers: https://github.com/elliotchance/concise/issues/34

assertContainsOnly()
--------------------

PHPUnit:

```php
$this->assertContainsOnly('string', array('1', '2', 3));
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/90

assertContainsOnlyInstancesOf()
-------------------------------

PHPUnit:

```php
$this->assertContainsOnlyInstancesOf('Foo', array(new Foo(), new Bar(), new Foo()));
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/91

assertCount()
-------------

PHPUnit:

```php
$this->assertCount(0, array('foo'));
```

Concise:

```php
$this->assert(count(array('foo')), equals, 0);
```

assertEmpty()
-------------

PHPUnit:

```php
$this->assertEmpty(array('foo'));
```

Concise:

```php
$this->assert(array('foo'), is_empty_array);
```

assertEqualXMLStructure()
-------------------------

PHPUnit:

```php
$expected = new DOMDocument;
$expected->loadXML('<foo><bar/><bar/><bar/></foo>');

$actual = new DOMDocument;
$actual->loadXML('<foo><baz/><baz/><baz/></foo>');

$this->assertEqualXMLStructure(
  $expected->firstChild, $actual->firstChild
);
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/93

assertEquals()
--------------

PHPUnit:

```php
$this->assertEquals(1, 0);
$this->assertEquals('bar', 'baz');
$this->assertEquals("foo\nbar\nbaz\n", "foo\nbah\nbaz\n");
```

Concise:

```php
$this->assert(1, equals, 0);
$this->assert('bar', equals, 'baz');
$this->assert("foo\nbar\nbaz\n", equals, "foo\nbah\nbaz\n");
```

PHPUnit offers a more specialised version of equals when using floating-point values:

```php
$this->assertEquals(1.0, 1.1, '', 0.2);
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/94