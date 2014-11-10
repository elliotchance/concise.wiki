<!-- start assertions -->

* **[callable](https://github.com/elliotchance/concise/wiki/Data-Types) does not throw [class](https://github.com/elliotchance/concise/wiki/Data-Types)** - Assert that a specific exception is not thrown.
* **[callable](https://github.com/elliotchance/concise/wiki/Data-Types) does not throw exception** - Assert that no exception is thrown.
* **[callable](https://github.com/elliotchance/concise/wiki/Data-Types) throws [class](https://github.com/elliotchance/concise/wiki/Data-Types)** - Assert a specific exception was thrown.
* **[callable](https://github.com/elliotchance/concise/wiki/Data-Types) throws anything except [class](https://github.com/elliotchance/concise/wiki/Data-Types)** - Assert any exception except a specific one was thrown.
* **[callable](https://github.com/elliotchance/concise/wiki/Data-Types) throws exactly [class](https://github.com/elliotchance/concise/wiki/Data-Types)** - Assert a specific exception was thrown.
* **[callable](https://github.com/elliotchance/concise/wiki/Data-Types) throws exception** - Assert an exception was thrown.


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
`\MyException`    | `? throws anything except \MyException`    | **FAIL**