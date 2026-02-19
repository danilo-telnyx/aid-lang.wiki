# CLI Reference

## Commands

| Command | Description |
|---------|-------------|
| `aid new <name>` | Create a new project |
| `aid build` | Compile the project |
| `aid run` | Build and execute |
| `aid test` | Run tests |
| `aid clean` | Remove build artifacts |
| `aid docs` | Generate documentation only |
| `aid fmt` | Format source code |
| `aid lint` | Run linter |
| `aid cortex status` | Show Cortex engine status and model info |
| `aid cortex test <block>` | Test a specific reason block interactively |
| `aid evolve status` | Show evolution status for all tracked blocks |
| `aid evolve history <block>` | Show evolution history for a specific block |
| `aid rollback <name>` | Revert an evolved reason block to previous version |
| `aid rollback <name> --to <version>` | Revert to a specific version |

## Build Flags

| Flag | Description |
|------|-------------|
| `--release` | Optimized release build |
| `--no-docs` | Skip documentation generation |
| `--verbose` | Detailed Cortex output |

```bash
aid build                  # standard build
aid build --release        # optimized
aid build --no-docs        # skip docs
aid build --verbose        # detailed output
```

## Run Flags

| Flag | Description |
|------|-------------|
| `--port <number>` | Override the server port |
| `--watch` | Rebuild and restart on file changes |

```bash
aid run                    # build + execute
aid run --watch            # auto-rebuild on changes
aid run --port 3000        # override port
```

## Test Flags

| Flag | Description |
|------|-------------|
| `--reason` | Test reason blocks specifically |
| `--coverage` | Generate coverage report |

```bash
aid test                   # run all tests
aid test --reason          # test only reason blocks
aid test --coverage        # with coverage
```

## Docs Flags

| Flag | Description |
|------|-------------|
| `--serve` | Generate and serve docs locally |

```bash
aid docs                   # generate docs
aid docs --serve           # generate and serve locally
```
