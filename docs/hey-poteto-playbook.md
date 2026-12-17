# Turning Agent Mistakes into Deterministic Checks: The Poteto Method at HEY Research Lab

When autonomous coding agents ship changes faster than humans can read line-by-line diffs, prose guidelines stop working. A rule written in a README or a prompt is a suggestion; an automated check that fails a build is a constraint.

In building `pq-check` — an automated post-quantum readiness and proof-of-build checker for builders listed on HEY Research Lab — we adopted the engineering method taught by Lauren Tan (`@poteto`) in her 25 August 2026 workshop and "slop into gold" talk. Her central premise is straightforward: treat verification as the product, turn every observed failure into a deterministic check, and hand reviewers proof artifacts rather than raw code. (In her talk, she reported keeping reverted PRs steady at around 0.5% as agent-authored PR volume climbed; our focus here is applying the engineering method itself and verifying it on our own codebase.)

Below is how each principle maps to concrete code, lints, tests, and artifacts in `pq-check`.

---

## 1. Every Mistake Becomes a Deterministic Check, Never a Prose Note

Whenever a bug, false positive, false negative, or reporting error is caught, we record it in `LESSONS.md` as a dated `L-NNN` entry with a machine-readable `guard:` field pointing to a pytest test or a lint rule in `tools/lint.py`. Two checks enforce this automatically:

- `tools/lint.py` verifies that every lesson in `LESSONS.md` points to an existing test or lint rule and fails the build if a guard is missing.
- `tests/test_docs.py::test_every_lesson_names_a_test_or_lint_guard` rejects prose-only guards.

As of 17 December 2026, `LESSONS.md` tracks **31 lessons (`L-001` through `L-031`)**, every one backed by a running guard:

- **Control-flow false negatives (`L-001`, `L-002`):** Our first EVM bytecode scanner tracked constants only within a single basic block, missing the BN254 pairing call (`0x08`) on HEY's `ZKEdgeOpenVerifier` example (`0x2828…f6a5`, Robinhood Chain) and `ecrecover` on ENS. Moving to CFG abstract interpretation and grouping entry stacks by return-address signature lifted reachable blocks on `ZKEdgeOpenVerifier` from 123/910 to 907/910. Guarded by `tests/test_bytecode.py::test_L001_address_pushed_before_internal_call_zkedge` and `test_L001_ens_ecrecover_through_helper`.
- **Source-scan false positives (`L-003`, `L-004`):** Matching `crypto_sign` flagged SUPERCOP / NIST PQC C reference code in `ETHFALCON` as 59 libsodium hits, and generic keyword matching counted docstrings mentioning ML-KEM as usage. Both became regression tests in `tests/test_source_rules.py`; prose mentions are now separated and tagged `[Inferred]`.
- **Legacy proxy slots (`L-008`, `L-009`):** A manual spot-check of USDC on Base showed "no permit selector found" because USDC stores its implementation in the legacy `org.zeppelinos.proxy.implementation` slot rather than EIP-1967. Guarded by `tests/test_live.py::test_L008_usdc_base_legacy_proxy_permit`.
- **Honest benchmark labelling (`L-027`):** After a missed card (`L-021`) was fixed against the seed-18 Ethereum Foundation `pq-chain-analysis` sample, that sample was mistakenly reported as "unseen 16/16". Instead of adding a reminder to be careful, we added `lint:ef-samples-labelled`: every EF sample JSON and markdown report must carry `used_for_development` (boolean) and `first_run_score`, and the lint fails if any file calls a development sample "held-out" or "unseen".
- **Algorand post-quantum false alarm (`L-029`):** `pqcheck/algorand.py` initially labelled every Algorand role as an exposed Ed25519 key even though mainnet runs consensus v43 (retaining v42's `EnablePQSchemeFalcon1024`). Guarded by 8 offline mainnet-fixture tests in `tests/test_algorand_pqsig.py`.
- **Outdated deprecation dates (`HP-14`):** `lint:deprecation-dates-cite-ir8547` and 3 tests in `tests/test_deprecation_dates.py` inspect every string expression and integer literal in `pqcheck/`. Any mention of `2030` or `2035` fails unless the same string cites [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) and notes that NIST's 3 December 2026 statement announced a faster revised deprecation schedule that is still pending.

**Rule of thumb:** A check you have never seen fail proves nothing. Every new lint or regression test is run against a failing fixture first (for example `tests/fixtures/deprecation-unpaired.py.txt`) before the passing fixture is accepted.

---

## 2. Error Messages Name the Supported Fix

A lint failure that only says "invalid" forces an agent (or human) to guess, search, and often invent a workaround. Following Lauren Tan's workshop rule, `L-031` introduced `lint:failure-names-alternative` in `tools/lint.py`: every lint failure message and CI exit path must state what to do instead.

Examples enforced in `tools/lint.py`:
- `docs/FEATURE-MAP.md is stale. Run: python tools/feature_map.py`
- `no-verdict-words`: names the offending word and instructs replacing it with the factual check answer and its evidence.
- `no-ephemeral-output-dirs`: tells the caller to write durable output to `demo/`, `reports/`, or `state/` rather than `out/`, `build/`, or `dist/`.
- `deprecation-dates-cite-ir8547`: includes the NIST IR 8547 URL and example pending-revision wording right inside the error message.

---

## 3. One Writer per Value

When four modules assemble the same JSON shape with inline dict literals, field names drift and invariants break silently. `L-030` added `lint:one-writer-per-value` in `tools/lint.py`:

- Check objects (`status`, `evidence`, `question`, `answer`) are constructed only through `pqcheck/check.py` (`make_check`), never as raw dicts in `findings.py`, `algorand.py`, `solana.py`, or `repo.py`.
- Remediation items are built only in `pqcheck/remediation.py`.
- The same single-chokepoint rule applies to infrastructure: `lint:one-http-api` restricts `urllib` to `pqcheck/net.py`, `lint:one-rpc-api` centralizes JSON-RPC calls, and `lint:one-bytecode-api` centralizes EVM bytecode analysis.

---

## 4. Feature Maps and Feature-Scoped Layout

In Lauren Tan's workshop, an agent could drive an application but had no map of what each feature did or how to verify it. `pq-check` maintains two synchronized maps:

- `docs/FEATURE-MAP.md`: generated by `tools/feature_map.py`, listing every check ID emitted by the codebase, the builder question it answers, and its evidence source. `lint:feature-map-in-sync` fails if the code adds or drops a check ID without updating the map.
- `docs/features/<command>.md`: `lint:feature-file-per-command` enforces that every CLI subcommand in `pqcheck/cli.py` has a feature file with `Preconditions`, `Run`, and `Observable proof` sections.

On the code-layout side, `demo/PROOF-SHEET.md` tracks the next structural step: splitting monolithic `pqcheck/bytecode.py` and `pqcheck/evm.py` into one-feature-per-folder modules under `pqcheck/checks/<family>/` so agents editing one check family cannot accidentally alter another.

---

## 5. Verify by Running the Real Thing — Ship Proof Sheets, Not Code

Reviewers should not have to read 2,000 lines of Python to decide whether a build works. Every verification pass runs `make verify` — the real CLI, real tests, and real mainnet targets — and writes a compact proof sheet (`demo/PROOF-SHEET.md`) where every line points to its disk artifact.

What `make verify` executes (verified 17 December 2026, 19:07 Dublin / UTC+0):
1. **`make lint`:** 17 lint rules across the repo, including `no-verdict-words`, `no-personal-paths`, `one-writer-per-value`, `failure-names-alternative`, `ef-samples-labelled`, and `deprecation-dates-cite-ir8547`, plus verification of all 31 lessons.
2. **`make unit`:** 126 offline unit, fixture, state-model (`tests/test_models.py`), and Hypothesis property tests (`tests/test_properties.py`).
3. **`make live`:** 4 live mainnet integration tests against deployed contracts.
4. **`make bundle-check`:** scans `ZKEdgeOpenVerifier` on Robinhood Chain, produces a CycloneDX 1.6 CBOM and a PQ-signed proof-of-build bundle (`ML-DSA-65` + `SLH-DSA-SHA2-128s`), and verifies signatures using two independent implementations: `pqcrypto` (Python/liboqs) and a lockfile-pinned `paulmillr/noble-post-quantum` verifier (Node).
5. **`make agent-check`:** runs `tools/agent_contract.py` over an unattended `tools/learn.py --dry-run` pass and asserts exit code 0, zero writes outside the project directory, and zero decoy-secret leaks.

Outside baselines are tracked with the same discipline across three 16-card Ethereum Foundation `pq-chain-analysis` samples:
- Seed 17 (`demo/ef-baseline.md`): `used_for_development: true`, first-run 12/16, latest 16/16.
- Seed 18 (`demo/ef-holdout.md`): `used_for_development: true`, first-run 15/16, latest 16/16.
- Seed 19 (`demo/ef-unseen-seed19.md`): `used_for_development: true`, first-run 15/16, latest 16/16.

And the 31-target live suite (`demo/suite-results.md`) scans every target twice per run to confirm stability (31/31 stable, 10/10 matching HEY's BN254 page, 0 errors as of 17 December 2026, 16:07 Dublin).

---

## 6. Earn Trust Before Automating

Automation sits at the top of the pyramid, not the bottom. `pq-check` follows a strict trust ladder:

1. **Deterministic constraints first:** lints, single-writer APIs, schema checks, and `no-verdict-words` so HEY Research Lab's public output rules (facts and evidence only; never trust scores, yes/no verdicts, or wallet profiling) are enforced in code.
2. **Runtime verification second:** `./pq-check drive doctor`, state-machine conformance tests (`tests/test_models.py` synced to `docs/models-sync.json`), and seeded fuzzing (`tools/fuzz.py`, replaying saved failing seeds first).
3. **Controlled outer loop last:** `tools/outer_loop.py` exercises live HEY projects and writes suspect findings as local fix tasks under `state/fix-tasks/`, which can close only with a new lesson, a guarding test, and a green `make verify`. Today it runs manually under `tools/agent_contract.py` confinement before any scheduled unattended run is enabled.

---

## Summary Checklist for Builders

| Principle | Deterministic implementation in `pq-check` |
|---|---|
| Mistakes become checks | `LESSONS.md` (31 entries) + `tools/lint.py` + `tests/test_docs.py` |
| Errors name the fix | `lint:failure-names-alternative` (`L-031`) |
| One writer per value | `lint:one-writer-per-value` (`L-030`), `pqcheck/check.py`, `pqcheck/remediation.py` |
| Feature map in sync | `docs/FEATURE-MAP.md` + `lint:feature-map-in-sync` + `lint:feature-file-per-command` |
| Proof sheets over code review | `make verify` + `demo/PROOF-SHEET.md` + dual-verifier PQ signatures |
| Honest evaluation discipline | `lint:ef-samples-labelled` (`L-027`) with `used_for_development` and `first_run_score` |
| Product-line guardrails | `lint:no-verdict-words` + `lint:no-personal-paths` + `lint:deprecation-dates-cite-ir8547` |
