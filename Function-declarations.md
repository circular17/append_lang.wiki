In Append, function declaration adopt the same word order as when they are called within expressions. The function itself is surrounded by double quotes to make it stand out.

## Regular definition

One-liner functions can be done by providing the result after an arrow `=>`:
* `fun x "sqr" => x * x` will compute the square of `x`

The type of a parameter can be specified just after it and the parameters can be matched:
```append
fun n int "factorial"
    | < 0 -> #err "Expecting positive number"
    | 0, 1 -> 1
    other n * ((n - 1) factorial)
```
Here the function is called recursively.

More complex functions can have a body in a `do`...`end` block. Moreover they can override an operator:
```append
fun () "doProcess" do
    () firstPart
    () secondPart
    () thirdPart
    #done
end
```
The return value is the last instruction. Here it is the tag `#done`.

## Function as constant or variable

A function can be defined as a constant or a variable using an expression.
```append
let h = f >> g // h is the composition of f then g
let double = :x => x*2 // double is defined by a lambda that returns the value multiplied by 2
```

See [[lambda functions]]