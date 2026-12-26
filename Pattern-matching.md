## ✅ Available

After a value, each case has a pattern and what to do. The first one accepting the value is used. `| _ ->` is the default case.

```scala
var n = 7
n
| < 0 -> "negative" print
| 0, 1 -> "small" print
| _ -> "The number is {n}" print
```

`@name` captures a value, which is especially useful with [[tags|Type declarations]]:

```scala
type shape = #circle float               // radius
           | #rectangle (float, float)   // width and height
           | #empty

func s: shape 'area' -> float
  | #circle @r -> 3.14 * r * r
  | #rectangle (@w, @h) -> w * h
  | #empty -> 0.0

#circle 2.0 \ area \ print
```

| Pattern | Accepts |
|---|---|
| `_` | any value |
| `@name` | any value, available as `name` |
| `@n: int`, `_: int` | any `int`, when several types are possible |
| `5`, `"a"`, `yes` | this value |
| `< 5` | also `<=`, `>`, `>=`, `!=` |
| `(@x, 0)` | a tuple with these values |
| `{. name = @n, age > 18 }` | a record with these values, the other fields being ignored |
| `[]`, `[@a, @b]` | a list with this number of elements |
| `[@first, ...@rest]` | a list with at least one element, `rest` being the other ones |
| `#circle @r`, `#empty` | this tag |
| `0, 1` | one of the patterns |

The compiler reports values that are not handled, and cases that are never reached.

### Lists

`...` stands for any number of elements. It can be anywhere in the list, once, with or without a name. All the lengths must be handled, so the empty list cannot be forgotten.

```scala
func names: [string] 'describe' -> string
  | [] -> "nobody"
  | [@name] -> name
  | [@a, @b] -> "{a} and {b}"
  | [@first, ..., @last] -> "from {first} to {last}"

["Ada", "Tim"] describe \ print              // Ada and Tim
["Ada", "Alan", "Tim"] describe \ print      // from Ada to Tim

func numbers: [int] 'total' -> int
  | [] -> 0
  | [@first, ...@rest] -> first + rest total

[1, 2, 3] total \ print                      // 6
```

### Without cases

When a value always has the same form, a pattern can directly name what it contains. In the parameters of a function, the type of each value is written. `_: type` is a value that is not used:

```scala
func #point (@ax: int, @ay: int) 'plus' #point (@bx: int, @by: int)
  => #point (ax + bx, ay + by)

#point (1, 2) \ plus #point (3, 4) \ print      // #point (4, 6)
```

In a [[lambda|Lambda functions]], a loop or after `let`, the types are already known:

```scala
let points = [(1, 2), (3, 4)]
points map (@x, @y) => x * y \ print            // [2, 12]
points loop (@x, @y) { "{x}, {y}" print }
let (@quotient, @rest) = (17 / 5, 17 % 5)
```

When a function only has cases, its parameter does not need a name:

```scala
func _: int 'describe' -> string
  | 0 -> "zero"
  | _ -> "another number"

5 describe \ print                              // another number
```

## 💡 Ideas

* An additional condition on a case.
* The type `[int, ...]` for a list with at least one element, written like the pattern.
