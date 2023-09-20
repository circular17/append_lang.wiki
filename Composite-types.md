Composite types represent aggregated or organized data. They broadly encompass collections, associations, and tagged values.

## Summary

A collection is a series of values while an association pairs keys with values. Below is an overview:

**Collections**
```text
Name         Syntax      Ordered  Indexable  Deconstruct  Countable  Recursive  Unique  Lazy eval
-----------  ----------  -------  ---------  -----------  ---------  ---------  ------  ---------
Tuple        T*U           Yes       No          Yes         Yes        No        No       No
List         [T]           Yes       Yes         No          Yes        No        No       No
Linked list  ::T           Yes       No          Yes         No         Yes       No       No
Set          set{T}        No        No          No          Yes        No        Yes      No
Sequence     seq->T        No        No          No          No         No        No       Yes
```

**Associations**
```text
Name        Syntax        Ordered  Indexable  Deconstruct  Countable  Recursive  Unique  Lazy eval
----------  ------------  -------  ---------  -----------  ---------  ---------  ------  ---------
Dictionary  dict{T->U}      No        Yes         No          Yes        No        Yes    No
Record      {|a U, b V|}    No        No          Yes         No         No        Yes    Property
```

Note: in records, keys are identifiers with potential varied types. Record values can be accessed by member name, not by index.

## Collections

### Tuple

A [[tuple]] is an aggregation of values, that has fixed length, is ordered and values are not named:
* `(12, 47)` is a tuple of type `int * int`
* `("hello", 12.23)` is a tuple of type `str * float`

Tuples can be deconstructed:
* `let (x, y) = (3, 4)` will deconstruct the tuple `(3, 4)` so `x` will be equal to `3`

### List

A [[list]] is a series of values of the same type, that has variable length and is ordered. It can be accessed by index:
* `let a = [1, 2, 3]` defines a constant list of type `[int]`
* `a[1] = 2` is true

### Linked list

A [[linked list]] is similar to a list except it is built by joining the items with `::` operator and ending with the empty linked list `<>`:
* `12::34::67::<>` is a linked list of type `::int` with 3 elements
* `12::others` is linked list with tail `others`, another linked list for elements after the head `12`.

### Set

A [[set]] is a collection of unique values of the same type. It is not ordered and elements can be added or deleted:
* `{1, 3, 2}` is the same as `{1, 2, 3}` and is of type `set{int}`
* `{1, 2} {+} {2, 3}` will result to `{1, 2, 3}`

### Sequence

A [[sequence]] is a lazy evaluated list. It can be expressed like a [[function|Function declarations]]. For example:
```scala
seq n int "getNumbersSeq": int do
    var i int = 0
    while i < n {
        yield i
        i += 1
    }
end
```
Each value is provided by a `yield` instruction.

All collections are compatible with the `seq` type because they can be enumerated.

## Associations

### Dictionary

A [[dictionary]] is a collection of unique keys associated with values. It is not ordered and keys can be added or deleted:
* `var d = dict{5 -> "five", 7 -> "seven"}` defines a variable dictionary of type `dict{int -> str}`
* `d[5] := "cinco"` changes the value associated with the key `5`

### Record

A [[record]] represents a collection of named values. While they bear similarities to objects in object-oriented programming with attributes such as properties and constructors, records in Append have their distinctive characteristics. Records can either be anonymous or have a designated type name.

**Basic Usage**: Create a point with an anonymous type.
* `let p1 = {| x: 4, y: 6 |}` defines a point that assumes the type `{| x int, y int |}`, which can also be written as `{| x/y int |}`.

**Named Records**: Naming a record gives it a unique identity.
* `var r = Rectangle {| x: 0, y: 0, width: 100, height: 100 |}` defines a variable rectangle of the named type `Rectangle`. This name differentiates it from a similar anonymous record.

**Deconstruction**: Records also support [[deconstruction]].

* `let {| x |} = {| x: 4; y: 6 |}` extracts the specific value `x` from the record into a local constant `x`.
* `let {| x: horizontal |} = {| x: 4; y: 6 |}` will renaming during deconstruction storing the value in a local constant `horizontal`.

## Tagged value

A tag can be put before any value to express a [[tagged value]]. Tags are used for example to express success or errors:
* `#ok 42` is of type `#ok int` and expresses the success of a function, returning the value 42
* `#done()` or `#done` expresses the success of a function, but without return value

These results can be handled with [[pattern matching]].

Tags are ordered:
* `#ok #found 42` is `#ok (#found 42)` where #ok is the containing tag.