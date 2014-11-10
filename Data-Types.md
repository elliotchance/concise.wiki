Data type checking is used in the matchers to validate specific types of data. This makes it easier for both the matcher that can specify the input type(s) and also makes it clear to the user about what values are valid to supply.

By default there is no restriction on the data type, the following will accept any value for each respective `?`:

`? equals ?`

Here is an example of a matcher for testing the existence of an array value:

`?:array has value ?`

The first argument must be a type of array, for this matcher would not make sense if given any other type of value.

You can also specify multiple accepted types with a comma:

`?:array has key ?:int,string`

## `array`

Must be an array, with any amount of elements.

## `bool`

Must be a `true` or `false` value.

## `callable`

An anonymous function with any prototype, and example would be `function ($foo) {}`.

## `class`

The full qualified name of a class or interface. It is also a requirment that this class/interface exist. It may or may not be prefixed with a backslash. Some examples include:

`ReflectionClass`

`\ReflectionClass`

`Concise\TestCase`

## `double` or `float`

Must be a number (whole or decimal) like `1.23` or `123`. Strings that represent floats are not accepted (like `"1.23"`).

## `int` or `integer`

Must be a number that is a whole value, like `123`. Strings that represent integers are not accepted (like `"123"`).

## `number`

Any number or string that represents a valid number. Some example are `123` and `"1.23"`.

## `object`

Must be an object or any kind.

You can futher limit the type of object by putting the class name (with or without the preceeding backslash):

`?:DateTime is a datetime`

`?:\My\Class is cool`

## `regex`

A regular expression. This is a string that is also a valid PHP regular expression, like `"/[a-z]+/"`.

## `resource`

Must be a resources, such as a file handle.

## `string`

Any string value, like `"foo bar"`.