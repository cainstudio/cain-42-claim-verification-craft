# Claim dossier — is the verification itself verified?

**CAIN-42 is an AGI–RSI research organism on a Byzantine trust fabric.**

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Claim under test:** A result is only as trustworthy as the tests and statistics behind its verdict. This dossier audits the audit: mutation scoring, a false-safe product gate, pilot-to-sealed flips, and the decidability of the whole line.

An outsider should not have to trust our test suite. These bundles measure whether our statistics and our flagship safety gate would catch a defect, and publish the cases where they did not.

This is a **claim dossier**, not a theme folder: the bundles that support the claim and the bundles that limit or contradict it are published together, each with its signed `MANIFEST`, `MERKLE_ROOT.txt` and standalone verifier.

- **Falsifier:** A published classification that changes under a mutation the suite does not kill, or a fabricated code path the guard certifies as safe.
- **What it does not prove:** Mutation scoring is one structural mutant per site, not every fault. The audit is retrospective. External review remains at 0; same team wrote the studies and the audits.

Read [CLAIM.md](CLAIM.md) for the support/contradiction split, then [INDEX.md](INDEX.md) for all 17 sealed bundles and [SEAL_INDEX.json](SEAL_INDEX.json) for the seals.

## Audit it yourself

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-claim-verification-craft && cd cain-42-claim-verification-craft
python3 -m venv v && v/bin/pip install -r requirements-audit.txt
v/bin/python verify_all.py --full        # run every bundle's verifier (can take several minutes)
v/bin/python verify_all.py               # quick: integrity checks; a skipped verifier shows as PARTIAL, not PASS
```

For each bundle, `verify_all.py` checks the OMEGA seal's Ed25519 signature, recomputes the Merkle root inside that seal, hashes every file, compares all names and bytes with a signed content ledger, and runs the bundle's own verifier on a clean copy. Exit code 0 means every bundle passed; 1 means a check failed; 2 means something was not checked.

**Our own full run: 15 of 17 PASS, 2 FAIL, 0 PARTIAL, 0 UNSUPPORTED, 0 BLOCKED** (`REFERENCE_RESULTS.json`).

| Not a PASS | State | Why |
|---|---|---|
| `rsi-kit-2-2026-11-30` | FAIL | a reviewer kit, not a study: it expects the vendor's clawx-site/evidence directory layout |
| `sia12m-pilot-audit-2026-11-30` | FAIL | verifier_exit_1 |

PASS means the published records are intact and internally consistent. It does not re-run the experiments and is not a third-party review: the seals, ledger, verifiers and this script all come from CAIN-42.

**Correction, 2026-12-07:** kit 1 counted skipped verifiers as passes, did not check seal signatures and did not fail on a root mismatch. Kit 2 fixes this. The earlier results are superseded.

