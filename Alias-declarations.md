## ✅ Available

An alias is another name for a type. There is no specific keyword, as this is what `type` does: see [[type declarations|Type declarations]].

```scala
type handle = int
var window: handle = 0       // the variable is of type int
window += 1
window print
```

It can depend on another type, written before a dash:

```scala
type T-list = [T]
var a: int-list = [1, 2]     // the variable is of type [int]
a print
```
