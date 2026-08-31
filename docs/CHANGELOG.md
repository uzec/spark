# Changelog

## Beta 2: Derive identity from the seed

- **Identity derived from the seed alone** (`spark-identity`, `Identity`)
  - The Ed25519 signing key, the X25519 key, the keyring AEAD key and the keyring address (`Addr`) are derived exactly as `docs/PROTOCOL.md` §2 specifies.
  - Only `from_mnemonic`, `from_seed` and `from_phrase` construct an `Identity`. The BIP-39 passphrase is fixed to empty and is not a parameter (`docs/PROTOCOL.md` §9.1 is still open).
  - No at-rest key storage (build-notes §5 lists it for stage 2; a `pure` crate has no filesystem and no passphrase is decided, so it is deferred to `spark-client`).
- **24-word mnemonics only** (`spark_crypto::Mnemonic`)
  - Entropy is passed in by the caller (`from_entropy`); the crate never reads OS randomness and has no `getrandom` dependency.
  - `parse` rejects valid 12-word phrases (`WrongWordCount`) as well as unknown words and bad checksums; surrounding whitespace is trimmed.
- **`spark-crypto` wraps audited primitives** (`spark-crypto`: `hash`, `kdf`, `sign`, `kem`, `secret`)
  - SHA-256, HKDF-SHA256 (extract and expand kept separate), Ed25519 and X25519, through `sha2`, `hkdf`, `ed25519-dalek` and `x25519-dalek`; no algorithm of its own.
  - Derived secret bytes are held in `Secret<N>`: zeroized on drop, compared in constant time, `Debug` shows only the length. `SigningKey` and `KemSecret` wrap the dalek keys, zeroized through their `zeroize` feature. `SigningKey`, `KemSecret` and `Mnemonic` also redact `Debug`; `Identity` shows only its `Addr`.
  - XChaCha20-Poly1305, HMAC-SHA256 and the RFC 9474 blind-signature client (all in `docs/PROTOCOL.md` §1) are not implemented yet.
- **Derivation frozen by committed test vectors** (`crates/spark-identity/tests/vectors.txt`, written by the `gen-vectors` example): two seeds (all-zero and counting entropy), each pinning the phrase, seed, both public keys, `addr` and the keyring key.
- **Harness rejects non-seed constructors of `Identity`** (`spark_invariants::check_identity_constructors`)
  - Reads `crates/spark-identity/src/lib.rs` and fails on a `pub fn` in `impl Identity` whose signature line returns `Self` or `Identity` (bare or in a `Result`) and is not one of the three seed constructors.
  - Also fails on `Deserialize`, `Default`, `From<[u8…]>` or `FromStr` derived or implemented for `Identity`.
  - New broken fixture: a `from_device_backup` constructor (`fixtures/broken/identity-backdoor.rs`).
- **Reproducibility check covers dependencies and build location** (`scripts/verify-reproducible.sh`, `scripts/build-repro.sh`)
  - The two builds go to differently named temporary directories outside the repo (were `repro-a` and `repro-b` inside it), so a pass also shows the output does not depend on the build path.
  - Artifacts under `release/deps/` are compared too (were top-level binaries and rlibs only).
  - Proc-macro dylibs (`.dylib`, `.so`, `.dll`) are excluded and listed on every run (the macOS linker writes their absolute output path into the install name after `--remap-path-prefix`; they never ship, and their output is in the compared rlibs).
  - `build-repro.sh` refuses an output directory inside the repo and remaps the output directory to `/target` (build scripts such as `serde_core`'s embed it).
  - `.gitignore` drops `repro-a` and `repro-b` and ignores `/out`.
- Measured:
  - 2026-08-31, `scripts/verify-reproducible.sh`, one machine, two differently named build directories: 15 → 65 artifacts byte-identical (now including `release/deps/` and the new dependencies); the excluded proc-macro dylibs differ in 53 bytes of 2.8 MB, all of it the output path (README "Status"; comment in the script).
  - 2026-08-31, the `docs/PROTOCOL.md` §2 derivation chain against an independent Python PBKDF2-HMAC-SHA512 and HKDF-SHA256 implementation: matches; the zero-entropy mnemonic matches the official BIP-39 test vector (README "Status").
- Tests added: 16
  - identity derivation (12): drift from the frozen vectors, two purposes sharing a key, weakened or corrupt mnemonics being accepted, secrets in `Debug` output.
  - identity constructors in the harness (4): a non-seed constructor, derive or impl for `Identity`; the vectors file going missing.
- Docs: README.md "Status" (stage 2 of 12; how gates 1 and 2 hold; `cargo test --workspace` and the artifact count).
- Total: 13 .rs files changed (10 new), +995 / −11 lines; data and config files: `.gitignore`, `scripts/build-repro.sh`, `scripts/verify-reproducible.sh`, `crates/spark-identity/tests/vectors.txt`; dependencies: added `sha2` 0.10, `hkdf` 0.12, `ed25519-dalek` 2, `x25519-dalek` 2, `bip39` 2, `zeroize` 1 and `subtle` 2 (`spark-crypto`), and `zeroize` 1 (`spark-identity`); tests: 14 → 30 (`cargo test --workspace` all passing).

## Beta 1: Correct the cargo-deny config

- **cargo-deny config corrected** (`deny.toml`)
  - `AGPL-3.0-or-later`, the workspace's own license, is on the license allow list (only `AGPL-3.0` was).
  - The empty `[bans.skip-tree]` table is removed.
- Total: No code changed; data and config files: `deny.toml`; dependencies unchanged; tests: 14 → 14 (`cargo test --workspace` all passing).

## Beta 0: Add workspace skeleton and invariant harness

- **Workspace skeleton: 15 crates, all stubs except the harness** (`Cargo.toml`, `crates/`, `server/`)
  - Eleven client crates from `spark-crypto` up to `spark-ffi` and `spark-cli`, the `spark-invariants` harness, and three servers, one per trust domain: `spark-keyring-server`, `spark-content-server`, `spark-issuer`.
  - Each library other than `spark-invariants` exports only a `STAGE` placeholder; the `spark` binary (`spark-cli`) prints its version and stage. No cryptography, no third-party dependencies.
  - Edition 2024, license `AGPL-3.0-or-later`; every crate is `#![forbid(unsafe_code)]`.
- **Crate graph enforced** (`docs/layering.toml`, `spark_invariants::check_layering`, `check_pure_sources`)
  - Every crate except the harness has a layer (dependencies point strictly downward) and a zone: `pure` (no network, filesystem or clock), `io`, or `boundary` (FFI and CLI, no cryptography). `spark-transport` is the only `io` crate below `spark-client`; the servers sit at layer 10, where no client crate may depend on them.
  - Each real `Cargo.toml` is checked against the declaration: undeclared or missing workspace dependencies, upward dependencies, I/O crates (`tokio`, `hyper`, `rusqlite`, …) in `pure` crates, cryptography crates in `boundary` crates.
  - The top-level `src/*.rs` files of `pure` crates may not name `std::net`, `std::fs`, `std::time::SystemTime`/`Instant` or `std::process` outside comments; a workspace member other than `spark-invariants` missing from `layering.toml` fails.
- **Permitted knowledge enforced for the three servers** (`docs/permitted-knowledge.toml`, `server/*-schema.toml`, `spark_invariants::check_permitted`)
  - Each server declares every persisted field in its `*-schema.toml`; the declaration must be a subset of that service's whitelist.
  - A banned-concept list (`sender`, `room`, `uploader`, `ip`, `transfer_history`, …) applies to every field and table name, matched on `_`-separated tokens so `ip` catches `client_ip` but not `receipt_count`; there is no allow list.
  - Checked against the declarations only; the server crates are stubs (gate 5 checks the real server).
- **Harness proven against deliberately broken stubs** (`crates/spark-invariants/fixtures/broken/`, `tests/broken_stubs.rs`)
  - Three fixture schemas (an upload-to-key link, a room membership index named as bookkeeping, a name transfer history); three layering slips checked against a reduced `layering.toml` fixture (`tokio` in `spark-chunk`, `spark-crypto` → `spark-client`, `spark-ffi` → `spark-chunk`); and `std::fs` named in a `pure` crate's source. Each rejection must name its specific reason.
  - The harness has no dependencies; its TOML reader (`toml_lite`) covers only the subset the manifests use and fails on anything else rather than skipping it.
- **Banned dependencies** (`deny.toml`, cargo-deny): HTML parsers, link-preview scrapers, embedded browsers and JS engines, push SDKs (`fcm`, `a2`) and telemetry (`sentry`, `opentelemetry`, `datadog-statsd`) are denied, as are wildcard versions and yanked crates; licenses are limited to an allow list.
- **Reproducible builds** (`.cargo/config.toml`, `[profile.release]`, `scripts/build-repro.sh`, `scripts/verify-reproducible.sh`)
  - Release and dev builds use one codegen unit, release builds also `panic = "abort"` with debuginfo stripped; incremental compilation is off for every build (`.cargo/config.toml`).
  - `build-repro.sh` fixes `SOURCE_DATE_EPOCH`, locale and timezone, disables incremental builds, remaps the repo and cargo-home paths and builds `--locked`.
  - `verify-reproducible.sh` builds twice into separate target directories and compares the SHA-256 of the top-level binaries and rlibs.
- Measured: 2026-08-31, `scripts/verify-reproducible.sh`, one machine, two builds: 15 artifacts byte-identical (README "Status").
- Tests added: 14
  - permitted knowledge (5): a server schema persisting a field outside its whitelist, a whitelist that contradicts its own ban list, token matching firing on innocent names.
  - layering (3): `Cargo.toml` files drifting from `layering.toml`, I/O named in `pure` sources, undeclared workspace members.
  - broken stubs (6): a check that passes everything; a manifest that half-parses.
- Docs: README.md (stage 1 of 12, the three nets), docs/SPARK-SPEC.md, docs/SPARK-BUILD-NOTES.md and docs/SPARK-AD.md, each with a Chinese copy in `docs/zh/`; docs/PROTOCOL.md (v0 draft: primitives, derivation, chunk format, lanes, server API, open questions).
- Total: 19 .rs files changed (19 new), +1064 / −0 lines; data and config files: `.gitignore`, `.cargo/config.toml`, `deny.toml`, `scripts/build-repro.sh`, `scripts/verify-reproducible.sh`, `docs/layering.toml`, `docs/permitted-knowledge.toml`, `server/keyring-schema.toml`, `server/content-schema.toml`, `server/issuer-schema.toml`, four fixtures in `crates/spark-invariants/fixtures/broken/`; dependencies: none (workspace crates only); tests: 0 → 14 (`cargo test --workspace` all passing).
