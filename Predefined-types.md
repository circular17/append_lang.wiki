## ✅ Available

| Type | Values | |
|---|---|---|
| `bool` | `yes`, `no` | |
| `int` | `42`, `-123`, `#inf` | 64 bits |
| `float` | `-12.45`, `34.0e10`, `#inf` | 64 bits, always written with a point or an exponent |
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

### Special numbers

Both `int` and `float` contain `#inf`, `-#inf` and `#undef`, so a calculation always gives a number:

```scala
[5 / 0, -5 / 0, 0 / 0] print                // [#inf, -#inf, #undef]
9000000000000000000 * 2 \ print             // #inf, as it is too large

func list: [int] 'average' => (list reduce 0; '+') / list count

func list: [int] 'report' => list average
  | #undef -> "no value"
  | #inf, -#inf -> "too large"
  | @n -> "average: {n}"

[] report \ print                           // no value
5 / 0 \ finite \ fill 100 \ print           // 100

var maximum: float = -#inf
```

* They are kept by the following calculations: `#undef + 1` is `#undef`.
* `finite` gives an `int?` or a `float?`, which is `#none` for a special number.
* `#undef = #undef` is true, but it is neither less nor greater than another number.
* The type comes from what is around, like in `5 + #inf`. Otherwise, write `#inf float`.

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

`{. name: string, age: int }` contains values with a name: see [[record|Record]].

## 💡 Ideas

* `int` could contain any integer without any limit, for example `100e50`.
* Types could be combined into other [[composite types|Composite types]]: enumerator, linked list, set and dictionary.
* The concatenation operator `++`, available for strings and lists, would work for most composite types.
* A type for exact decimal numbers, in particular for prices.
