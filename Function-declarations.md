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
type point = #point (int, int)
func a: point '+' b: point -> point
  => (a, b) | (#point (@ax, @ay), #point (@bx, @by)) -> #point (ax + bx, ay + by)

#point (1, 2) + #point (3, 4) \ print
```

Functions can be defined inside other functions, and use their variables. Several functions can have the same name with different types of parameters.

See also [[functions as values|Lambda functions]] and [[missing values and errors|Missing values and errors]].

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
