# Roadmap

## ✅ Completed

| Feature | Date |
|---------|------|
| Language specification v1.0 | 2026-02-19 |
| Type system design | 2026-02-19 |
| Entity and function semantics | 2026-02-19 |
| Reason block design + V1 implementation | 2026-02-19 |
| Evolve block design + V1 telemetry | 2026-02-19 |
| HTTP server API design + Axum codegen | 2026-02-19 |
| CLI command set (build, run, clean, docs, fmt, lint, cortex, rollback, evolve) | 2026-02-19 |
| Auto-documentation pipeline | 2026-02-19 |
| Contract validation (English rules → type-safe validators) | 2026-02-19 |
| Full parser (entities, async, pattern matching, loops, error handling, contracts, implements) | 2026-02-19 |
| Rust transpiler (AST → Rust/Axum code generation) | 2026-02-19 |
| GitHub repository, wiki, and project website | 2026-02-19 |
| 4 working examples (hello, tickets, full-demo, contracts) | 2026-02-19 |
| Intent routing (auto-discovery by naming convention, /api/routes endpoint) | 2026-02-19 |
| 5 working examples (hello, tickets, full-demo, contracts, intent) | 2026-02-19 |
| WASM compilation target (`--target wasm` → wasm32-wasip1) | 2026-02-19 |
| 6 working examples (hello, tickets, full-demo, contracts, intent, wasm-module) | 2026-02-19 |
| **v0.1.0 release — All roadmap features complete** | **2026-02-19** |

## 📋 v0.2.0 Roadmap

- **Cortex V1** — Quantized local model (~1B params) replacing keyword matching
- **Standard library expansion** — `std.db` (database), `std.html` (templating), `std.ws` (WebSocket), `std.crypto`
- **Test framework** — Built-in testing with reason block–specific assertions
- **Evolve V2** — Telemetry-driven retraining with approval workflow
- **Generics / Traits** — Full generic type parameters

## 🔮 Future Vision

- **Cortex V1 release** — Quantized model (~1B params) and vector similarity engine running locally
- **Package manager** — Dependency management for AID projects
- **VS Code extension** — Syntax highlighting, intellisense, reason block previews
- **Generics** — Generic type parameters for entities and functions
- **Database module** — `std.db` with query builder and ORM-like ergonomics
- **WebSocket support** — `std.ws` for real-time communication
- **Cortex plugin system** — External models as fallback reasoning backends
- **Cloud deployment tooling** — One-command deploy to edge/cloud platforms
