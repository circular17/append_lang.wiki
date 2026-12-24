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

### Constants

The keyword `let` declares a constant. The value is required, and the type is optional.

```scala
let pi = 3.14
let limit: int = 100
let a = [1, 2, 3]
"{pi} {limit} {a}" print
```

A constant cannot be changed, and neither can what it contains: `pi := 3.0`, `a[1] := 4` and `a ++= [4]` are errors, found before the program runs.

### What can be modified

Only what is declared with `var` can be modified. The parameters of [[functions|Function declarations]] and the values named with `@x` are like constants. To start from their value, copy it in a variable:

```scala
func l: [int] 'with_zero' {
  var copy = l
  copy[0] := 0
  copy
}

let a = [1, 2, 3]
a with_zero \ print          // [0, 2, 3]
a print                      // [1, 2, 3]
```

The variable can even have the same name as the parameter: `var l = l`.

## 💡 Ideas

### Private names

An identifier starting with `_` would be private to its module, like `let _pi = 3.14`. The name `_` alone is already used in [[pattern matching|Pattern matching]].

### Several declarations at once

* `let x: float = 10.0; y: float = 7.0` would define `x` and `y`.
* `let x/y/z = 0` would define the three identifiers `x`, `y` and `z` to be equal to `0`.

### Mutable parameters

Variables could be passed as mutable to functions: `mut year addOne`, supposing the function `addOne` increments its parameter. This would be refused for a constant.
