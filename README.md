# pq-check

Post-quantum crypto inventory for smart contracts, programs and repos. Evidence for every finding, PQ-signed reports, no scores or verdicts.

pq-check reports facts about deployed code and keys, each with its evidence, and gives no score, grade, or verdict. It is an independent project built for builders listed on HEY Research Lab. HEY Research Lab has not reviewed or endorsed it.

Figures, dates, rounds, block numbers, and addresses below are copied from the proof sheet and the documents linked here. Proof-sheet times on 17 Dec 2026 are Europe/Dublin (UTC+0), the same as UTC on that date. Times on 19 Dec 2026 are Europe/Dublin (GMT / UTC+0). Artifact paths named in those documents (`logs/`, `demo/`, `tests/`, `reports/`) are citations; this documentation set is the README, the proof sheet, and `docs/`.

- [Public proof sheet](proof-sheet-public.md)
- [Poteto method: mistakes into deterministic checks](docs/hey-poteto-playbook.md)
- [Algorand Falcon-1024 (`pqsig`) tracker scope](docs/algorand-pq-tracker-scope.md)
- [Multi-chain post-quantum roadmap](docs/multichain-pq-roadmap.md)
- [Repository outline](docs/github-repo-outline.md)

## What it reports

A check records which elliptic-curve and pairing primitives deployed code calls (BN254, BLS12-381, KZG, P-256), where signatures are accepted (`ecrecover`, permit, EIP-712, ERC-1271), whether code can be upgraded, which keys control it, and whether those public keys are already on chain. As of 19 Dec 2026 the same evidence-only reports also cover ERC-8547 AI-agent post-quantum anchors (`HP-20`), Safe ERC-1271 contract owners (`HP-21`), left-aligned `PUSH32` ERC-1271 selector matching (`L-064`), a one-click `replay.sh` inside every signed proof bundle (`HP-22`), contract upgrade-diff mode (`HP-23`, `./pq-check diff`), a GitHub CI Action for PR post-quantum regression gates (`HP-24`, `action.yml`, `./pq-check ci-gate`), and EVM unnamed storage-slot and immutable verifier discovery (`HP-25`, `pqcheck/bytecode/slot_targets.py`, `pqcheck/evm_linked_slots.py`).

Each check is a plain-English question, a factual answer, and on-chain or commit-pinned evidence, plus a CycloneDX 1.6 CBOM. The repository outline names the report labels verified, single-read, and `[Inferred]`. The playbook and roadmap record `[Inferred]` as the tag for prose mentions and for `EVM-PQ-PRIMITIVE` and `REPO-PQ-MENTIONS`.

The outline describes the output bundle as `report.json`, `report.md`, `cbom.json` (CycloneDX 1.6), `attestation.json` (an EAS-style record), and `signature.json`. The signing key included with a bundle is generated locally and only says that this pq-check instance produced the report.

Signed-bundle check recorded for `reports/selftest-zkedge` at the 17 Dec 2026 21:19 Dublin gate: SHA-256 and SHA3-256 match; ML-DSA-65 and SLH-DSA-SHA2-128s signatures verified by pqcrypto and again by noble-post-quantum (the playbook names the Node package `paulmillr/noble-post-quantum`); attestation hash matches; `cbom.json` matches the signed report; the bundle record is `ok = true` (`demo/make-verify-output.txt`, 21:19).

On 19 Dec 2026, every `pq-check proof` bundle also includes an executable, read-only `replay.sh` (`HP-22`, `pqcheck/replay.py`) for offline dual-PQ signature verification (`--offline`) and read-only EVM, Solana, and Algorand RPC bytecode and anchor replay (`--rpc` / `--latest`).

On 19 Dec 2026 (~16:30 GMT), `./pq-check diff` (`HP-23`, `pqcheck/upgrade_diff.py`, `pqcheck/upgrade_diff_cli.py`) compares two saved `pq-check` reports/bundles or two live on-chain EVM targets and emits evidence-only JSON (`pq-check/upgrade-diff/v1`) and Markdown.

On 19 Dec 2026 (~16:43 GMT), a reusable composite GitHub Action at repo root (`HP-24`, `action.yml`) and `./pq-check ci-gate` (`pqcheck/ci_gate.py`, `pqcheck/ci_gate_cli.py`, `pq-check/ci-gate/v1`) emit evidence-only PR post-quantum regression records.

On 19 Dec 2026 (~16:56 GMT), EVM unnamed storage-slot and immutable verifier discovery (`HP-25`, `pqcheck/bytecode/slot_targets.py`, `pqcheck/evm_linked_slots.py`) follows unnamed `SLOAD` slots and immutable/hardcoded address constants that flow into `STATICCALL`, `CALL`, or `DELEGATECALL` targets, and emits factual provenance on `EVM-LINKED` (`bytecode-immutable` / `eth_getStorageAt`, bytecode offset, slot, call op).

## Chains and checks

Chain IDs are from the [multi-chain roadmap](docs/multichain-pq-roadmap.md). The support line is from the [repository outline](docs/github-repo-outline.md): EVM (Robinhood Chain, Base, Ethereum, BNB Smart Chain, Elysium) full; Solana and Algorand partial, including Falcon-1024 `pqsig` accounts; GitHub repositories.

The fixed live suite on 17 Dec 2026 16:07:54 Dublin covered 31 targets. By source: Robinhood Chain 22, Solana 2, GitHub repositories 2, Ethereum 1, Base 1, BNB Smart Chain 1, Elysium 1, Algorand 1.

| Family | Chain IDs | Native post-quantum on mainnet, as the roadmap records it | Checks the 17 Dec 2026 docs record as detected, plus 19 Dec 2026 additions |
|---|---|---|---|
| EVM | Ethereum `1`, Base `8453`, Robinhood Chain `4663`, BNB Smart Chain `56`, Elysium `99901` | No native EVM post-quantum signature precompile is live on mainnet. Robinhood Chain, Base, BNB Smart Chain, and Elysium inherit the EVM precompile set. PQ verification on EVM today lives in smart-contract verifiers (such as ETHFALCON) or draft EIPs. On Ethereum, EIP-8538 (SLH-DSA / FIPS 205, draft created 5 December 2026) and EIP-8355 (ML-DSA) are drafts. | `EVM-BN254`, `EVM-BN254-PAIRING`, `EVM-ECRECOVER`, `EVM-P256`, `EVM-BLS12`, `EVM-KZG`, `EVM-MODEXP`, `EVM-CURVE-IN-CODE`; `EVM-LINKED` (routers, diamond facets, ERC-7579 validator modules, Safe modules, ABI-named verifier registries); `EVM-DAC-BLS`; `EVM-PERMIT`, `EVM-SIG-ENTRYPOINTS`, `EVM-UPGRADE-PATH`, `EVM-FROZEN-VERIFIER`; `EVM-ROLE-<role>`, `EVM-ROLE-<role>-EXPOSED`, `EVM-ROLE-<role>-7702`, `EVM-ROLE-<role>-SIGNERS`, `EVM-EXPOSED-VALUE`; `EVM-SOURCE-MATCH` via Sourcify on all 5 EVM chains; `EVM-PQ-PRIMITIVE` tagged `[Inferred]`. 19 Dec 2026 additions: ERC-8547 PQ anchor detection (`HP-20`); Safe ERC-1271 contract-owner inspection (`HP-21`); left-aligned `PUSH32` ERC-1271 selector matching (`L-064`); `EVM-HEGOTA-PQ` recorded on live Base Permit2; contract upgrade-diff mode (`HP-23`, `./pq-check diff`); unnamed storage-slot and immutable verifier discovery (`HP-25`, `EVM-LINKED` provenance `bytecode-immutable` / `eth_getStorageAt`) |
| Solana | - | Accounts and transaction authorization use Ed25519. No native protocol-level post-quantum account signature scheme is live on mainnet today. PQ work in the Solana ecosystem is currently at the program/vault and proposal stage. | `SOL-UPGRADEABLE`; `SOL-ROLE-<role>` (Ed25519 key, off-curve PDA, or renounced); `SOL-ROLE-<role>-EXPOSED` |
| Algorand | - | Consensus v43 is live and preserves v42's `EnablePQSchemeFalcon1024`. Native Falcon-1024 `pqsig` accounts (scheme `f1`) and rekeying existing accounts to a `pqsig` authority are live. AVM v12 has `falcon_verify`. | `ALGO-<PROGRAM>-OPS`, `ALGO-<PROGRAM>-FALCON`; `ALGO-ROLE-<role>`, `ALGO-AUTHORITY-<role>`, `ALGO-ROLE-UNREAD` (Ed25519, native Falcon-1024 `pqsig`, rekeyed-to-`pqsig`, or off-curve authority whose scheme was not confirmed) |
| GitHub repositories | - | N/A (code and build artifacts) | `REPO-COMMIT`, `REPO-PQ-PRIMITIVES`, `REPO-PQ-MENTIONS` (`[Inferred]`), `REPO-CLASSICAL`, `REPO-SOLIDITY`, with commit-pinned permalinks. 19 Dec 2026 additions: GitHub CI Action for PR post-quantum regression gates (`HP-24`, `action.yml`, `./pq-check ci-gate`) |

Live classical precompiles and curve math the roadmap lists for EVM: `ecrecover` (`0x01`), BN254 (`0x06`–`0x08`), KZG (`0x0a`), modexp (`0x05`), BLS12-381 (EIP-2537), P-256 (`0x100`), EIP-7702 account delegation, and embedded elliptic-curve constants.

### Targets named in the 17 Dec 2026 docs

Fixed live suite, 17 Dec 2026 16:07:54 Dublin (`demo/suite-results.md`, `demo/suite-results.json`): 31 targets, each scanned twice. Stability: 31 of 31 targets gave identical answers on both reads. Errors 0, problems 0. HEY BN254 cross-check: 10 of 10 targets from HEY's BN254 page match that page. Composition: HEY board top 10 (10), HEY BN254 page (10), HEY's own contracts (2), cross-chain (7), repositories (2).

Board ranking used: HEY "Building now" surface, ordered by meaningful ships in the last 30 days, projects with a token, Robinhood Chain (fetched 17 Dec 2026 15:50 Dublin). Tracking diff at 16:07 Dublin (`demo/tracking/LATEST.md`): 27 targets changed only in the tool's answers (new checks in this build), 4 unchanged; no on-chain changes; HEY board ranking new 0, dropped 0, moved 0.

Chain benchmarks the roadmap records as already in `demo/suite-results.md` on 17 December 2026:

- Robinhood Chain (`4663`): `$HEY`, HEY `ShipEscrow`, HEY "Building now" top 10, 10/10 match with HEY's BN254 page (including Bankhaus's three `ConfidentialToken` contracts), plus the 561-contract / 192-project Rook reproduction (`demo/rook-comparison.md`) showing 6 EIP-7702 owners delegating to `EIP7702StatelessDeleGator`, `CaliburEntry`, and `SemiModularAccount7702`.
- Ethereum (`1`): ENS token (`permit` + `ecrecover`, no upgrade path), AnyTrust `SequencerInbox` fixture, and the 48-card EF `pq-chain-analysis` samples. The roadmap ties that fixture to `EVM-DAC-BLS` (L-020).
- Base (`8453`): USDC (`zos` proxy + `permit`, lessons L-008 and L-009).
- BNB Smart Chain (`56`): CAKE (`ecrecover`, contract owner).
- Elysium (`99901`): active contract bytecode and a Sourcify scan.
- Solana: Jupiter v6 program (`JUP6LkbZ…TaV4`, upgradeable with PDA authority) and JUP token mint (`JUPyiwrY…DvCN`, renounced mint and freeze authorities).
- Algorand: Tinyman v2 AMM app (`1002541853`).
- Repositories: `ETHFALCON` and `liboqs-python`.

`ZKEdgeOpenVerifier` (`0x28285647f1f14632d3dcfa1d6248690b7ec2f6a5` in the outline quickstart; `0x2828…f6a5` in the playbook) is the Robinhood Chain example in lesson L-001. The playbook records that moving to CFG abstract interpretation and grouping entry stacks by return-address signature lifted reachable blocks on that contract from 123/910 to 907/910. Lesson L-003 records a keyword match that flagged SUPERCOP / NIST PQC C reference code in `ETHFALCON` as 59 libsodium hits; that case is a regression test, and prose mentions are tagged `[Inferred]`.

### Targets named in the 19 Dec 2026 docs

The 17 Dec 2026 suite record above is unchanged. The 19 Dec 2026 build added these live and fixture records:

- Robinhood Chain (`4663`): ERC-8547 daily anchor (`0xd730...`) and `FlyLogRootsV2` (`0x9344...`) for `HP-20` (`pqcheck/agent_pq_anchor.py`). `ZKEdgeOpenVerifier` (`0x28285647f1f14632d3dcfa1d6248690b7ec2f6a5`) for `HP-22` `replay.sh`: offline dual-PQ verification passed, and `--rpc --latest` matched the 18,367-byte `code_sha256`. A non-archive RPC that prunes historical blocks returns an explicit hint.
- Base (`8453`): Uniswap Permit2 (`0x000000000022D473030F116dDEE9F6B43aC78BA3`) for `L-064`. Live Base Permit2 reports `EVM-SIG-ENTRYPOINTS: EIP-712, ERC-1271` (offset `0x227b`) and `EVM-HEGOTA-PQ: ecRecover paired with ERC-1271 (0x1626ba7e) fallback`.
- Base (`8453`) live `HP-23` diffs (~16:30 GMT): USDC proxy (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) vs Uniswap Permit2 (`0x000000000022D473030F116dDEE9F6B43aC78BA3`) recorded `on_chain_change`, `proxy_implementation` `0x2ce6311ddae708829bc0784c967b7d77d19fd779 -> null`, Added 0 / Removed 5 / Changed 9 / Unchanged 6. The same USDC proxy vs its current `FiatTokenV2_2` implementation (`0x2ce6311ddae708829bc0784c967b7d77d19fd779`) with `--dry-run` recorded `on_chain_change`, Added 0 / Removed 3 / Changed 7 / Unchanged 10, `written: false`. Live self-diff of Base Permit2 vs Base Permit2 with `--dry-run` recorded `unchanged`, Added 0 / Removed 0 / Changed 0 / Unchanged 15.
- Synthetic fixture: a Safe ERC-1271 contract owner calling `ecrecover`, reported as `classical_ecrecover` (`1 ERC-1271 contract signer(s) (1 ecrecover)`) for `HP-21` (`pqcheck/safe_erc1271.py`).
- GitHub CI (`HP-24`, ~16:43 GMT): end-to-end verified on a temp git repo PR commit adding `contracts/Signer.sol` calling `ecrecover(h, v, r, s)` with `--fail-on new-classical`: exit `2`, `has-changes=true`, `added-count=1`, `changed-count=1`, `added-classical-count=1`, `policy-triggered=true`, emitting evidence-only Markdown summary. Also verified `./pq-check ci-gate --path . --dry-run --format md` on `pq-check` itself (`mode: snapshot`, exit `0`, zero writes).
- Base (`8453`) live `HP-25` (~16:56 GMT): `L2StandardBridge` (`0x4200000000000000000000000000000000000010`) discovered `sload-slot 0x000...0003` at offset `0x16dc` reading proxy storage -> `L2CrossDomainMessenger` (`0x4200000000000000000000000000000000000007`), matching `eth_getStorageAt` ground truth (`2055`-byte deployed bytecode). Uniswap Universal Router (`0x3fC91A3afd70395Cd496C647d5a6CC9D4B2b7FAD`) live inspection caught `solc` `PUSH32` (`0x7F`) encoding for `address immutable`; after widening `0x6B..0x73` to `0x6B..0x7F`, discovered all 5 real immutable targets: Base WETH9 (`0x4200...0006`, `STATICCALL`), Uniswap Permit2 (`0x0000...8ba3`, `CALL`, surfacing `EVM-ECRECOVER: yes`), Seaport 1.5 (`0x0000...14dc`), `0x9e18...fe85`, and Seaport 1.4 (`0x0000...0dd6`). `L2CrossDomainMessenger` (`0x4200000000000000000000000000000000000007`) discovered `L2ToL1MessagePasser` (`0x4200...0016`) via `immutable-push20` at offset `0x1419`. Base USDC (`0x8335...2913`) and Base Permit2 (`0x0000...8BA3`): zero false positives, zero duplicate links.
- Robinhood Chain (`4663`) live `HP-25` (~16:56 GMT): `ZKEdgeOpenVerifier` (`0x2828...f6a5`): zero false positives, zero duplicate links.

## Verification evidence (17 Dec 2026)

The gate (`make verify`, run through `./pq-check drive verify`) runs lint, offline unit tests, live read-only mainnet tests, a signed-bundle check, and an unattended-run contract check, and stops at the first failure.

| Finished (Dublin) | Result | Lint rules | Lessons guarded | Unit tests | Live tests | Artifact cited by the proof sheet |
|---|---|---|---|---|---|---|
| 13:19:30 | passed | 12 | 16 | 86 passed | 4 passed | `logs/drive/verify-20261217T131907Z.log` |
| 13:25:21 | failed (lint: a lesson guard pointed at a misnamed rule), fixed | - | - | - | - | `logs/drive/verify-20261217T132521Z.log` |
| 13:26:06 | passed | 13 | 17 | 86 passed | 4 passed | `logs/drive/verify-20261217T132543Z.log` |
| 14:29:13 | passed | 13 | 25 | 105 passed | 4 passed | `logs/drive/verify-20261217T142847Z.log` |
| 14:30:06 | passed | 13 | 25 | 105 passed | 4 passed | `logs/drive/verify-20261217T142940Z.log` |
| 15:52:08 | passed | 16 | 31 | 123 passed | 4 passed | `logs/drive/verify-20261217T155111Z.log` |
| 16:08:32 | passed | 16 | 31 | 123 passed | 4 passed | `logs/drive/verify-20261217T160759Z.log`, `demo/make-verify-output.txt` |
| about 19:00-19:07 (build pass) | passed | 17 | 31 | 126 passed | 4 passed | `LEARNING-LOG.md` (19:00 build pass), `logs/runs/20261217T190517Z-364fe8.json`, `logs/runs/20261217T190741Z-f0af87.json` |
| 21:19:56 | passed | 17 | 31 | 126 passed | 4 passed | `logs/drive/verify-20261217T211922Z.log`, `demo/make-verify-output.txt` |

Seven saved gate logs record a pass. The 19:00 build pass is recorded in the learning log and its two unattended-run manifests (exit 0), not in a saved gate log. The playbook describes the 19:07 Dublin pass as `make lint` (17 rules, including `no-verdict-words`, `no-personal-paths`, `one-writer-per-value`, `failure-names-alternative`, `ef-samples-labelled`, and `deprecation-dates-cite-ir8547`, plus all 31 lessons), `make unit` (126 offline tests), `make live` (4 mainnet tests), `make bundle-check`, and `make agent-check`.

### Latest gate (17 Dec 2026 21:19:56 Dublin)

- Unit tests (offline): 126 passed, 4 deselected (the live tests).
- Live tests (read-only mainnet reference targets): 4 passed.
- Lint rules: 17. Lessons: 31 (`L-001` to `L-031`), each guarded by a named test or lint rule; lint fails if a guard is missing.
- Signed verification bundle: see `reports/selftest-zkedge` above.
- Unattended-run contract: manifest `20261217T211956Z-0f42f9` shows exit 0, no writes outside the project, decoy secret not leaked.

## Verification evidence (19 Dec 2026)

All times in this section are Europe/Dublin (GMT / UTC+0). The 17 Dec 2026 gate table above is preserved.

Two consecutive clean passes were recorded: 14:48–14:49 GMT, and again about 16:00 GMT after `HP-22`.

| Check | 19 Dec 2026 result (both passes) |
|---|---|
| `make models` | 25 passed |
| `./pq-check drive verify` | 343+ passed, 20 lint rules, 64+ guarded lessons (passed twice) |
| `make bench-check` | p95 0.356–0.43 ms (passed twice) |
| `make proof-check` | passed twice |
| `make garden-check` | passed twice |

A further two consecutive clean passes were recorded about 16:30 GMT after `HP-23`.

| Check | 19 Dec 2026 ~16:30 GMT result (both passes) |
|---|---|
| `make models` | 25 passed |
| `./pq-check drive verify` | 351 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 80s each) |
| `make bench-check` | p50 0.223–0.234 ms, p95 0.36 ms (ceiling 250.0 ms, passed twice) |
| `make proof-check` | passed twice |
| `make garden-check` | passed twice |

A further two consecutive clean passes were recorded about 16:43 GMT after `HP-24`.

| Check | 19 Dec 2026 ~16:43 GMT result (both passes) |
|---|---|
| `make models` | 25 passed |
| `./pq-check drive verify` | 361 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 79–80s each) |
| `make bench-check` | p50 0.221–0.225 ms, p95 0.348–0.361 ms (ceiling 250.0 ms, passed twice) |
| `make proof-check` | passed twice |
| `make garden-check` | passed twice |

A further two consecutive clean passes were recorded about 16:56 GMT after `HP-25`.

| Check | 19 Dec 2026 ~16:56 GMT result (both passes) |
|---|---|
| `make models` | 25 passed |
| `./pq-check drive verify` | 367 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 81s each) |
| `make bench-check` | p50 0.224–0.226 ms, p95 0.36–0.381 ms (ceiling 250.0 ms, passed twice) |
| `make proof-check` | passed twice |
| `make garden-check` | passed twice |

## Build milestones (19 Dec 2026)

All times in this section are Europe/Dublin (GMT / UTC+0). Findings below are evidence-only.

### HP-20 — ERC-8547 AI-agent post-quantum anchors (`pqcheck/agent_pq_anchor.py`)

- Detects on-chain ERC-8547 PQ anchor contracts and emits evidence-only findings.
- Live-verified on Robinhood Chain against an ERC-8547 daily anchor (`0xd730...`) and `FlyLogRootsV2` (`0x9344...`).

### HP-21 — Safe ERC-1271 contract-owner inspection (`pqcheck/safe_erc1271.py`)

- Inspects Safe multisig contract owners implementing `isValidSignature(bytes32,bytes)` (`0x1626ba7e`) and reports whether an owner falls back to classical `ecrecover`.
- Verified with a synthetic Safe ERC-1271 contract owner calling `ecrecover`, reported factually as `classical_ecrecover` (`1 ERC-1271 contract signer(s) (1 ecrecover)`).

### Lesson L-064 — Uniswap Permit2 left-aligned `PUSH32` ERC-1271 selector detection (`pqcheck/bytecode/patterns.py`)

- Live Base trial on Uniswap Permit2 (`0x000000000022D473030F116dDEE9F6B43aC78BA3`) uncovered a miss where `ERC-1271` (`0x1626ba7e`) is encoded as a left-aligned 32-byte `PUSH32` constant (`bytes4 << 224`) at bytecode offset `0x227b`.
- `selectors_present()` now matches exact left-aligned 32-byte `PUSH32` ERC-1271 constants (`0x1626ba7e` followed by 28 zero bytes). Positive and 5 negative regression tests were added in `tests/test_bytecode.py`, and Lesson `L-064` was recorded in `LESSONS.md`.
- Live Base Permit2 reports `EVM-SIG-ENTRYPOINTS: EIP-712, ERC-1271` (offset `0x227b`) and `EVM-HEGOTA-PQ: ecRecover paired with ERC-1271 (0x1626ba7e) fallback`.

### HP-22 — One-click `replay.sh` inside every signed proof bundle (`pqcheck/replay.py`)

- Every `pq-check proof` bundle includes an executable, read-only `replay.sh` script for one-click offline dual-PQ signature verification (`--offline`) and read-only EVM, Solana, and Algorand RPC bytecode and anchor replay (`--rpc` / `--latest`).
- Live-verified against Robinhood Chain `ZKEdgeOpenVerifier` (`0x28285647f1f14632d3dcfa1d6248690b7ec2f6a5`): offline dual-PQ verification passed and `--rpc --latest` matched the 18,367-byte `code_sha256` (with an explicit hint when a non-archive RPC prunes historical blocks).
- Guarded by `tests/test_replay.py`, including Hypothesis `bash -n` shell-safety invariants.

### HP-23 — Contract upgrade-diff mode (`./pq-check diff`, `pqcheck/upgrade_diff.py`, `pqcheck/upgrade_diff_cli.py`, `docs/features/diff.md`, `tests/test_diff.py`)

- Compares two saved `pq-check` reports/bundles or two live on-chain EVM targets (such as a proxy vs a candidate implementation) via `./pq-check diff --before <a_or_addr> --after <b_or_addr> [--chain <chain>] [--out <dir>] [--format json|md] [--dry-run]`.
- Emits evidence-only JSON (`pq-check/upgrade-diff/v1`) and Markdown grouping deltas into `cryptographic_primitives`, `signature_entrypoints`, `upgrade_and_proxy`, `role_controllers`, `key_exposure`, and `other`, while separating `on_chain_change` from `tool_or_schema_only` changes.
- Supports `--dry-run` (writes zero files) and lists all commands/flags in `--help`.
- Live-verified on Base mainnet:
  - Base USDC proxy (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) vs Base Uniswap Permit2 (`0x000000000022D473030F116dDEE9F6B43aC78BA3`): `on_chain_change`, `proxy_implementation` `0x2ce6311ddae708829bc0784c967b7d77d19fd779 -> null`, Added 0 / Removed 5 / Changed 9 / Unchanged 6.
  - Base USDC proxy (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) vs its current `FiatTokenV2_2` implementation (`0x2ce6311ddae708829bc0784c967b7d77d19fd779`) (`--dry-run`): `on_chain_change`, Added 0 / Removed 3 / Changed 7 / Unchanged 10, `written: false`.
  - Live self-diff of Base Permit2 vs Base Permit2 (`--dry-run`): `unchanged`, Added 0 / Removed 0 / Changed 0 / Unchanged 15.
- Guarded by 10 unit, Hypothesis property, and CLI tests in `tests/test_diff.py` (including regression guards for `zos_implementation`/`eip1967_implementation` extraction and negative `bytecode-scan` envelope suppression on unchanged answers) and `lint:no-verdict-words`.

### HP-24 — GitHub CI Action for PR post-quantum regression gates (`action.yml`, `./pq-check ci-gate`, `pqcheck/ci_gate.py`, `pqcheck/ci_gate_cli.py`, `docs/examples/pq-check-pr-gate.yml`, `docs/features/ci-gate.md`, `tests/test_ci_action.py`)

- Reusable composite GitHub Action at repo root (`action.yml`, passing all inputs via `env:` with zero raw `${{ inputs.* }}` shell interpolation) plus CLI command `./pq-check ci-gate` (`pq-check/ci-gate/v1`).
- Supports `git-diff` (isolated `git archive` export of `--base-ref`), `baseline-diff`, `report-diff`, and `snapshot` modes; strips commit-SHA-only drift in repo diffs; emits evidence-only GitHub Step Summary Markdown (`$GITHUB_STEP_SUMMARY`) and `$GITHUB_OUTPUT` metrics (`has-changes`, `added-count`, `changed-count`, `removed-count`, `added-classical-count`, `removed-pq-count`, `policy-triggered`, `summary-path`, `json-path`).
- Supports explicit factual `--fail-on` policies (`none` default, `new-classical`, `removed-pq`, `dep-advisory`, `kat-regression`, `any-on-chain-change`, `any-regression`) with deterministic exit codes (`0` clean/informational, `2` factual policy triggered, `1` usage/runtime error) and `--dry-run` (writes zero files and leaves `$GITHUB_STEP_SUMMARY` / `$GITHUB_OUTPUT` untouched).
- End-to-end verified on a temp git repo PR commit adding `contracts/Signer.sol` calling `ecrecover(h, v, r, s)` with `--fail-on new-classical`: exit `2`, `has-changes=true`, `added-count=1`, `changed-count=1`, `added-classical-count=1`, `policy-triggered=true`, emitting evidence-only Markdown summary; also verified `./pq-check ci-gate --path . --dry-run --format md` on `pq-check` itself (`mode: snapshot`, exit `0`, zero writes).
- Guarded by 10 unit, Hypothesis property, YAML schema, and subprocess e2e tests in `tests/test_ci_action.py` and `lint:no-verdict-words`.

### HP-25 — EVM unnamed storage-slot & immutable verifier discovery (`pqcheck/bytecode/slot_targets.py`, `pqcheck/evm_linked_slots.py`, `tests/test_slot_targets.py`)

- CFG-backed symbolic bytecode analyzer (`pqcheck/bytecode/slot_targets.py`, 233 lines) discovers immutable/hardcoded `PUSH12..PUSH20` and Solidity `PUSH32` (`0x7F`) zero-padded address constants plus unnamed `SLOAD` (with optional `SHR`/`DIV` packed shift and `AND 0xff..ff` mask) storage slots that flow into `STATICCALL`, `CALL`, or `DELEGATECALL` targets, excluding precompiles (`<= 0x100`), zero address, `0xff..ff` masks, non-call constants, and unreachable code.
- Bounded resolver (`pqcheck/evm_linked_slots.py`, 110 lines, `max_slots_per_contract=8`, `limit=8`) reads `eth_getStorageAt` against proxy storage when scanning implementations, verifies deployed bytecode via `eth_getCode`, prevents self-reference and mutual-cycle loops, and emits factual provenance on `EVM-LINKED` (`bytecode-immutable` / `eth_getStorageAt`, bytecode offset, slot, call op).
- Live-verified on Base and Robinhood Chain:
  - Base `L2StandardBridge` (`0x4200000000000000000000000000000000000010`): discovered `sload-slot 0x000...0003` at offset `0x16dc` reading proxy storage -> `L2CrossDomainMessenger` (`0x4200000000000000000000000000000000000007`), matching `eth_getStorageAt` ground truth (`2055`-byte deployed bytecode).
  - Base Uniswap Universal Router (`0x3fC91A3afd70395Cd496C647d5a6CC9D4B2b7FAD`): live inspection caught `solc` `PUSH32` (`0x7F`) encoding for `address immutable`; after widening `0x6B..0x73` to `0x6B..0x7F`, discovered all 5 real immutable targets: Base WETH9 (`0x4200...0006`, `STATICCALL`), Uniswap Permit2 (`0x0000...8ba3`, `CALL`, surfacing `EVM-ECRECOVER: yes`), Seaport 1.5 (`0x0000...14dc`), `0x9e18...fe85`, and Seaport 1.4 (`0x0000...0dd6`).
  - Base `L2CrossDomainMessenger` (`0x4200000000000000000000000000000000000007`): discovered `L2ToL1MessagePasser` (`0x4200...0016`) via `immutable-push20` at offset `0x1419`.
  - Base USDC (`0x8335...2913`), Base Permit2 (`0x0000...8BA3`), and Robinhood Chain `ZKEdgeOpenVerifier` (`0x2828...f6a5`): zero false positives, zero duplicate links.
- Guarded by 6 unit and Hypothesis fuzzing tests in `tests/test_slot_targets.py` (including `PUSH32` immutable regression guard, packed `SLOAD`, cycle/cap safety, and 150-example bytecode fuzzing) and `lint:no-verdict-words`.

### Ethereum Foundation `pq-chain-analysis` cards

Each sample is 16 confirmed cards. A card counts when pq-check finds the primitive the EF pattern implies. All three samples are labelled development samples (`used_for_development: true`) because misses found on them were fixed on them (lesson L-027). The roadmap refers to the same three 16-card samples as the 48-card EF `pq-chain-analysis` set.

| Sample | First-run score | Latest run | Artifact |
|---|---|---|---|
| seed 17 | 12/16 | 16/16 | `demo/ef-baseline.md` |
| seed 18 | 15/16 | 16/16 | `demo/ef-holdout.md` |
| seed 19 (stored as `demo/ef-unseen-seed19.md`) | 15/16 | 16/16 | `demo/ef-unseen-seed19.md` |

Seed 19 was a fresh `random.seed(19)` sample of confirmed cards per pattern, excluding every card in the seed 17 and seed 18 samples, drawn and run once on 17 Dec 2026 before any code change. Its first run scored 15/16. The one miss (card `contract-2299fe4d-wallet-owner-keys`, P-256 signers stored in deployment signer records) became lesson L-026, and the latest run scores 16/16. Because the fix was made on this sample, 16/16 is a development score, not a held-out result. No held-out EF sample has been scored yet.

`lint:ef-samples-labelled` requires every EF sample JSON and markdown report to carry `used_for_development` and `first_run_score`, and fails if a file calls a development sample held-out or unseen.

## Bankhaus ConfidentialToken

Read-only hand check, 17 Dec 2026 14:31-14:55 Dublin, re-read at 15:56 Dublin. Sources named in the proof sheet: Robinhood Chain RPC (chain 4663), Sourcify, HEY's BN254 page. Artifacts: `demo/bankhaus/BANKHAUS-CHECK.md`, `logs/recheck-bankhaus-7702.json`.

| Fact | Evidence recorded in the proof sheet |
|---|---|
| Verifier `0x7f6b4b2e26467210cf14c27b01b057d2695d31ee` is `SigmaBulletsVerifier` and is one of Bankhaus's 5 contracts on HEY's BN254 page | HEY BN254 page data; Sourcify name; verified source calls `0x06` and `0x07` (AltBn128) and `0x05` (modexp) |
| Three `ConfidentialToken` contracts: `0x2025c6ee9f15b46ae8ed4b76bbd688e41948ca15`, `0x2ac72c1dbe9aa3d03d4af67996dc8a709f36d59f`, `0xacb78864ae2f54358e817ba7fdc1b6dfc3caf345` | All three store authority `0x56f82b293cd055536cea387fc14cdee384a898f9` in slot 1 and verifier `0x7f6b4b2e26467210cf14c27b01b057d2695d31ee` in slot 3; `authority()` and `verifier()` return the same addresses |
| Re-read block | 140,428,320 (17 Dec 2026 15:56 Dublin): slots unchanged |
| Authority `0x56f8...98f9` | An EOA (no code), nonce 82 at the re-read, so it has signed 82 transactions |
| Authority key on chain | Deployment txs `0xdd48e56e0c51dcd1d459ee3858e4bc3b2422a971fca2ab6100da54c118ef9596` (nonce 31, created `SigmaBulletsVerifier`) and `0xd90a5546a15aeb6b22a0bc2f648c8cd64f9bcd499a9464663f0cb44e2763d8cc` (nonce 32, created `0x2025...ca15`), both 13 Oct 2026 22:23 Dublin, are type-2 transactions carrying signature `(r, s)`; a sender's public key is recoverable from its transaction signature |
| `setVerifier` (selector `0x5437988d`) | In the verified source, `function setVerifier(...) external onlyAuthority`; in deployed bytecode the only gate before the slot-3 write is "caller == slot 1", otherwise it reverts `Unauthorized()` |
| Admin history | All logs of the three tokens from block 0 to 140,378,372 read with no errors; no `VerifierUpdated`, `AuthorityTransferStarted`, `AuthorityTransferAccepted`, or `PauseToggled` event, so the verifier and authority set at deployment are the ones in storage |

The verifier sits in storage slot 3 and can be replaced through `setVerifier`, only by the slot-1 authority, a single EOA whose public key is recoverable from its past transactions. An earlier suite line (13:20) described the Bankhaus verifier as frozen; that came from pq-check not yet reading the verifier link or the authority role (lessons L-021, L-023). The proof sheet says the reports now read both.

## Algorand Falcon-1024 (`pqsig`)

Proof-sheet record (`tests/test_algorand_pqsig.py`, 8 tests; `tests/fixtures/algorand/`; lesson L-029; HP-12):

- Consensus: mainnet `algod /v2/status` `last-version` is specs hash `73c43b4a...`, which go-algorand names `ConsensusV43`. v43 keeps v42's `EnablePQSchemeFalcon1024 = true`. The [tracker scope](docs/algorand-pq-tracker-scope.md) records that hash, captured at round 67,971,010, as `last-version` ending in `73c43b4a9699390884c51e2a9598d49e28373d10`. Fixture cited by the proof sheet: `tests/fixtures/algorand/mainnet-status.json`, last-round 67,971,010.
- Test transaction: `U6NDFMOVRJSJB4S7ZUAQAK4FYJ36PGVBTJ5NW4JE2DGNEA34Q7IA`, confirmed at round 64,318,882 (22 Aug 2026 17:53:17 UTC in the proof sheet). The tracker scope records the same transaction as 22 August 2026 17:53 UTC / 18:53 Dublin (IST, UTC+1). It is a 0 ALGO payment from `PPF57PQN...NN7Y` to itself, signed with `signature.pqsig` (scheme `f1`, salt 3), with note `Biatec Wallet supports native Falcon 1024 accounts` (`tests/fixtures/algorand/pqsig-tx.json`).
- Native `pqsig` account: `PPF57PQNUKYUGNH7SENJFOJFFD7T2QFFCWDKAZ2TCPCURLS6QU7NRFNN7Y`, reported as "Falcon-1024 pqsig account".
- Account rekeyed to a `pqsig`: `Y5I6E7S3I4SIQEX4W7ZY3UMJZVWVCL32UR5P2WO4EIERLXK5E5DJS4R6VY`, auth-addr `7BIB4BO4JTBYFHNOK2YRQUNXI5TMBXFEHBP4BBWS5NMZH3MO7DBBBLCZGA`, reported as "rekeyed to a Falcon-1024 pqsig".

The tracker scope's verified baseline adds, across the first 3,000 `pqsig` transactions inspected on mainnet, 48 accounts rekeyed to a `pqsig` authority, including:

- `Y5I6E7S3I4SIQEX4W7ZY3UMJZVWVCL32UR5P2WO4EIERLXK5E5DJS4R6VY` rekeyed to `7BIB4BO4JTBYFHNOK2YRQUNXI5TMBXFEHBP4BBWS5NMZH3MO7DBBBLCZGA`, confirmed by `pqsig` tx `STI6JDFUDANX3USSNYCJSOYGTMAELCTWWALCT3DZ6TH7LDCCEKKA` (round 64,713,613, 4 September 2026 06:41 UTC / 07:41 Dublin (IST, UTC+1), scheme `f1`).
- Native `pqsig` account `5DGTKVS34SWF55P5Q3SZSXFRGMHQIOR7BZNJC5V34GZNW227GE5GLUU2UQ` rekeyed to `7374XF6EQESVRYZ7WNHOWSHJ7OWJG43LTMNKSX7BQCY424BE6TIR3ZDUIU`.
- Classic Ed25519 control account `4HIR5U2J4FCIEAG6WMBJ4BS3VBTT6S7PLXXERVR2SQIOKZGZZZF2ZV27U4` (Tinyman creator), contrasted with those `pqsig` authorities.

Before lesson L-029, every Algorand role was labelled "Ed25519 account" with `pubkey_revealed` true. The proof sheet records the check as:

1. Take the authorizing account (`auth-addr` if the account is rekeyed, otherwise the account itself).
2. Check whether that address is an Ed25519 curve point. An Ed25519 account's address is a curve point.
3. If it is off the curve, read the account's sent transactions from the indexer and look for a `pqsig` whose salted address, `SHA512/256("PQA" || scheme || salt || pk)`, equals the authority. A match marks the role Falcon-1024 `pqsig`.
4. `pqsig` roles and roles rekeyed to a `pqsig` are not marked as exposed and get no rekey fix. An off-curve authority whose scheme was not confirmed is reported as such, not as Ed25519. A failed account read is reported as not read (`ALGO-ROLE-UNREAD`) instead of "not rekeyed".
5. An Ed25519 account is still reported as Ed25519 (guard `test_hp12_ed25519_account_is_still_reported_as_ed25519`).

The continuous mainnet tracker is scoped in [docs/algorand-pq-tracker-scope.md](docs/algorand-pq-tracker-scope.md). The roadmap lists that tracker, and LogicSig disassembly to confirm `falcon_verify` on non-`pqsig` off-curve rekey targets, as next checks.

## Deprecation dates and primary sources

- [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) gives deprecate 2030, disallow 2035 for the classical algorithms it covers. [NIST's 3 Dec 2026 statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) says it will soon release a revised, more aggressive deprecation timeline. No new dates were published when NIST's page was re-read on 17 Dec 2026 at 19:00 Dublin (HP-14).
- Lint `deprecation-dates-cite-ir8547` (built 17 Dec 2026) reads every string expression in `pqcheck/` (literals, f-strings, `+` chains) and fails when one contains 2030 or 2035 without both the NIST IR 8547 citation and a note that a faster revised schedule is pending (NIST statement, 3 Dec 2026). A bare integer 2030 or 2035 also fails.
- `tests/test_deprecation_dates.py` has three tests: unpaired dates are flagged (fixture `tests/fixtures/deprecation-unpaired.py.txt`, 4 offending lines), paired dates pass (fixture `tests/fixtures/deprecation-paired.py.txt`), and the `pqcheck/` tree has no unpaired deprecation year. The positive test was shown failing with the rule disabled and passing with it on. No existing `pqcheck/` text contained a 2030/2035 date.
- Google Quantum AI et al., [arXiv 2612.13694](https://arxiv.org/abs/2612.13694) (8 Dec 2026), lesson L-028 (HP-11): a role key with nonce 0 carries the note that nonce 0 is not protection, because its first transaction reveals the public key, and that recovery within block time is described in that paper. Example: `reports-suite/USDC_on_Base__proxy___permit_/report.md` (proxy admin, nonce 0). Guard: `tests/test_links.py::test_hp11_nonce0_role_key_says_first_transaction_exposes_it`.

## Quickstart

Commands from the [repository outline](docs/github-repo-outline.md):

```bash
git clone https://github.com/sevenmilmarko/pq-check && cd pq-check
make setup                                # venv + pinned deps + noble cross-verifier (Node 20+)
./pq-check 0x28285647f1f14632d3dcfa1d6248690b7ec2f6a5 --chain robinhood --out reports/zkedge
./pq-check verify reports/zkedge          # offline: hashes + ML-DSA-65 + SLH-DSA-SHA2-128s signatures
./pq-check https://github.com/ZKNoxHQ/ETHFALCON
./pq-check batch targets.json
./pq-check recheck targets.json           # what changed since the last run
```

Reproduction commands from the [proof sheet](proof-sheet-public.md):

```bash
make setup
./pq-check drive verify        # lint, unit, live, signed bundle, unattended-run contract
./pq-check drive suite         # 31-target live suite, two reads per target
./pq-check drive ef-baseline   # EF pq-chain-analysis sample
./pq-check verify reports/selftest-zkedge
```

`./pq-check verify <bundle>` checks SHA-256, SHA3-256, and both PQ signatures with pqcrypto and again with noble-post-quantum. `make suite` is the fixed live suite, each target scanned twice, with BN254 entries compared with HEY's BN254 page. `make ef-baseline` is the outside baseline against Ethereum Foundation `pq-chain-analysis` cards, with first-run scores and development-sample labels.

On 19 Dec 2026, a signed proof bundle also contains `replay.sh` (`HP-22`). From the bundle directory:

```bash
./replay.sh --offline          # dual-PQ signature verification
./replay.sh --rpc --latest     # read-only RPC bytecode and anchor replay
```

Live verification of that script on Robinhood Chain `ZKEdgeOpenVerifier` (`0x28285647f1f14632d3dcfa1d6248690b7ec2f6a5`) recorded that offline dual-PQ verification passed and that `--rpc --latest` matched the 18,367-byte `code_sha256`. When a non-archive RPC prunes historical blocks, `replay.sh` prints an explicit hint.

On 19 Dec 2026 (~16:30 GMT), contract upgrade-diff mode (`HP-23`) is:

```bash
./pq-check diff --before <a_or_addr> --after <b_or_addr> [--chain <chain>] [--out <dir>] [--format json|md] [--dry-run]
```

`--dry-run` writes zero files. `--help` lists all commands and flags.

On 19 Dec 2026 (~16:43 GMT), GitHub CI Action PR post-quantum regression gates (`HP-24`) are:

```bash
./pq-check ci-gate --path . --dry-run --format md
```

`--dry-run` writes zero files and leaves `$GITHUB_STEP_SUMMARY` / `$GITHUB_OUTPUT` untouched. The reusable composite Action is `action.yml` at repo root; an example workflow is `docs/examples/pq-check-pr-gate.yml`.

On 19 Dec 2026 (~16:56 GMT), the build records `HP-25` (`pqcheck/bytecode/slot_targets.py`, `pqcheck/evm_linked_slots.py`) as shipped. Linked `EVM-LINKED` findings carry factual provenance (`bytecode-immutable` / `eth_getStorageAt`, bytecode offset, slot, call op).

Live chain reads depend on public RPC and indexer state at the time of the run. Block numbers and rounds above are the ones recorded in the artifacts.

These command blocks are copied from the outline and the proof sheet. The implementations they name are not in this documentation commit. The outline lists `./pq-check drive` steps, an MCP server, and GitHub Action status (scaffold) for agents and CI. The proof sheet records the `./pq-check drive` commands above. On 19 Dec 2026 (~16:43 GMT), the build records `HP-24` (`action.yml` and `./pq-check ci-gate`) as shipped. On 19 Dec 2026 (~16:56 GMT), the build records `HP-25` (`pqcheck/bytecode/slot_targets.py`, `pqcheck/evm_linked_slots.py`) as shipped.

## Method

Done means proven. Every finding is reproduced from a second source or labelled. Every mistake becomes a `LESSONS.md` entry guarded by a test or lint rule. The playbook is the map from that method onto this tree: [docs/hey-poteto-playbook.md](docs/hey-poteto-playbook.md).

As of the 21:19:56 Dublin gate, `LESSONS.md` has 31 lessons (`L-001` through `L-031`). The playbook records these guards:

- Every lesson points at an existing test or lint rule (`tests/test_docs.py::test_every_lesson_names_a_test_or_lint_guard`).
- `lint:failure-names-alternative` (L-031): a failure message names what to do instead.
- `lint:one-writer-per-value` (L-030): check objects are built through `pqcheck/check.py` (`make_check`); remediation items are built in `pqcheck/remediation.py`.
- `lint:ef-samples-labelled` (L-027) and `lint:deprecation-dates-cite-ir8547` (HP-14), as above.
- `lint:feature-map-in-sync` and `lint:feature-file-per-command` keep `docs/FEATURE-MAP.md` and `docs/features/<command>.md` aligned with emitted check IDs and CLI subcommands.
- A new lint or regression test is run against a failing fixture first (for example `tests/fixtures/deprecation-unpaired.py.txt`) before the passing fixture is accepted.

`docs/FEATURE-MAP.md`, `docs/features/`, and `LESSONS.md` are named by the playbook. They are not in this documentation set.

On 19 Dec 2026, `./pq-check drive verify` recorded 64+ guarded lessons and 20 lint rules. Lesson `L-064` records the Uniswap Permit2 left-aligned `PUSH32` ERC-1271 selector miss and the `selectors_present()` fix in `pqcheck/bytecode/patterns.py`, guarded by positive and 5 negative regression tests in `tests/test_bytecode.py`. The ~16:30 GMT gate after `HP-23` recorded 351 passed, 6 live passed, 20 lint rules, and 64 guarded lessons. The ~16:43 GMT gate after `HP-24` recorded 361 passed, 6 live passed, 20 lint rules, and 64 guarded lessons. The ~16:56 GMT gate after `HP-25` recorded 367 passed, 6 live passed, 20 lint rules, and 64 guarded lessons.

## Limits recorded in the sources

From the proof sheet:

- EF samples are development samples; no held-out EF score is recorded.
- PQ verifier correctness (running NIST test vectors against a deployed PQ verifier) is planned, not built (HP-04).
- Algorand rekey targets are matched by salted `pqsig` address; decoding the target's LogicSig to confirm `falcon_verify` is on the roadmap.
- The third EF sample's file name still contains "unseen" although the file itself labels it a development sample.

Further checks the roadmap lists as next, with the fixture it names:

- HP-04: NIST Known Answer Test vectors via `eth_call` against a deployed Falcon / ML-DSA / SPHINCS+ verifier. Next fixture: deployed `ETHFALCON` verifier and `tests/test_pq_kat.py`.
- HP-13: `STATICCALL` detection for EIP-8538 and EIP-8355 once precompile addresses are assigned, then FIPS 205 / FIPS 204 KAT vectors via `eth_call`.
- HP-08 and HP-05: a live Safe-owned contract in `suite/targets.json`, and an ERC-8004-style agent-registry controller check.
- A new EF seed kept `used_for_development: false`. The proof sheet records that no held-out sample has been scored.
- HP-26: Solana Squads v3/v4 multisig member and threshold decoding for upgrade authorities; BPF instruction scan for Ed25519 and secp256k1 precompiles and hash-based PQ vault patterns; a PQ syscall check once a mainnet feature gate or precompile address is assigned.
- HP-07 `REPO-DEPS`: known-advisory versions in `pyproject.toml`, `package.json`, `Cargo.toml`, and `foundry.toml`, starting with `eth-ape <= 0.8.55`, `GHSA-qx7h-4cg5-m4pm`. Next fixture: `tests/test_repo_deps.py`.

The outline also states that stored addresses without a named getter, module list, or router are not followed, and that live results depend on chain state at run time.

Queued on 19 Dec 2026 in the [multi-chain roadmap](docs/multichain-pq-roadmap.md), evidence-only:

- `HP-26`: Solana Squads v3/v4 multisig member and threshold decoding for upgrade authorities.

## Relationship to HEY Research Lab

Built for builders listed on HEY and follows its evidence-first style. Independent project. HEY Research Lab has not reviewed or endorsed it.

## Sources

Primary sources cited by the proof sheet, playbook, tracker scope, and roadmap:

- [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final): deprecate 2030, disallow 2035. [NIST's 3 Dec 2026 statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) says a faster revised schedule is pending. No new dates were published on the 17 Dec 2026 19:00 Dublin re-read.
- [arXiv 2612.13694](https://arxiv.org/abs/2612.13694): Google Quantum AI et al., 8 Dec 2026.
- HEY BN254 page and HEY "Building now" surface (Robinhood Chain ranking fetched 17 Dec 2026 15:50 Dublin). The proof sheet does not print a URL for those pages.
- Ethereum Foundation `pq-chain-analysis` cards (seeds 17, 18, and 19).
- Robinhood Chain RPC (chain 4663), Sourcify, Algorand `algod` and indexer (`mainnet-api.algonode.cloud`, `mainnet-idx.algonode.cloud`), and go-algorand consensus naming, as cited beside the facts above.
- 19 Dec 2026 live reads: Robinhood Chain ERC-8547 daily anchor (`0xd730...`), `FlyLogRootsV2` (`0x9344...`), and `ZKEdgeOpenVerifier` (`0x28285647f1f14632d3dcfa1d6248690b7ec2f6a5`); Base Uniswap Permit2 (`0x000000000022D473030F116dDEE9F6B43aC78BA3`); Base USDC proxy (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) and its current `FiatTokenV2_2` implementation (`0x2ce6311ddae708829bc0784c967b7d77d19fd779`) for `HP-23`. `HP-24` (~16:43 GMT) records a temp git repo PR commit adding `contracts/Signer.sol` calling `ecrecover(h, v, r, s)`, and `./pq-check ci-gate --path . --dry-run --format md` on `pq-check` itself. `HP-25` (~16:56 GMT) records Base `L2StandardBridge` (`0x4200000000000000000000000000000000000010`), Base Uniswap Universal Router (`0x3fC91A3afd70395Cd496C647d5a6CC9D4B2b7FAD`), Base `L2CrossDomainMessenger` (`0x4200000000000000000000000000000000000007`), Base USDC (`0x8335...2913`), Base Permit2 (`0x0000...8BA3`), and Robinhood Chain `ZKEdgeOpenVerifier` (`0x2828...f6a5`).
- Example repository in the outline quickstart: [ZKNoxHQ/ETHFALCON](https://github.com/ZKNoxHQ/ETHFALCON).
