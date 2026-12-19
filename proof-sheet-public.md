# pq-check: public proof sheet (draft)

Draft for review, 17 Dec 2026. Not published. Every figure below is copied from a named artifact in this repository, listed beside it.
All times are Europe/Dublin (UTC+0), which is the same as UTC on this date.
Updated 19 Dec 2026 with HP-20, HP-21, L-064, HP-22, HP-23, HP-24, and HP-25. Times on 19 Dec 2026 are Europe/Dublin (GMT / UTC+0). The 17 Dec 2026 sections below are preserved. Earlier 19 Dec 2026 records for HP-20, HP-21, L-064, HP-22, HP-23, and HP-24 are preserved.

pq-check is a post-quantum crypto inventory for smart contracts, programs and repositories. It reports facts about deployed code and keys, each with its evidence, and gives no score, grade or verdict. It is an independent project built for builders listed on HEY Research Lab; HEY Research Lab has not reviewed or endorsed it.

## 1. Verification gate: rounds on 17 Dec 2026

The gate (`make verify`, run through `./pq-check drive verify`) runs lint, offline unit tests, live read-only mainnet tests, a signed-bundle check and an unattended-run contract check, and stops at the first failure.

| Finished (Dublin) | Result | Lint rules | Lessons guarded | Unit tests | Live tests | Artifact |
|---|---|---|---|---|---|---|
| 13:19:30 | passed | 12 | 16 | 86 passed | 4 passed | logs/drive/verify-20261217T131907Z.log |
| 13:25:21 | failed (lint: a lesson guard pointed at a misnamed rule), fixed | - | - | - | - | logs/drive/verify-20261217T132521Z.log |
| 13:26:06 | passed | 13 | 17 | 86 passed | 4 passed | logs/drive/verify-20261217T132543Z.log |
| 14:29:13 | passed | 13 | 25 | 105 passed | 4 passed | logs/drive/verify-20261217T142847Z.log |
| 14:30:06 | passed | 13 | 25 | 105 passed | 4 passed | logs/drive/verify-20261217T142940Z.log |
| 15:52:08 | passed | 16 | 31 | 123 passed | 4 passed | logs/drive/verify-20261217T155111Z.log |
| 16:08:32 | passed | 16 | 31 | 123 passed | 4 passed | logs/drive/verify-20261217T160759Z.log, demo/make-verify-output.txt |
| about 19:00-19:07 (build pass) | passed | 17 | 31 | 126 passed | 4 passed | LEARNING-LOG.md (19:00 build pass), logs/runs/20261217T190517Z-364fe8.json, logs/runs/20261217T190741Z-f0af87.json |
| 21:19:56 | passed | 17 | 31 | 126 passed | 4 passed | logs/drive/verify-20261217T211922Z.log, demo/make-verify-output.txt |

Seven saved gate logs record a pass. The 19:00 build pass is recorded in the learning log and its two unattended-run manifests (exit 0), not in a saved gate log.

### Current counts (latest gate, 17 Dec 2026 21:19:56 Dublin)
- Unit tests (offline): 126 passed, 4 deselected (the live tests).
- Live tests (read-only mainnet reference targets): 4 passed.
- Lint rules: 17. Lessons in LESSONS.md: 31 (L-001 to L-031), each guarded by a named test or lint rule; lint fails if a guard is missing.
- Signed verification bundle (reports/selftest-zkedge): SHA-256 and SHA3-256 match; ML-DSA-65 and SLH-DSA-SHA2-128s signatures verified by pqcrypto and again by noble-post-quantum; attestation hash matches; cbom.json matches the signed report; ok = true (demo/make-verify-output.txt, 21:19).
- Unattended-run contract: manifest 20261217T211956Z-0f42f9 shows exit 0, no writes outside the project, decoy secret not leaked.

## 1b. Verification gate: rounds on 19 Dec 2026

All times in this section are Europe/Dublin (GMT / UTC+0). The 17 Dec 2026 gate table in section 1 is preserved.

Two consecutive clean passes were recorded: 14:48–14:49 GMT, and again about 16:00 GMT after HP-22.

| Check | 19 Dec 2026 result (both passes) |
|---|---|
| make models | 25 passed |
| ./pq-check drive verify | 343+ passed, 20 lint rules, 64+ guarded lessons (passed twice) |
| make bench-check | p95 0.356–0.43 ms (passed twice) |
| make proof-check | passed twice |
| make garden-check | passed twice |

### Current counts (19 Dec 2026 gates)
- make models: 25 passed.
- ./pq-check drive verify: 343+ passed, 20 lint rules, 64+ guarded lessons.
- make bench-check: p95 0.356–0.43 ms.
- make proof-check: passed.
- make garden-check: passed.

### Verification gate after HP-23 (19 Dec 2026 ~16:30 GMT)
Two consecutive clean passes were recorded about 16:30 GMT after HP-23. The earlier 19 Dec 2026 gate table above is preserved.

| Check | 19 Dec 2026 ~16:30 GMT result (both passes) |
|---|---|
| make models | 25 passed |
| ./pq-check drive verify | 351 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 80s each) |
| make bench-check | p50 0.223–0.234 ms, p95 0.36 ms (ceiling 250.0 ms, passed twice) |
| make proof-check | passed twice |
| make garden-check | passed twice |

### Current counts (19 Dec 2026 ~16:30 GMT gates after HP-23)
- make models: 25 passed.
- ./pq-check drive verify: 351 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 80s each).
- make bench-check: p50 0.223–0.234 ms, p95 0.36 ms (ceiling 250.0 ms, passed twice).
- make proof-check: passed twice.
- make garden-check: passed twice.

### Verification gate after HP-24 (19 Dec 2026 ~16:43 GMT)
Two consecutive clean passes were recorded about 16:43 GMT after HP-24. The earlier 19 Dec 2026 gate tables above are preserved.

| Check | 19 Dec 2026 ~16:43 GMT result (both passes) |
|---|---|
| make models | 25 passed |
| ./pq-check drive verify | 361 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 79–80s each) |
| make bench-check | p50 0.221–0.225 ms, p95 0.348–0.361 ms (ceiling 250.0 ms, passed twice) |
| make proof-check | passed twice |
| make garden-check | passed twice |

### Current counts (19 Dec 2026 ~16:43 GMT gates after HP-24)
- make models: 25 passed.
- ./pq-check drive verify: 361 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 79–80s each).
- make bench-check: p50 0.221–0.225 ms, p95 0.348–0.361 ms (ceiling 250.0 ms, passed twice).
- make proof-check: passed twice.
- make garden-check: passed twice.

### Verification gate after HP-25 (19 Dec 2026 ~16:56 GMT)
Two consecutive clean passes were recorded about 16:56 GMT after HP-25. The earlier 19 Dec 2026 gate tables above are preserved.

| Check | 19 Dec 2026 ~16:56 GMT result (both passes) |
|---|---|
| make models | 25 passed |
| ./pq-check drive verify | 367 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 81s each) |
| make bench-check | p50 0.224–0.226 ms, p95 0.36–0.381 ms (ceiling 250.0 ms, passed twice) |
| make proof-check | passed twice |
| make garden-check | passed twice |

### Current counts (19 Dec 2026 ~16:56 GMT gates after HP-25)
- make models: 25 passed.
- ./pq-check drive verify: 367 passed, 6 live passed, 20 lint rules, 64 guarded lessons (passed twice, 81s each).
- make bench-check: p50 0.224–0.226 ms, p95 0.36–0.381 ms (ceiling 250.0 ms, passed twice).
- make proof-check: passed twice.
- make garden-check: passed twice.

## 2. Targets checked

### Fixed live suite (demo/suite-results.md, demo/suite-results.json)
- Run 17 Dec 2026 16:07:54 Dublin: 31 targets, each scanned twice.
- Stability: 31 of 31 targets gave identical answers on both reads. Errors 0, problems 0.
- HEY BN254 cross-check: 10 of 10 targets from HEY's BN254 page match that page.
- Composition: HEY board top 10 (10), HEY BN254 page (10), HEY's own contracts (2), cross-chain (7), repositories (2).
- By source: Robinhood Chain 22, Solana 2, GitHub repositories 2, Ethereum 1, Base 1, BNB Smart Chain 1, Elysium 1, Algorand 1.
- Ecosystems covered: EVM chains (Robinhood Chain, Base, Ethereum, BNB Smart Chain, Elysium), Solana, Algorand, and GitHub repositories.
- Board ranking used: HEY "Building now" surface, ordered by meaningful ships in the last 30 days, projects with a token, Robinhood Chain (fetched 17 Dec 2026 15:50 Dublin).
- Tracking diff at 16:07 Dublin (demo/tracking/LATEST.md): 27 targets changed only in the tool's answers (new checks in this build), 4 unchanged; no on-chain changes; HEY board ranking new 0, dropped 0, moved 0.

### 19 Dec 2026 live and fixture records
The 17 Dec 2026 suite record above is unchanged. The 19 Dec 2026 build added these records:

- HP-20 (pqcheck/agent_pq_anchor.py): detects on-chain ERC-8547 PQ anchor contracts and emits evidence-only findings. Live-verified on Robinhood Chain against an ERC-8547 daily anchor (0xd730...) and FlyLogRootsV2 (0x9344...).
- HP-21 (pqcheck/safe_erc1271.py): inspects Safe multisig contract owners implementing isValidSignature(bytes32,bytes) (0x1626ba7e) and reports whether an owner falls back to classical ecrecover. Verified with a synthetic Safe ERC-1271 contract owner calling ecrecover, reported factually as classical_ecrecover (1 ERC-1271 contract signer(s) (1 ecrecover)).
- L-064 (pqcheck/bytecode/patterns.py): live Base trial on Uniswap Permit2 (0x000000000022D473030F116dDEE9F6B43aC78BA3) uncovered a miss where ERC-1271 (0x1626ba7e) is encoded as a left-aligned 32-byte PUSH32 constant (bytes4 << 224) at bytecode offset 0x227b. selectors_present() now matches exact left-aligned 32-byte PUSH32 ERC-1271 constants (0x1626ba7e followed by 28 zero bytes). Positive and 5 negative regression tests were added in tests/test_bytecode.py, and Lesson L-064 was recorded in LESSONS.md. Live Base Permit2 reports EVM-SIG-ENTRYPOINTS: EIP-712, ERC-1271 (offset 0x227b) and EVM-HEGOTA-PQ: ecRecover paired with ERC-1271 (0x1626ba7e) fallback.
- HP-22 (pqcheck/replay.py): every pq-check proof bundle includes an executable, read-only replay.sh script for one-click offline dual-PQ signature verification (--offline) and read-only EVM/Solana/Algorand RPC bytecode and anchor replay (--rpc / --latest). Live-verified against Robinhood Chain ZKEdgeOpenVerifier (0x28285647f1f14632d3dcfa1d6248690b7ec2f6a5): offline dual-PQ verification passed and --rpc --latest matched the 18,367-byte code_sha256 (with an explicit hint when a non-archive RPC prunes historical blocks). Guarded by tests/test_replay.py including Hypothesis bash -n shell-safety invariants.
- HP-23 (./pq-check diff, pqcheck/upgrade_diff.py, pqcheck/upgrade_diff_cli.py, docs/features/diff.md, tests/test_diff.py), verified 19 Dec 2026 ~16:30 GMT: compares two saved pq-check reports/bundles or two live on-chain EVM targets (such as a proxy vs a candidate implementation) via ./pq-check diff --before <a_or_addr> --after <b_or_addr> [--chain <chain>] [--out <dir>] [--format json|md] [--dry-run]. Emits evidence-only JSON (pq-check/upgrade-diff/v1) and Markdown grouping deltas into cryptographic_primitives, signature_entrypoints, upgrade_and_proxy, role_controllers, key_exposure, and other, while separating on_chain_change from tool_or_schema_only changes. Supports --dry-run (writes zero files) and lists all commands/flags in --help. Live-verified on Base mainnet: Base USDC proxy (0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913) vs Base Uniswap Permit2 (0x000000000022D473030F116dDEE9F6B43aC78BA3): on_chain_change, proxy_implementation 0x2ce6311ddae708829bc0784c967b7d77d19fd779 -> null, Added 0 / Removed 5 / Changed 9 / Unchanged 6. Base USDC proxy (0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913) vs its current FiatTokenV2_2 implementation (0x2ce6311ddae708829bc0784c967b7d77d19fd779) (--dry-run): on_chain_change, Added 0 / Removed 3 / Changed 7 / Unchanged 10, written: false. Live self-diff of Base Permit2 vs Base Permit2 (--dry-run): unchanged, Added 0 / Removed 0 / Changed 0 / Unchanged 15. Guarded by 10 unit, Hypothesis property, and CLI tests in tests/test_diff.py (including regression guards for zos_implementation/eip1967_implementation extraction and negative bytecode-scan envelope suppression on unchanged answers) and lint:no-verdict-words.
- HP-24 (action.yml, ./pq-check ci-gate, pqcheck/ci_gate.py, pqcheck/ci_gate_cli.py, docs/examples/pq-check-pr-gate.yml, docs/features/ci-gate.md, tests/test_ci_action.py), verified 19 Dec 2026 ~16:43 GMT: reusable composite GitHub Action at repo root (action.yml, passing all inputs via env: with zero raw ${{ inputs.* }} shell interpolation) plus CLI command ./pq-check ci-gate (pq-check/ci-gate/v1). Supports git-diff (isolated git archive export of --base-ref), baseline-diff, report-diff, and snapshot modes; strips commit-SHA-only drift in repo diffs; emits evidence-only GitHub Step Summary Markdown ($GITHUB_STEP_SUMMARY) and $GITHUB_OUTPUT metrics (has-changes, added-count, changed-count, removed-count, added-classical-count, removed-pq-count, policy-triggered, summary-path, json-path). Supports explicit factual --fail-on policies (none default, new-classical, removed-pq, dep-advisory, kat-regression, any-on-chain-change, any-regression) with deterministic exit codes (0 clean/informational, 2 factual policy triggered, 1 usage/runtime error) and --dry-run (writes zero files and leaves $GITHUB_STEP_SUMMARY / $GITHUB_OUTPUT untouched). End-to-end verified on a temp git repo PR commit adding contracts/Signer.sol calling ecrecover(h, v, r, s) with --fail-on new-classical: exit 2, has-changes=true, added-count=1, changed-count=1, added-classical-count=1, policy-triggered=true, emitting evidence-only Markdown summary; also verified ./pq-check ci-gate --path . --dry-run --format md on pq-check itself (mode: snapshot, exit 0, zero writes). Guarded by 10 unit, Hypothesis property, YAML schema, and subprocess e2e tests in tests/test_ci_action.py and lint:no-verdict-words.
- HP-25 (pqcheck/bytecode/slot_targets.py, pqcheck/evm_linked_slots.py, tests/test_slot_targets.py), verified 19 Dec 2026 ~16:56 GMT: CFG-backed symbolic bytecode analyzer (pqcheck/bytecode/slot_targets.py, 233 lines) discovers immutable/hardcoded PUSH12..PUSH20 and Solidity PUSH32 (0x7F) zero-padded address constants plus unnamed SLOAD (with optional SHR/DIV packed shift and AND 0xff..ff mask) storage slots that flow into STATICCALL, CALL, or DELEGATECALL targets, excluding precompiles (<= 0x100), zero address, 0xff..ff masks, non-call constants, and unreachable code. Bounded resolver (pqcheck/evm_linked_slots.py, 110 lines, max_slots_per_contract=8, limit=8) reads eth_getStorageAt against proxy storage when scanning implementations, verifies deployed bytecode via eth_getCode, prevents self-reference and mutual-cycle loops, and emits factual provenance on EVM-LINKED (bytecode-immutable / eth_getStorageAt, bytecode offset, slot, call op). Live-verified on Base and Robinhood Chain: Base L2StandardBridge (0x4200000000000000000000000000000000000010) discovered sload-slot 0x000...0003 at offset 0x16dc reading proxy storage -> L2CrossDomainMessenger (0x4200000000000000000000000000000000000007), matching eth_getStorageAt ground truth (2055-byte deployed bytecode). Base Uniswap Universal Router (0x3fC91A3afd70395Cd496C647d5a6CC9D4B2b7FAD) live inspection caught solc PUSH32 (0x7F) encoding for address immutable; after widening 0x6B..0x73 to 0x6B..0x7F, discovered all 5 real immutable targets: Base WETH9 (0x4200...0006, STATICCALL), Uniswap Permit2 (0x0000...8ba3, CALL, surfacing EVM-ECRECOVER: yes), Seaport 1.5 (0x0000...14dc), 0x9e18...fe85, and Seaport 1.4 (0x0000...0dd6). Base L2CrossDomainMessenger (0x4200000000000000000000000000000000000007) discovered L2ToL1MessagePasser (0x4200...0016) via immutable-push20 at offset 0x1419. Base USDC (0x8335...2913), Base Permit2 (0x0000...8BA3), and Robinhood Chain ZKEdgeOpenVerifier (0x2828...f6a5): zero false positives, zero duplicate links. Guarded by 6 unit and Hypothesis fuzzing tests in tests/test_slot_targets.py (including PUSH32 immutable regression guard, packed SLOAD, cycle/cap safety, and 150-example bytecode fuzzing) and lint:no-verdict-words.

### Outside baseline: Ethereum Foundation pq-chain-analysis cards
Each sample is 16 confirmed EF cards. A card counts when pq-check finds the primitive the EF pattern implies. All three samples are labelled development samples (used_for_development: true) because misses found on them were fixed on them (lesson L-027).

| Sample | First-run score | Latest run | Artifact |
|---|---|---|---|
| seed 17 | 12/16 | 16/16 | demo/ef-baseline.md |
| seed 18 | 15/16 | 16/16 | demo/ef-holdout.md |
| seed 19 (stored as demo/ef-unseen-seed19.md) | 15/16 | 16/16 | demo/ef-unseen-seed19.md |

How seed 19 was scored: a fresh random.seed(19) sample of confirmed cards per pattern, excluding every card in the seed 17 and seed 18 samples, drawn and run once on 17 Dec 2026 before any code change. Its first run scored 15/16; the one miss (card contract-2299fe4d-wallet-owner-keys, P-256 signers stored in deployment signer records) became lesson L-026, and the latest run scores 16/16. Because the fix was made on this sample, 16/16 is a development score, not a held-out result. No held-out EF sample has been scored yet.

## 3. Bankhaus ConfidentialToken: on-chain evidence

Read-only hand check, 17 Dec 2026 14:31-14:55 Dublin, re-read at 15:56 Dublin. Sources: Robinhood Chain RPC (chain 4663), Sourcify, HEY's BN254 page. Facts only, no verdict. Artifacts: demo/bankhaus/BANKHAUS-CHECK.md, logs/recheck-bankhaus-7702.json.

| Fact | Evidence |
|---|---|
| Verifier 0x7f6b4b2e26467210cf14c27b01b057d2695d31ee is SigmaBulletsVerifier and is one of Bankhaus's 5 contracts on HEY's BN254 page | HEY BN254 page data; Sourcify name; verified source calls 0x06 and 0x07 (AltBn128) and 0x05 (modexp) |
| Three ConfidentialTokens: 0x2025c6ee9f15b46ae8ed4b76bbd688e41948ca15, 0x2ac72c1dbe9aa3d03d4af67996dc8a709f36d59f, 0xacb78864ae2f54358e817ba7fdc1b6dfc3caf345 | all three store authority 0x56f82b293cd055536cea387fc14cdee384a898f9 in slot 1 and verifier 0x7f6b4b2e26467210cf14c27b01b057d2695d31ee in slot 3; authority() and verifier() return the same addresses |
| Re-read block | 140,428,320 (17 Dec 2026 15:56 Dublin): slots unchanged |
| Authority 0x56f8...98f9 | an EOA (no code), nonce 82 at the re-read, so it has signed 82 transactions |
| Authority key on chain | deployment txs 0xdd48e56e0c51dcd1d459ee3858e4bc3b2422a971fca2ab6100da54c118ef9596 (nonce 31, created SigmaBulletsVerifier) and 0xd90a5546a15aeb6b22a0bc2f648c8cd64f9bcd499a9464663f0cb44e2763d8cc (nonce 32, created 0x2025...ca15), both 13 Oct 2026 22:23 Dublin, are type-2 transactions carrying signature (r, s); a sender's public key is recoverable from its transaction signature |
| setVerifier (selector 0x5437988d) | in the verified source, `function setVerifier(...) external onlyAuthority`; in deployed bytecode the only gate before the slot-3 write is "caller == slot 1", otherwise it reverts Unauthorized() |
| Admin history | all logs of the three tokens from block 0 to 140,378,372 read with no errors; no VerifierUpdated, AuthorityTransferStarted, AuthorityTransferAccepted or PauseToggled event, so the verifier and authority set at deployment are the ones in storage |

Nuance: the verifier is not fixed in place. It sits in storage slot 3 and can be replaced through setVerifier, but only by the slot-1 authority, a single EOA whose public key is recoverable from its past transactions. An earlier suite line (13:20) described the Bankhaus verifier as frozen; that came from pq-check not yet reading the verifier link or the authority role (lessons L-021, L-023), and the reports now read both.

## 4. Algorand Falcon-1024 (pqsig) accounts on mainnet

Artifacts: tests/test_algorand_pqsig.py (8 tests), tests/fixtures/algorand/, lesson L-029, HARD-PROBLEMS.md HP-12.

- Consensus: the mainnet algod /v2/status last-version is specs hash 73c43b4a..., which go-algorand names ConsensusV43; v43 keeps v42's EnablePQSchemeFalcon1024 = true (tests/fixtures/algorand/mainnet-status.json, last-round 67,971,010).
- Test transaction: U6NDFMOVRJSJB4S7ZUAQAK4FYJ36PGVBTJ5NW4JE2DGNEA34Q7IA, confirmed at round 64,318,882 (22 Aug 2026 17:53:17 UTC). It is a 0 ALGO payment from PPF57PQN...NN7Y to itself, signed with signature.pqsig (scheme f1, salt 3), with note "Biatec Wallet supports native Falcon 1024 accounts" (tests/fixtures/algorand/pqsig-tx.json).
- Native pqsig account found: PPF57PQNUKYUGNH7SENJFOJFFD7T2QFFCWDKAZ2TCPCURLS6QU7NRFNN7Y, reported as "Falcon-1024 pqsig account".
- Account rekeyed to a pqsig found: Y5I6E7S3I4SIQEX4W7ZY3UMJZVWVCL32UR5P2WO4EIERLXK5E5DJS4R6VY, auth-addr 7BIB4BO4JTBYFHNOK2YRQUNXI5TMBXFEHBP4BBWS5NMZH3MO7DBBBLCZGA, reported as "rekeyed to a Falcon-1024 pqsig".
- Before this fix, every Algorand role was labelled "Ed25519 account" with pubkey_revealed true, which marked these pqsig roles as exposed Ed25519 keys.

How pq-check tells them apart from exposed Ed25519 keys:
1. It takes the authorizing account (auth-addr if the account is rekeyed, otherwise the account itself).
2. It checks whether that address is an Ed25519 curve point. An Ed25519 account's address is a curve point.
3. If it is off the curve, it reads the account's sent transactions from the indexer and looks for a pqsig whose salted address, SHA512/256("PQA" || scheme || salt || pk), equals the authority. A match marks the role Falcon-1024 pqsig.
4. pqsig roles and roles rekeyed to a pqsig are not marked as exposed and get no rekey fix. An off-curve authority whose scheme was not confirmed is reported as such, not as Ed25519. A failed account read is reported as not read (ALGO-ROLE-UNREAD) instead of "not rekeyed".
5. An Ed25519 account is still reported as Ed25519 (guard test_hp12_ed25519_account_is_still_reported_as_ed25519).

## 5. Deprecation dates and NIST IR 8547

- Primary sources: NIST IR 8547 (https://csrc.nist.gov/pubs/ir/8547/final) gives deprecate 2030, disallow 2035 for the classical algorithms it covers. NIST's 3 Dec 2026 statement (https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) says it will soon release a revised, more aggressive deprecation timeline; no new dates were published when NIST's page was re-read on 17 Dec 2026 at 19:00 Dublin (HARD-PROBLEMS.md HP-14, LEARNING-LOG.md).
- Rule: lint deprecation-dates-cite-ir8547 (tools/lint.py, built 17 Dec 2026) reads every string expression in pqcheck/ (literals, f-strings, "+" chains) and fails when one contains 2030 or 2035 without both the NIST IR 8547 citation and a note that a faster revised schedule is pending (NIST statement, 3 Dec 2026). A bare integer 2030 or 2035 also fails. The failure message names the fix.
- Tests: tests/test_deprecation_dates.py has three tests: unpaired dates are flagged (fixture tests/fixtures/deprecation-unpaired.py.txt, 4 offending lines), paired dates pass (fixture tests/fixtures/deprecation-paired.py.txt), and the pqcheck/ tree has no unpaired deprecation year. The positive test was shown failing with the rule disabled and passing with it on. No existing pqcheck/ text contained a 2030/2035 date.
- Related evidence, Google Quantum AI et al. arXiv 2612.13694 (8 Dec 2026): lesson L-028 (HP-11). A role key with nonce 0 now carries the note that nonce 0 is not protection, because its first transaction reveals the public key, and that recovery within block time is described in arXiv 2612.13694. Example: reports-suite/USDC_on_Base__proxy___permit_/report.md (proxy admin, nonce 0). Guard: tests/test_links.py::test_hp11_nonce0_role_key_says_first_transaction_exposes_it.

## 6. Reproduce these results

```bash
make setup
./pq-check drive verify        # lint, unit, live, signed bundle, unattended-run contract
./pq-check drive suite         # 31-target live suite, two reads per target
./pq-check drive ef-baseline   # EF pq-chain-analysis sample
./pq-check verify reports/selftest-zkedge
```

On 19 Dec 2026, a signed proof bundle also contains replay.sh (HP-22). From the bundle directory:

```bash
./replay.sh --offline          # dual-PQ signature verification
./replay.sh --rpc --latest     # read-only RPC bytecode and anchor replay
```

On 19 Dec 2026 (~16:30 GMT), contract upgrade-diff mode (HP-23) is:

```bash
./pq-check diff --before <a_or_addr> --after <b_or_addr> [--chain <chain>] [--out <dir>] [--format json|md] [--dry-run]
```

--dry-run writes zero files. --help lists all commands and flags.

On 19 Dec 2026 (~16:43 GMT), GitHub CI Action PR post-quantum regression gates (HP-24) are:

```bash
./pq-check ci-gate --path . --dry-run --format md
```

--dry-run writes zero files and leaves $GITHUB_STEP_SUMMARY / $GITHUB_OUTPUT untouched. The reusable composite Action is action.yml at repo root; an example workflow is docs/examples/pq-check-pr-gate.yml.

On 19 Dec 2026 (~16:56 GMT), HP-25 (pqcheck/bytecode/slot_targets.py, pqcheck/evm_linked_slots.py) records unnamed storage-slot and immutable verifier discovery, with factual EVM-LINKED provenance (bytecode-immutable / eth_getStorageAt, bytecode offset, slot, call op).

Live chain reads depend on public RPC and indexer state at the time of the run; block numbers and rounds above are the ones recorded in the artifacts.

## Limits stated in the artifacts
- EF samples are development samples; no held-out EF score is recorded.
- PQ verifier correctness (running NIST test vectors against a deployed PQ verifier) is planned, not built (HP-04).
- Algorand rekey targets are matched by salted pqsig address; decoding the target's LogicSig to confirm falcon_verify is on the roadmap.
- The third EF sample's file name still contains "unseen" although the file itself labels it a development sample.
- Queued on 19 Dec 2026 (evidence-only, docs/multichain-pq-roadmap.md): HP-26 Solana Squads v3/v4 multisig member and threshold decoding for upgrade authorities.
