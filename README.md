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
pip install cryptography
python3 verify_all.py          # hashes + Merkle roots + fast verifiers + a random sample
python3 verify_all.py --full   # every bundle verifier
```

The verifier imports no CAIN code and never modifies the repository. External reviewer attestations: **0**.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
