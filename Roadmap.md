# Roadmap

## ✅ Completed

| Feature | Date |
|---------|------|
| Language specification v1.0 | 2026-02-19 |
| Type system design | 2026-02-19 |
| Entity and function semantics | 2026-02-19 |
| Reason block design | 2026-02-19 |
| Evolve block design | 2026-02-19 |
| HTTP server API design | 2026-02-19 |
| CLI command set design | 2026-02-19 |
| Auto-documentation pipeline design | 2026-02-19 |
| Contract and intent routing design | 2026-02-19 |
| GitHub repository and wiki | 2026-02-19 |

## 🚧 In Progress

- **Parser and AST** — Parsing `.aid` files into an abstract syntax tree
- **Type checker** — Static type analysis with inference
- **Cortex engine V1** — Keyword matching for `reason` blocks
- **Rust transpiler** — AID AST → Rust source code
- **WASM compilation** — Rust → WebAssembly pipeline

## 📋 Planned

- **Intent routing implementation** — AI-native HTTP routing via Cortex
- **Contract implementation** — Natural language validation rules → generated validators
- **Evolve telemetry pipeline** — Runtime feedback loop for self-improving reason blocks
- **Auto-documentation generator** — Compile-time doc generation from AST + Cortex
- **Standard library** — `std.http`, `std.json`, `std.io`, `std.time`, `std.crypto`, etc.
- **Test framework** — Built-in testing with reason block–specific assertions

## 🔮 Future Vision

- **Cortex V1 release** — Quantized model (~1B params) and vector similarity engine running locally
- **Package manager** — Dependency management for AID projects
- **VS Code extension** — Syntax highlighting, intellisense, reason block previews
- **Generics** — Generic type parameters for entities and functions
- **Database module** — `std.db` with query builder and ORM-like ergonomics
- **WebSocket support** — `std.ws` for real-time communication
- **Cortex plugin system** — External models as fallback reasoning backends
- **Cloud deployment tooling** — One-command deploy to edge/cloud platforms
