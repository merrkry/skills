---
name: rust-crates
description: Non-obvious preferred Rust crates and ecosystem maintenance shifts. Use when choosing, adding, or replacing a Rust dependency.
---

# Rust Crates

This guide skips obvious mainstream defaults (`serde`, `tokio`, `clap`, `anyhow`, `thiserror`, `reqwest`, `tracing`, `rayon`, `regex`, `axum`) and focuses on three failure modes: hand-rolling solved problems, overlooking strong org-backed crates, and picking stale crates from training data.

Prefer these crates over reimplementing what they provide unless the project must stay dependency-free. Resolve crate versions through Cargo or a registry lookup rather than from memory.

## Prefer Over Hand-Rolling

Crates that replace boilerplate, subtle edge-case code, or risky `unsafe` that agents often write by hand.

- `anstream` / `anstyle`: Stream-aware ANSI styling (TTY, pipe, `NO_COLOR`, and Windows console handling) instead of hardcoded escape codes or manual TTY checks; used by Cargo and `clap`.
- `arc-swap`: Lock-free atomic swaps of `Arc<T>` instead of `Arc<RwLock<T>>` for read-heavy, rarely updated config or state.
- `backon`: Composable sync and async retry policies (exponential backoff, jitter, filters) via `.retry()` instead of hand-rolled retry loops; built for Apache OpenDAL.
- `bon`: Compile-time-checked builders for structs and functions (named-argument style) instead of hand-written builder structs or runtime-checked builder macros.
- `camino`: UTF-8 path types (`Utf8Path`, `Utf8PathBuf`) instead of scattering `.to_str().ok_or(...)` across CLI and build tools.
- `derive_more`: Derives common standard traits (`From`, `Display`, `Deref`, arithmetic) on newtypes and wrappers instead of manual boilerplate impls.
- `directories`: Platform-standard config, cache, and data paths (XDG, macOS, Windows) instead of hardcoding `~/.config` or env-var branches; use `etcetera` for configurable layouts.
- `educe`: Customizable standard derives (`Debug`, `PartialEq`, `Hash`, `Default`) with per-field bounds and exclusions instead of manual trait impls.
- `figment`: Layered configuration merging (files, env vars, defaults) with per-value provenance for clear errors instead of ad-hoc env and file merging.
- `fs-err`: Drop-in `std::fs` wrapper that includes the failing path in every `io::Error` instead of wrapping every file call with manual context.
- `ignore`: Parallel directory traversal honoring `.gitignore` and custom ignore files instead of layering filters on `walkdir`; pair with `globset` for multi-glob matching.
- `insta`: Snapshot testing with interactive diff review (`cargo-insta`) instead of giant inline expected strings; use `snapbox` (from Cargo and `clap`) for CLI output and directory-tree snapshots.
- `itertools`: Iterator adaptors for chunking, grouping, deduplication, Cartesian products, and joining instead of mutable accumulator loops.
- `miette`: Source-annotated diagnostic errors with spans and help hints instead of hand-formatted line/column error strings.
- `moka`: Concurrent in-memory cache with TinyLFU eviction and TTL/TTI expiration (used by `crates.io`) instead of hand-rolled `Mutex<HashMap>` caches.
- `pin-project-lite`: Lightweight, proc-macro-free struct pin projection instead of `unsafe` `get_unchecked_mut()` in manual `Future` or `Stream` impls.
- `secrecy` / `zeroize`: Secret wrappers that redact values from `Debug`/`Display` logs and clear key material on drop instead of manual redaction impls.
- `strum`: Enum-to-string parsing, formatting, and variant iteration derives instead of hand-written `match` tables.
- `tokio-util`: Ready-made `CancellationToken`, `TaskTracker`, and framing codecs instead of ad-hoc `watch` shutdown channels and manual `JoinSet` bookkeeping.
- `toml_edit`: Format- and comment-preserving TOML editing (used by Cargo) instead of string patching or lossy `toml` round-trips.

## Org-Backed and Underused Picks

Production crates built or adopted by major open-source organizations and companies that agents often overlook.

- `argh`: Google's code-size-optimized derive CLI parser (from Fuchsia) when `clap`'s binary size or compile time is too heavy; use `lexopt` when zero dependencies matter most.
- `cap-std`: Bytecode Alliance's capability-based filesystem and network APIs for preventing symlink and `..` path-traversal bugs.
- `cc`: Invokes the platform C/C++ compiler from `build.rs` so `-sys` crates build self-contained without external Makefiles (recommended by rust-lang and Microsoft's Pragmatic Rust Guidelines).
- `chumsky`: Parser combinators with error recovery and rich diagnostics for DSLs and language frontends.
- `cxx`: Safe, statically checked bidirectional C++/Rust FFI bridge (used in Chromium and Android) instead of raw `extern "C"` bindings.
- `divan`: Fast, attribute-based wall-clock and allocation benchmarking (`#[divan::bench]`) with far less boilerplate than `criterion`.
- `fjall`: Pure-Rust embedded LSM-tree key-value store for write-heavy workloads and range scans without C++ RocksDB build overhead.
- `flate2` (`zlib-rs` backend): Pair `flate2` with Trifecta Tech / Prossimo's `zlib-rs` backend for C-level gzip/deflate speed in pure Rust.
- `foldhash`: Fast, compact non-cryptographic hasher adopted by `hashbrown` as its default hasher for trusted keys; use `rustc-hash` when deterministic hashing is required.
- `gix`: Pure-Rust Git implementation (gitoxide, adopted by Cargo) for repo inspection and operations without `libgit2` C build dependencies.
- `googletest`: Google's composable test matcher library with structured failure diffs.
- `gungraun`: Deterministic instruction- and cache-counting benchmarks via Valgrind/Callgrind (formerly `iai-callgrind`) for stable regression checks on noisy CI runners.
- `icu`: Modular Unicode internationalization (ICU4X, backed by Unicode and Google) for locale-aware formatting, collation, and segmentation without C ICU; use `unicode-segmentation` if you only need grapheme or word boundaries.
- `mimalloc`: Microsoft's high-throughput global allocator, recommended by Microsoft's Pragmatic Rust Guidelines for allocation-heavy binaries; libraries must not set a global allocator.
- `object_store` / `opendal`: Apache's unified storage abstractions (`object_store` from Arrow for lean async S3/GCS/Azure/local streaming; `opendal` for 50+ backends and layered retry/logging middleware) instead of heavy per-cloud SDKs.
- `papaya`: Lock-free concurrent hash map (epoch-based reclamation) as a low-latency, read-heavy alternative to sharded-lock `dashmap`.
- `redb`: Pure-Rust embedded copy-on-write B-tree key-value store with full ACID transactions and MVCC.
- `rustix`: Bytecode Alliance's safe, low-level bindings to POSIX, Unix, Linux, and Winsock-like syscalls instead of unsafe `libc` calls.
- `ureq`: Pure-Rust, Sans-IO synchronous HTTP client for CLIs and tools that should not pull in `tokio` just for blocking HTTP calls.
- `winnow`: Fast, zero-copy parser combinator library (adopted by Cargo and `toml`) for structured text, config formats, and binary protocols.
- `yoke`: Zero-copy lifetime erasure (from ICU4X and Google) for storing parsed views alongside their backing buffer without self-referential `unsafe`.
- `zerocopy`: Google's formally verified traits (`FromBytes`, `IntoBytes`) for safe zero-copy parsing and casting of binary layouts and network packets; use `bytemuck` for lightweight POD casting with lower compile-time cost.

## Maintenance and Ecosystem Shifts

Avoid selecting these crates from outdated examples or training data. Entries reflect long-term maintenance status and ecosystem shifts, not transient vulnerabilities.

### Use `std` instead

Prefer standard library APIs over these crates unless an older MSRV or a missing capability noted below requires them:

| Avoid | Use instead | Notes |
| --- | --- | --- |
| `async-trait` (static dispatch) | Native `async fn` in traits, or `impl Future + Send` / `trait-variant` | Stabilized in Rust 1.75; preserve `+ Send` bounds on public traits used with multithreaded executors, and keep `async-trait` when `dyn Trait` object safety is required. |
| `atty`, `is-terminal` | `std::io::IsTerminal` | Stabilized in Rust 1.70; `atty` is unmaintained. |
| `lazy_static`, `once_cell` | `std::sync::LazyLock`, `std::sync::OnceLock` | Stabilized in Rust 1.80 / 1.70 (plus `std::cell::LazyCell`, `OnceCell`); keep `once_cell` for `no_std` or fallible `get_or_try_init`. |
| `memoffset` | `core::mem::offset_of!` | Stabilized in Rust 1.77; keep `memoffset` if you need `span_of!`. |
| `num_cpus` (logical parallelism) | `std::thread::available_parallelism` | Stabilized in Rust 1.59; keep `num_cpus` when you specifically need physical core counts (`get_physical`). |
| `pin-utils` | `std::pin::pin!` or `pin-project-lite` | `pin-utils` is archived; `std::pin::pin!` stabilized in Rust 1.68. |

### Unmaintained, unsound, or discontinued

Do not add these to new projects. Replace them when touching existing dependencies, after verifying wire-format and behavioral compatibility:

| Avoid | Use instead | Reason |
| --- | --- | --- |
| `ansi_term` | `anstream` + `anstyle`, or `owo-colors` | Unmaintained. |
| `async-std`, `surf`, `tide` | `tokio` (or `smol`), `reqwest`, `axum` | Discontinued runtime and its HTTP client/server ecosystem. |
| `backoff` | `backon` | Unmaintained. |
| `bincode` | `postcard` (compact `no_std`) or `rkyv` (zero-copy) for new formats; `wincode` when keeping bincode wire compatibility | Discontinued / unmaintained; `postcard` and `rkyv` do not preserve bincode's wire format. |
| `derivative` | `educe` or `derive_more` | Unmaintained. |
| `directories-next`, `dirs-next` | `directories` (or `dirs`, `etcetera`) | Temporary forks from an earlier hiatus; upstream `dirs`/`directories` are maintained again. |
| `dotenv` | `dotenvy` | Unmaintained. |
| `error-chain`, `failure` | `thiserror`, `anyhow` | Deprecated legacy error crates. |
| `fxhash` | `foldhash` or `rustc-hash` | Unmaintained. |
| `humantime` | `jiff` | Stalled / unmaintained. |
| `iai-callgrind` | `gungraun` | Renamed; development continues under `gungraun`. |
| `instant` | `web-time` | Unmaintained (for native + WASM `Instant`/`SystemTime`). |
| `owning_ref` | `yoke` or `self_cell` | Permanently unsound and unmaintained with no patched release. |
| `paste` | `pastey` | Unmaintained. |
| `proc-macro-error`, `proc-macro-error2` | `syn::Error` or `manyhow` | Both unmaintained. |
| `rust-crypto` | `sha2`, `chacha20poly1305`, `aes-gcm`, `argon2`, `blake3` | Unmaintained legacy crate; distinct from the active RustCrypto org crates. |
| `rustls-pemfile` | `rustls-pki-types` (`PemObject`) | Archived; PEM parsing moved into `rustls-pki-types`. |
| `serde_cbor` | `ciborium` | Unmaintained. |
| `serde_yaml`, `serde_yml` | `serde-saphyr` (pure-Rust, panic-free YAML) | Both archived / unmaintained. |
| `sled` | `redb` or `fjall` | Stalled in beta without active maintenance. |
| `structopt` | `clap` (`derive` feature) | Deprecated; merged into `clap`. |
| `tempdir` | `tempfile` | Deprecated; merged into `tempfile`. |
| `tokio-tar` | `tar` (on a blocking thread) | Archived and unmaintained. |
| `tui` | `ratatui` | Unmaintained; continued as `ratatui`. |
| `unic` | `icu` | Unmaintained Unicode suite; superseded by ICU4X. |
| `users` | `rustix` or `uzers` | Unmaintained. |
| `winapi` | `windows-sys` (raw FFI) or `windows` (typed/COM/WinRT) | Superseded by Microsoft's official bindings. |
| `yaml-rust` | `saphyr` (pure-Rust YAML parser/AST) | Unmaintained. |

### Newer defaults

These crates are still maintained, so keep or use them when ecosystem interoperability or specific constraints require them. Otherwise, prefer the newer defaults:

| Older default | Prefer for new code | When the older crate still fits |
| --- | --- | --- |
| `chrono`, `time` | `jiff` (civil/timestamp/zoned types, built-in IANA TZ) | Interop with public APIs exposing `chrono`/`time`, or `no_std` (`time`). |
| `config` | `figment` | Existing projects already structured around `config`. |
| `derive_builder`, `typed-builder` | `bon` | Maintaining code that relies on their existing attributes. |
| `git2` | `gix` | Git write operations not yet covered by `gix`. |
| `native-tls`, `openssl` | `rustls` (defaults to `aws-lc-rs`) | Environments requiring the system OpenSSL or OS TLS stack. |
| `nix` | `rustix` | High-level Unix wrappers not yet in `rustix`. |
| `nom` | `winnow` or `chumsky` | Existing `nom` grammars. |
| `quickcheck` | `proptest` | Simple property tests without custom shrinking strategies. |
| `serde_urlencoded` | `serde_html_form` (repeated keys, sequences, empty values) | Legacy single-value query or form encoding without repeated keys. |
| `termcolor` | `anstream` + `anstyle` | Supporting legacy Windows consoles without ANSI escape support. |
| `warp` | `axum` | Maintaining existing `warp` services (upstream is low-activity maintenance). |

## Maintaining this skill

Keep this skill focused; do not add obvious mainstream defaults that agents already pick reliably.

- Add crates only when they fit one of the three sections above, sorted lexicographically within each section or table.
- Write one practical sentence stating what the crate replaces or why to pick it (do not copy vague `crates.io` blurbs).
- Base shift and avoidance entries on long-term maintenance or soundness status, not transient vulnerabilities.
- Keep recommendations and avoidance entries consistent so no crate appears in both.
