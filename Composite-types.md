💡 This page contains ideas, except where ✅ is written. The examples need to be adapted to the current syntax.

What exists today to combine values: tuples, [[lists|List]], [[records|Record]] and [[tags|Type declarations]].

Composite types represent aggregated or organized data. They broadly encompass collections, associations, and tagged values.

## Summary

A collection is a series of values while an association pairs keys with values. Below is an overview:

**Collections**
```text
Name         Syntax      Ordered  Indexable  Deconstruct  Countable  Recursive  Unique  Lazy eval
-----------  ----------  -------  ---------  -----------  ---------  ---------  ------  ---------
Tuple        (T, U)        Yes       No          Yes         Yes        No        No       No
List         [T]           Yes       Yes         No          Yes        No        No       No
Linked list  T<>           Yes       No          No          No         Yes       No       No
Set          set{T}        No        No          No          Yes        No        Yes      No
Enumerator   T-enum        No        No          No          No         No        No       Yes
```

**Associations**
```text
Name        Syntax        Ordered  Indexable  Deconstruct  Countable  Recursive  Unique  Lazy eval
----------  ------------  -------  ---------  -----------  ---------  ---------  ------  ---------
Dictionary  [T -> U]        Yes       Yes         No          Yes        No        Yes    No
Record      {. a: U, b: V }  No        No          Yes         No         No        Yes    Property
```

Note: in records, keys are identifiers with potential varied types. Record values can be accessed by member name, not by index.

**Current direction for the notation**: the delimiters remind how the value is used.

| | Value | Type | |
|---|---|---|---|
| ✅ Tuple | `(2, 3)` | `(int, int)` | |
| ✅ List | `[2, 3]` | `[int]` | read with `l[0]` |
| ✅ Dictionary | `[5 -> "five"]` | `[int -> string]` | read with `d[5]` |
| ✅ Record | `{. name = "Ada" }` | `{. name: string }` | read with `p.name` |
| Set | `{\| 1, 2 }` | `{\| int }` | with a vertical bar like a union |

## Collections

### Tuple
✅ Available. A tuple contains a fixed number of values without naming them, in a certain order. The type is written like the value:
* `(12, 47)` has type `(int, int)`, which can also be written `int^2`.
* `("hello", 12.23)` has type `(string, float)`.

The values are read with [[pattern matching|Pattern matching]]:

```scala
func a: int 'divide' b: int => (a / b, a % b)
17 divide 5 | (@quotient, @rest) -> "{quotient}, rest {rest}" print
```

They can also be named directly: `let (@x, @y) = (3, 4)`.

### List

✅ Available: see [[list|List]].

### Linked list

A linked list is similar to a list except it is built by joining the items with `::` operator and ending with the empty linked list `<>`:
* `12::34::67::<>` is a linked list of type `int<>` with 3 elements.
* `12::others` is linked list with tail `others`, another linked list for elements after the head `12`.

### Set

A set is a collection of unique values of the same type. It is not ordered and elements can be added or deleted:
* `{1, 3, 2}` is the same as `{1, 2, 3}` and is of type `set{int}`.
* `{1, 2} {+} {2, 3}` will result to `{1, 2, 3}`.

### Enumerator

An enumerator is a lazy evaluated list. It can only be traversed once. It is represented by two generics types `T-enum` and `T-asyncEnum` where T is the type for enumerated items.

[[Ranges|Range]], which are ✅ available, are a simple case of it.

An enumerator can also be expressed with the `enum` keyword like a [[function|Function declarations]] that yields the values. For example:
```scala
enum n: int 'getNumbersSeq' -> int { // indicate the element type: int
    var i = 0
    i < n loop {
        yield i // provide a value
        i += 1
    }
}
```

The actual result type of this function is an enumerator `int-enum`. It is a record with a `fetch` function that return the next value. Here is how it would be implemented explicitly:
```scala
fun n int "getNumbersSeq": int-enum => {|
    _i int = 0
    state fun () "fetch" =>
        _i < n ? {
            let yieldValue = _i
            _i += 1
            return #ok yieldValue
        } else
            #done
|}
```

All collections are compatible with the `enum`/`asyncEnum` type because they can be enumerated.

## Associations

### Dictionary

✅ Available. A dictionary pairs unique keys with corresponding values. The type is written like the value, for example `[string -> int]`:

```scala
var ages = ["Ada" -> 36, "Alan" -> 41]
ages["Tim"] := 25                    // adds the key or replaces its value
ages["Ada"] print                    // #ok 36
ages["Bob"] \ fill 0 \ print         // 0
ages has "Tim" \ print               // yes
ages := ages without "Tim"
ages keys \ print                    // ["Ada", "Alan"]
ages loop (@name, @age) { "{name}: {age}" print }
```

As a key can be missing, reading gives an [[optional value|Missing values and errors]]. To change a value according to the current one, tell what to do if it is missing:

```scala
var counts: [string -> int] = []
["a", "b", "a"] loop @w { counts[w] fill 0 += 1 }    // starts with 0
counts print                                         // ["a" -> 2, "b" -> 1]

var stock = ["pen" -> 5]
func item: string 'sell' n: int -> void! {
  stock[item] require "unknown item" -= n            // leaves the function
  #ok
}
"ink" sell 1 \ print                                 // #err "unknown item"
```

The keys stay in the order in which they were added, but two dictionaries are equal whatever the order.

### Record

✅ Available: see [[record|Record]].

## Tagged value

Tags are ✅ available: see [[type declarations|Type declarations]] and [[missing values and errors|Missing values and errors]].
