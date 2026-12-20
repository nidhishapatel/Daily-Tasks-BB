# Week 01 — Privacy Audit & Permitted Clip Selection

## 1. Audit Summary
- **Project**: Surveillance Event Clip Collection & Verification (Week 01)
- **Manifest**: `dataset/annotations.csv`
- **Total Approved Clips**: `2,000` (`privacy_approved = yes`)
- **Duration Parse Fallbacks**: `0`
- **Audit Status**: Passed (`week01_dataset_verification.ipynb`)

---

## 2. Permitted Clip Source

| Source Dataset | Location in Workspace | Clips Included | Format | Domain & Provenance Notes |
| --- | --- | ---: | --- | --- |
| **Real Life Violence Dataset** | `dataset/clips/Real Life Violence Dataset/` | 2,000 | `.mp4` / `.avi` | Public Kaggle violence/non-violence benchmark (`NonViolence` + `Violence`). Note: 192 `.mp4` files use AVI headers internally and are parsed by container signature. |

---

## 3. Excluded Duplicate Data
To prevent scene/frame leakage across splits and avoid redundant storage inside `dataset/clips/`, the following duplicate folder from the raw archive was excluded from `annotations.csv` and removed from the workspace:

1. `real life violence situations/` — Nested duplicate copy of `Real Life Violence Dataset/`.

---

## 4. Privacy Restrictions & Compliance Controls
1. **Public Research Benchmark Only**: All `2,000` clips originate from the publicly released Kaggle `Real Life Violence Dataset`; no private live CCTV feeds or unconsented restricted recordings were ingested.
2. **No Personal Identifiers (PII) Stored**: `dataset/annotations.csv` records only relative clip path (`clip_name`), observable event class (`event_label`), temporal interval (`start_sec`, `end_sec`), synthetic camera identifier (`camera_id`), `split`, and `privacy_approved`. No names, faces, license plates, or biometric metadata are extracted or stored.
3. **Local Containment**: Video files remain strictly in `dataset/clips/` and are referenced by relative paths rather than redistributed.
4. **Domain Scope Note**: `Real Life Violence Dataset` includes handheld, social-media, and general real-world clips alongside CCTV-like footage, and covers `normal` and `violence` events (no separate `weaponized` class).
