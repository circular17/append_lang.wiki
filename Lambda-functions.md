A function can be used as a value: stored in a variable, or given to another function.

## ✅ Available

### Lambdas

A lambda is a function without name, written where it is needed. `@x` gives a name to the value that it receives.

```scala
[1, 2, 3] map @x => x * 2 \ print            // [2, 4, 6]
[1, 2, 3] where @x => x > 1 \ print          // [2, 3]
[3, 1, 2] sort @a; @b => a > b \ print       // [3, 2, 1]
```

The type is written when it cannot be deduced. A function in a variable is called like any other one:

```scala
var double = @x: int => x * 2
var answer = () => 42
5 double \ print
() answer \ print
```

A lambda can directly name what the value contains, with a [[pattern|Pattern matching]]:

```scala
[(1, 2), (3, 4)] map (@x, @y) => x * y \ print   // [2, 12]
[#circle 1, #circle 2] map (#circle @r) => r \ print
```

The brackets are needed around `#circle @r`, because `#circle @r => r` is a tag containing a lambda.

The body can be a block in braces, and `return` leaves only the lambda.

### Chaining

The body stops before the pipe `\`, so there is no need for brackets:

```scala
var names = ["Grace", "", "Ada"]
names
\ where @n => n != ""
\ map @n => "Hello {n}"
\ sort '<'
\ loop 'print'
```

It also stops before `|`. To use [[pattern matching|Pattern matching]] inside a lambda, put brackets:

```scala
[0, 5] map @x => (x | 0 -> "zero" | _ -> "other") \ print
```

### Existing functions

The name of a function between single quotes is its value. This works with operators as well.

```scala
func x: int 'square' => x * x
[1, 2, 3] map 'square' \ print               // [1, 4, 9]
[1, 2, 3] reduce 0; '+' \ print              // 6
```

### Types of functions

The type is written like a lambda, in brackets: `(int => bool)`, `(int; int => int)` with several parameters, `(() => int)` without parameter. The brackets are not needed when it is already between delimiters, like in a list: `[int => bool]`.

```scala
func l: [int] 'count_if' test: (int => bool) -> int {
  var n = 0
  l loop @x { x test ? n += 1 }
  n
}
[1, 5, 8] count_if @x => x > 4 \ print       // 2
```

A variable containing a function has precedence over the functions with the same name.

### Variables outside of the function

A function used as a value keeps the variables as they were when it was created. It can read them but not modify them.

```scala
func n: int 'adder' -> (int => int) => @x => x + n
var add_ten = 10 adder
5 add_ten \ print                            // 15
```

To modify a variable while going through a list, use [[a loop|Flow control]].

## 💡 Ideas

* Composition: `f >> g` would be the function applying `f` then `g`.
* Objects that are shared, to exchange values between functions.
