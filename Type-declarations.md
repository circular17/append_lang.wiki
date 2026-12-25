## ✅ Available

### Tags

A tag tells what a value is. It is followed by one value or by nothing. To have several ones, use a [[tuple|Composite types]]. A tag does not have to be defined:

```scala
var p = #point (2, 3)                  // its type is #point int^2
p := #point (4, 5)

func p: #point int^2 'x'
  | #point (@x, _) -> x

p x \ print                            // 4
```

### Giving a name to a type

The `type` keyword gives a name to any type. It does not create another type: `point2` and `#point int^2` are the same.

```scala
type point2 = #point int^2
type point3 = #point int^3
type pair = (int, int)

func p: point2 'dimension' => 2
func p: point3 'dimension' => 3

#point (1, 2, 3) \ dimension \ print   // 3
```

### Choice between types

A type can accept several tags. It can contain itself.

```scala
type tree = #empty | #node (tree, int, tree)

func t: tree 'sum' -> int
  | #empty -> 0
  | #node (@left, @value, @right) -> left sum + value + right sum

var t: tree = #node (#empty, 5, #node (#empty, 8, #empty))
t print
t sum \ print
```

* The values are read with [[pattern matching|Pattern matching]]. `=`, `!=`, `string` and `print` are available for all these types.
* A value can be given to any type that accepts its tag.
* With `var t = #empty`, the variable only accepts `#empty`. With `var t: tree = #empty`, it accepts any `tree`.

A choice can include types that already have a name. All their tags are accepted:

```scala
type point = #point int^2
type circle = #circle (point, int)
type shape = point | circle | #empty
type drawing = shape | #text string

func s: shape 'area' -> int
  | #circle (_, @r) -> 3 * r * r
  | _ -> 0

let circles = [#circle (#point (0, 0), 1), #circle (#point (5, 5), 2)]
circles map 'area' \ print             // [3, 12]
```

* A `shape` can be given where a `drawing` is needed, and a `[circle]` where a `[shape]` is needed.
* A tag has only one content in a choice, so `point2 | point3` is refused.
* When a function exists for several types, the most specific one is used.
* A choice can be written without a name: `func p: point | #empty 'f' -> int | #none`. The cases then start on the next line.
* Brackets are needed when there is also a function: `(int | string) => int` or `int | (string => int)`.

The types do not need a tag. The type of the value is then recognized with `@name: type`:

```scala
type json = int | string | [json] | #null

func j: json 'sum' -> int
  | @n: int -> n
  | @l: [json] -> l map 'sum' \ reduce 0; '+'
  | _ -> 0

let j: json = [1, "a", [2, 3]]
j sum \ print                          // 6
```

A value must be recognized before using it as an `int`: `j + 1` is an error.

## 💡 Ideas

### Records

[[Records|Record]] could be put after a tag, to name what it contains.

### Generics

Generics could be defined with the generic parameters and a dash as a prefix:

```text
type<T> vec3 = T^3            // a tuple of three values of some type T
var v: int-vec3 = (1, 2, 3)
```

### Naming what is in a parameter

`func #point (x: int, y: int) 'norm2' => x * x + y * y` would directly give a name to the values of the tuple.
