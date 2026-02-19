# Architecture

## Compilation Pipeline

AID source files go through six stages to produce a deployable binary and documentation:

```
AID Source (.aid)
       │
  ┌────▼────┐
  │  Parse   │──────▶ Abstract Syntax Tree (AST)
  └────┬────┘
       │
  ┌────▼────────┐
  │  Type Check  │──▶ Typed AST (all types resolved)
  └────┬────────┘
       │
  ┌────▼─────────────┐
  │  Cortex Process   │──▶ Enriched AST
  │                   │    • reason → decision logic
  │                   │    • evolve → telemetry integration
  │                   │    • intent → routing tables
  │                   │    • contract → validators
  └────┬─────────────┘
       │
  ┌────▼────────┐
  │  Transpile   │──▶ Rust source code
  └────┬────────┘
       │
  ┌────▼────────┐
  │  Compile     │──▶ Native binary or WASM (.wasm)
  └────┬────────┘
       │
  ┌────▼────────┐
  │  Document    │──▶ Markdown/HTML docs
  └─────────────┘
```

Example build output:

```
$ aid build

  AID Compiler v1.0.0
  ────────────────────
  ✓ Parse          12 files, 0 errors
  ✓ Type Check     847 symbols resolved
  ⚡ Cortex         3 reason blocks, 1 evolve, 1 intent, 1 contract
  ✓ Transpile      Generated 2,341 lines of Rust
  ✓ Compile        build/output.wasm (148 KB)
  ✓ Docs           build/docs/ (14 files)

  Build complete in 3.2s
```

## The Cortex Engine

The Cortex is a **local AI reasoning engine** embedded in the AID compiler. It processes all AI-related constructs during compilation.

### What It Is

- Analyzes natural language directives in AID source code
- Generates optimized, deterministic code from those directives
- Runs locally with no network access
- Specialized for classification, pattern matching, and validation

### What It Is Not

- Not a general-purpose LLM
- Does not connect to cloud services
- Does not generate AID code for the developer to edit
- Does not make decisions that aren't explicitly declared in `reason` blocks

## Cortex Modes

| Mode | Compile Time | Runtime | Use Case |
|------|-------------|---------|----------|
| `static` | ✅ Full analysis | ❌ None | Deterministic decisions, max performance |
| `dynamic` | ❌ Minimal | ✅ Full inference | Unpredictable inputs, complex reasoning |
| `hybrid` (default) | ✅ Full analysis | ✅ Fallback only | Best balance of speed and intelligence |

Configure in `aid.toml`:

```toml
[cortex]
mode = "hybrid"
confidence = 0.85
```

## Confidence Threshold

Every Cortex decision has a confidence score (0.0 to 1.0):

- **`static` mode** — If confidence is below threshold, the build **fails**. Developer must provide more examples or constraints.
- **`hybrid` mode** — Compile-time logic is generated at whatever confidence is achievable. At runtime, inputs below threshold trigger live inference.
- **`dynamic` mode** — All decisions at runtime. Confidence affects logging, not behavior.

## V1 Implementation

The initial Cortex supports two backends:

| Backend | Description | Trade-off |
|---------|-------------|-----------|
| **Quantized model** (default) | ~1B parameter model, quantized for CPU | More flexible, slower |
| **Vector similarity engine** | Embedding-based vector distance | Faster, less flexible |

The backend is selected automatically based on `reason` block complexity, or forced in config:

```toml
[cortex]
backend = "model"       # "model" | "vector" | "auto"
```

Both backends run entirely locally with no network access.

## Compilation Targets

AID supports two compilation targets:

| Target | Flag | Output | Use Case |
|--------|------|--------|----------|
| **Native** (default) | `--target native` | Platform binary (macOS/Linux) | Production servers, CLI tools |
| **WASM** | `--target wasm` | `.wasm` binary (wasm32-wasip1) | Edge computing, sandboxed execution, portability |

### WASM Compilation

When building with `--target wasm`, the compiler:
1. Transpiles AID → Rust (same as native)
2. Compiles Rust → wasm32-wasip1 using the `wasm32-wasip1` target
3. Produces a `.wasm` binary (typically ~1.9 MB for a full module)

```bash
$ aid build examples/wasm-module.aid --target wasm
  ✓ Parse
  ✓ Transpile
  ✓ Compile (wasm32-wasip1)
  ✓ Binary → build/aid-wasm-module.wasm (1.9 MB)
  ✓ Docs
  Build complete
```

WASM modules can be run with any WASI-compatible runtime (Wasmtime, Wasmer, etc.).
