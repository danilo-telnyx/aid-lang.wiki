# std.html — Templates & Static Files Module

> **Added in v0.2.0**

The `std.html` module provides HTML templating, static file serving, and response helpers. Import with `use std.html`.

## Operations

| Function | Description |
|----------|-------------|
| `html.template("path", data)` | Render HTML template with variable substitution |
| `html.serve_static("dir/")` | Serve static files via tower-http ServeDir |
| `html.render(content)` | Return HTML response |
| `html.redirect(url)` | HTTP redirect response |

## Template Syntax

- `{{variable}}` — Variable substitution
- `{{#each items}}...{{/each}}` — Loop over arrays
- `{{#if condition}}...{{/if}}` — Conditional rendering

## Example

```aid
module main
use std.http
use std.html

fn main() {
    server := http.new(port: 8080)

    server.get("/") => fn(req) -> Response {
        data := { "title": "My App", "heading": "Welcome" }
        content := html.template("templates/index.html", data)
        html.render(content)
    }

    server.get("/static") => fn(req) -> Response {
        html.serve_static("public/")
    }

    server.start()
}
```

## Architecture

- Built-in recursive template engine with regex-based processing
- Static file serving via `tower_http::services::ServeDir`
- HTML responses via `axum::response::Html`

## Generated Dependencies

- `regex = "1"` — when `html.template()` is used
- `tower-http = { version = "0.6", features = ["fs"] }` — when `html.serve_static()` is used

## See Also

- [`examples/html-demo.aid`](https://github.com/danilo-telnyx/aid-lang/blob/main/examples/html-demo.aid)
