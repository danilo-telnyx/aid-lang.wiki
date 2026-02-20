# AID — Auto-Intelligent Development Language

AID is a statically typed, compiled programming language designed for building intelligent APIs and web services. It introduces **embedded reasoning** — the ability to declare AI-powered decision logic directly in source code using natural language, compiled and optimized alongside traditional code.

AID compiles to native binaries or WebAssembly via Rust transpilation, ensuring high performance and portability. The language combines Go-like readability with Rust-like safety guarantees, adding first-class AI constructs that feel native to the language rather than bolted on.

## Current Status: v0.2.0 — The 3 Pillars 🎉

### 🏛️ Pillar 1: Standard Library
- **[[std.db]]** — SQLite database (connect, query, execute, migrate)
- **[[std.env]]** — Environment variables & .env files
- **[[std.auth]]** — JWT tokens, bcrypt hashing, API keys, middleware
- **[[std.html]]** — HTML templates, static file serving, redirects

### 🧠 Pillar 2: Cortex V1
- **[[Cortex V1]]** — Local LLM via llama.cpp sidecar, keyword fallback
- No cloud, no network, 100% local AI

### 🛠️ Pillar 3: Developer Tools
- `aid new` — Project scaffolding (`--template api|minimal`)
- VS Code extension — Syntax highlighting & autocomplete
- **[[Package Spec]]** — aid.toml, semver, registry design

### 🚀 Showcase
- **Webhook Classifier** — Complete app using every AID feature (std.db, std.env, std.auth, std.html, reason, evolve, contracts, intent routing)

### ✅ Everything from v0.1.0
- Rust compiler with pest parser (~5,000+ lines, 58 tests)
- Reason blocks, evolve blocks, contracts, intent routing
- WASM compilation, auto-documentation
- Full CLI: build, run, new, clean, docs, fmt, lint, cortex, rollback, evolve
- 12 working examples

## Key Features

- **Strong static typing** with local type inference
- **Immutable by default** — opt into mutability with `mut`
- **Entities** — structured data types with methods and defaults
- **`reason` blocks** — AI-powered decision logic as a language construct
- **`evolve` blocks** — self-improving code through telemetry feedback loops
- **Intent routing** — AI-native HTTP request routing
- **Contracts** — natural language validation rules compiled to type-safe validators
- **Auto-documentation** — every build generates complete docs automatically
- **Standard library** — std.db, std.env, std.auth, std.html
- **Cortex V1** — local LLM for reason blocks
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
| **Cortex V1** | [[Cortex V1]] |
| **HTTP Server** | [[HTTP Server]] |
| **std.db** | [[std.db]] |
| **std.env** | [[std.env]] |
| **std.auth** | [[std.auth]] |
| **std.html** | [[std.html]] |
| **Package Spec** | [[Package Spec]] |
| **CLI Reference** | [[CLI Reference]] |
| **Architecture** | [[Architecture]] |
| **Roadmap** | [[Roadmap]] |
| **License** | [[License]] |
