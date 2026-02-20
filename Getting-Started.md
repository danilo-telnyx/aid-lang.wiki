# Getting Started

## Installation

```bash
# Clone the repo
git clone https://github.com/danilo-telnyx/aid-lang.git
cd aid-lang

# Build the compiler (requires Rust)
cd compiler && cargo build --release
```

## Create a New Project

```bash
# Full API project (default) — templates, static files, migrations
./target/release/aid new my-api

# Minimal project
./target/release/aid new my-api --template minimal
```

### API Template Structure

```
my-api/
├── main.aid              # Entry point with std.http, std.env, std.html
├── .env                  # Environment config
├── .env.example          # Config template
├── .gitignore
├── README.md
├── templates/
│   └── index.html        # HTML template
├── public/
│   └── style.css         # Static assets
└── migrations/
    └── 001_init.sql      # Database migrations
```

## Hello World

```aid
module main

use std.http

fn main() {
    server := http.new(port: 8080)

    server.get("/") => fn(req) -> Response {
        Response.text("Hello from AID")
    }

    server.start()
}
```

## Build and Run

```bash
# Build
./target/release/aid build main.aid

# Run
./build/aid-main
# → 🚀 AID server listening on http://0.0.0.0:8080
```

## Enable Local AI (Cortex V1)

```bash
# Download a model (~670MB)
./target/release/aid cortex pull

# Start the sidecar
./target/release/aid cortex serve

# Now build — reason blocks use the local LLM!
./target/release/aid build main.aid
```

See [[Cortex V1]] for full configuration details.

## What Happens Under the Hood

```
AID Source (.aid)
       │
       ▼
   1. Parse ──────────▶ Abstract Syntax Tree (AST)
       │
       ▼
   2. Cortex Process ─▶ reason/evolve/intent/contract → optimized logic
       │
       ▼
   3. Transpile ──────▶ Rust source code (+ codegen for std.db, std.auth, etc.)
       │
       ▼
   4. Compile ────────▶ Native binary or WASM
       │
       ▼
   5. Document ───────▶ Auto-generated docs
```

## CLI Quick Reference

| Command | Description |
|---------|-------------|
| `aid build <file>` | Parse → transpile → compile |
| `aid build --target wasm` | Compile to WebAssembly |
| `aid run` | Build and run |
| `aid new <name>` | Create a new project |
| `aid clean` | Remove build artifacts |
| `aid docs` | Generate documentation |
| `aid fmt` | Format source files |
| `aid lint` | Lint source files |
| `aid cortex pull` | Download LLM model |
| `aid cortex serve` | Start Cortex sidecar |
| `aid cortex status` | Check Cortex health |

See [[CLI Reference]] for the complete command reference.

## Next Steps

- [[Reason Blocks]] — AI-powered decision functions
- [[std.db]] — Database operations
- [[std.auth]] — Authentication
- [[Cortex V1]] — Local AI setup
