## ✅ Available

From the strongest to the weakest:

| Operators | |
|---|---|
| `-a` `!a` | opposite |
| `a f b; c` | [function calls](https://github.com/circular17/append_lang/wiki/Function-calls) |
| `*` `/` `%` | |
| `+` `-` | |
| `..=` `..<` | [ranges](https://github.com/circular17/append_lang/wiki/Range) |
| `++` | joins strings or lists |
| `<` `<=` `=` `!=` `>=` `>` | comparisons |
| `&` | logical and |
| `or` `xor` | |
| `not` | |
| `\` | pipe |
| `? else` | condition |
| <code>&#124; -></code> | [pattern matching](https://github.com/circular17/append_lang/wiki/Pattern-matching) |
| `:=` `+=` `-=` `*=` `/=` `%=` `++=` `&=` | assignments |

The length of a negation tells how far it applies: `!` sticks to the next value or function, `not` applies to everything after it.

```scala
func a: int 'even' => a % 2 = 0
5 !even \ print          // opposite of: 5 even
not 4 even & 5 even \ print
```

Operators can be defined for other types with a [[function|Function declarations]].

## 💡 Ideas

### Exponentiation

`a ^ b`, stronger than the multiplication.

### Bits

`xor` could also apply to integers. Shifts are rare, so they would be functions with a name instead of `<<` and `>>`, with a signed and an unsigned version.

### Function composition

`f >> g` would be `f` then `g`. See [[lambda functions|Lambda functions]].

### Set operators

Those operators could be applied to sets and to types that are convertible to sets like [[lists|List]] and sequences (see [[composite types|Composite types]]). They ignore duplicates.

* `A {-} B` is the set difference, so elements in A that are not in B.
* `A {+} B` is the set union, so elements that are either in A or B or both.
* `A {&} B` is the set intersection, so elements that are in both A and B.
* `A {*} B` is the cartesian product, the set of all possible tuples of elements of A and B.
* `A {^} n` is the cartesian power, so similar to a cartesian product but done on the same set `n` times.
* `A {=} B` checks that elements of A are also in B and vice versa, ignoring duplicates.
* `A {!=} B` checks A is not equal to B, ignoring duplicates. That's the contrary of above `{=}`.
* `A {<} B` checks that A is a subset of B, but A is different than B.
* `A {<=} B` checks that A is a subset of B.
* `A {>} B` checks that A includes B but A is different than B.
* `A {>=} B` checks that A includes B, and A can be equal to B.
