## ✅ Available

The [[keyword|Keywords]] `var` declares a variable, defined by a name, a type (optional) and a value (optional). At least the type or the value must be specified.

```scala
var age: int             // default value 0
var year = 1996          // the type is inferred
var name: string = "Ada"
age := 10
year += 1
"{name}: {age}, {year}" print
```

* `=` defines a variable or compares, `:=` changes a variable.
* A variable is visible from its declaration to the end of its block.
* A type with tags has no default value, so the initial value is required.

## 💡 Ideas

### Constants

Constants are immutable values, meaning once they are assigned a value, it cannot be changed. The keyword `let` would precede a constant declaration:

* `let pi = 3.14` has implicit type `float`.
* `let a = [1, 2, 3]` defines a constant list of integers.
* `let person = {| firstName: "John", var lastName: "Doe" |}`: even though `lastName` is a variable within the record, it is immutable due to the constant declaration of `person`.

What it would imply:

* **Value assignment**: `x := 5` would be a compile error if `x` is a constant.
* **List modifications**: trying to modify an element of a constant list, such as `a[1] := 4`, would not be permitted.
* **Function parameters**: constants could not be passed as mutable parameters. Thus, `mut person changeName` would be flagged during compilation.

### Private names

An identifier starting with `_` would be private to its module, like `let _pi = 3.14`. The name `_` alone is already used in [[pattern matching|Pattern matching]].

### Several declarations at once

* `let x: float = 10.0; y: float = 7.0` would define `x` and `y`.
* `let x/y/z = 0` would define the three identifiers `x`, `y` and `z` to be equal to `0`.

### Mutable parameters

Variables could be passed as mutable to functions: `mut year addOne`, supposing the function `addOne` increments its parameter.
