💡 This page only contains ideas.

A function could be stored in a constant or variable using an expression:

```text
let h = f >> g            // h is the composition of f then g
let double = :x => x*2    // doubles the value of x
```

When doing so, the constant or variable in the scope would have precedence over regular function declarations. Hence the identifier would point to a unique definition, not allowing signature overload. For example:

```text
let head = :s string => s[0]
```

The function `head` would return the first character of a string. But defining it like this would mask the `head` function that returns the first element of a linked list.
