## ✅ Available

A record contains values with a name. In a type, `:` tells the type of each field. In a value, `=` tells its value:

```scala
type person = {. name: string, age: int }

var ada = {. name = "Ada", age = 36 }
let before = ada
ada.age += 1
"{ada.name} was {before.age}, now {ada.age}" print    // Ada was 36, now 37
```

* Fields are separated by a comma or an end of line. Their order does not matter.
* All the fields of the type must be given, and no other one.
* A field can be changed if the variable is defined with `var`. This never changes another variable, like `before` here.
* A keyword can be the name of a field: `node.next`.

When the order of the values is obvious, a [[tuple|Composite types]] is enough: `#point (2, 3)`.

### Combining

Records can contain lists and other records:

```scala
var drawing = {.
  title = "House"
  size = {. width = 800, height = 600 }
  points = [(0, 0), (10, 5)]
}
drawing.size.width := 1024
drawing.points ++= [(20, 0)]
"{drawing.size.width}, {drawing.points count} points" print   // 1024, 3 points
```

### Pattern matching

A [[case|Pattern matching]] only mentions the useful fields. They can be compared directly:

```scala
type person = {. name: string, age: int }

func p: person 'describe' -> string
  | {. age < 18, name = @n } -> "{n} is a minor"
  | {. name = @n } -> "{n} is an adult"

{. name = "Ada", age = 36 } describe \ print          // Ada is an adult
```

### With a tag

The names of the fields already tell what a record is, so it does not need a [[tag|Type declarations]]. A tag is useful when there is something to distinguish:

```scala
type person = {. name: string, age: int }
type contact = #relative person | #star person

func c: contact 'describe' -> string
  | #relative {. name = @n } -> "{n}, from the family"
  | #star {. name = @n } -> "{n}, the star"

let ada = {. name = "Ada", age = 36 }
#star ada \ describe \ print                           // Ada, the star
```

The dot goes through a tag if this is the only possibility: `(#star ada).name`. With a choice, use cases to know what the value contains.

The type of the fields can be chosen when using the type, see [[generic types|Type declarations]]:

```scala
type T-point = {. x: T, y: T }
let p: float-point = {. x = 1.5, y = 2.0 }
p.x print                                              // 1.5
```

## 💡 Ideas

The notations below are not decided.

* A default value for a field.
* A copy with one field changed, in one expression. The first idea was `p <| x: 4.0`, and `p <| !x` to remove a field.
* A shorter way to write `{. name = name }`.
* A type that includes the fields of other ones, with `...`:
```scala
type point = {. x: float, y: float }
type point3 = {. ...point, z: float }
```

