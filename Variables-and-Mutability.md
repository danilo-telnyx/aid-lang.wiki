# Variables and Mutability

All bindings in AID are **immutable by default**. This supports predictable behavior in concurrent/async code, safer reasoning by the Cortex, and fewer bugs in API handlers.

## Immutable Bindings (Default)

```aid
name := "AID"
name = "changed"        // ❌ COMPILE ERROR: cannot mutate immutable binding
```

## Mutable Bindings

Use the `mut` keyword to opt into mutability:

```aid
mut counter := 0
counter = counter + 1   // ✅ OK

mut user := User { id: 1, name: "Dan", email: "dan@x.com" }
user.name = "Danilo"    // ✅ OK — entity fields are mutable when binding is mut
```

## Constants

Compile-time constants use `const`. They must be deterministic — no function calls, no `reason` blocks.

```aid
const MAX_RETRIES = 3
const API_VERSION = "v1"
const TIMEOUT_MS = 5000
```

## Shadowing

Immutable bindings can be shadowed (re-declared) in the same scope. This is preferred over mutation for transformations:

```aid
input := read_body(req)
input := trim(input)           // shadows the previous binding
input := parse_json(input)     // shadows again — each step is immutable
```

Each shadowed binding is a new immutable value. The previous binding becomes inaccessible.
