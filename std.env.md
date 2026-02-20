# std.env — Environment Variables Module

> **Added in v0.2.0**

The `std.env` module provides environment variable access and `.env` file loading. Import with `use std.env`.

## Operations

| Function | Description |
|----------|-------------|
| `env.get("KEY")` | Read env var as `Option<String>` (returns `None` if unset) |
| `env.require("KEY")` | Read env var as `String` (panics if missing) |
| `env.load_dotenv()` | Load `.env` file using `dotenvy` crate |
| `env.all()` | Get all env vars as `HashMap<String, String>` |

## Example

```aid
module main
use std.http
use std.env

fn main() {
    env.load_dotenv()
    port := env.get("PORT")
    secret := env.require("JWT_SECRET")

    server := http.new(port: port)
    server.get("/config") => fn(req) -> Response {
        Response.json({ port: port })
    }
    server.start()
}
```

## Generated Dependencies

- `dotenvy = "0.15"` — added automatically when `env.load_dotenv()` is used

## See Also

- [`examples/env-demo.aid`](https://github.com/danilo-telnyx/aid-lang/blob/main/examples/env-demo.aid)
