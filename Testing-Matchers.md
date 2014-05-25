Testing a single matcher thoroughly can be tricky. This wiki page is to aid as a guide to make sure all the obvious bases are covered.

## Exclude Data Types That Do Not Work Together or Are Ambiguous

While your matcher can accept any data type - that does not mean you have to support it. If a silly or inapproproate value is being passed to your matcher you should throw an exception to force the tester to be more specific about what they mean.

An example of this would be the `? starts with ?` matcher that handles (mostly) strings. If somebody tried to pass one of the inputs as a boolean that would not make sense and should throw an exception becuase the tester is either doing something unwilling or being to ambiguous.

## Handling of Data Types

Here is a list of common data types and situations:

* `NULL`
* Boolean values (`true` and `false`)
* Integers
* Floating-point numbers
* Strings
* Arrays
* Objects (with or without `__toString()`)
* Resources
* Functions (or closures)

Remember to also consider that a matcher by definition matches two or more things. So all the above data type situations may be compared through a wide range of combinations.