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

### Choice between tags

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

## 💡 Ideas

### Choice between types with a name

`type shape = point2 | #empty` would combine a type that already has a name with other tags.

[[Records|Record]] could be put after a tag, to name what it contains.

### Generics

Generics could be defined with the generic parameters and a dash as a prefix:

```text
type<T> vec3 = T^3            // a tuple of three values of some type T
var v: int-vec3 = (1, 2, 3)
```

### Values without tag

A choice could contain types without tag, like `int | #err string`.

### Naming what is in a parameter

`func #point (x: int, y: int) 'norm2' => x * x + y * y` would directly give a name to the values of the tuple.
