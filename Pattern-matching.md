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
| `{. name = @n, age > 18 .}` | a record with these values, the other fields being ignored |
| `#circle @r`, `#empty` | this tag |
| `0, 1` | one of the patterns |

The compiler reports values that are not handled, and cases that are never reached.

## 💡 Ideas

* An additional condition on a case.
* A function that matches its parameter currently mentions its type, then its content again in the cases. This could be written only once.
* Deconstruction of lists.
