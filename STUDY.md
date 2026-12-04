# e255-graph-cv-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000205 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T11:44:12Z |
| Merkle root | `c18d1e4e49ed17b172f4816d228a7821ac8cbe29a503c53f9b74ef2e2c59f47e` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e255-graph-cv-2026-11-25/`.

## Contents

- `E255_ACCEPTANCE_REGISTRY.json`
- `E255_EXTERNAL_REVIEW_STATUS.json`
- `E255_FINAL_REPORT.md`
- `E255_LIMITATIONS.md`
- `E255_MANIFEST.json`
- `E255_NEXT_RESEARCH_PLAN.md`
- `E255_OMEGA_SEAL.json`
- `E255_PREREGISTRATION.json`
- `E255_PREREGISTRATION_FREEZE.json`
- `E255_PUBLIC_SUMMARY.md`
- `E255_RUN_REPORT.json`
- `E255_SALT_REVEALED.json`
- `E255_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e255_offline.py`
