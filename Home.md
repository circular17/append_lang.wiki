Append is a programming language crafted on the core philosophy of appending actions directly to data, promoting a harmonious blend of functional and fluent design principles.

## How to read this wiki

Each page separates two things:

* ✅ **Available**: works today in the virtual machine. The exact reference is [SPEC.md](https://github.com/circular17/append_lang/blob/main/SPEC.md).
* 💡 **Ideas**: hypotheses for the future. Nothing is decided, neither the feature nor its syntax. Examples may use notations that need to be adapted to the current syntax.

## Pages

| Page | ✅ Available | 💡 Ideas |
|---|---|---|
| [[Predefined types]] | `int`, `float`, `bool`, `string`, `void` | integers without limit |
| [[Variable and constant declarations]] | `var`, `let` | private names, several names at once |
| [[Operators]] | arithmetic, comparison, logic, `++` | sets, composition, exponentiation, bits |
| [[Function calls]] | `a f b; c`, pipe `\`, `!f` | `mut`, `defer` |
| [[Function declarations]] | `func`, nested functions, `any T func` | `sub`, `async`, effects, error blocks |
| [[Lambda functions]] | `@x => ...`, `'name'`, `(int => bool)` | composition, shared objects |
| [[Flow control]] | `? else`, `loop`, `break`, `next` | `wise`, `repeat` |
| [[Pattern matching]] | `\| pattern -> ...` | lists |
| [[Type declarations]] | tags, names of types, choices, generic types | |
| [[Missing values and errors]] | `int?`, `int!`, `fill`, `recover`, `require` | `when` block, `resume` |
| [[Alias declarations]] | `type name = ...` | |
| [[List]] | `[int]`, `a[0]`, `++=`, `count`, `at`, `map`, `where`, `sort`, `reduce` | `mut` |
| [[Range]] | `1..=10`, `0..<10` | steps, descending ranges |
| [[Composite types]] | tuples, records, dictionaries | sets, enumerators |
| [[Record]] | `{. name = "Ada" }`, `p.name` | default values, copy with a change |
| [[Keywords]] | reserved words of today | words considered |
| [[Translation]] | | writing programs in any language |

## What changed since the first ideas

| First idea | Now |
|---|---|
| `n int` | `n: int` |
| `fun`, `sub` | `func` |
| `"name"` around the name of a function | `'name'` |
| `do ... end` | `{ ... }` |
| `while`, `repeat` | `condition loop { ... }`, `loop { ... }` |
| `a each @x` | `a loop @x { ... }` |
| `:x => x * 2` | `@x => x * 2` |
| `-->` or `other` for the default case | `\| _ ->` |
| `str` | `string` |
| `yes and no` | `yes & no` |
| `x ?? 0` | `x \ fill 0` or `x \ recover 0` |
| `int * int` | `(int, int)` |
| `#circle radius: float` | `#circle float` |
| `alias` | `type` |
| `#done` | `#ok` without value |
| errors returned automatically | `x \ require` |
| `$n` for a variable | `n` |
