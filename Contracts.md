# Contracts

> **Status: ✅ Implemented (V1)** — Natural language rules → type-safe validators.

Contracts combine interfaces with AI-generated validation. Describe validation rules in natural language; the compiler parses them into type-safe, efficient validation code at compile time.

## Syntax

```aid
contract <Name> {
    "<validation rule in natural language>"
    "<another rule>"

    fn <method>(<params>) -> <return_type>
}
```

A contract contains two types of declarations:
1. **Rules** — Quoted strings describing validation requirements in natural language
2. **Methods** — Function signatures that the contract enforces

## Working Example — contracts.aid

```aid
module main

use std.http

entity User {
    id: int
    name: string
    email: string
    age: int
    role: string = "viewer"
}

entity ApiError {
    code: int
    message: string
    field: string
}

contract UserAPI {
    "User ID must be a positive integer"
    "Name must be between 2 and 100 characters"
    "Email must contain exactly one @ symbol"
    "Age must be between 13 and 120"
    "Role must be one of: admin, editor, viewer"

    fn create(user: User) -> result<User, ApiError>
    fn get(id: int) -> option<User>
}

fn main() {
    server := http.new(port: 8080)

    server.get("/") => fn(req) -> Response {
        Response.text("AID Contract Validation Demo")
    }

    server.post("/users") => fn(req) -> Response {
        Response.json({ status: "validated" })
    }

    server.start()
}
```

## Recognized Rule Patterns

The V1 compiler recognizes these natural language patterns and generates corresponding validators:

| Pattern | Example Rule | Generated Check |
|---------|-------------|-----------------|
| **Positive integer** | "must be a positive integer" | `value > 0` |
| **Between N and M** | "must be between 2 and 100" | `value >= 2 && value <= 100` |
| **Contains** | "must contain exactly one @" | `value.contains("@")` |
| **One of** | "must be one of: admin, editor, viewer" | `["admin","editor","viewer"].contains(value)` |

## Generated Output

The compiler generates a `/validate` endpoint that validates input against all contract rules:

```bash
# Build and run
aid build examples/contracts.aid
./build/aid-contracts

# Test the validation endpoint
$ curl -X POST http://localhost:8080/validate \
  -H "Content-Type: application/json" \
  -d '{"id": -1, "name": "A", "email": "invalid", "age": 5, "role": "hacker"}'

{
  "valid": false,
  "errors": [
    {"field": "id", "rule": "User ID must be a positive integer"},
    {"field": "name", "rule": "Name must be between 2 and 100 characters"},
    {"field": "email", "rule": "Email must contain exactly one @ symbol"},
    {"field": "age", "rule": "Age must be between 13 and 120"},
    {"field": "role", "rule": "Role must be one of: admin, editor, viewer"}
  ]
}

$ curl -X POST http://localhost:8080/validate \
  -H "Content-Type: application/json" \
  -d '{"id": 1, "name": "Alice", "email": "alice@example.com", "age": 30, "role": "admin"}'

{
  "valid": true,
  "errors": []
}
```

## The /validate Endpoint

When a contract is present, the compiler automatically generates a `POST /validate` route that:
1. Accepts JSON input
2. Runs all contract rules against the input
3. Returns validation results with field-level error details

## Implementing Contracts

```aid
module handlers.users

use contracts.UserAPI

implement UserAPI {
    fn create(user: User) -> result<User, ApiError> {
        // Validation runs automatically before this code executes
        saved := try db.insert(user)
        return Ok(saved)
    }

    fn get(id: int) -> option<User> {
        // ID validation runs automatically (must be positive)
        return db.find_by_id(id)
    }
}
```

## ValidationError Entity

AID provides a built-in `ValidationError`:

```aid
entity ValidationError {
    field: string           // which field failed
    rule: string            // the natural language rule that was violated
    value: string           // the offending value (as string)
    code: string = ""       // optional machine-readable code
}
```

## Auto-Documentation Output

Contracts produce rich documentation because the rules are already natural language:

| Method | Parameters | Returns | Validations Applied |
|--------|-----------|---------|---------------------|
| create | user: User | result<User, ApiError> | Rules 1-5 |
| get | id: int | option<User> | Rule 1 |
