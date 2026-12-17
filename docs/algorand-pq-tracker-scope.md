# Algorand Mainnet Post-Quantum (`pqsig`) Account Tracker — Scope

## 1. Purpose and Public Framing

Algorand mainnet already supports native post-quantum accounts authorized by Falcon-1024 (`pqsig`, scheme `f1`). Builders and users can create native `pqsig` accounts or rekey existing Ed25519 accounts to a `pqsig` authority without changing their address.

This document scopes a live, incremental tracker for Algorand mainnet `pqsig` adoption that feeds factual data into HEY Research Lab's builder pages and `pq-check`. Following HEY Research Lab's product lines, the tracker reports **on-chain facts, counts, transaction references, and builder attribution only** — never trust scores, yes/no verdicts, or wallet profiling.

---

## 2. Verified Mainnet Baseline (17 December 2026)

All baseline facts below were verified directly against Algorand mainnet (`mainnet-api.algonode.cloud` and `mainnet-idx.algonode.cloud`) and archived as offline fixtures in `tests/fixtures/algorand/` (covered by 8 unit tests in `tests/test_algorand_pqsig.py`):

- **Consensus version live on mainnet:** `algod /v2/status` (captured at round `67,971,010`) reports `last-version` ending in `73c43b4a9699390884c51e2a9598d49e28373d10`, which `go-algorand` names `ConsensusV43`. Consensus v43 preserves v42's `EnablePQSchemeFalcon1024 = true` flag.
- **Native `pqsig` test case (round `64,318,882`):**
  - Transaction: `U6NDFMOVRJSJB4S7ZUAQAK4FYJ36PGVBTJ5NW4JE2DGNEA34Q7IA` (type `pay`, confirmed at round `64,318,882`, 22 August 2026 17:53 UTC / 18:53 Dublin (IST, UTC+1)).
  - Sender: `PPF57PQNUKYUGNH7SENJFOJFFD7T2QFFCWDKAZ2TCPCURLS6QU7NRFNN7Y`.
  - Signature: `pqsig`, scheme `f1` (Falcon-1024), salt `3`.
  - Transaction note: `"Biatec Wallet supports native Falcon 1024 accounts"`.
- **Early mainnet rekeying sample:** Across the first **3,000 `pqsig` transactions** inspected on mainnet, **48 accounts** had been rekeyed to a `pqsig` authority, including:
  - Classic Ed25519 account rekeyed to `pqsig`: `Y5I6E7S3I4SIQEX4W7ZY3UMJZVWVCL32UR5P2WO4EIERLXK5E5DJS4R6VY` rekeyed (`auth-addr`) to `7BIB4BO4JTBYFHNOK2YRQUNXI5TMBXFEHBP4BBWS5NMZH3MO7DBBBLCZGA`, confirmed by `pqsig` tx `STI6JDFUDANX3USSNYCJSOYGTMAELCTWWALCT3DZ6TH7LDCCEKKA` (round `64,713,613`, 4 September 2026 06:41 UTC / 07:41 Dublin (IST, UTC+1), scheme `f1`).
  - Native `pqsig` account rekeyed to another `pqsig` authority: `5DGTKVS34SWF55P5Q3SZSXFRGMHQIOR7BZNJC5V34GZNW227GE5GLUU2UQ` rekeyed to `7374XF6EQESVRYZ7WNHOWSHJ7OWJG43LTMNKSX7BQCY424BE6TIR3ZDUIU`.
  - Contrasted with classic Ed25519 control account `4HIR5U2J4FCIEAG6WMBJ4BS3VBTT6S7PLXXERVR2SQIOKZGZZZF2ZV27U4` (Tinyman creator).

---

## 3. Classification Logic (Already Built in `pqcheck/algorand.py`)

The tracker reuses the exact deterministic classification implemented in `pqcheck/algorand.py` (`HP-12`, `L-029`):

1. **Read current spending authority from `algod`:** Call `GET /v2/accounts/{addr}?exclude=all` and read `auth-addr`. If the read fails after retries, raise `AccountUnavailable` and record `ALGO-ROLE-UNREAD` — never treat an unread account as "not rekeyed".
2. **Test the authorizing address on the Ed25519 curve:** Set `authority = auth-addr or addr`, decode the 32-byte payload and checksum, and run `on_ed25519_curve(pk)` (matching `go-algorand` `crypto.IsEdwards25519Point`).
   - If **on curve**: classify as `Ed25519` (`pubkey_revealed: true`, because an Ed25519 address encodes the public key directly).
   - If **off curve**: no Ed25519 key can sign for it.
3. **Confirm `pqsig` via salted-address recomputation:** From the transaction's `signature.pqsig` object (`scheme`, `salt`, `public-key`), compute:
   ```
   SHA512/256("PQA" || scheme || uint8(salt) || pk)
   ```
   and check that its base32-encoded Algorand address equals `authority`.
   - If matched and `scheme == "f1"`: classify as `Falcon-1024 pqsig` (`pubkey_revealed: false`). Distinguish:
     - **Native `pqsig` account:** `auth-addr` is empty and `addr == authority`.
     - **Ed25519 account rekeyed to `pqsig`:** `auth-addr` is set, `addr` is on the Ed25519 curve, and `auth-addr` matches the `pqsig` salted address (note: `addr` still encodes its original Ed25519 public key, which no longer authorizes spending while the rekey stands).
     - **`pqsig` account rekeyed to `pqsig`:** both `addr` and `auth-addr` are off-curve and `auth-addr` matches the `pqsig` salted address.
   - If off-curve and no matching `pqsig` is confirmed (e.g., LogicSig account or indexer timeout): classify as `off-curve authority, scheme not confirmed` — never as Ed25519.

---

## 4. Data Sources and Rate-Limit Handling

| Source | Endpoints used | Role |
|---|---|---|
| Algorand Indexer (`mainnet-idx.algonode.cloud`) | `GET /v2/transactions?sig-type=pqsig&min-round=<cursor>&limit=1000&next=<token>` | Discover every new `pqsig` transaction and sender incrementally |
| Algorand Indexer | `GET /v2/transactions?address=<addr>&address-role=sender&limit=50` | Confirm `pqsig` scheme/salt for targeted builder accounts |
| Algorand `algod` (`mainnet-api.algonode.cloud`) | `GET /v2/status`, `GET /v2/accounts/{addr}?exclude=all`, `POST /v2/teal/disassemble` | Confirm consensus version, current `auth-addr` (including un-rekeys), and AVM `falcon_verify` opcodes |

**Observed quota constraint:** During live verification on 17 December 2026, the public AlgoNode `algod` endpoint returned intermittent HTTP 403 quota errors under rapid polling (see retry logic in `pqcheck/algorand.py`). The tracker must:
- Use exponential backoff with jitter and a bounded concurrency cap (1–2 in-flight requests to public endpoints).
- Batch account lookups only for newly seen senders or senders whose `rekey-to` field changed in the new round window.
- Support configurable secondary endpoints (e.g., a self-hosted archival/follower node or paid indexer) via environment config without changing tracker code.

---

## 5. Tracked Metrics

Every metric is derived deterministically from indexed transactions and `algod` account records:

1. **Account adoption counts (cumulative & daily delta):**
   - Native `pqsig` accounts seen sending at least one transaction.
   - Ed25519 accounts currently rekeyed to a confirmed `pqsig` authority (plus count of accounts that later rekeyed away).
   - `pqsig`-to-`pqsig` rekeyed accounts.
   - Unconfirmed off-curve authorities (separated explicitly so LogicSigs are not miscounted as `pqsig`).
2. **Transaction activity:**
   - Daily `pqsig` transaction count and breakdown by `tx-type` (`pay`, `axfer`, `appl`, `keyreg`, `acfg`).
   - Breakdown by `pqsig` scheme identifier (`f1` today; ready for future schemes).
3. **Builder and protocol migration signals:**
   - Application creator accounts (`ALGO-AUTHORITY-creator`) and ASA manager/reserve/freeze/clawback accounts that migrate to `pqsig`.
   - Applications whose disassembled TEAL uses AVM v12 `falcon_verify` (`ALGO-<PROGRAM>-FALCON`).
4. **Wallet and tooling adoption signals:**
   - Self-declared wallet/tool notes (such as Biatec Wallet's round `64,318,882` note) recorded as `[Inferred]` labels with exact tx links — never guessing wallet identity from transaction patterns.

---

## 6. Architecture, Cadence, and Failure Modes

### Incremental Pipeline
- **Cursor state:** Store `last_confirmed_round`, `last_next_token`, and known account state in durable JSON/SQLite under `state/algorand-pq-tracker/` (never under ephemeral `out/` or `build/` folders, per `L-007`).
- **Start round:** Initialize at round `64,000,000` (safely before the round `64,318,882` Biatec test transaction) or the consensus v42 activation round, then advance monotonically.
- **Idempotency:** Deduplicate by transaction ID (`tx.id`) so re-scanning an overlapping 100-round safety window never double-counts accounts or transactions.
- **Deterministic verification checks:**
  - Every indexed `pqsig` transaction must pass `salted_address` verification locally before incrementing counts.
  - A failed `algod` read keeps the account's previous confirmed state and increments an `unread_accounts` counter rather than flipping `rekeyed` to `false` (mirroring `L-016` and `ALGO-ROLE-UNREAD`).
  - Schema check and `no-verdict-words` lint run before publishing updated snapshots.

### Cadence
- **MVP:** Daily scheduled sweep (compatible with the existing CPX12 server budget noted in `ROADMAP.md`, EUR 9.99/month already owned, zero extra infra spend).
- **Phase 2:** Hourly incremental sweep once a dedicated or higher-quota indexer endpoint is configured.

### Failure Modes and Mitigations
| Failure mode | Impact | Mitigation |
|---|---|---|
| Public AlgoNode HTTP 403 / 429 quota limits | Incomplete round sweep or missing `auth-addr` | Retry with backoff, cap concurrency, preserve prior state on read failure, log `unread_accounts` |
| Indexer lag behind `algod` tip | Recent `pqsig` txs missed until caught up | Advance cursor only to `min(algod_last_round, indexer_current_round) - 20` |
| Account rekeys back from `pqsig` to Ed25519 | Stale "rekeyed to pqsig" count | Re-verify `auth-addr` on any `rekey-to` transaction involving a tracked account, plus weekly full refresh of tracked accounts |
| Off-curve LogicSig mistaken for `pqsig` | Inflated PQ adoption count | Require local `SHA512/256("PQA" || scheme || salt || pk)` match against a real `pqsig` signature; label others `off-curve authority, scheme not confirmed` |

---

## 7. Delivery Phases

### Phase 1 — MVP (Local & Public Static Snapshot)
- Incremental CLI job (`tools/algo_pq_tracker.py`) scanning `sig-type=pqsig` from consensus v42 activation to chain tip with overlapping-window idempotency.
- Deterministic JSON snapshot + daily time-series CSV under `demo/tracking/algorand-pq/` and a plain-English HEY-style markdown summary citing rounds, tx IDs, and consensus version.
- Offline pytest suite using the saved mainnet fixtures in `tests/fixtures/algorand/` plus synthetic cursor-resume and HTTP-403 failure fixtures.

### Phase 2 — Builder Cross-Reference and Deeper Verification
- Cross-reference tracked `pqsig` accounts against HEY Research Lab's indexed Algorand builders, applications, and ASAs so builder pages automatically reflect verified `pqsig` migrations.
- Decode LogicSig programs for accounts rekeyed to non-`pqsig` off-curve addresses to confirm `falcon_verify` opcode usage instead of `[Inferred]` (`ROADMAP.md` item 5).
- Emit signed daily proof sheets (ML-DSA-65 + SLH-DSA-SHA2-128s) and track any new Algorand `pqsig` schemes beyond `f1` as consensus upgrades ship.
