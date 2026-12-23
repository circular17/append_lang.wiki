## ✅ Available

A list contains values of the same type, in a certain order. The type is written with the type of the elements in square brackets, like `[int]`.

```scala
var a = [1, 2, 3]
var names: [string]          // empty by default
a[0] := 10                   // the first index is 0
a[1] += 5
a ++= [4, 5]
names ++= ["Ada"]
a print                      // [10, 7, 3, 4, 5]
names print
[1, 2] ++ [3] \ print
```

A list alone without elements, `[]`, needs a type: `var b: [int] = []`.

### Copies

A list behaves like a number: changing a variable never changes another one. In the same way, a function cannot change the list of the caller.

```scala
var a = [1, 2]
var b = a
b[0] := 9
"{a} {b}" print              // [1, 2] [9, 2]
```

### Reading elements

An index outside of the list stops the program. The functions `at`, `first` and `last` give an [[optional value|Missing values and errors]] instead.

```scala
var a = [10, 20]
a count \ print              // 2
a[1] print                   // 20
a at 5 \ fill 0 \ print      // 0
a first \ print              // #ok 10
```

### Going through the elements

See [[flow control|Flow control]].

```scala
["Ada", "Alan"] loop @name { "Hello {name}" print }
```

### Lists in lists

```scala
var grid = [[1, 2], [3, 4]]
grid[1][0] := 9
grid print
```

## 💡 Ideas

* Constant lists, with `let`.
* `mut myList add 12`, to allow a function to modify the list of the caller.
* Transforming, filtering and sorting with [[lambda functions|Lambda functions]].
* Other collections: see [[composite types|Composite types]].
