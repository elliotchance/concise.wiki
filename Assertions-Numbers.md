<!-- start assertions -->

# Numbers

* `? is a number` - Assert that a value is an integer or floating-point.
* `? is an int` - Assert value is an integer type.
* `? is an integer` - Assert value is an integer type.
* `? is not a number` - Assert that a value is not an integer or floating-point.
* `? is not an int` - Assert a value is not an integer type.
* `? is not an integer` - Assert a value is not an integer type.
* `? is not numeric` - Assert value is not a number or string that represents a number.
* `? is numeric` - Assert value is a number or string that represents a number.
* `?:number between ?:number and ?:number` - A number must be between two values (inclusive).
* `?:number greater than ?:number` - A number is greater than another number.
* `?:number greater than or equal ?:number` - A number is greater than or equal to another number.
* `?:number gt ?:number` - A number is greater than another number.
* `?:number gte ?:number` - A number is greater than or equal to another number.
* `?:number is between ?:number and ?:number` - A number must be between two values (inclusive).
* `?:number is greater than ?:number` - A number is greater than another number.
* `?:number is greater than or equal to ?:number` - A number is greater than or equal to another number.
* `?:number is less than ?:number` - A number is less than another number.
* `?:number is less than or equal to ?:number` - A number is less than or equal to another number.
* `?:number is not between ?:number and ?:number` - A number must not be between two values (inclusive).
* `?:number less than ?:number` - A number is less than another number.
* `?:number less than or equal ?:number` - A number is less than or equal to another number.
* `?:number lt ?:number` - A number is less than another number.
* `?:number lte ?:number` - A number is less than or equal to another number.
* `?:number not between ?:number and ?:number` - A number must not be between two values (inclusive).


<!-- end assertions -->

Comparison of Numbers
---------------------

assertion       | 123 | 1.23 | '123' | '1.23'
----------------|-----|------|-------|-------
`is an integer` | YES | NO   | NO    | NO
`is a number`   | YES | YES  | NO    | NO
`is numeric`    | YES | YES  | YES   | YES