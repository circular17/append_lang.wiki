In Append, function declaration adopt the same word order as when they are called within expressions. The function itself is surrounded by double quotes to make it stand out.

Here the term "function" is used as a general term that encompasses functions that return a value (`fun`), subroutines that do not return a value (`sub`) and lazy-evaluated [[sequences|Sequence]] (`seq`).

As other identifiers, if the name of a function starts with `_` then it is private.

## Regular definition

One-liner functions can be done by providing the result after an arrow `=>`:
* `fun x "sqr" => x * x` will compute the square of `x`

The type of a parameter can be specified just after it and the parameters can be [[matched|Pattern matching]]:
```append
fun n int "factorial"
    | < 0 -> #err "Expecting positive number"
    | 0, 1 -> 1
    other n * ((n - 1) factorial)
```
Here the function is called recursively.

More complex functions can have a body in a `do`...`end` block:
```append
sub () "doProcess" do
    () firstPart
    () secondPart
    () thirdPart
end
```

Without an explicit `return` statement, the last instruction is the result of the function:
```append
fun () getNumber: int do
    1
    2
    3
end // result will be 3
```

Functions can also override an [[operator|Operators]]. For example to make the `+` [[operator|Operators]] return the concatenation of two [[strings|String]]:
```append
fun str1 str "+" str2 str => str1 ++ str2
```

## Error handling

Errors are handled as union types returned by functions. When a result different from a success (`#done` or `#ok` tag) is not handled explicitly by the code, it will stop the execution of the function and be returned directly.

This can be caught by a `when` block:
```append
// function "someStuff" without parameters, return void or an error
fun () "someStuff": () | #err any | #notNecessary any do
    // regular body of the function
when
    | #note @message -> resume // prevent a note from stopping the function
    | #notNecessary @message -> "This processing is not necessary so we'll stop" print
    | #warning @message -> {
        "We have been warned but we will continue anyway: {message}" print
        resume
    }
end
```


## Function as constant or variable

A function can be defined as a [[constant or variable|Constant and variable declarations]] using an expression.
```append
let h = f >> g // h is the composition of f then g
let double = :x => x*2 // doubles the value of x
```

When doing so, the constant or variable in the scope has precedence over regular function declarations. Hence the identifier points to a unique definition, not allowing signature overload. For example:
```append
let head = :s str => s[0]
```
The function head returns the first character of a string. But defining it like this will mask the `head` function that return the first element of a linked list.

See [[lambda functions]].