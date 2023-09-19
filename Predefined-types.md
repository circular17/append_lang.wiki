# Predefined types

## Scalar types

### Boolean

The type `bool` can either be _no_ or _yes_:
* `yes **or** no = yes`
* `yes **xor** yes = no`
* `yes **and** no = no`
* `yes != no` is true

### Integer

The type `int` can contain any integer without any limit:
* `-123` is an integer
* `100e50` is also an integer
* `10 < 20` is true

### Floating point numbers

The type `float` can contain a floating point numbers with 64 bit precision. They always are expressed with a point.
* `-12.45` is a float
* `34.0e10` is a float
* `-10.0 > -20.0` is true

### Strings

The type `str` contains a sequence of Unicode characters. While strings are not strictly scalar, they can be compared. The braces, unless doubled, introduce the formatting of a value.
* `"hello" < "world"` is true
* `"I have {appleCount} apples" = "I have 3 apples"` when `appleCount = 3`
* `"Press {{Enter}} please"` will be in fact `Press {Enter} please`

## Void value

The void value `()` is the only possible value for the void type `()`. It can be used as parameter or return value to indicate that no value is expected.
* `() greetings` calls the function `greetings` without parameter
* `int -> ()` indicates the type for a function taking an int as parameter and returning nothing

A voidable type is the union of any type and the void type:
* `int?` is the same as the type `int | ()` and indicates either a number or void
