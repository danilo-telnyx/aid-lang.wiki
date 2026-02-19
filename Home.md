# AID — Auto-Intelligent Development Language

AID is a statically typed, compiled programming language designed for building intelligent APIs and web services. It introduces **embedded reasoning** — the ability to declare AI-powered decision logic directly in source code using natural language, compiled and optimized alongside traditional code.

AID compiles to native binaries or WebAssembly via Rust transpilation, ensuring high performance and portability. The language combines Go-like readability with Rust-like safety guarantees, adding first-class AI constructs that feel native to the language rather than bolted on.

The core innovation is the `reason` block — a language construct that lets developers declare *what* a decision should achieve while the Cortex (a local AI reasoning engine) handles the *how*. No cloud API calls, no network dependency. Everything runs locally.

## Current Status (v0.1.0) 🎉

### ✅ All Roadmap Features Complete
- Rust compiler with pest parser (~5,000+ lines)
- Full parser: entities, functions, async, pattern matching, loops, error handling, contracts, implements
- Reason blocks: AI-powered decision functions (V1 keyword matching)
- Evolve blocks: runtime telemetry logging + /telemetry endpoint
- Contract validation: English rules → type-safe validators + /validate endpoint
- Intent routing: auto-discovery by naming convention, /api/routes endpoint
- WASM compilation target (`--target wasm` → wasm32-wasip1)
- Auto-documentation generated at every build
- CLI: build, run, clean, docs, fmt, lint, cortex, rollback, evolve
- std.http → Axum mapping with routes, middleware, JSON support
- 6 working examples: hello, tickets, full-demo, contracts, intent, wasm-module

### 🔮 Next (v0.2.0)
- Cortex V1 with local AI model
- Standard library expansion (std.db, std.html)
- Package manager
- VS Code extension

## Key Features

- **Strong static typing** with local type inference
- **Immutable by default** — opt into mutability with `mut`
- **Entities** — structured data types with methods and defaults
- **`reason` blocks** — AI-powered decision logic as a language construct
- **`evolve` blocks** — self-improving code through telemetry feedback loops
- **Intent routing** — AI-native HTTP request routing ✅
- **Contracts** — natural language validation rules compiled to type-safe validators ✅
- **Auto-documentation** — every build generates complete docs automatically
- **HTTP server** built into the standard library
- **No null** — use `option<T>` for absent values, `result<T,E>` for errors

## Wiki Pages

| Section | Page |
|---------|------|
| **Getting Started** | [[Getting Started]] |
| **Type System** | [[Type System]] |
| **Variables & Mutability** | [[Variables and Mutability]] |
| **Entities** | [[Entities]] |
| **Functions** | [[Functions]] |
| **Control Flow** | [[Control Flow]] |
| **Error Handling** | [[Error Handling]] |
| **Modules** | [[Modules]] |
| **Reason Blocks** | [[Reason Blocks]] |
| **Evolve Blocks** | [[Evolve Blocks]] |
| **Intent Routing** | [[Intent Routing]] |
| **Contracts** | [[Contracts]] |
| **HTTP Server** | [[HTTP Server]] |
| **CLI Reference** | [[CLI Reference]] |
| **Architecture** | [[Architecture]] |
| **Roadmap** | [[Roadmap]] |
| **License** | [[License]] |
