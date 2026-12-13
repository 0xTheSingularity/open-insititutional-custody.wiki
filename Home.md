**Open Institutional Custody** is a set of Rust components for institutional
payment authorization and signing. Approvers review each payment independently,
and signers check the bytes, rules, and receipts before they produce a signature.

New here? Run the [5-minute quickstart](https://github.com/0xTheSingularity/open-insititutional-custody#5-minute-quickstart),
then [follow a treasury payment](Follow-a-treasury-payment).

Start with [getting started](Getting-started) to run a local transfer.
Then [follow a payment](Follow-a-treasury-payment) from request to settlement.
Use [core concepts](Custody-concepts-from-first-principles) when a custody term is unfamiliar.

## Guides

| Task | Guide |
| --- | --- |
| Follow one payment across the components | [Payment walkthrough](Follow-a-treasury-payment) |
| Learn the vocabulary through a treasury payment | [Custody concepts from first principles](Custody-concepts-from-first-principles) |
| Install prerequisites and run the current code | [Getting started](Getting-started) |
| Run the custody demo as a check in CI | [Custody check in CI](Custody-check-in-CI) |
| Bootstrap and restart a development HTTP custody stack | [Local simulator stack](Development-only-local-custody-stack) |
| Set up local approval trust and credentials | [Approval client](Approval-client) |
| Screen destinations before approval and require an automated co-signer (not audited) | [Screening and co-signer](How-to-screen-destinations-and-require-an-automated-co-signer) |
| Exercise D1 signing and D2 consensus over Commonware | [Signer network](Run-the-signer-network-tests) |
| Keep sealing keys in a PKCS#11 token and require TEE attestation (opt-in, not audited) | [HSM key protection and TEE attestation](HSM-key-protection-and-TEE-attestation-opt-in) |
| See which RFC 0001 acceptance scenarios have tests | [Acceptance test coverage](Acceptance-test-coverage-A01A38) |
| Build the separate fixed-committee WASM/passkey verifier | [Independent D2 approver](https://github.com/0xTheSingularity/open-insititutional-custody/blob/2aa15eee0abd275bdbd9a2c0c325e29c5becbed2/apps/approver-client/README.md) |
| Choose tests, check vectors and run the authority model | [Development](Development) |
| Find a subsystem or trace its behavior | [OpenWiki quickstart](Open-Institutional-Custody-quickstart) |

## Reference by system

| System | Reference |
| --- | --- |
| Architecture and ownership | [System overview](System-overview) |
| Objects and signed formats | [Security objects and encoding](Security-objects-and-canonical-encoding) |
| Policy rules and approvals | [Policy evaluation](Deterministic-policy-evaluation) |
| Global state and budgets | [Authorization authority](Authorization-authority-and-exposure) |
| Candidate preparation and signing orchestration | [Build and coordinate](Build-authorize-and-coordinate-signing) |
| Independent approver verification | [Approval workflow](Independent-approval-workflow) |
| Key-share boundary | [Signer verification](Signer-verification-and-share-release) |
| Chain semantics | [EVM](EVM-transaction-adapter), [Solana](Solana-message-adapter) |
| Cryptographic backends | [Crypto providers](Development-and-FROST-crypto-providers) |
| Crash/rollback handling | [Durable state and recovery](Durable-state-fencing-and-recovery) |
| Signed history | [Audit log](Signed-audit-log-and-checkpoints) |
| Delivery and settlement | [Broadcast and finality](Broadcast-finality-and-uncertain-outcomes) |
| Test chains | [Simulators](Deterministic-chain-simulators) |
| Test and conformance details | [Verification guide](Build-and-verification-guide) |
| Roadmap and readiness limits | [Implementation boundaries](Implementation-boundaries-and-RFC-roadmap) |

## Design documents

An RFC proposes requirements or a design. Source code and tests establish which
parts exist today.

- [RFC 0001](https://github.com/0xTheSingularity/open-insititutional-custody/blob/2aa15eee0abd275bdbd9a2c0c325e29c5becbed2/spec/rfc-0001-open-institutional-custody.md): custody, authorization, signing, and chain behavior.
- [RFC 0002](https://github.com/0xTheSingularity/open-insititutional-custody/blob/2aa15eee0abd275bdbd9a2c0c325e29c5becbed2/spec/rfc-0002-product-completion.md): treasury product, accounting, operation, and acceptance tests.
- [RFC 0003](https://github.com/0xTheSingularity/open-insititutional-custody/blob/2aa15eee0abd275bdbd9a2c0c325e29c5becbed2/spec/rfc-0003-institution-operated-signer-network.md): proposed institution network and approver light client.
- [RFC 0004](https://github.com/0xTheSingularity/open-insititutional-custody/blob/2aa15eee0abd275bdbd9a2c0c325e29c5becbed2/spec/RFC004/README.md): product experience, installation, migration, UI workflows, and illustrative mockups.

## Documentation ownership

`README.md` and `docs/` are the human-facing usage guides. `openwiki/` is the deeper
reference, authored by Codex from repository source and tests through OpenWiki's
resumable page/Claims lifecycle. OpenWiki manages its indexes, provenance and
claim metadata. The documents under `spec/` contain proposed requirements and
designs. They are not a list of completed features.

When the two disagree, verify the current source and focused tests, then update the
affected documentation. See [updating documentation](Development#updating-documentation).

The [GitHub wiki](https://github.com/0xTheSingularity/open-insititutional-custody/wiki)
mirrors `docs/` and `openwiki/`. The Wiki sync workflow
(`.github/workflows/wiki-sync.yml`) rebuilds it from `main` and replaces every
page, so edit the files here, not the wiki.
