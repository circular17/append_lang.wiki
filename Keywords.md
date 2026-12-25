Append tries to have few reserved words: **symbols to calculate, words to structure**. Most words, like `print` or `fill`, are just names of functions.

## ✅ Available

| Keyword | |
|---|---|
| `type` | introduces a [type](https://github.com/circular17/append_lang/wiki/Type-declarations) |
| `func` | introduces a [function](https://github.com/circular17/append_lang/wiki/Function-declarations) |
| `var` | introduces a [variable](https://github.com/circular17/append_lang/wiki/Variable-and-constant-declarations) |
| `let` | introduces a [constant](https://github.com/circular17/append_lang/wiki/Variable-and-constant-declarations) |
| `else` | alternative of a condition: `a ? b else c` |
| `loop` | [repeats](https://github.com/circular17/append_lang/wiki/Flow-control) while a condition is true, for each value, or until `break` |
| `break` | exits the current loop |
| `next` | goes to the next iteration of the loop |
| `return` | returns to the caller |
| `require` | takes a value or [leaves the function](https://github.com/circular17/append_lang/wiki/Missing-values-and-errors) |
| `yes`, `no` | the two values of `bool` |
| `or`, `xor`, `not` | [logic](https://github.com/circular17/append_lang/wiki/Operators) |

`any` and `like` introduce the types of a [generic function](https://github.com/circular17/append_lang/wiki/Function-declarations), but they are not reserved: a variable can have this name.

## 💡 Ideas

Words that have been considered. Some may become useful, others could be replaced by symbols or simple functions.

* Declarations: `enum` (enumerator), `sub` (function without result).
* Types: `set`, `dict`.
* [[Records|Record]]: `const`, `base`, `init`, `prop`, `new`.
* Functions: `async`, `global`, `defer`, `mut`, `yield`.
* Blocks: `wise`, `when`, `resume`, `with`.
* Loops: `repeat`.
* Operators: `in` (checks if an element is within a collection), `by` (step of a [[range|Range]]).
