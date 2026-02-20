# std.auth — Authentication Module (JWT + Bcrypt)

> **Added in v0.2.0**

The `std.auth` module provides JWT tokens, bcrypt password hashing, API key extraction, and auth middleware. Import with `use std.auth`.

## Operations

| Function | Description |
|----------|-------------|
| `auth.jwt_sign(claims, secret)` | Generate JWT token with auto-expiry (1h default) |
| `auth.jwt_verify(token, secret)` | Verify and decode JWT token |
| `auth.hash_password(password)` | Bcrypt hash with default cost |
| `auth.verify_password(password, hash)` | Bcrypt password verification |
| `auth.api_key(header_name)` | Extract API key from request headers |
| `auth.middleware(handler)` | Wrap routes with JWT auth middleware |

## Example

```aid
module main
use std.http
use std.auth

fn main() {
    server := http.new(port: 8080)

    server.post("/login") => fn(req) -> Response {
        token := auth.jwt_sign("{\"sub\":\"user1\"}", "my_secret")
        Response.json({ token: token })
    }

    server.post("/register") => fn(req) -> Response {
        hash := auth.hash_password("user_password")
        Response.json({ hash: hash })
    }

    // Protected route
    server.get("/admin") => auth.middleware(fn(req) -> Response {
        Response.json({ message: "Welcome, admin" })
    })

    server.start()
}
```

## Architecture

- JWT: `jsonwebtoken` crate (v9) with Bearer token extraction
- Bcrypt: `bcrypt` crate (v0.15) with default cost
- Middleware: Axum `from_fn` middleware
- Dependencies auto-detected — only included when used

## Generated Dependencies

- `jsonwebtoken = "9"` — when JWT operations are used
- `bcrypt = "0.15"` — when password hashing is used

## See Also

- [`examples/auth-demo.aid`](https://github.com/danilo-telnyx/aid-lang/blob/main/examples/auth-demo.aid)
