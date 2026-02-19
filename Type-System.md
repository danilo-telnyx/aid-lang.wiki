# Type System

AID uses a **strong, static type system with local type inference**. Every value has a known type at compile time. The compiler infers types where possible, but explicit annotations are always available.

## Scalar Types

| Type | Description | Example |
|------|-------------|---------|
| `int` | 64-bit signed integer | `42`, `-1`, `0` |
| `float` | 64-bit floating point (IEEE 754) | `3.14`, `-0.5` |
| `bool` | Boolean | `true`, `false` |
| `string` | UTF-8 string | `"hello"`, `""` |
| `byte` | Unsigned 8-bit integer | `0xFF`, `255` |

## Composite Types

| Type | Description | Example |
|------|-------------|---------|
| `array<T>` | Ordered, variable-length collection | `[1, 2, 3]` |
| `map<K, V>` | Key-value hash map | `{ "a": 1, "b": 2 }` |
| `option<T>` | Value that may or may not exist | `Some(42)`, `None` |
| `result<T, E>` | Success or error | `Ok(data)`, `Err(e)` |
| `stream<T>` | Asynchronous data stream | *(see [[Functions]] — Async)* |
| `entity` | Named structured type | *(see [[Entities]])* |

## Type Inference

The walrus operator `:=` triggers type inference. The compiler deduces the type from the right-hand expression.

```aid
name := "AID"               // inferred: string
port := 8080                 // inferred: int
ratio := 0.75                // inferred: float
active := true               // inferred: bool
tags := ["api", "fast"]      // inferred: array<string>
config := { "port": 8080 }   // inferred: map<string, int>
```

Explicit annotation uses `name: type = value` syntax:

```aid
port: int = 8080
name: string = "AID"
verbose: bool = false
```

## Type Aliases

Create named aliases for complex types:

```aid
type UserID = int
type Headers = map<string, string>
type Handler = fn(Request) -> Response
```

## Nullability

AID has **no null**. Absence of a value is expressed through `option<T>`:

```aid
fn find_user(id: int) -> option<User> {
    // returns Some(user) or None
}

// Caller must handle both cases
match find_user(42) {
    Some(user) => greet(user)
    None => log("User not found")
}
```

This eliminates null pointer errors by design. See [[Error Handling]] for more on `option<T>` and `result<T, E>`.
