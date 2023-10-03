A record represents a collection of named values. While they bear similarities to objects in object-oriented programming with attributes such as properties and constructors, records in Append have their distinctive characteristics. Records can either be anonymous or have a designated type name.

Here is an anonymous record: `let myPoint = {| x: 3.0, y: 45.4 |}`

It is possible to clone the record and:
* Modify one member: `myPoint <| x: 4.0` will give the record `{| x: 4.0, y: 45.4 |}`
* Remove one member: `myPoint <| !y` will give the record `{| x: 3.0 |}`
