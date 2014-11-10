<!-- start assertions -->

* **[[number|Data Types]] is between [[number|Data Types]] and [[number|Data Types]]** - A number must be between two values (inclusive).
* **[[number|Data Types]] between [[number|Data Types]] and [[number|Data Types]]** - A number must be between two values (inclusive).
* **[[number|Data Types]] does not equal [[number|Data Types]] within [[number|Data Types]]** - Assert two values are not close to each other.
* **[[number|Data Types]] equals [[number|Data Types]] within [[number|Data Types]]** - Assert two values are close to each other.
* **[[mixed|Data Types]] is a number** - Assert that a value is an integer or floating-point.
* **[[mixed|Data Types]] is an int** - Assert value is an integer type.
* **[[mixed|Data Types]] is an integer** - Assert value is an integer type.
* **[[number|Data Types]] is greater than [[number|Data Types]]** - A number is greater than another number.
* **[[number|Data Types]] greater than [[number|Data Types]]** - A number is greater than another number.
* **[[number|Data Types]] gt [[number|Data Types]]** - A number is greater than another number.
* **[[number|Data Types]] is greater than or equal to [[number|Data Types]]** - A number is greater than or equal to another number.
* **[[number|Data Types]] greater than or equal [[number|Data Types]]** - A number is greater than or equal to another number.
* **[[number|Data Types]] gte [[number|Data Types]]** - A number is greater than or equal to another number.
* **[[number|Data Types]] is less than [[number|Data Types]]** - A number is less than another number.
* **[[number|Data Types]] less than [[number|Data Types]]** - A number is less than another number.
* **[[number|Data Types]] lt [[number|Data Types]]** - A number is less than another number.
* **[[number|Data Types]] is less than or equal to [[number|Data Types]]** - A number is less than or equal to another number.
* **[[number|Data Types]] less than or equal [[number|Data Types]]** - A number is less than or equal to another number.
* **[[number|Data Types]] lte [[number|Data Types]]** - A number is less than or equal to another number.
* **[[mixed|Data Types]] is not a number** - Assert that a value is not an integer or floating-point.
* **[[mixed|Data Types]] is not an int** - Assert a value is not an integer type.
* **[[mixed|Data Types]] is not an integer** - Assert a value is not an integer type.
* **[[mixed|Data Types]] is not numeric** - Assert value is not a number or string that represents a number.
* **[[mixed|Data Types]] is numeric** - Assert value is a number or string that represents a number.
* **[[number|Data Types]] is not between [[number|Data Types]] and [[number|Data Types]]** - A number must not be between two values (inclusive).
* **[[number|Data Types]] not between [[number|Data Types]] and [[number|Data Types]]** - A number must not be between two values (inclusive).


<!-- end assertions -->

Comparison of Numbers
---------------------

assertion       | 123 | 1.23 | '123' | '1.23'
----------------|-----|------|-------|-------
`is an integer` | YES | NO   | NO    | NO
`is a number`   | YES | YES  | NO    | NO
`is numeric`    | YES | YES  | YES   | YES