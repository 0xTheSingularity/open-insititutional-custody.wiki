_Entry-point orientation and task-routing map for the implemented custody workspace, runnable tests, independent approval CLI, and source-grounded architecture and workflow documentation._

For human-facing setup and usage, start with the [root README](https://github.com/0xTheSingularity/open-insititutional-custody/blob/f35eb2c7f91d4b08007305c8ee1a5700d0bb7792/README.md) and [documentation home](Home). The guides cover [getting started](Getting-started), [approval client commands](Approval-client), and [development](Development). This wiki supplies the deeper source-and-test reference and task map.

This repository implements Rust components for independently verified EVM/Solana custody authorization and signing. Its current 21-package workspace includes a policy kernel, authorization authority, pinned chain adapters, signer, development/FROST providers, independent approval CLI, builder/coordinator/broadcaster libraries, durable stores, audit, simulators and conformance/model tests.

The source and tests are authoritative. RFCs specify additional product and network work; they do not establish a production installation, complete accounting/API service, or security audit. Read [implementation boundaries](Implementation-boundaries-and-RFC-roadmap) before treating a proposed requirement as shipped behavior.

## Start here

Run from the repository root with a Rust toolchain and native linker:

```sh
cargo test --workspace --locked
cargo run -p oic-approval-client --locked --bin oic-approve -- --help
```

The initialization run at `0910530` passed **363 tests, 0 failed, 0 ignored** using Rust/Cargo 1.99.0 and the lower-disk command documented in the [verification guide](Build-and-verification-guide). The manifest declares Rust 1.85, but that minimum was not separately tested with the current lockfile.

To try the implemented transfer flow without live credentials:

```sh
cargo test -p oic-service-coordinator --locked --test coordinator \
  evm_erc20_end_to_end_signs_and_mines_in_the_simulator -- --exact
cargo test -p oic-service-coordinator --locked --test coordinator \
  solana_frost_2_of_3_end_to_end_for_every_signing_pair -- --exact
```

These execute real cryptography and simulator effects through the library integration. Service crates do not supply an API-server launcher. The approval CLI consumes independently enrolled trust/profile files and a builder-produced package; [approval workflow](Independent-approval-workflow) documents its complete command sequence.

## Runtime flow

```text
register intent → acquire evidence → build/re-verify candidate → independent approval
→ evaluate policy → reserve global budget/resources → verify signer sessions
→ commit authority release → produce/aggregate shares → verify signed transaction
→ durably submit → cross-check inclusion/finality → settle or prove invalidation
```

The builder explains and constructs. Signers independently verify meaning and gate outputs. The authority owns cumulative exposure and ordered issuance/freezes. The broadcaster cannot sign; it preserves exact bytes and uncertainty. A missing acknowledgement or expired approval does not prove a possibly issued transaction was cancelled.

## Task-routing map

| I want to… | Read |
| --- | --- |
| Understand components, ownership, crate map and trust boundaries | [System overview](System-overview) |
| Understand amounts, byte formats, object relationships and envelope hashes | [Security objects and canonical encoding](Security-objects-and-canonical-encoding) |
| Change rule ordering, hard denials, role/time or rolling-limit behavior | [Policy evaluation](Deterministic-policy-evaluation) |
| Trace idempotency, reservations, nonce locks, replacement exposure and freeze races | [Authorization authority](Authorization-authority-and-exposure) |
| Build a preview/package and drive signing, including failures around release | [Build and coordinate](Build-authorize-and-coordinate-signing) |
| Run `oic-approve`, enroll roots, review a card or sign/verify a grant | [Independent approval](Independent-approval-workflow) |
| Understand signer-local checks, destination quorum and output gating | [Signer boundary](Signer-verification-and-share-release) |
| Extend EVM semantics, calldata, native signing, nonce or fee evidence | [EVM adapter](EVM-transaction-adapter) |
| Extend Solana messages, lookups, SPL/ATA checks or blockhash validity | [Solana adapter](Solana-message-adapter) |
| Change backend topology, FROST DKG/signing or sealed shares | [Crypto providers](Development-and-FROST-crypto-providers) |
| Recover file state, detect rollback, fence old generations or protect one-time state | [Durable state and recovery](Durable-state-fencing-and-recovery) |
| Verify/export signed audit history or compare witness checkpoints | [Audit log](Signed-audit-log-and-checkpoints) |
| Handle lost acknowledgements, rebroadcast, reorg, source conflict or expiry proof | [Broadcast and finality](Broadcast-finality-and-uncertain-outcomes) |
| Write deterministic economic/finality/fork scenarios | [Chain simulators](Deterministic-chain-simulators) |
| Choose tests, run SDK differential checks, review vectors or bound model search | [Verification guide](Build-and-verification-guide) |
| Separate implemented libraries from accounting/API/Commonware/light-client proposals | [Implementation boundaries](Implementation-boundaries-and-RFC-roadmap) |

## Source entrypoints

The root `Cargo.toml` lists real members and dependencies. `services/coordinator/tests/coordinator.rs` is the shortest complete integration route. `apps/independent-approval-client/src/main.rs` defines the user CLI. `crates/signer/src/verify.rs`, `crates/authorization-state/src/authority.rs` and `crates/policy-kernel/src/lib.rs` own the main verification/state/decision boundaries. `tests/golden-vectors/tests/conformance.rs` checks protocol commitments and native payload compatibility.

For exact capability limits, follow the adapter and provider pages. For planned work, read the three RFCs under `spec/` and compare their requirements with current code. Empty/reserved paths and declarations do not count as implemented systems.

## Using and maintaining this wiki

Use this page as a task map, then read the relevant page and its source/tests. Wiki pages include repository-grounded Claims; generated provenance and Claim sidecars are managed by OpenWiki. When source changes, run the host-driven OpenWiki update lifecycle with Codex as researcher/writer and OpenWiki as queue/Claims/finalization manager. Do not manually rewrite its indexes or control files.

Maintain the root README and `docs/` as the human usage entrypoints. [Development documentation](Development#updating-documentation) explains how to request a Codex-authored update and preserve the split between usage guides, implementation reference, and proposed RFCs.

The checked-in generated workflow is a separate scheduling mechanism; creating it does not establish that CI credentials, GitHub Actions, or a scheduled refresh have executed. Verify its configuration before relying on automation.
