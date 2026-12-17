# pq-check: GitHub repository description and README outline (draft)

Draft for when the repository opens publicly later. Nothing has been published, pushed or created on GitHub. Creating the public repository and pushing need the maintainer's approval (ROADMAP.md).

## Repository description (under 160 characters)

Post-quantum crypto inventory for smart contracts, programs and repos. Evidence for every finding, PQ-signed reports, no scores or verdicts.

(Length: 140 characters.)

Alternative: `Evidence-first post-quantum crypto inventory for EVM chains, Solana, Algorand and GitHub repos, with ML-DSA and SLH-DSA signed reports.`

## Suggested topics

`post-quantum`, `pqc`, `cryptography`, `cbom`, `cyclonedx`, `smart-contracts`, `evm`, `robinhood-chain`, `solana`, `algorand`, `bn254`, `ml-dsa`, `slh-dsa`, `falcon`, `static-analysis`

## README outline

1. **Title and one-line summary**
   pq-check: a post-quantum crypto inventory for smart contracts, programs and repos. Proof, not opinion.
   State up front: no score, no grade, no verdict; every answer carries evidence.

2. **What it reports**
   Which elliptic-curve and pairing primitives deployed code calls (BN254, BLS12-381, KZG, P-256), where signatures are accepted (ecrecover, permit, EIP-712, ERC-1271), whether code can be upgraded, which keys control it and whether those public keys are already on chain. Shows what a report looks like with one short excerpt (check, answer, evidence, verified / single-read / [Inferred]).

3. **Chains and ecosystems**
   The support table from the current README: EVM (Robinhood Chain, Base, Ethereum, BNB Smart Chain, Elysium) full; Solana and Algorand partial (including Falcon-1024 pqsig accounts); GitHub repositories.

4. **Quickstart**
   ```bash
   git clone <this repo> && cd pq-check
   make setup                                # venv + pinned deps + noble cross-verifier (Node 20+)
   ./pq-check 0x28285647f1f14632d3dcfa1d6248690b7ec2f6a5 --chain robinhood --out reports/zkedge
   ./pq-check verify reports/zkedge          # offline: hashes + ML-DSA-65 + SLH-DSA-SHA2-128s signatures
   ./pq-check https://github.com/ZKNoxHQ/ETHFALCON
   ./pq-check batch targets.json
   ./pq-check recheck targets.json           # what changed since the last run
   ```

5. **Output bundle**
   report.json, report.md, cbom.json (CycloneDX 1.6), attestation.json (EAS-style record), signature.json. Explain that the included signing key is generated locally and only says "this pq-check instance produced this report".

6. **Verification workflow**
   - `./pq-check verify <bundle>`: SHA-256, SHA3-256, both PQ signatures checked by pqcrypto and again by noble-post-quantum.
   - `make verify` / `./pq-check drive verify`: lint, unit tests, live mainnet tests, signed-bundle check, unattended-run contract.
   - `make suite`: fixed live suite, each target scanned twice for stability, BN254 entries compared with HEY's BN254 page.
   - `make ef-baseline`: outside baseline against Ethereum Foundation pq-chain-analysis cards, with first-run scores and development-sample labels.
   - Link the public proof sheet (proof-sheet-public.md) as the evidence summary.

7. **Method: proof, not opinion**
   Done means proven; every finding reproduced from a second source or labelled; every mistake becomes a LESSONS.md entry guarded by a test or lint rule; autonomous runs only after verify passes.

8. **Lessons and guards**
   Short pointer to LESSONS.md and the lint rules (for example deprecation-dates-cite-ir8547, ef-samples-labelled, one-writer-per-value).

9. **For agents and CI**
   The `./pq-check drive` steps, MCP server, GitHub Action status (scaffold).

10. **Limits**
    What is not followed (stored addresses without a named getter, module list or router), partial chain support, planned checks (PQ verifier test vectors, HP-04), and that live results depend on chain state at run time.

11. **Relationship to HEY Research Lab**
    Built for builders listed on HEY and follows its evidence-first style; independent project; HEY Research Lab has not reviewed or endorsed it. No wording that implies endorsement.

12. **Sources, license, credits**
    SOURCES.md, MIT LICENSE, NOTICE.

## Keep out of the public repository
- Signing keys (keys/) and any long-lived key; decide the public key story before release.
- Local run logs and state (logs/, state/), caches (.venv/, .cache/, .hypothesis/), regenerated reports (reports/, reports-suite/). These are already in .gitignore.
- Raw third-party data dumps (research/*.json, research/*.txt).
- Internal notes that name the owner, box paths or bot addresses; lint no-personal-paths fails on these.
- Unfinished work and proposals presented as done (for example the per-family folder proposal in ROADMAP.md, HP-04 planned tests).
- Any score, grade, trust or risk rating, or verdict.
