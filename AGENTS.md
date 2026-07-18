# Agent notes

## Cursor Cloud specific instructions

This environment is scoped to **gossipsub-interop** (Shadow-based GossipSub interop). Other suites (`transport-interop`, `hole-punch-interop`, `perf`) are out of scope unless explicitly requested.

### What runs here

| Piece | Role |
|-------|------|
| `gossipsub-interop/run.py` | Generates Shadow configs, builds binaries via `make binaries`, runs the sim |
| Shadow v3.3.0 | Network simulator (`shadow` on `PATH`, typically `~/.local/bin`) |
| Impl binaries | `go`, `rust`, `jvm`, `nim` under `gossipsub-interop/` (see `IMPLEMENTATIONS` in `experiment.py`) |

Standard commands are in [`gossipsub-interop/README.md`](gossipsub-interop/README.md) and [`gossipsub-interop/Makefile`](gossipsub-interop/Makefile).

### Non-obvious gotchas

- **`run.py` always runs `make binaries`**, which builds *all* implementations (including Nim), even if `--composition` is only `go`. Ensure Nim (`nim`/`nimble` via choosenim), Go (≥ 1.24.1 per `go-libp2p/go.mod`), recent Rust stable, and JDK/Gradle are available before any `uv run run.py …`.
- **Shadow build**: install with `CXX=g++ CC=gcc ./setup build --clean` if the default `c++` (clang) fails linking `-lstdc++`. See CI steps in `.github/workflows/gossipsub-interop-pr.yml`.
- **PATH**: keep `/usr/local/go/bin`, `~/.local/bin` (Shadow + `uv`), `~/.nimble/bin`, and Cargo’s bin dir on `PATH`.
- **Quick validation**: `make -C gossipsub-interop test-go` (go-only partial-messages / chain / fanout). Hello-world from the README: `cd gossipsub-interop && uv run run.py --node_count 2 --composition go --scenario "partial-messages" && uv run checks/partial_messages.py latest/`.
- **Lint**: `cd gossipsub-interop && uv run ruff check .`
- **Go unit tests**: `cd gossipsub-interop/go-libp2p && go test ./...`
- Full `make test` is large (many Shadow scenarios across go/rust/jvm/nim). Prefer filtered targets (`test-go`, `test-rust-only`, or a single `uv run run.py …`) while iterating.
- Outputs land under `gossipsub-interop/shadow-outputs/`; `latest` is a symlink to the last run. Checks look for `"msg":"All parts received"` in each host `*.stdout`.
