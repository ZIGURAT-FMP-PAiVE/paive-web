# Snowdon pipeline fixtures (v2 submission)

- **v01 (baseline):** `run_001_baseline_v01b.json` — copy of `frontend 2nd partial submission v2/fixtures/result.json` (full `d2` VE options on baseline).
- **v02 (change):** `run_002_v02b.json` — prior Snowdon pipeline export.

Older copies lived under `frontend 2nd partial submission v2/fixtures/snowdon/` at commit `8ff49a1`. Reload with:

`node scripts/extract-snowdon-fixtures.mjs`

The app loads these when the uploaded IFC filename contains `snowdon`, `v01b`, or `v02b` (typology `v01`/`v02` files keep the small bundled fixtures).