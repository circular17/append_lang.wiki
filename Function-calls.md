In Append, function calls adopt a fluid syntax by placing the function name after the first parameter. This approach enhances readability, drawing inspiration from the fluent design and binary operators.

## ✅ Available

### Basic function calls

Instead of wrapping arguments in brackets, you simply follow them with the function. Without parameter, the call starts with `()`.

```scala
func () 'greetings' => "Good morning" print
"hello" print
() greetings
```

Function calls are stronger than operators: `1 + 3 sqr` is `1 + (3 sqr)`.

```scala
func x: int 'sqr' => x * x
(1 + 3) sqr \ print      // 16
2 * 2 sqr \ print        // 8, as it is 2 * (2 sqr)
```

### Chaining function calls

The pipe `\` applies a function to everything before it. It can start a line.

```scala
func x: int 'sqr' => x * x
4 sqr \ print            // 16
1 + 3
\ sqr
\ print                  // 16
```

### Functions with multiple parameters

The second parameter comes after the function, and the others are separated by `;`. An argument can itself be a call.

```scala
func x: int 'sqr' => x * x
func a: int 'add' b: int => a + b
func a: int 'clamp' low: int; high: int => a < low ? low else a > high ? high else a
2 add 3 \ print          // 5
2 add 3 sqr \ print      // 11, as it is 2 add (3 sqr)
15 clamp 0; 10 \ print   // 10
```

### Giving a function

A parameter can be a function, either a [[lambda|Lambda functions]] or an existing one between quotes.

```scala
[1, 2, 3] map @x => x * 2 \ print   // [2, 4, 6]
[3, 1, 2] sort '<' \ print          // [1, 2, 3]
```

### Opposite of a function

`5 !even` is the opposite of `5 even`.

### Unused values

An instruction whose value is not used, like `x + 1` followed by other instructions, gives a warning before the program runs. The program runs anyway. In the same way, `x = 5` alone gives a warning, because it compares: use `x := 5` to change the variable.

## 💡 Ideas

### Mutable parameters

`mut myList add 12`: the keyword `mut` would denote that `myList` will be modified.

### Asynchronous functions

By default, asynchronous functions would be awaited, ensuring synchronous behavior. To proceed without waiting, one would use the keyword `defer`: `"phonebook.txt" readFile defer` would return a promise rather than directly providing the file content.
