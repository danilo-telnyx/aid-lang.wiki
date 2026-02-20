# Cortex V1 — Local LLM Integration

> **Added in v0.2.0**

Cortex is AID's local AI engine. It runs a **llama.cpp sidecar** on your machine — no cloud, no network, complete privacy.

## Architecture: Sidecar + Fallback

1. **`aid cortex serve`** starts a local HTTP server wrapping llama.cpp
2. Generated code tries the sidecar (localhost:8090) first
3. Falls back to V1 keyword matching if sidecar is unavailable
4. **Zero breaking changes** — existing reason blocks work without Cortex

## CLI Commands

| Command | Description |
|---------|-------------|
| `aid cortex pull` | Download a GGUF model (default: TinyLlama-1.1B-Chat, ~670MB) |
| `aid cortex serve` | Start the Cortex sidecar server |
| `aid cortex status` | Show model info, config, and sidecar health |
| `aid cortex init` | Generate `cortex.toml` configuration file |

## Quick Start

```bash
# Download the model
$ aid cortex pull

# Start the sidecar
$ aid cortex serve

# Build your app — reason blocks now use LLM
$ aid build main.aid
```

## Configuration (cortex.toml)

```toml
[model]
path = ".cortex/models/tinyllama.gguf"
temperature = 0.3
max_tokens = 100
top_p = 0.9

[sidecar]
port = 8090
timeout_ms = 5000

[fallback]
enabled = true
```

## How Reason Blocks Use Cortex

When Cortex is available, the compiler generates code that:
1. Builds a prompt from the reason block's goal + constraints + examples
2. Sends it to the local LLM via HTTP
3. Parses the response to extract the classification
4. Falls back to keyword matching if the LLM is unavailable

## Code Generation

- `compiler/src/codegen/cortex.rs` — Cortex-aware code generation
- `generate_cortex_reason_function()` — LLM-first with keyword fallback
- `generate_cortex_infer_function()` — HTTP client helper for sidecar
- `ureq` crate added for HTTP calls

## Example

See [`examples/cortex-demo.aid`](https://github.com/danilo-telnyx/aid-lang/blob/main/examples/cortex-demo.aid) — 3 reason blocks powered by Cortex V1.
