# std.db — Database Module (SQLite)

> **Added in v0.2.0**

The `std.db` module provides SQLite database operations. Import with `use std.db`.

## Operations

| Function | Description |
|----------|-------------|
| `db.connect("sqlite://path.db")` | Open SQLite database via rusqlite |
| `db.execute("SQL")` | Run DDL/DML statements (CREATE, INSERT, UPDATE, DELETE) |
| `db.query("SQL")` | Query database, returns `Vec<serde_json::Value>` with column mapping |
| `db.migrate("dir/")` | Run `.sql` migration files in alphabetical order |

## Example

```aid
module main
use std.http
use std.db

fn main() {
    db.connect("sqlite://data.db")
    db.execute("CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY, name TEXT)")
    db.execute("INSERT OR IGNORE INTO items (id, name) VALUES (1, 'Widget')")

    items := db.query("SELECT * FROM items")

    server := http.new(port: 8080)
    server.get("/items") => fn(req) -> Response {
        Response.json({ items: items })
    }
    server.start()
}
```

## Architecture

- Query results materialized at startup, served via Axum `AppState`
- Automatic column-to-JSON mapping (Integer, Real, Text, Blob, Null)
- `rusqlite` with `bundled` feature — no system SQLite dependency needed

## Generated Dependencies

- `rusqlite = { version = "0.31", features = ["bundled"] }` — added automatically when `use std.db` is detected

## See Also

- [`examples/database.aid`](https://github.com/danilo-telnyx/aid-lang/blob/main/examples/database.aid)
- [`examples/webhook-classifier/`](https://github.com/danilo-telnyx/aid-lang/tree/main/examples/webhook-classifier)
