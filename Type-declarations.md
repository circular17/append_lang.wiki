## ✅ Available

A type declaration is introduced with the `type` keyword. The type is a choice between tags, each one containing its own values. It can contain itself.

```scala
type tree = #empty | #node left: tree; value: int; right: tree

func t: tree 'sum' -> int
  | #empty -> 0
  | #node @left; @value; @right -> left sum + value + right sum

var t: tree = #node #empty; 5; (#node #empty; 8; #empty)
t print
t sum \ print
```

The values are read with [[pattern matching|Pattern matching]]. `=`, `!=`, `string` and `print` are available for all these types.

## 💡 Ideas

### Other types with a name

```text
type vec2 = float * float     // a tuple of two floats
var u = #vec2 (12.5, 8.0)     // a new variable of type vec2
```

[[Records|Record]] could be defined the same way and have specific features of inheritance.

### Generics

Generics could be defined with the generic parameters and a dash as a prefix:

```text
type<T> vec3 = T^3            // a tuple of three values of some type T
var v = #int-vec3 (1, 2, 3)
```

### Tags without declaration

A tag could be used without declaring it in a type, to clarify the intent of a value: `#ok 42` would be of type `#ok int`. Tags could be nested: `#ok #found 42` would be `#ok (#found 42)`. Types could then be combined in place, like `int | #err string`.

### Alias

See [[alias declarations|Alias declarations]].
