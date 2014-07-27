Overview
========

Concise will have equilivilents for most of the assertions in PHPUnit, and there is always more on the way. This page acts a cheat sheet.

PHPUnit allows all assertions to have a custom message on failure. Concise does not yet do this, but the functionality is on the way: https://github.com/elliotchance/concise/issues/83

 * [[assertArrayHasKey()|PHPUnit Assertions#assertarrayhaskey]]
 * [[assertClassHasAttribute()|PHPUnit Assertions#assertclasshasattribute]]
 * [[assertClassHasStaticAttribute()|PHPUnit Assertions#assertclasshasstaticattribute]]
 * [[assertContains()|PHPUnit Assertions#assertcontains]]
 * [[assertContainsOnly()|PHPUnit Assertions#assertcontainsonly]]
 * [[assertContainsOnlyInstancesOf()|PHPUnit Assertions#assertcontainsonlyinstancesof]]
 * [[assertCount()|PHPUnit Assertions#assertcount]]
 * [[assertEmpty()|PHPUnit Assertions#assertempty]]
 * [[assertEqualXMLStructure()|PHPUnit Assertions#assertequalxmlstructure]]
 * [[assertEquals()|PHPUnit Assertions#assertequals]]
 * [[assertFalse()|PHPUnit Assertions#assertfalse]]
 * [[assertFileEquals()|PHPUnit Assertions#assertfileequals]]
 * [[assertFileExists()|PHPUnit Assertions#assertfileexists]]
 * [[assertGreaterThan()|PHPUnit Assertions#assertgreaterthan]]
 * [[assertGreaterThanOrEqual()|PHPUnit Assertions#assertgreaterthanorequal]]
 * [[assertInstanceOf()|PHPUnit Assertions#assertinstanceof]]
 * [[assertInternalType()|PHPUnit Assertions#assertinternaltype]]
 * [[assertJsonFileEqualsJsonFile()|PHPUnit Assertions#assertjsonfileequalsjsonfile]]
 * [[assertJsonStringEqualsJsonFile()|PHPUnit Assertions#assertjsonstringequalsjsonfile]]
 * [[assertJsonStringEqualsJsonString()|PHPUnit Assertions#assertjsonstringequalsjsonstring]]
 * [[assertLessThan()|PHPUnit Assertions#assertlessthan]]
 * [[assertLessThanOrEqual()|PHPUnit Assertions#assertlessthanorequal]]
 * [[assertNull()|PHPUnit Assertions#assertnull]]
 * [[assertObjectHasAttribute()|PHPUnit Assertions#assertobjecthasattribute]]
 * [[assertRegExp()|PHPUnit Assertions#assertregexp]]
 * [[assertStringMatchesFormat()|PHPUnit Assertions#assertstringmatchesformat]]
 * [[assertStringMatchesFormatFile()|PHPUnit Assertions#assertstringmatchesformatfile]]
 * [[assertSame()|PHPUnit Assertions#assertsame]]
 * [[assertSelectCount()|PHPUnit Assertions#assertselectcount]]
 * [[assertSelectEquals()|PHPUnit Assertions#assertselectequals]]
 * [[assertSelectRegExp()|PHPUnit Assertions#assertselectregexp]]
 * [[assertStringEndsWith()|PHPUnit Assertions#assertstringendswith]]
 * [[assertStringEqualsFile()|PHPUnit Assertions#assertstringequalsfile]]
 * [[assertStringStartsWith()|PHPUnit Assertions#assertstringstartswith]]
 * [[assertTag()|PHPUnit Assertions#asserttag]]
 * [[assertThat()|PHPUnit Assertions#assertthat]]
 * [[assertTrue()|PHPUnit Assertions#asserttrue]]
 * [[assertXmlFileEqualsXmlFile()|PHPUnit Assertions#assertxmlfileequalsxmlfile]]
 * [[assertXmlStringEqualsXmlFile()|PHPUnit Assertions#assertxmlstringequalsxmlfile]]
 * [[assertXmlStringEqualsXmlString()|PHPUnit Assertions#assertxmlstringequalsxmlstring]]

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

assertFalse()
-------------

PHPUnit:

```php
$this->assertFalse(true);
```

Concise:

```php
$this->assert(true, is_false);
```

assertFileEquals()
------------------

PHPUnit:

```php
$this->assertFileEquals('/home/sb/expected', '/home/sb/actual');
```

Concise:

```php
$this->assert(file('/home/sb/expected'), equals, file('/home/sb/actual'));
```

assertFileExists()
------------------

PHPUnit:

```php
$this->assertFileExists('/path/to/file');
```

While there is no direct assertion in consise, it makes sense to write the assertion like:

```php
$this->assert(file_exists('/path/to/file'));
```

assertGreaterThan()
-------------------

PHPUnit:

```php
$this->assertGreaterThan(2, 1);
```

Concise:

```php
$this->assert(1, is_greater_than, 2);
$this->assert(1, gt, 2);
```

assertGreaterThanOrEqual()
--------------------------

PHPUnit:

```php
$this->assertGreaterThanOrEqual(2, 1);
```

Concise:

```php
$this->assert(1, is_greater_than_or_equal_to, 2);
$this->assert(1, gte, 2);
```

assertInstanceOf()
------------------

PHPUnit:

```php
$this->assertInstanceOf('RuntimeException', new Exception());
```

Concise:

```php
$this->assert(new Exception(), instance_of, 'RuntimeException');
```

assertInternalType()
--------------------

PHPUnit:

```php
$this->assertInternalType('string', 42);
```

Concise does not have a direct assertion for this, however you could use:

```php
$this->assert(gettype(42), equals, 'string');
```

assertJsonFileEqualsJsonFile()
------------------------------

PHPUnit:

```php
$this->assertJsonFileEqualsJsonFile('path/to/fixture/file', 'path/to/actual/file');
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/95

assertJsonStringEqualsJsonFile()
--------------------------------

PHPUnit:

```php
$this->assertJsonStringEqualsJsonFile(
    'path/to/fixture/file', json_encode(array("Mascott" => "ux"))
);
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/96

assertJsonStringEqualsJsonString()
----------------------------------

PHPUnit:

```php
$this->assertJsonStringEqualsJsonString(
    json_encode(array("Mascott" => "Tux")), json_encode(array("Mascott" => "ux"))
);
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/97

assertLessThan()
----------------

PHPUnit:

```php
$this->assertLessThan(1, 2);
```

Concise:

```php
$this->assert(2, is_less_than, 1);
$this->assert(2, lt, 1);
```

assertLessThanOrEqual()
-----------------------

PHPUnit:

```php
$this->assertLessThanOrEqual(1, 2);
```

Concise:

```php
$this->assert(2, is_less_than_or_equal_to, 1);
$this->assert(2, lte, 1);
```

assertNull()
------------

PHPUnit:

```php
$this->assertNull('foo');
```

Concise:

```php
$this->assert('foo', is_null);
```

assertObjectHasAttribute()
--------------------------

PHPUnit:

```php
$this->assertObjectHasAttribute('foo', new stdClass());
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/98

assertRegExp()
--------------

PHPUnit:

```php
$this->assertRegExp('/foo/', 'bar');
```

Concise:

```php
$this->assert('bar', matches_regex, '/foo/');
```

assertStringMatchesFormat()
---------------------------

PHPUnit:

```php
$this->assertStringMatchesFormat('%i', 'foo');
```

There is currently no assertion for this in concise. See https://github.com/elliotchance/concise/issues/99

assertStringMatchesFormatFile()
-------------------------------

See `assertStringMatchesFormatFile()`

assertSame()
------------

PHPUnit:

```php
$this->assertSame('2204', 2204);
```

Concise:

```php
$this->assert(2204, exactly_equals, '2204');
$this->assert(2204, is_the_same_as, '2204');
```

assertSelectCount()
-------------------

Not supported.

assertSelectEquals()
--------------------

Not supported.

assertSelectRegExp()
--------------------

Not supported.

assertStringEndsWith()
----------------------

PHPUnit:

```php
$this->assertStringEndsWith('suffix', 'foo');
```

Concise:

```php
$this->assert('foo', ends_with, 'suffix');
```

assertStringEqualsFile()
------------------------

PHPUnit:

```php
$this->assertStringEqualsFile('/home/sb/expected', 'actual');
```

There is no direct assertion for concise (https://github.com/elliotchance/concise/issues/100), however one solution may be:

```php
$this->assert(explode("\n", 'actual'), equals, file('/home/sb/expected'));
```

assertStringStartsWith()
------------------------

PHPUnit:

```php
$this->assertStringStartsWith('prefix', 'foo');
```

Concise:

```php
$this->assert('foo', starts_with, 'prefix');
```

assertTag()
-----------

Not supported.

assertThat()
------------

`assertThat` is not a single assertion, so it is difficult to compare directly to Concise. At the moment Concise does not have the ability to chain multiple assertion into a single one.

assertTrue()
------------

PHPUnit:

```php
$this->assertTrue(false);
```

Concise:

```php
$this->assert(false, is_true);
$this->assert(false);
```

assertXmlFileEqualsXmlFile()
----------------------------

Not supported.

assertXmlStringEqualsXmlFile()
------------------------------

Not supported.

assertXmlStringEqualsXmlString()
--------------------------------

Not supported.