A record represents a collection of named values. While they bear similarities to objects in object-oriented programming with attributes such as properties and constructors, records in Append have their distinctive characteristics. Records can either be anonymous or have a designated type name.

Here is an anonymous record: `let myPoint = {| x: 3.0, y: 45.4 |}`

It is possible to clone the record and:
* Modify one member: `myPoint <| x: 4.0` will give the record `{| x: 4.0, y: 45.4 |}`
* Remove one member: `myPoint <| !y` will give the record `{| x: 3.0 |}`

To define a named record type, introduce type with the `record` [[keyword|Keywords]] and instance with `new`:
```scala
record PointF {| x/y float |}

// usage with "new" keyword
let p1 = new PointF {| x: 3.0, y: 45.4 |}

// it is impossible to remove a member from a named record,
// so the next line will trigger a compiler error
let justX = p1 <| !y
```

It is possible to define a generic type by prefixing the generic parameter and a dash.
```scala
record T-Point {| x T, y T |}
var p2 = new int-Point {| x:2, y: 3 |}
```

To inherit from another record, one can use the splat operator `...`. It is possible to combine multiple types:
```scala
record T-Altitude {| z T |}
record T-Point3 {| ...T-Point, ...T-Altitude |}
```