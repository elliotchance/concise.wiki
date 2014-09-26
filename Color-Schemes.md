Concise provides several color schemes to help viewing of output data (as well
as making it a bit more fun).

List All of the Available Color Schemes
---------------------------------------

```bash
concise --list-color-schemes
```

And you should see something like this:

```
Color Schemes:
  default
```


Picking a Color Scheme
----------------------

If your fine with the default colors then you don't need to configure anything,
but there are also several other colors schemes to choose from.

There are a few ways to specify another color scheme with the `--color-scheme`
flag:

1. Specify the simple name: `--color-scheme default` (as listed from
   `--list-color-schemes`)

2. Specify the fully-qualified class name to any class that implements
   `Concise\Console\Theme\ThemeInterface`


Testing a Color Scheme
----------------------

You may use the `--test-colors` flag to print out examples, like (obviously
these will be colored when you run this):

```
Some assertion examples:
  null is null
  true does not equal false
  {"foo":123} has key "foo" with value 123
  DateTime:{"date":"2014-09-23 21:41:14","timezone_type":3,"timezone":"Australia/Sydney"} is instance of "DateTime"
  1.57 equals 1.5 within 0.5
  function is instance of "Closure"
```
