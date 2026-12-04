# ksr5b-self-written-witnesses-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001585 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T19:13:17Z |
| Merkle root | `f5789a372220824a2f3de349447412e0cc96958076d1ab51e28cf3995a62a66d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 14 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr5b-self-written-witnesses-2026-12-01/`.

## Contents

- `API_LEDGER.json`
- `CANDIDATES.json`
- `DEVIATIONS.json`
- `EXPLORATORY_PARSED_SUBSET.json`
- `KSR5B_RESULT.json`
- `KSR5B_ROWS.json`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PREREGISTRATION.json`
- `SALTS_REVEALED.json`
- `TAMPER_RESULTS.json`
- `TASKS.json`
- `verify_ksr5b_offline.py`
