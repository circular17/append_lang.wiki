## General declaration keywords

* `let` introduces a [[constant|Variable and constant declarations]].
* `var` introduces a [[variable|Variable and constant declarations]]. It can be used within a record.
* `fun` introduces a [[function|Function declarations]] with a return value.
* `sub` introduces a [[subroutine|Function declarations]] i.e. a function without return value.
* `enum` introduces an [[enumerator|Enumerator]] function or lambda.
* `type` introduces a named [[type|Type declarations]].
* `alias` introduces a [[type alias|Alias declarations]].

## Type keywords

* `any` represents any type.
* `set` prefixes a [[set]] of value, or introduces the setter of a property within a record.
* `dict` prefixes a [[dictionary]].
* `yes` and `no` are the two possible boolean values.

## Record keywords

* `var` as seen above modifies a member of a [[record]] to be a variable.
* `const` modifies a member to be a constant (cannot even be modified when cloning the [[record]]).
* `base` specifies that a base member is required or assigned.
* `init` specifies that a member needs to be defined in the constructor.
* `prop` introduces a property of a [[record]].
* `new` starts the constructor block of code (ended with `end` keyword).

## Function keywords

* `async` appears before `fun` or `sub` to modify a [[function|Function declarations]] to be asynchronous.
* `global` appears before `fun` or `sub` to modify a [[function|Function declarations]] to be accessible outside of module even if the module is not imported explicitly (useful for [[operator|Operators]] overloading).
* `defer` is a suffix to a function called to return the promise instead of the result.
* `mut` is a prefix to a parameter to indicate its content is going to be changed by the [[function|Function declarations]].
* `return` returns to the caller (useful to exit in advance).
* `yield` returns one value for the [[sequence]] and pauses until next element is queried.

## Code blocks keywords

* `do` starts a code block. Alternatively a function result can be defined with an arrow `=>` and an inline block is within braces `{`...`}`.
* `end` ends a code block.
* `wise` after a variable introduce a [[wise block]] where the variable members are directly accessible.
* `when` introduces the error matching block.
* `resume` instructs to resume execution after an error.

## Loop keywords
* `while` introduces a conditional loop.
* `iter` introduces a potentially infinite loop if `next` is used
* `for` introduces a loop on the elements of the value to its left
* `break` exits current loop
* `next` skip loop iteration

## Operator-like keywords

* `or` is the logical disjunction and symmetric to the `&` [[operator|Operators]].
* `xor` is the exclusive or.
* `in` checks if an element is within a collection.
* `else` is for the alternative in the ternary expression: ...`?` ... `else` ...
* `by` allows to specify a step for a range
