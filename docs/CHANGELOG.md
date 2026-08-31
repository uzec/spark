# Changelog

## Beta 4: Implement the three servers

- **Server storage records its own shape** (new crate `server/spark-store`, `Db`; layer 9, zone `io`)
  - In-memory tables whose rows carry named fields; every write records its field names, and `Db::inventory` lists every field ever written, deleted rows included.
  - `put_if_absent` is the one write-once primitive (content names, spent tokens, spent vouchers).
  - Each service is an in-process `handle(Request) -> Response` over its own `Db`; none listens on a network yet.
- **Keyring service implemented** (`server/spark-keyring-server`, `Keyring::handle`)
  - Authentication is stateless: the challenge is an HMAC of the address and the current minute under a server secret, the address must be the hash of the presented key, and the signature must verify over the current challenge. The caller sets the minute (`set_minute`); the service reads no clock.
  - One snapshot and an indexed delta list per address; a new snapshot drops the deltas, an append reports `compact` from the 64th delta on, and bytes that are not a chunk are refused.
  - Quota starts at 1 MiB per key (`FREE_QUOTA`); token withdrawal debits it, and `CreditRefund` credits back a caller-stated amount against a voucher that is only checked against the spent list. Requests are counted per address per minute; no limit is enforced.
  - Withdrawn tokens are placeholder strings containing the address in hex (`token-{addr}-{n}`); RFC 9474 blind RSA is deferred to stage 8.
- **Content service implemented, with no accounts** (`server/spark-content-server`, `Content::handle`)
  - Names are write-once; a taken room-chunk name is refused (`NameTaken`) so the losing commit-lane writer moves to the next seq.
  - Every `Put` spends its token before any other check, so a refused upload (including a `NameTaken` commit-lane loser) costs it too; a duplicate media upload gets a receipt and the same `Stored` response as a fresh one.
  - A media name must equal `SHA-256(chunk)` (`NameMismatch` otherwise); other kinds' names are accepted as claimed.
  - `Release` frees a chunk when its receipt count reaches zero and returns a refund voucher; `Delete` removes a room-log chunk and its receipts outright and is refused for other kinds.
  - `Get`, `Head` and `Delete` take only the name; `Release` takes the name and a receipt.
  - Tokens are only checked against the spent list, not verified; receipts and vouchers are counter-based stand-ins, and the receipt is stored as-is in the `receipt_hash` field.
- **Issuer implemented** (`server/spark-issuer`, `Issuer::handle`)
  - Names resolve by exact match only; registering takes 1–64 ASCII letters, digits or `-`, refuses a held name, and spends a voucher.
  - A transfer signed by the current holder over the name and new key overwrites the mapping and keeps the paid-until day; no history is kept.
  - `BlindSign` spends a voucher and counts the issuance but returns a placeholder, not a signature (RFC 9474 deferred to stage 10); vouchers are only checked against the spent list.
- **Workspace marked unpublishable** (`Cargo.toml`: `publish = false`, inherited by every crate)
- **The reproducibility check hashes with `sha256sum` when present, `shasum` otherwise** (`scripts/verify-reproducible.sh`)
- **cargo-deny config admits the OpenMLS tree** (`deny.toml`)
  - `MPL-2.0` allowed, for `hpke-rs` and its backends.
  - `RUSTSEC-2026-0173` (`proc-macro-error2` unmaintained) ignored by ID; it is reached only through the dev-dependency `openmls_rust_crypto`.
  - `allow-wildcard-paths = true`, so version-less workspace path dependencies pass the wildcard ban.
- **The invariant harness depends on the crates it audits, as dev-dependencies only** (`crates/spark-invariants/Cargo.toml`): its `[dependencies]` stay empty.
- Measured: 2026-08-31, `scripts/verify-reproducible.sh`, two release builds: 128 → 130 artifacts byte-identical (README "Status").
- Tests added: 13
  - gate 5, one in-process session through all three services (6): a stored field outside `docs/permitted-knowledge.toml`, `server/*-schema.toml` drifting from what the code writes in either direction (for the tables the session writes; `BlindSign` is not exercised), plaintext on any server, an account address or key in the content store, a keyring-service row naming two accounts, the server's address derivation drifting from the client's, a wrong key or stale challenge authenticating.
  - content-service rules (7): an overwritable name, a discounted or distinguishable duplicate upload, a reusable token, a forged media name, media freed while held or room chunks surviving deletion, reads that require anything.
- Docs: README.md — Status (stage 5 of 12, gate 5) and a new "The three services" section.
- Total: 6 .rs files changed (3 new), +1705 / −9 lines; data and config files: `deny.toml`, `scripts/verify-reproducible.sh`, `docs/layering.toml`; dependencies unchanged; tests: 63 → 76 (`cargo test --workspace` all passing).

## Beta 3: Add chunk format, keyring and rooms

- **Chunk format implemented** (`spark-chunk`; `Chunk`, `media`, `room`, `LaneId`; `docs/PROTOCOL.md` §3–4)
  - A chunk is a 32-byte header (magic, version, kind, nonce) used as AAD, then ciphertext; nothing else sits outside the AEAD, the caller of `Chunk::seal` supplies the nonce, and a non-zero reserved flags field is rejected.
  - Media is convergent: key and nonce derive from the file's hash, and the name is `SHA-256(chunk)`, which the store can verify without a key.
  - Room-log chunks are named `HMAC(room_root, lane ‖ seq)`, with key and nonce derived from the same slot; the store cannot verify the name and an outsider cannot compute it.
  - A room has one commit lane and one message lane per member, keyed by identity key (MLS leaf indices are recycled, so two members could land on one lane).
- **Chunk AEAD and naming MAC added** (`spark-crypto`; `aead`, `mac`)
  - XChaCha20-Poly1305 (chosen over AES-256-GCM for the 24-byte nonce, since room-chunk nonces are derived); every open failure is the single `AeadError::NotAuthentic`, and plaintext comes back zeroizing.
  - HMAC-SHA256 over several parts (`hmac_sha256_parts`), for room-chunk names.
  - `Secret` serializes only behind the opt-in `serde` feature, which only `spark-keyring` enables.
- **Keyring is a sealed snapshot plus append-only sealed deltas** (`spark-keyring`; `Keyring`, `Delta`; contents per `docs/PROTOCOL.md` §8)
  - Both are `Kind::Keyring` chunks under the seed-derived keyring key, postcard-encoded after a tag byte, so a delta opened as a snapshot fails instead of decoding; `Keyring::restore` rebuilds from a snapshot and its deltas.
  - Every delta is idempotent, and `AdvanceHead` applies as a maximum, so a replayed or late head advance cannot rewind a lane.
  - `COMPACT_AFTER = 64` is declared; nothing compacts yet.
  - `Debug` prints the version, counts and bytes held, never room roots.
- **Rooms: the F4 owner policy on OpenMLS** (`spark-mls`; `Room`, `OwnerSet`; README "Rooms")
  - OpenMLS 0.9 with ciphersuite `MLS_128_DHKEMX25519_AES128GCM_SHA256_Ed25519`; the provider (entropy, crypto backend, storage) is a parameter of every MLS operation, so the crate stays `pure`.
  - The owner set is a group context extension (`OWNERS_EXT = 0xff5b`), so every owner change is a commit ordered by MLS; joining a group without one fails (`OwnerSetError::Missing`).
  - The MLS signature key and credential are the Spark identity key (`signer_for`).
  - Only owners add, remove, appoint and dismiss; the last owner cannot leave, be dismissed or be removed. `dissolve` is for the sole owner, returns the room root for deleting the room's chunks, and sends nothing to members.
  - `Room::join` takes the room root as a parameter (MLS gives a joiner no pre-join history, so a member re-shares it out of band).
  - `Room::leave` returns a proposal; the departure takes effect when an owner calls `commit_pending`.
  - Removing an owner makes two commits, the removal and then the owner-set update, and `remove_member` returns only the second (its doc comment says one commit).
- **Zone bans check shipping dependencies only** (`spark-invariants`; `check_layering`, `cargo_shipping_deps`)
  - Dev- and build-dependencies are exempt from the `pure` and `boundary` bans but still count in the dependency-graph checks; every dev-only exemption from the `pure` ban list is named in `tests/layering.rs` (only `spark-mls` → `openmls_rust_crypto`).
  - `docs/layering.toml` bans `getrandom`, `rand`, `rand_core`, `openmls_rust_crypto` and `openmls_memory_storage` in `pure` crates (entropy is a parameter everywhere below the I/O line).
- Measured: 2026-08-31, `scripts/verify-reproducible.sh`, two release builds: 65 → 128 artifacts byte-identical (README "Status").
- Tests added: 33
  - chunk format (16): a tampered or relabelled chunk opening, malformed or reserved-flag chunks getting past the boundary, a header carrying more than kind and nonce, identical files not converging on one chunk, a media name the store cannot verify, room names or keys that repeat across slots or can be computed without the root, lanes keyed by position.
  - gate 3, recovery from the seed alone (6): history that needs more than the 24 words, plaintext on either server, a wrong seed opening anything, a guessed sentence locating its chunk, replayed deltas changing the keyring or a late head advance rewinding a lane, a delta opening as a snapshot.
  - gate 4, rooms (10): members diverging, a removed member reading on or staying an owner, the last owner leaving, an owner unable to leave once another owner exists, a non-owner managing the room, a 1:1 needing its own path, an MLS leaf that is not its Spark identity, a malformed or non-canonical owner set.
  - layering (1): an unlisted dev-only exception to the zone bans.
- Docs: README.md — Status (stage 4 of 12, gates 3 and 4) and new sections "The envelope" and "Rooms".
- Total: 22 .rs files changed (14 new), +2720 / −57 lines; data and config files: `docs/layering.toml`; dependencies: added `chacha20poly1305` 0.10, `hmac` 0.12 and optional `serde` 1 (`spark-crypto`), `serde` 1 and `postcard` 1 (`spark-keyring`), `openmls` 0.9, `openmls_traits` 0.6, `openmls_basic_credential` 0.6 and dev-only `openmls_rust_crypto` 0.6 (`spark-mls`); `spark-chunk` and `spark-keyring` use `zeroize` 1 directly (already in the graph); tests: 30 → 63 (`cargo test --workspace` all passing).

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
