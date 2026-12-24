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

A pipe at the end applies to the result, whichever branch it comes from. Without `else`, there is no value, so the pipe is a part of the branch:

```scala
var x = 5
x > 3 ? "big" else "small" \ print       // writes one or the other
x > 3 ? "big" \ print                    // writes only if x > 3
```

To have a pipe in a branch before `else`, write brackets or braces: `x > 3 ? { a \ print } else { b \ print }`.

To choose according to a value, see [[pattern matching|Pattern matching]].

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

After a [[list|List]] or a [[range|Range]], the loop goes through its values. The keywords `break` and `next` work the same way.

```scala
["Ada", "Alan"] loop @name { name print }
1..=3 loop @i { i print }
1..=2 loop { "hip" print }           // the value is not needed

var results: [int!] = [#ok 5, #err "too bad"]
results loop                         // the cases apply to each value
| #ok @x -> x print
| #err @message -> message print
```

The instructions are always between braces. An expression after `loop` is a [[function|Lambda functions]], called with each value:

```scala
["Ada", "Alan"] loop 'print'
1..=3 loop @x => (x * x) print
```

A block `@x { ... }` is a part of the code around it: it can modify its variables and use `break`, `next` and `return`. A lambda `@x => ...` cannot. The value `@x` itself cannot be modified.

The list is evaluated once: changing it during the loop does not change what the loop goes through.

## 💡 Ideas

### Loop on other data

`loop` could also go through [[sets, dictionaries and enumerators|Composite types]].

### Block about a value

`person wise { "The person is {.firstName} {.lastName}" print }` would use the keyword `wise` to introduce instructions where the dot `.` directly refers to `person`, giving access to its members.

### Repeat on demand

`repeat` would only repeat when `next` is encountered, for example to go through an enumerator.
