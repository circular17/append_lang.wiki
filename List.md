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

A list declared with `let` cannot be modified, nor its elements. See [[constants|Variable and constant declarations]].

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

### Transforming, filtering and sorting

These functions give a new list. They receive a [[lambda or an existing function|Lambda functions]], and also apply to [[ranges|Range]].

```scala
var a = [3, 1, 2]
a map @x => x * 10 \ print           // [30, 10, 20]
a where @x => x > 1 \ print          // [3, 2]
a sort '<' \ print                   // [1, 2, 3]
a sort '>' \ print                   // [3, 2, 1]
a reduce 0; '+' \ print              // 6, starting with 0
```

The function given to `sort` tells if the first value goes before the second.

### Lists in lists

```scala
var grid = [[1, 2], [3, 4]]
grid[1][0] := 9
grid print
```

## 💡 Ideas

* `myList without 5` to remove a value and `myList has 5` to look for it, like in a [[dictionary|Composite types]].
* `mut myList add 12`, to allow a function to modify the list of the caller.
* Other collections: see [[composite types|Composite types]].
