💡 This page only contains ideas. The examples need to be adapted to the current syntax.

An alias is a name that is defined to be a type expression, but the name is not part of type. It is just a shorthand:
```scala
alias handle = int
var windowHandle: handle = 0 // windowHandle variable will simply be of type int

alias T-list = [T]
var a: T-list // a will be of type [T]
```