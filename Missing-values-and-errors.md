Errors are values returned by functions. There are no exceptions.

## ✅ Available

These types were added by [pull request 4](https://github.com/circular17/append_lang/pull/4).

| Type | Values | |
|---|---|---|
| `int?` | `#ok 5` or `#none` | an `int` that can be missing |
| `int!` | `#ok 5` or `#err "message"` | an `int`, or an error |
| `void!` | `#ok` or `#err "message"` | an action that can fail |

It applies to any type, not only `int`.

```scala
func a: int 'divide' b: int -> int?
  => b = 0 ? #none else a / b

func age: int 'ticketPrice' -> int! {
  age < 0 ? return #err "negative age"
  age < 12 ? 5 else 10
}

func a: int 'familyPrice' b: int -> int! {
  var x = a ticketPrice \ require    // leaves the function if it is an error
  var y = b ticketPrice \ require
  x + y
}

40 familyPrice 8
| #ok @price -> "price: {price}" print
| #err @message -> message print

10 divide 0 \ fill 0 \ print         // if it is missing, takes 0
-1 ticketPrice \ recover 10 \ print  // if it is an error, takes 10
```

| | `int?` | `int!` |
|---|---|---|
| other value | `\ fill 0` | `\ recover 0` |
| leave the function | `\ require` | `\ require` |
| leave with a message | `\ require "message"` | |

An error cannot be ignored: the program does not compile.

## 💡 Ideas

### Errors of .NET

Exceptions of .NET, for example a file that does not exist, would be caught when calling it and converted to `#err` with their message.

### Handling the errors of a whole function

A `when` block could handle all the errors of a function in one place. `resume` would continue the execution where it was, for example after a warning:

```text
func () 'someStuff' -> void! {
    // regular body of the function
}
when
    | #notNecessary @message -> "Processing is unnecessary so lets stop" print
    | #warning @message -> {
        "We have been warned but we will continue anyway: {message}" print
        resume
    }
```

### Errors with more than a message

The error could have its own type, to distinguish kinds of errors.
