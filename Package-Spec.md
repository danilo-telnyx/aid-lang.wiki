# Package Specification

> **Designed in v0.2.0** — See [docs/PACKAGE-SPEC.md](https://github.com/danilo-telnyx/aid-lang/blob/main/docs/PACKAGE-SPEC.md) for the full specification.

## Overview

AID's package system uses `aid.toml` for project configuration and dependency management, similar to Cargo.toml.

## Manifest (aid.toml)

```toml
[package]
name = "my-app"
version = "1.0.0"
description = "My AID application"
license = "MIT"
authors = ["Your Name"]

[dependencies]
community/redis = "^1.2.0"
community/postgres = "~2.0.0"

[dev-dependencies]
testing/mock-http = "^0.5.0"
```

## CLI Commands

| Command | Description |
|---------|-------------|
| `aid install` | Install all dependencies from aid.toml |
| `aid install <package>` | Add a dependency |
| `aid search <query>` | Search the registry |
| `aid publish` | Publish your package |

## Features

- **Semver versioning** with `^`, `~`, and exact version constraints
- **Central registry** at `registry.aidlang.dev`
- **Git-based sources** for private/custom packages
- **Dependency resolution** with conflict detection
- **Security model** with package signing
