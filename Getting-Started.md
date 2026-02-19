# Getting Started

## Installation

```bash
# Install the AID toolchain
curl -sSf https://install.aidlang.dev | sh

# Verify installation
aid --version
```

The installer provides:
- `aid` — compiler and build tool
- `cortex` — the local reasoning engine
- `aid-doc` — documentation generator (also runs automatically on build)

## Project Structure

```
my-project/
├── aid.toml            # Project configuration
├── src/
│   ├── main.aid        # Entry point
│   └── models/
│       └── user.aid    # Entity definitions
├── build/
│   ├── output.wasm     # Compiled binary
│   └── docs/           # Auto-generated documentation
└── .cortex/
    ├── telemetry/      # Evolve tracking data
    └── cache/          # Cortex compilation cache
```

Create a new project with:

```bash
aid new my-api
cd my-api
```

### Project Configuration (`aid.toml`)

```toml
[project]
name = "my-api"
version = "0.1.0"
entry = "src/main.aid"

[cortex]
mode = "hybrid"         # static | dynamic | hybrid
confidence = 0.85       # minimum confidence threshold
model = "cortex-1b"     # local model to use

[build]
target = "wasm"
optimize = true
docs = true             # generate docs on every build

[evolve]
storage = ".cortex/telemetry"
auto_approve = false    # require human approval for logic changes
```

## Hello World

```aid
// src/main.aid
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
# Build only
aid build

# Build and run
aid run

# Build, run, and watch for changes
aid run --watch
```

Example output:

```
$ aid build

  AID Compiler v1.0.0
  ────────────────────
  ✓ Parse          1 file, 0 errors
  ✓ Type Check     5 symbols resolved
  ✓ Transpile      Generated 84 lines of Rust
  ✓ Compile        build/output.wasm (42 KB)
  ✓ Docs           build/docs/ (2 files)

  Build complete in 1.1s

$ aid run
→ Server listening on http://localhost:8080
```

## What Happens Under the Hood

The AID compilation pipeline has six stages:

```
AID Source (.aid)
       │
       ▼
   1. Parse ──────────▶ Abstract Syntax Tree (AST)
       │
       ▼
   2. Type Check ─────▶ All types resolved, errors caught
       │
       ▼
   3. Cortex Process ─▶ reason/evolve/intent/contract → optimized logic
       │
       ▼
   4. Transpile ──────▶ Rust source code
       │
       ▼
   5. Compile ────────▶ WebAssembly binary (.wasm)
       │
       ▼
   6. Document ───────▶ Markdown/HTML docs (auto-generated)
```

1. **Parse** — `.aid` files are parsed into an AST
2. **Type Check** — Static type analysis with inference; all types resolved
3. **Cortex Process** — The Cortex engine processes AI constructs (`reason`, `evolve`, `intent`, `contract`) and generates optimized decision logic
4. **Transpile** — The enriched AST is transpiled to Rust
5. **Compile** — Rust compiles to WebAssembly
6. **Document** — Documentation is generated from the AST + Cortex outputs

Documentation generation is not optional — it's a compiler output, as fundamental as the binary itself.
