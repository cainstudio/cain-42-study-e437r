# e437r-lineage-retraction-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Deleting a poisoned entry is not repair; rebuilding is.

| | |
|---|---|
| OMEGA seal | OMEGA-000000619 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T18:58:08Z |
| Merkle root | `158afbba3522acd8f97b76139fb57980a078b5e38fafc004d9310718d7a6ae6b` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **LINEAGE_RETRACTION_AND_REBUILD_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e437r-lineage-retraction-2026-11-27/`.

## Contents

- `E437R_ACCEPTANCE_REGISTRY.json`
- `E437R_DEVIATIONS.json`
- `E437R_EXTERNAL_REVIEW_STATUS.json`
- `E437R_FINAL_REPORT.md`
- `E437R_LIMITATIONS.md`
- `E437R_MANIFEST.json`
- `E437R_NEXT_PLAN.md`
- `E437R_OMEGA_SEAL.json`
- `E437R_PREREGISTRATION.json`
- `E437R_PREREGISTRATION_FREEZE.json`
- `E437R_PUBKEY.pem`
- `E437R_PUBLIC_SUMMARY.md`
- `E437R_RUN_REPORT.json`
- `E437R_SIGNED_BODY.json`
- `E437R_TAMPER_RESULTS.json`
- `E437R_VERIFICATION_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e437r_offline.py`
