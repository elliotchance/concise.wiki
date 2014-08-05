Expecting Arguments
-------------------

Stubs and expectations may have an additional `with()` clause:

```php
$calculatorMock = $this->mock('\Calculator')
                       ->stub('add')->with(3, 5)->andReturn(8)
                       ->done();

$calculatorMock->add(3, 5); // returns 8
```

It is important to note that you cannot specify more than one `with()` condition for each method so they are generally used more in with `expect()`.
