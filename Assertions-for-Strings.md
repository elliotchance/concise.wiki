<!-- start assertions -->

<!-- start assertions -->

<!-- start assertions -->

<!-- start assertions -->

<!-- start assertions -->

<!-- start assertions -->

<!-- start assertions -->

* `?:array does not have key ?:int,string` - Assert an array does not have a key.
* `?:array does not have keys ?:array` - Assert an array does not contain any keys.
* `?:array does not have value ?` - Assert an array does not have any occurrences of the given value.
  * `?:array does not contain ?` - Assert an array does not have any occurrences of the given value.
* `?:array has key ?:string with value ?` - Assert an array has key and value item.
  * `?:array has item ?:array` - Assert an array has key and value item.
* `?:array has items ?:array` - Assert an array has all key and value items.
* `?:array has key ?:int,string` - Assert an array has key.
* `?:array has keys ?:array` - Assert an array has several keys in any order.
* `?:array has value ?` - Assert an array has at least one occurrence of the given value.
  * `?:array contains ?` - Assert an array has at least one occurrence of the given value.
* `?:array has values ?:array` - Assert an array has several values in any order.
* `? is an array` - Assert a value is an array.
* `?:array is an associative array` - Assert an array is associative.
* `?:array is empty array` - Assert an array is empty (no elements).
  * `?:array is an empty array` - Assert an array is empty (no elements).
* `? is not an array` - Assert a value is not an array.
* `?:array is not an associative array` - Assert an array is associative.
* `?:array is not empty array` - Assert an array is not empty (at least one element).
  * `?:array is not an empty array` - Assert an array is not empty (at least one element).
* `?:array is not unique` - Assert that an array only has at least one element that is repeated.
* `?:array is unique` - Assert that an array only contains unique values.


<!-- end assertions -->* `? equals ?` - Assert values with no regard to exact data types.
  * `? is equal to ?` - Assert values with no regard to exact data types.
* `? is exactly equal to ?` - Assert two values match data type and value.
  * `? exactly equals ?` - Assert two values match data type and value.
  * `? is the same as ?` - Assert two values match data type and value.
* `? is not null` - Assert a value is not null.
* `? is null` - Assert a value is null.
* `? not equals ?` - Assert two value do not match with no regard to type.
  * `? is not equal to ?` - Assert two value do not match with no regard to type.
  * `? does not equal ?` - Assert two value do not match with no regard to type.
* `? is not exactly equal to ?` - Assert two values are of exactly the same type and value.
  * `? does not exactly equal ?` - Assert two values are of exactly the same type and value.
  * `? is not the same as ?` - Assert two values are of exactly the same type and value.


<!-- end assertions -->* `false` - Always fail.
* `? is false` - Assert value is false.
* `? is true` - Assert a value is true.
* `true` - Always pass.


<!-- end assertions -->* `?:callable does not throw ?:class` - Assert that a specific exception is not thrown.
* `?:callable does not throw exception` - Assert that no exception is thrown.
* `?:callable throws ?:class` - Assert a specific exception was thrown.
* `?:callable throws anything except ?:class` - Assert any exception except a specific one was thrown.
* `?:callable throws exactly ?:class` - Assert a specific exception was thrown.
* `?:callable throws exception` - Assert an exception was thrown.


<!-- end assertions -->

Comparison of Exception Assertions
----------------------------------

Consider the following classes:

```
class MyException extends Exception {}
```

```
class OtherException extends Exception {}
```

The complete assertion matrix is:

Actually Throws   | Assertion                  | Outcome
----------------- | -------------------------- | -------
Nothing           | `? throws exception`       | **FAIL**
`\Exception`      | `? throws exception`       | _PASS_
`\MyException`    | `? throws exception`       | _PASS_

Actually Throws   | Assertion                    | Outcome
----------------- | ---------------------------- | -------
Nothing           | `? does not throw exception` | _PASS_
`\Exception`      | `? does not throw exception` | **FAIL**
`\MyException`    | `? does not throw exception` | **FAIL**

Actually Throws   | Assertion                  | Outcome
----------------- | -------------------------- | -------
Nothing           | `? throws \Exception`      | **FAIL**
Nothing           | `? throws \MyException`    | **FAIL**
`\Exception`      | `? throws \Exception`      | _PASS_
`\Exception`      | `? throws \MyException`    | **FAIL**
`\MyException`    | `? throws \Exception`      | _PASS_
`\MyException`    | `? throws \MyException`    | _PASS_
`\MyException`    | `? throws \OtherException` | **FAIL**
`\OtherException` | `? throws \Exception`      | _PASS_
`\OtherException` | `? throws \MyException`    | **FAIL**
`\OtherException` | `? throws \OtherException` | _PASS_

Actually Throws   | Assertion                          | Outcome
----------------- | ---------------------------------- | -------
Nothing           | `? throws exactly \Exception`      | **FAIL**
Nothing           | `? throws exactly \MyException`    | **FAIL**
`\Exception`      | `? throws exactly \Exception`      | _PASS_
`\Exception`      | `? throws exactly \MyException`    | **FAIL**
`\MyException`    | `? throws exactly \Exception`      | **FAIL**
`\MyException`    | `? throws exactly \MyException`    | _PASS_

Actually Throws   | Assertion                          | Outcome
----------------- | ------------------------------------------ | -------
Nothing           | `? throws anything except \Exception`      | **FAIL**
Nothing           | `? throws anything except \MyException`    | **FAIL**
`\Exception`      | `? throws anything except \Exception`      | **FAIL**
`\Exception`      | `? throws anything except \MyException`    | _PASS_
`\MyException`    | `? throws anything except \Exception`      | _PASS_
`\MyException`    | `? throws anything except \MyException`    | **FAIL*** `?:number is between ?:number and ?:number` - A number must be between two values (inclusive).
  * `?:number between ?:number and ?:number` - A number must be between two values (inclusive).
* `? is a number` - Assert that a value is an integer or floating-point.
* `? is an int` - Assert value is an integer type.
  * `? is an integer` - Assert value is an integer type.
* `?:number is greater than ?:number` - A number is greater than another number.
  * `?:number greater than ?:number` - A number is greater than another number.
  * `?:number gt ?:number` - A number is greater than another number.
* `?:number is greater than or equal to ?:number` - A number is greater than or equal to another number.
  * `?:number greater than or equal ?:number` - A number is greater than or equal to another number.
  * `?:number gte ?:number` - A number is greater than or equal to another number.
* `?:number is less than ?:number` - A number is less than another number.
  * `?:number less than ?:number` - A number is less than another number.
  * `?:number lt ?:number` - A number is less than another number.
* `?:number is less than or equal to ?:number` - A number is less than or equal to another number.
  * `?:number less than or equal ?:number` - A number is less than or equal to another number.
  * `?:number lte ?:number` - A number is less than or equal to another number.
* `? is not a number` - Assert that a value is not an integer or floating-point.
* `? is not an int` - Assert a value is not an integer type.
  * `? is not an integer` - Assert a value is not an integer type.
* `? is not numeric` - Assert value is not a number or string that represents a number.
* `? is numeric` - Assert value is a number or string that represents a number.
* `?:number is not between ?:number and ?:number` - A number must not be between two values (inclusive).
  * `?:number not between ?:number and ?:number` - A number must not be between two values (inclusive).


<!-- end assertions -->

Comparison of Numbers
---------------------

assertion       | 123 | 1.23 | '123' | '1.23'
----------------|-----|------|-------|-------
`is an integer` | YES | NO   | NO    | NO
`is a number`   | YES | YES  | NO    | NO
`is numeric`    | YES | YES  | YES   | YES* `? is an object` - Assert value is an object.
* `?:object is an instance of ?:class` - Assert an objects class or subclass.
  * `?:object is instance of ?:class` - Assert an objects class or subclass.
  * `?:object instance of ?:class` - Assert an objects class or subclass.
* `? is not an object` - Assert a value is not an object.
* `?:object is not an instance of ?:class` - Assert than an object is not a class or subclass.
  * `?:object is not instance of ?:class` - Assert than an object is not a class or subclass.
  * `?:object not instance of ?:class` - Assert than an object is not a class or subclass.


<!-- end assertions -->* `?:string does not match regular expression ?:regex` - Assert a string does not match a regular expression.
  * `?:string doesnt match regular expression ?:regex` - Assert a string does not match a regular expression.
  * `?:string does not match regex ?:regex` - Assert a string does not match a regular expression.
  * `?:string doesnt match regex ?:regex` - Assert a string does not match a regular expression.
* `? is a string` - Assert value is a string.
* `?:string is blank` - Assert a string is zero length.
* `? is not a string` - Assert a value is not a string.
* `?:string is not blank` - Assert a string has at least one character.
* `?:string matches regular expression ?:regex` - Assert a string matches a regular expression
  * `?:string matches regex ?:regex` - Assert a string matches a regular expression
* `? does not end with ?` - Assert a string does not end with another string.
* `? does not start with ?` - Assert a string does not not start (begin) with another string.
* `?:string ends with ?:string` - Assert a string ends with another string.
* `?:string starts with ?:string` - Assert a string starts (begins) with another string.


<!-- end assertions -->