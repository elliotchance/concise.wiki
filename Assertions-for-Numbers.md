<!-- start assertions -->

* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) is between [number](https://github.com/elliotchance/concise/wiki/Data-Types) and [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number must be between two values (inclusive).
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) between [number](https://github.com/elliotchance/concise/wiki/Data-Types) and [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number must be between two values (inclusive).
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) does not equal [number](https://github.com/elliotchance/concise/wiki/Data-Types) within [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - Assert two values are not close to each other.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) equals [number](https://github.com/elliotchance/concise/wiki/Data-Types) within [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - Assert two values are close to each other.
* **[mixed](https://github.com/elliotchance/concise/wiki/Data-Types) is a number** - Assert that a value is an integer or floating-point.
* **[mixed](https://github.com/elliotchance/concise/wiki/Data-Types) is an int** - Assert value is an integer type.
* **[mixed](https://github.com/elliotchance/concise/wiki/Data-Types) is an integer** - Assert value is an integer type.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) is greater than [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is greater than another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) greater than [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is greater than another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) gt [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is greater than another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) is greater than or equal to [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is greater than or equal to another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) greater than or equal [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is greater than or equal to another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) gte [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is greater than or equal to another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) is less than [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is less than another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) less than [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is less than another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) lt [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is less than another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) is less than or equal to [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is less than or equal to another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) less than or equal [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is less than or equal to another number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) lte [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number is less than or equal to another number.
* **[mixed](https://github.com/elliotchance/concise/wiki/Data-Types) is not a number** - Assert that a value is not an integer or floating-point.
* **[mixed](https://github.com/elliotchance/concise/wiki/Data-Types) is not an int** - Assert a value is not an integer type.
* **[mixed](https://github.com/elliotchance/concise/wiki/Data-Types) is not an integer** - Assert a value is not an integer type.
* **[mixed](https://github.com/elliotchance/concise/wiki/Data-Types) is not numeric** - Assert value is not a number or string that represents a number.
* **[mixed](https://github.com/elliotchance/concise/wiki/Data-Types) is numeric** - Assert value is a number or string that represents a number.
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) is not between [number](https://github.com/elliotchance/concise/wiki/Data-Types) and [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number must not be between two values (inclusive).
* **[number](https://github.com/elliotchance/concise/wiki/Data-Types) not between [number](https://github.com/elliotchance/concise/wiki/Data-Types) and [number](https://github.com/elliotchance/concise/wiki/Data-Types)** - A number must not be between two values (inclusive).


<!-- end assertions -->

Comparison of Numbers
---------------------

assertion       | 123 | 1.23 | '123' | '1.23'
----------------|-----|------|-------|-------
`is an integer` | YES | NO   | NO    | NO
`is a number`   | YES | YES  | NO    | NO
`is numeric`    | YES | YES  | YES   | YES