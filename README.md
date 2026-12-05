# 9pe-server

Rust server that exposes a directory tree over 9P.e, a 9P2000-derived
protocol, using QUIC by default with legacy TCP as a fallback. The crate also
contains a GHOSTDAG consensus layer for distributed work, a WASM translator
runtime, a FUSE mounting client, and mesh-network discovery.

## What it does

- Serves files over 9P.e (`src/protocol/`) on port 5640. QUIC is the default
  transport (`src/transport/quic.rs`, built on `quinn` and `rustls`); `--no-quic`
  selects TCP (`src/transport/tcp.rs`).
- Runs translators as WebAssembly modules through `wasmtime` (`src/wasm/`), and
  hosts them from `translators/` and `srv/translators/` (`sqlite_translator.wasm`).
- Implements GHOSTDAG work ordering and distribution under `src/consensus/`
  (`ghostdag.rs`, `bounded_ghostdag.rs`, `work_distribution.rs`, `crypto.rs`).
- Discovers peers on a mesh port (9650 by default) using `mdns-sd`
  (`src/mesh.rs`, `src/network/`).
- Provides a client side that can mount a remote namespace through FUSE
  (`src/fuse_mount.rs`, `src/cli/commands/client.rs`).
- Optionally exposes compute host functions via OpenCL (`src/opencl/`,
  `opencl3`) and SYCL (`src/sycl/`, `sycl_wrapper/`, compiled by `build.rs`
  when AdaptiveCpp's `acpp` is installed).

## Layout

- `src/main.rs` - entry point; parses `src/cli/` and dispatches the subcommand.
- `src/lib.rs` - library root; declares the modules `auth`, `auto_mount`,
  `config`, `cli`, `consensus`, `error`, `fuse_mount`, `mesh`,
  `namespace_manager`, `network`, `protocol`, `server`, `settrans`, `stats`,
  `synth`, `sycl`, `transport`, `wasm`, plus `mesh_control`,
  `consensus_control`, `compute_control`, `util`.
- `src/server/` - `builder.rs` (builder-pattern configuration), `session.rs`,
  `handler/`.
- `src/cli/commands/` - `serve.rs`, `client.rs`, `auto_mount.rs`.
- `9PE/` - path dependency published as the crate `ninepee`.
- `tests/` - integration, property and end-to-end tests (QUIC, FUSE, mesh,
  consensus, SYCL, ninepee extensions).
- `legacy/tests/` - older test suite, not compiled by the default test target.
- `examples/` - C and WAT translators plus build scripts.
- `proofs/`, `coq/` - Coq specifications; `z3/`, `verification/` - SMT-LIB
  files and `z3/run_tests.py`.
- `ui/` - static HTML/JS/CSS dashboard; `src-tauri/` and `tauri-app/` - Tauri
  desktop wrapper; `gtk_*.py` - GTK dashboards.
- `config.toml` - server, consensus, GPU and logging settings.

## Requirements

- A Rust toolchain with Cargo (edition 2021).
- For the mount client: FUSE support (`fuser`).
- Optional: OpenCL runtime for `opencl3` host functions; AdaptiveCpp (`acpp`)
  for SYCL; `qemu`/ARM toolchain only when cross-compiling (see
  `DEPLOYMENT_GUIDE.md`).

Key dependencies from `Cargo.toml` include `tokio`, `clap`, `quinn`,
`rustls`, `wasmtime`, `wasmtime-wasi`, `fuser`, `opencl3`, `argon2`,
`ed25519-dalek`, `mdns-sd`, `serde`, `toml`, `reqwest` and `sha2`.

## Build / Run

`DEPLOYMENT_GUIDE.md` documents the release build:

```sh
cargo build --release
# binary: target/release/ninep-server
```

Start the server:

```sh
./target/release/ninep-server serve --port 5640 --root .
```

`serve` accepts `--bind`, `--port`, `--root`, `--no-quic`, `--server-name`,
`--mesh-port`, `--mesh`, `--max-message-size` and `--workers`. A configuration
file can be passed with `--config` (or the `NINEPEE_CONFIG` environment
variable).

Other subcommands:

```sh
ninep-server client connect <server> [--port 5640] [--tcp]
ninep-server client mount <server|auto> [--mount-point <dir>]
ninep-server client cleanup
ninep-server auto-mount start --mount-point <dir>
ninep-server auto-mount stop|status|list
ninep-server version
```

## Tests

```sh
cargo test
```

The `tests/` directory holds property-based tests (`proptest`) and end-to-end
tests for QUIC, FUSE, mesh and consensus. Files ending in `.disabled` are not
compiled. Z3 checks are run with `python3 z3/run_tests.py`; the Coq proofs
under `proofs/` and `coq/` require `coqc` and have no build script in the repo.

## Status / Notes

- The `9PE/` crate (`ninepee`, a path dependency) currently contains only
  `pub fn hello() {}`; the protocol messages used by the server live in
  `src/protocol/`.
- The repository root contains many design and strategy documents
  (`*.md`) describing intended capabilities; they are broader than what the
  code implements and should be read as design notes, not API documentation.
- Licensed under the GNU Affero General Public License v3 (see `LICENSE`;
  `Cargo.toml` declares `AGPL-3.0-or-later`).
