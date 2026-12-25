## ✅ Available

| Type | Values | |
|---|---|---|
| `bool` | `yes`, `no` | |
| `int` | `42`, `-123` | 64 bits |
| `float` | `-12.45`, `34.0e10` | 64 bits, always written with a point or an exponent |
| `string` | `"hello"` | Unicode characters |
| `void` | `()` | absence of value |

There is no implicit conversion between them: it is written explicitly, like `2 float`, `2.9 int` or `2 string`.

### Boolean

```scala
(yes or no) = yes \ print
(yes xor yes) = no \ print
(yes & no) = no \ print
yes != no \ print
```

### Numbers

```scala
10 < 20 \ print
-10.0 > -20.0 \ print
2 float + 0.5 \ print
```

### String

Strings can be compared. The braces, unless doubled, introduce the formatting of a value.

```scala
var appleCount = 3
"hello" < "world" \ print
"I have {appleCount} apples" print
"Press {{Enter}} please" print      // Press {Enter} please
```

### Void value

The void value `()` is the only possible value for the type `void`. It is written before a function that has no parameter: `() greetings`.

### Optional type and errors

`int?` is an `int` that can be missing, and `int!` is an `int` or an error. See [[Missing values and errors]].

### Several possible types

`int | string` is either an `int` or a `string`: see [[type declarations|Type declarations]].

### Functions

`(int => bool)` is a function taking an `int` and giving a `bool`: see [[lambda functions|Lambda functions]].

### Lists and ranges

`[int]` is a [[list|List]] of `int`. The type `range` contains the integers between two values: see [[range|Range]].

### Records

`{. name: string, age: int .}` contains values with a name: see [[record|Record]].

## 💡 Ideas

* `int` could contain any integer without any limit, for example `100e50`.
* Types could be combined into other [[composite types|Composite types]]: enumerator, linked list, set and dictionary.
* The concatenation operator `++`, available for strings and lists, would work for most composite types.
* A type for exact decimal numbers, in particular for prices.
