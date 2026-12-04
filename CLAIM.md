# Claim

> A result is only as trustworthy as the tests and statistics behind its verdict. This dossier audits the audit: mutation scoring, a false-safe product gate, pilot-to-sealed flips, and the decidability of the whole line.

**Why it matters.** An outsider should not have to trust our test suite. These bundles measure whether our statistics and our flagship safety gate would catch a defect, and publish the cases where they did not.

## What would falsify it

A published classification that changes under a mutation the suite does not kill, or a fabricated code path the guard certifies as safe.

## Supporting sealed bundles

- SIA-19V: the statistical core's four assertions killed 30/137 mutants (score 0.219); 72 surviving mutants change a published RSD-1 classification. The repaired suite kills 99/99 harmful mutants.
- SIA-20M: the KEYSTONE fix-safety gate certified pathlib writes (`write_text`, `unlink`, `mkdir`) as safe. They are now blocked; the gate kills 67/67 mutants.
- RSD-1: 80% of the line's 50 matched contrasts were underpowered to detect a 5-point effect; median MDE 16.4 points.
- SIA-12M: pilot support overstates sealed support one-directionally (4 flips, all optimistic); the pilot is a design screen, not a decision.
- E447-R / RVP / RSI-KIT-2 / RSI-KIT-3: reviewer packets and clean-copy reproduction across 4 and 8 records.

## Contradicting or limiting sealed bundles

These are kept in the same repository on purpose. A claim that hides its counter-evidence is marketing, not evidence.

- `frd-frontier-docket-2026-11-30` — no capability gain since CSP-2; the docket says so.
- `xir-clean-room-replication-2026-11-30` — clean-room reproduction is record-level; it does not re-execute the science.
- `rsi-kit-2-2026-11-30` / `rsi-kit-3-2026-11-30` — reproduction by the same team, **not** an external review; 0 attestations.

## What this does not prove

Mutation scoring is one structural mutant per site, not every fault. The audit is retrospective. External review remains at 0; same team wrote the studies and the audits.

## How to check one bundle

```bash
python3 verify_all.py <bundle-name>     # full verifier for one bundle
```

Every bundle's `*_RUN_REPORT.json` (or equivalent) carries its own verdict and limits. The verdict shown in `INDEX.md` is copied as-is; it is never upgraded.
