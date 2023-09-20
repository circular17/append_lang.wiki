In Append, function declaration adopt the same word order as when they are called within expressions. The function itself is surrounded by double quotes to make it stand out.

The lines begin with the kind of function: `fun` if it returns a value, `sub` (for subroutine) if it doesn't and finally `seq` if it is a lazy-evaluated [[sequence]].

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

Function can also override an [[operator|Operators]]. For example to make the `+` operator return the concatenation of two strings:
```append
fun str1 str "+" str2 str => str1 ++ str2
```

## Function as constant or variable

A function can be defined as a [[constant or variable|Constant and variable declarations]] using an expression.
```append
let h = f >> g // h is the composition of f then g
let double = :x => x*2 // doubles the value of x
```

When doing so, the constant or variable in the scope has precedence over regular function declarations. Hence the identifier points to a unique definition, not allowing signature overload.

See [[lambda functions]].