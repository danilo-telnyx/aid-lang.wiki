# AID — Auto-Intelligent Development Language

AID is a statically typed, compiled programming language designed for building intelligent APIs and web services. It introduces **embedded reasoning** — the ability to declare AI-powered decision logic directly in source code using natural language, compiled and optimized alongside traditional code.

AID compiles to **WebAssembly (WASM)** via Rust transpilation, ensuring portability across processors, operating systems, and deployment environments — from edge devices to cloud servers. The language combines Go-like readability with Rust-like safety guarantees, adding first-class AI constructs that feel native to the language rather than bolted on.

The core innovation is the `reason` block — a language construct that lets developers declare *what* a decision should achieve while the Cortex (a local AI reasoning engine) handles the *how*. No cloud API calls, no network dependency. Everything runs locally.

## Key Features

- **Strong static typing** with local type inference
- **Immutable by default** — opt into mutability with `mut`
- **Entities** — structured data types with methods and defaults
- **`reason` blocks** — AI-powered decision logic as a language construct
- **`evolve` blocks** — self-improving code through telemetry feedback loops
- **Intent routing** — AI-native HTTP request routing (planned)
- **Contracts** — natural language validation rules compiled to type-safe code (planned)
- **Auto-documentation** — every build generates complete docs automatically
- **HTTP server** built into the standard library
- **No null** — use `option<T>` for absent values, `result<T,E>` for errors
- **WASM compilation target** — write once, deploy anywhere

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

## Current Status

### ✅ Working
- Language specification (v1.0)
- Type system design
- Entity and function semantics
- Reason block and evolve block design
- HTTP server API design
- CLI command set
- Auto-documentation pipeline design

### 🚧 In Progress
- Parser and AST implementation
- Type checker
- Cortex engine V1 (keyword matching)
- Rust transpiler

### 📋 Planned
- Intent routing
- Contracts
- Package manager
- VS Code extension
- Cortex V1 with quantized model / vector engine
- Generics
