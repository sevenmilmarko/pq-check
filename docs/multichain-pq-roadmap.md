# Multi-Chain Post-Quantum Migration Roadmap for `pq-check`

## 1. Scope and Standards Anchor

`pq-check` currently scans all **seven chains** where HEY Research Lab lists builders (`pqcheck/chains.py`):

- **EVM chains (5):** Ethereum (chain ID `1`), Base (`8453`), Robinhood Chain (`4663`), BNB Smart Chain (`56`), and Elysium (`99901`).
- **Non-EVM chains (2):** Solana and Algorand.

Every check follows HEY Research Lab's public product lines: report **which cryptographic primitives, upgrade paths, and role keys are present on chain, with reproducible evidence and sourced fixes** — never trust scores, yes/no verdicts, or wallet profiling.

`pq-check` is an independent project. HEY Research Lab has not reviewed or endorsed it.

### Timeline Reference (Enforced by Lint)
When referencing classical public-key deprecation timelines, `pq-check` cites [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) (which sets deprecation at 2030 and disallowance at 2035) alongside NIST's 3 December 2026 statement ([NIST PQC statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)) announcing that a **faster, more aggressive revised deprecation schedule is pending** (no revised dates published as of 17 December 2026). This pairing is enforced across `pqcheck/` by `lint:deprecation-dates-cite-ir8547` (`HP-14`).

For key-exposure risk, `pq-check` also incorporates Google Quantum AI et al. ([arXiv:2612.13694](https://arxiv.org/abs/2612.13694), 8 December 2026): a role key with `nonce == 0` is **not** protected, because its first broadcast transaction reveals the public key within block-inclusion time (`HP-11`, `L-028`).

---

## 2. Chain-by-Chain Status and Next Deterministic Checks

### A. EVM Chains — Shared Bytecode, Role, and Source Engine
*(Ethereum `1`, Base `8453`, Robinhood Chain `4663`, BNB Smart Chain `56`, Elysium `99901`)*

- **Live on mainnet today:**
  - Classical precompiles and curve math: `ecrecover` (`0x01`), BN254 (`0x06`–`0x08`), KZG (`0x0a`), modexp (`0x05`), BLS12-381 (EIP-2537), P-256 (`0x100`), EIP-7702 account delegation, and embedded elliptic-curve constants.
  - No native EVM post-quantum signature precompiles are live on mainnet yet; PQ verification on EVM today lives in smart-contract verifiers (such as `ETHFALCON`) or draft EIPs.
- **What `pq-check` detects today:**
  - CFG bytecode analysis (`EVM-BN254`, `EVM-BN254-PAIRING`, `EVM-ECRECOVER`, `EVM-P256`, `EVM-BLS12`, `EVM-KZG`, `EVM-MODEXP`, `EVM-CURVE-IN-CODE`), reproduced on a second RPC where available.
  - Linked-logic traversal (`EVM-LINKED`): 0x feature routers, diamond facets, ERC-7579 validator modules, Safe modules, and ABI-named verifier registries (validated across three 16-card Ethereum Foundation `pq-chain-analysis` samples — first-run 12/16, 15/16, 15/16; latest 16/16 on all three). As of 19 December 2026 (~16:56 GMT), `HP-25` also follows unnamed `SLOAD` slots and immutable/hardcoded address constants that flow into `STATICCALL`, `CALL`, or `DELEGATECALL` targets, with factual provenance (`bytecode-immutable` / `eth_getStorageAt`, bytecode offset, slot, call op).
  - Off-chain committee registries: `EVM-DAC-BLS` for Arbitrum AnyTrust `SequencerInbox` BLS12-381 keysets (`L-020`).
  - App-level signature lock-in: `EVM-PERMIT`, `EVM-SIG-ENTRYPOINTS`, `EVM-UPGRADE-PATH` (EIP-1967, legacy `zos`, beacon, clones, upgrade selectors), and `EVM-FROZEN-VERIFIER`.
  - Role keys and exposure: `EVM-ROLE-<role>`, `EVM-ROLE-<role>-EXPOSED` (with `arXiv:2612.13694` first-spend warning for `nonce == 0`), `EVM-ROLE-<role>-7702` (naming the delegate and what its code verifies, while noting the secp256k1 key remains active), `EVM-ROLE-<role>-SIGNERS` (Safe threshold and signers), and `EVM-EXPOSED-VALUE`.
  - Source and build integrity: `EVM-SOURCE-MATCH` via Sourcify (covering all 5 EVM chains) + `--repo` byte-identical commit tie + `EVM-PQ-PRIMITIVE` (`[Inferred]` from verified source).
  - **19 December 2026 additions (evidence-only):**
    - `HP-20` (`pqcheck/agent_pq_anchor.py`): detects on-chain ERC-8547 PQ anchor contracts and emits evidence-only findings. Live-verified on Robinhood Chain against an ERC-8547 daily anchor (`0xd730...`) and `FlyLogRootsV2` (`0x9344...`).
    - `HP-21` (`pqcheck/safe_erc1271.py`): inspects Safe multisig contract owners implementing `isValidSignature(bytes32,bytes)` (`0x1626ba7e`) and reports whether an owner falls back to classical `ecrecover`. Verified with a synthetic Safe ERC-1271 contract owner calling `ecrecover`, reported factually as `classical_ecrecover` (`1 ERC-1271 contract signer(s) (1 ecrecover)`).
    - `L-064` (`pqcheck/bytecode/patterns.py`): `selectors_present()` matches exact left-aligned 32-byte `PUSH32` ERC-1271 constants (`0x1626ba7e` followed by 28 zero bytes). Live Base Permit2 (`0x000000000022D473030F116dDEE9F6B43aC78BA3`) reports `EVM-SIG-ENTRYPOINTS: EIP-712, ERC-1271` (offset `0x227b`) and `EVM-HEGOTA-PQ: ecRecover paired with ERC-1271 (0x1626ba7e) fallback`.
    - `HP-22` (`pqcheck/replay.py`): every `pq-check proof` bundle includes an executable, read-only `replay.sh` for offline dual-PQ signature verification (`--offline`) and read-only EVM/Solana/Algorand RPC bytecode and anchor replay (`--rpc` / `--latest`). Live-verified against Robinhood Chain `ZKEdgeOpenVerifier` (`0x28285647f1f14632d3dcfa1d6248690b7ec2f6a5`): offline dual-PQ verification passed and `--rpc --latest` matched the 18,367-byte `code_sha256`.
    - `HP-23` (`./pq-check diff`, `pqcheck/upgrade_diff.py`, `pqcheck/upgrade_diff_cli.py`, `docs/features/diff.md`, `tests/test_diff.py`), verified 19 December 2026 ~16:30 GMT: compares two saved `pq-check` reports/bundles or two live on-chain EVM targets (such as a proxy vs a candidate implementation) via `./pq-check diff --before <a_or_addr> --after <b_or_addr> [--chain <chain>] [--out <dir>] [--format json|md] [--dry-run]`. Emits evidence-only JSON (`pq-check/upgrade-diff/v1`) and Markdown grouping deltas into `cryptographic_primitives`, `signature_entrypoints`, `upgrade_and_proxy`, `role_controllers`, `key_exposure`, and `other`, while separating `on_chain_change` from `tool_or_schema_only` changes. Supports `--dry-run` (writes zero files) and lists all commands/flags in `--help`. Guarded by 10 unit, Hypothesis property, and CLI tests in `tests/test_diff.py` (including regression guards for `zos_implementation`/`eip1967_implementation` extraction and negative `bytecode-scan` envelope suppression on unchanged answers) and `lint:no-verdict-words`.
    - `HP-24` (`action.yml`, `./pq-check ci-gate`, `pqcheck/ci_gate.py`, `pqcheck/ci_gate_cli.py`, `docs/examples/pq-check-pr-gate.yml`, `docs/features/ci-gate.md`, `tests/test_ci_action.py`), verified 19 December 2026 ~16:43 GMT: reusable composite GitHub Action at repo root (`action.yml`, passing all inputs via `env:` with zero raw `${{ inputs.* }}` shell interpolation) plus CLI command `./pq-check ci-gate` (`pq-check/ci-gate/v1`). Supports `git-diff` (isolated `git archive` export of `--base-ref`), `baseline-diff`, `report-diff`, and `snapshot` modes; strips commit-SHA-only drift in repo diffs; emits evidence-only GitHub Step Summary Markdown (`$GITHUB_STEP_SUMMARY`) and `$GITHUB_OUTPUT` metrics (`has-changes`, `added-count`, `changed-count`, `removed-count`, `added-classical-count`, `removed-pq-count`, `policy-triggered`, `summary-path`, `json-path`). Supports explicit factual `--fail-on` policies (`none` default, `new-classical`, `removed-pq`, `dep-advisory`, `kat-regression`, `any-on-chain-change`, `any-regression`) with deterministic exit codes (`0` clean/informational, `2` factual policy triggered, `1` usage/runtime error) and `--dry-run` (writes zero files and leaves `$GITHUB_STEP_SUMMARY` / `$GITHUB_OUTPUT` untouched). Guarded by 10 unit, Hypothesis property, YAML schema, and subprocess e2e tests in `tests/test_ci_action.py` and `lint:no-verdict-words`.
    - `HP-25` (`pqcheck/bytecode/slot_targets.py`, `pqcheck/evm_linked_slots.py`, `tests/test_slot_targets.py`), verified 19 December 2026 ~16:56 GMT: CFG-backed symbolic bytecode analyzer (`pqcheck/bytecode/slot_targets.py`, 233 lines) discovers immutable/hardcoded `PUSH12..PUSH20` and Solidity `PUSH32` (`0x7F`) zero-padded address constants plus unnamed `SLOAD` (with optional `SHR`/`DIV` packed shift and `AND 0xff..ff` mask) storage slots that flow into `STATICCALL`, `CALL`, or `DELEGATECALL` targets, excluding precompiles (`<= 0x100`), zero address, `0xff..ff` masks, non-call constants, and unreachable code. Bounded resolver (`pqcheck/evm_linked_slots.py`, 110 lines, `max_slots_per_contract=8`, `limit=8`) reads `eth_getStorageAt` against proxy storage when scanning implementations, verifies deployed bytecode via `eth_getCode`, prevents self-reference and mutual-cycle loops, and emits factual provenance on `EVM-LINKED` (`bytecode-immutable` / `eth_getStorageAt`, bytecode offset, slot, call op). Guarded by 6 unit and Hypothesis fuzzing tests in `tests/test_slot_targets.py` (including `PUSH32` immutable regression guard, packed `SLOAD`, cycle/cap safety, and 150-example bytecode fuzzing) and `lint:no-verdict-words`.
- **Chain-specific live benchmarks already in `demo/suite-results.md` (17 December 2026):**
  - **Robinhood Chain (`4663`):** `$HEY`, HEY `ShipEscrow`, HEY "Building now" top 10, 10/10 match with HEY's BN254 page (including Bankhaus's three `ConfidentialToken` contracts whose `authority` `0x56f8…98f9` can swap `SigmaBulletsVerifier` `0x7f6b…31ee`), plus the 561-contract / 192-project Rook reproduction (`demo/rook-comparison.md`) showing 6 EIP-7702 owners delegating to `EIP7702StatelessDeleGator`, `CaliburEntry`, and `SemiModularAccount7702`.
  - **Ethereum (`1`):** ENS token (`permit` + `ecrecover`, no upgrade path), AnyTrust `SequencerInbox` fixture, and the 48-card EF `pq-chain-analysis` samples.
  - **Base (`8453`):** USDC (`zos` proxy + `permit`, `L-008`/`L-009`).
  - **BNB Smart Chain (`56`):** CAKE (`ecrecover`, contract owner).
  - **Elysium (`99901`):** Active contract bytecode + Sourcify scan.
- **Chain-specific live records added 19 December 2026 (Europe/Dublin, GMT / UTC+0):**
  - **Robinhood Chain (`4663`):** ERC-8547 daily anchor (`0xd730...`) and `FlyLogRootsV2` (`0x9344...`) for `HP-20`; `ZKEdgeOpenVerifier` (`0x28285647f1f14632d3dcfa1d6248690b7ec2f6a5`) for `HP-22` `replay.sh` (offline dual-PQ verification passed; `--rpc --latest` matched the 18,367-byte `code_sha256`; explicit hint when a non-archive RPC prunes historical blocks). `HP-25` (~16:56 GMT): `ZKEdgeOpenVerifier` (`0x2828...f6a5`) recorded zero false positives and zero duplicate links.
  - **Base (`8453`):** Uniswap Permit2 (`0x000000000022D473030F116dDEE9F6B43aC78BA3`) for `L-064`. The live trial uncovered a miss where `ERC-1271` (`0x1626ba7e`) is encoded as a left-aligned 32-byte `PUSH32` constant (`bytes4 << 224`) at bytecode offset `0x227b`. After the `selectors_present()` fix, live Base Permit2 reports `EVM-SIG-ENTRYPOINTS: EIP-712, ERC-1271` (offset `0x227b`) and `EVM-HEGOTA-PQ: ecRecover paired with ERC-1271 (0x1626ba7e) fallback`. Positive and 5 negative regression tests are in `tests/test_bytecode.py`; Lesson `L-064` is recorded in `LESSONS.md`.
  - **Base (`8453`) live `HP-23` diffs (~16:30 GMT):** Base USDC proxy (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) vs Base Uniswap Permit2 (`0x000000000022D473030F116dDEE9F6B43aC78BA3`): `on_chain_change`, `proxy_implementation` `0x2ce6311ddae708829bc0784c967b7d77d19fd779 -> null`, Added 0 / Removed 5 / Changed 9 / Unchanged 6. Base USDC proxy (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) vs its current `FiatTokenV2_2` implementation (`0x2ce6311ddae708829bc0784c967b7d77d19fd779`) (`--dry-run`): `on_chain_change`, Added 0 / Removed 3 / Changed 7 / Unchanged 10, `written: false`. Live self-diff of Base Permit2 vs Base Permit2 (`--dry-run`): `unchanged`, Added 0 / Removed 0 / Changed 0 / Unchanged 15.
  - **Base (`8453`) live `HP-25` (~16:56 GMT):** `L2StandardBridge` (`0x4200000000000000000000000000000000000010`) discovered `sload-slot 0x000...0003` at offset `0x16dc` reading proxy storage -> `L2CrossDomainMessenger` (`0x4200000000000000000000000000000000000007`), matching `eth_getStorageAt` ground truth (`2055`-byte deployed bytecode). Uniswap Universal Router (`0x3fC91A3afd70395Cd496C647d5a6CC9D4B2b7FAD`) live inspection caught `solc` `PUSH32` (`0x7F`) encoding for `address immutable`; after widening `0x6B..0x73` to `0x6B..0x7F`, discovered all 5 real immutable targets: Base WETH9 (`0x4200...0006`, `STATICCALL`), Uniswap Permit2 (`0x0000...8ba3`, `CALL`, surfacing `EVM-ECRECOVER: yes`), Seaport 1.5 (`0x0000...14dc`), `0x9e18...fe85`, and Seaport 1.4 (`0x0000...0dd6`). `L2CrossDomainMessenger` (`0x4200000000000000000000000000000000000007`) discovered `L2ToL1MessagePasser` (`0x4200...0016`) via `immutable-push20` at offset `0x1419`. Base USDC (`0x8335...2913`) and Base Permit2 (`0x0000...8BA3`): zero false positives, zero duplicate links.
  - **Synthetic fixture:** Safe ERC-1271 contract owner calling `ecrecover`, reported as `classical_ecrecover` (`1 ERC-1271 contract signer(s) (1 ecrecover)`) for `HP-21`.
  - **GitHub CI `HP-24` (~16:43 GMT):** end-to-end verified on a temp git repo PR commit adding `contracts/Signer.sol` calling `ecrecover(h, v, r, s)` with `--fail-on new-classical`: exit `2`, `has-changes=true`, `added-count=1`, `changed-count=1`, `added-classical-count=1`, `policy-triggered=true`, emitting evidence-only Markdown summary. Also verified `./pq-check ci-gate --path . --dry-run --format md` on `pq-check` itself (`mode: snapshot`, exit `0`, zero writes).
- **19 December 2026 verification gate (Europe/Dublin, GMT / UTC+0):** two consecutive clean passes (14:48–14:49 GMT and again about 16:00 GMT after `HP-22`): `make models` 25 passed; `./pq-check drive verify` 343+ passed, 20 lint rules, 64+ guarded lessons (passed twice); `make bench-check` p95 0.356–0.43 ms (passed twice); `make proof-check` passed twice; `make garden-check` passed twice. The 17 December 2026 suite records above are preserved.
- **19 December 2026 verification gate after `HP-23` (~16:30 GMT, Europe/Dublin):** two consecutive clean passes: `make models` 25 passed; `./pq-check drive verify` 351 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 80s each); `make bench-check` p50 0.223–0.234 ms, p95 0.36 ms (ceiling 250.0 ms, passed twice); `make proof-check` passed twice; `make garden-check` passed twice. The earlier 19 December 2026 gate record above is preserved.
- **19 December 2026 verification gate after `HP-24` (~16:43 GMT, Europe/Dublin):** two consecutive clean passes: `make models` 25 passed; `./pq-check drive verify` 361 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 79–80s each); `make bench-check` p50 0.221–0.225 ms, p95 0.348–0.361 ms (ceiling 250.0 ms, passed twice); `make proof-check` passed twice; `make garden-check` passed twice. The earlier 19 December 2026 gate records above are preserved.
- **19 December 2026 verification gate after `HP-25` (~16:56 GMT, Europe/Dublin):** two consecutive clean passes: `make models` 25 passed; `./pq-check drive verify` 367 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 81s each); `make bench-check` p50 0.224–0.226 ms, p95 0.36–0.381 ms (ceiling 250.0 ms, passed twice); `make proof-check` passed twice; `make garden-check` passed twice. The earlier 19 December 2026 gate records above are preserved.
- **Draft / research PQ items and next deterministic checks + fixtures:**
  1. **PQ verifier KAT verification (`HP-04`):** Move `EVM-PQ-PRIMITIVE` from `[Inferred]` to verified by running NIST Known Answer Test vectors against deployed Falcon / ML-DSA / SPHINCS+ verifiers via `eth_call`. *Next fixture:* deployed `ETHFALCON` verifier + `tests/test_pq_kat.py`.
  2. **SLH-DSA and ML-DSA precompiles (`HP-13`):** Track **EIP-8538** (draft, created 5 December 2026 — three SLH-DSA / FIPS 205 precompiles) and **EIP-8355** (ML-DSA precompiles). Once precompile addresses are assigned, add `STATICCALL` detection to `pqcheck/bytecode.py` and run FIPS 205 / FIPS 204 KAT vectors via `eth_call`.
  3. **Safe multisig and agent-registry coverage (`HP-08`, `HP-05`):** Add a live Safe-owned contract to `suite/targets.json` (verifying `EVM-ROLE-*-SIGNERS` end to end) and add an ERC-8004-style agent-registry controller check flagging single-EOA controllers.
  4. **Fresh unseen EF evaluation sample:** Draw a new seed sample covering additional EF patterns (such as `PQ-17` and `PQ-19`) and keep it strictly `used_for_development: false` for unbiased scoring.

---

### B. Solana

- **Live on mainnet today:**
  - Native accounts and transaction authorization use Ed25519; every on-curve Solana address is its Ed25519 public key by construction.
  - No native protocol-level post-quantum account signature scheme is live on mainnet today. PQ work in the Solana ecosystem is currently at the program/vault and proposal stage (e.g., hash-based Winternitz one-time signature vaults and research proposals for future PQ signature verification).
- **What `pq-check` detects today (`pqcheck/solana.py`):**
  - `SOL-UPGRADEABLE`: reads BPF Upgradeable Loader `programData` upgrade authority.
  - `SOL-ROLE-<role>`: classifies upgrade, mint, and freeze authorities as Ed25519 key vs. off-curve PDA (recomputed locally from address bytes) vs. renounced.
  - `SOL-ROLE-<role>-EXPOSED`: flags on-curve Ed25519 authorities as public-key exposed by construction.
  - Live suite targets: Jupiter v6 program (`JUP6LkbZ…TaV4`, upgradeable with PDA authority) and JUP token mint (`JUPyiwrY…DvCN`, renounced mint and freeze authorities).
- **Next deterministic checks + fixtures:**
  1. **Squads v3/v4 multisig member and threshold decoding for upgrade authorities (`HP-26`, queued 19 December 2026):** When a program or mint authority is a Squads PDA, decode the Squads vault/multisig account to list member keys, threshold, and Ed25519 exposure (analogous to `EVM-ROLE-*-SIGNERS`). *Next fixture:* archived mainnet Squads v3/v4 multisig account JSON + `tests/test_solana_multisig.py`.
  2. **Program bytecode / instruction scan:** Inspect deployed BPF ELF binaries (or verified Anchor/IDL sources) for Ed25519 (`Ed25519SigVerify111111111111111111111111111`) and secp256k1 (`KeccakSecp256k11111111111111111111111111111`) precompile invocations, plus hash-based PQ vault patterns (e.g., Winternitz vault program IDs). *Next fixture:* saved BPF program header/instruction fixture + `tests/test_solana_bytecode.py`.
  3. **PQ syscall / proposal watcher:** Monitor Solana SIMD proposals for native PQ signature verification; add a deterministic check once a mainnet feature gate or precompile address is assigned.

---

### C. Algorand

- **Live on mainnet today:**
  - Consensus v43 is live on mainnet (preserving v42's `EnablePQSchemeFalcon1024`), enabling native Falcon-1024 `pqsig` accounts (scheme `f1`) and rekeying existing accounts to `pqsig` authorities.
  - AVM v12 ships the `falcon_verify` opcode, and Algorand state proofs use Falcon keys.
- **What `pq-check` detects today (`pqcheck/algorand.py`):**
  - `ALGO-<PROGRAM>-OPS` and `ALGO-<PROGRAM>-FALCON` via `algod` TEAL disassembly.
  - `ALGO-ROLE-<role>`, `ALGO-AUTHORITY-<role>`, and `ALGO-ROLE-UNREAD` — distinguishing Ed25519, native Falcon-1024 `pqsig`, rekeyed-to-`pqsig`, and unconfirmed off-curve authorities (`HP-12`, `L-029`).
  - Live suite target: Tinyman v2 AMM app (`1002541853`), plus 8 offline mainnet-fixture tests in `tests/test_algorand_pqsig.py`.
- **Next deterministic checks + fixtures:**
  1. **LogicSig disassembly for rekey targets:** When an account is rekeyed to an off-curve address that is not a `pqsig`, fetch and disassemble its LogicSig program to confirm `falcon_verify` usage rather than leaving it `[Inferred]` (`ROADMAP.md` item 5). *Next fixture:* mainnet Falcon LogicSig transaction + `tests/test_algorand_logicsig.py`.
  2. **Live `pqsig` mainnet tracker:** Implement the incremental tracker scoped in `docs/algorand-pq-tracker-scope.md` to surface native `pqsig` and rekeyed builder accounts continuously.

---

### D. Cross-Chain Repository and Supply-Chain Layer

- **What `pq-check` detects today (`pqcheck/repo.py`, `pqcheck/source_scan.py`):**
  - `REPO-COMMIT`, `REPO-PQ-PRIMITIVES`, `REPO-PQ-MENTIONS` (`[Inferred]`), `REPO-CLASSICAL`, and `REPO-SOLIDITY` with commit-pinned permalinks.
  - Live suite targets: `ETHFALCON` and `liboqs-python`.
  - **19 December 2026 addition (evidence-only):** `HP-24` (`action.yml`, `./pq-check ci-gate`) GitHub CI Action for PR post-quantum regression gates, verified ~16:43 GMT.
- **Next deterministic check + fixture:**
  - `REPO-DEPS` (`HP-07`): flag known-advisory versions of crypto and build dependencies in `pyproject.toml`, `package.json`, `Cargo.toml`, and `foundry.toml` (starting with `eth-ape <= 0.8.55`, `GHSA-qx7h-4cg5-m4pm`). *Next fixture:* synthetic manifest fixture + `tests/test_repo_deps.py`.

---

## 3. Summary Matrix

| Chain / Family | Native PQ live on mainnet? | Detected by `pq-check` today | Next deterministic check + fixture |
|---|---|---|---|
| **Algorand** | **Yes** — Falcon-1024 `pqsig` (v42/v43) + AVM `falcon_verify` | App crypto opcodes, `falcon_verify`, native & rekeyed `pqsig` vs Ed25519 | LogicSig `falcon_verify` decoding + live `pqsig` tracker (`docs/algorand-pq-tracker-scope.md`) |
| **Ethereum (1)** | **No** — EIP-8538 (SLH-DSA) & EIP-8355 (ML-DSA) are draft | Full EVM CFG bytecode, linked routers/modules, AnyTrust BLS, EIP-7702, roles, nonce-0 warning, Sourcify tie; 19 Dec 2026 shared EVM engine: `HP-21` Safe ERC-1271 contract-owner inspection (synthetic fixture), `L-064` left-aligned `PUSH32` ERC-1271 matching, `HP-22` `replay.sh`, `HP-23` `./pq-check diff`, `HP-24` `./pq-check ci-gate`, `HP-25` unnamed storage-slot and immutable verifier discovery | `eth_call` NIST KATs on deployed PQ verifiers (`HP-04`); EIP-8538/8355 precompiles once assigned (`HP-13`); Safe live fixture (`HP-08`) |
| **Robinhood Chain (4663)** | **No** — inherits EVM precompile set | Same full EVM engine; 10/10 HEY BN254 page match; 561-contract Rook baseline; 19 Dec 2026: ERC-8547 anchors (`HP-20`) on `0xd730...` and `FlyLogRootsV2` (`0x9344...`); `HP-22` replay of `ZKEdgeOpenVerifier`; `HP-23` `./pq-check diff`; `HP-24` `./pq-check ci-gate`; `HP-25` on `ZKEdgeOpenVerifier` (`0x2828...f6a5`, zero false positives, zero duplicate links) | agent-registry EOA controller check (`HP-05`); continuous HEY board diffs |
| **Base (8453), BNB (56), Elysium (99901)** | **No** — inherit EVM precompile set | Same full EVM engine (including legacy `zos` proxies, Sourcify on all 3); 19 Dec 2026: Base Permit2 `L-064` left-aligned `PUSH32` ERC-1271 at offset `0x227b`; Base `HP-23` live diffs of USDC proxy `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` vs Permit2 `0x000000000022D473030F116dDEE9F6B43aC78BA3`, vs `FiatTokenV2_2` `0x2ce6311ddae708829bc0784c967b7d77d19fd779`, and Permit2 self-diff; `HP-24` `./pq-check ci-gate`; Base `HP-25` live records on `L2StandardBridge` `0x4200000000000000000000000000000000000010`, Uniswap Universal Router `0x3fC91A3afd70395Cd496C647d5a6CC9D4B2b7FAD`, `L2CrossDomainMessenger` `0x4200000000000000000000000000000000000007`, USDC `0x8335...2913`, and Permit2 `0x0000...8BA3` | Expand live suite beyond 1 contract/chain to top HEY builders per chain; same KAT & precompile upgrades |
| **Solana** | **No** — Ed25519 native; PQ vaults/SIMDs in research | Upgradeability, PDA vs Ed25519 on-curve authority exposure | Squads v3/v4 multisig member and threshold decoding for upgrade authorities (`HP-26`); BPF sig-verify instruction scan; Winternitz/PQ vault detection |
| **GitHub Repos (all chains)** | N/A (code & build artifacts) | Commit-pinned PQ vs classical source rules, Sourcify byte-identical tie; 19 Dec 2026: GitHub CI Action for PR post-quantum regression gates (`HP-24`, `action.yml`, `./pq-check ci-gate`) | `REPO-DEPS` advisory scan on manifests (`HP-07`) |

---

## 4. Feeding HEY Research Lab's Public Builder Pages

Every chain module writes through the same single-writer pipeline (`pqcheck/check.py`, `pqcheck/remediation.py`, `pqcheck/cbom.py`, `pqcheck/sign.py`):

1. **Structured builder evidence:** Each check produces a plain-English question, factual answer, verifiable on-chain or commit-pinned evidence, and a CycloneDX 1.6 CBOM.
2. **PQ-signed proof-of-build bundles:** Every report is signed with `ML-DSA-65` and `SLH-DSA-SHA2-128s` and cross-verified offline by both `pqcrypto` and `paulmillr/noble-post-quantum`. As of 19 December 2026, every `pq-check proof` bundle also includes executable, read-only `replay.sh` (`HP-22`) for `--offline` dual-PQ verification and `--rpc` / `--latest` read-only bytecode and anchor replay, guarded by `tests/test_replay.py` including Hypothesis `bash -n` shell-safety invariants.
3. **Continuous diff tracking without noise:** `tools/track.py` separates tool-upgrade diffs from genuine on-chain changes (`L-024`), so a builder page updates only when a contract, authority, delegate, or commit actually changes on chain. As of 19 December 2026 (~16:30 GMT), `./pq-check diff` (`HP-23`) compares two saved reports/bundles or two live on-chain EVM targets and emits evidence-only JSON (`pq-check/upgrade-diff/v1`) and Markdown, separating `on_chain_change` from `tool_or_schema_only` changes.
4. **Public guardrails enforced in CI:** `lint:no-verdict-words` blocks trust scores or "safe"/"unsafe" labels, `lint:no-personal-paths` keeps publishable trees clean, and `make verify` must pass before any snapshot is promoted. As of 19 December 2026 (~16:43 GMT), a reusable composite GitHub Action (`HP-24`, `action.yml`) and `./pq-check ci-gate` (`pq-check/ci-gate/v1`) emit evidence-only PR post-quantum regression records, with `$GITHUB_STEP_SUMMARY` Markdown and `$GITHUB_OUTPUT` metrics. As of 19 December 2026 (~16:56 GMT), `HP-25` (`pqcheck/bytecode/slot_targets.py`, `pqcheck/evm_linked_slots.py`) follows unnamed storage slots and immutable verifier addresses and emits factual `EVM-LINKED` provenance (`bytecode-immutable` / `eth_getStorageAt`, bytecode offset, slot, call op).
