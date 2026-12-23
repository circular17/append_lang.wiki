Append is designed to make it easy to control the flow of the program and carry data along the way.

## ✅ Available

### Chaining

The pipe `\` carries the value to the next function: `12 square \ double`. See [[function calls|Function calls]].

### Conditional branching

```scala
12 > 10 ? "greater" else "not greater" \ print
var n = 5
n > 3 ? {
  "big" print
  n := 3
}
n print
```

Without `else`, there is no value. To choose according to a value, see [[pattern matching|Pattern matching]].

### Loops

A loop with a condition repeats as long as it is true. Without condition, it repeats until `break` or `return`. The keyword `next` goes to the next iteration.

```scala
var i = 0
i < 10 loop {
  i += 1
  i = 3 ? next
  i = 6 ? break
  i print
}
```

## 💡 Ideas

### Loop on data

When the data is enumerable, `each` would loop over the values, until the end of the data is reached or a `break` or `return` instruction is encountered (see [[range|Range]]):

```text
0 ..= 9 each @n
    "n = {n}" print
```

The item could be directly matched, for example to handle errors:

```text
a each
| #ok @x -> result += x
| #err @e -> return #err e
```

### Block about a value

`person wise { "The person is {.firstName} {.lastName}" print }` would use the keyword `wise` to introduce instructions where the dot `.` directly refers to `person`, giving access to its members.

### Repeat on demand

`repeat` would only repeat when `next` is encountered, for example to go through an enumerator.
