In Append, function declarations adopt the same word order as when they are called within expressions. The name of the function is surrounded by single quotes to make it stand out.

## ✅ Available

One-liner functions provide the result after an arrow `=>`. More complex functions have a body in braces, and the last instruction is the result.

```scala
func x: int 'sqr' => x * x

func a: int 'clamp' low: int; high: int -> int {
  a < low ? return low
  a > high ? return high
  a
}

func () 'answer' => 42

3 sqr \ clamp 0; 5 \ print
() answer \ print
```

The return type can be left out, except if the function is called before the end of its definition, in particular when it is recursive.

Parameters cannot be modified. To start from their value, copy it in a [[variable|Variable and constant declarations]]: `var n = n`.

The first parameter can be directly [[matched|Pattern matching]]:

```scala
func n: int 'factorial' -> int!
  | < 0 -> #err "Expecting positive number"
  | 0, 1 -> 1
  | _ -> n * ((n - 1) factorial \ require)

5 factorial \ print
-5 factorial \ print
```

Functions can also define an [[operator|Operators]] for other types:

```scala
func #point (@ax: int, @ay: int) '+' #point (@bx: int, @by: int)
  => #point (ax + bx, ay + by)

#point (1, 2) + #point (3, 4) \ print
```

Functions can be defined inside other functions, and use their variables. Several functions can have the same name with different types of parameters.

### Generic functions

A generic function works with several types. `any` gives a name to a type that can be anything. It is deduced from the values when calling the function:

```scala
any T func list: [T] 'second' -> T? => list at 1
any T, U func (@a: T, @b: U) 'swap' => (b, a)

[1, 2, 3] second \ print               // #ok 2
(1, "a") swap \ print                  // ("a", 1)
```

A value of such a type can be given, stored, compared with `=` or written, but there is no `+` for example. With `like`, the function can do what is possible with the given type:

```scala
any T like int
func {. x = @ax: T, y = @ay: T } 'plus' {. x = @bx: T, y = @by: T }
  => {. x = ax + bx, y = ay + by }

{. x = 1, y = 2 } plus {. x = 3, y = 4 } \ print
{. x = 1.5, y = 2.0 } plus {. x = 3.0, y = 4.0 } \ print
```

* The definition is checked with `int` here, then for each other type it is used with. If a type is not possible, the error is where the function is called.
* `any` applies only to the function that follows, on the same line or on the next one.
* Each type after `any` must be in the parameters.
* If there is also a function for the precise type, like `[int]`, it is preferred.

See also [[generic types|Type declarations]], [[functions as values|Lambda functions]] and [[missing values and errors|Missing values and errors]].

## 💡 Ideas

* A keyword `sub` for subroutines that do not return a value, and `enum` or `seq` for lazy-evaluated sequences (see [[composite types|Composite types]]).
* `async` before a function, `global` to make it accessible outside of its module without importing it.
* A name starting with `_` would be private.
* Effects, specified after `with`, to know what a function can do:
  ```text
  do with JSConsole
      "Hello" print
  end
  ```
