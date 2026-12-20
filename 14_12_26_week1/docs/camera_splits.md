# Week 01 — Observable Event Labels, Intervals & Camera Splits

## 1. Predefined Observable Event Labels
Labels strictly capture visually observable actions/conditions rather than inferred intent.

### Active Labels in `dataset/annotations.csv` (`2,000` clips)
| `event_label` | Definition (Observable Visual Criteria) | Source Mapping | Clip Count |
| --- | --- | --- | ---: |
| `normal` | Routine non-violent human/scene activity | RLVD `NonViolence` (1,000) | 1,000 |
| `violence` | Visible physical fighting, striking, or violent altercation between people | RLVD `Violence` (1,000) | 1,000 |

---

## 2. Annotation Intervals (`start_sec`, `end_sec`)
- **Granularity**: Whole-clip temporal intervals (`start_sec = 0.0`, `end_sec = clip_duration_sec`).
- **Duration Extraction**: Read directly from container headers (`RIFF`/`avih` for AVI containers—including the 192 AVI-encoded `.mp4` files in RLVD—and `mvhd` for MP4 containers, with OpenCV fallback).
- **Observed Range**: `1.00s` min, `375.75s` max, `5.26s` average (`0` fallback values required).
- **Validation Rule**: Every row must satisfy `start_sec >= 0` and `end_sec > start_sec`.

---

## 3. Camera Identifiers & Split Reservation Policy
To prevent camera/scene leakage across `train`, `val`, and `test`, every clip is assigned a `camera_id`, and **all clips sharing a `camera_id` are reserved into a single split**.

### Camera Identifier Rules
- **Real Life Violence Dataset**: `rlvd_<clip_stem>` (2,000 unique `camera_id`s).
  - Deterministically split by `md5(camera_id) % 100`: `< 70` → `train` (`1,441` clips), `70..84` → `val` (`273` clips), `>= 85` → `test` (`286` clips).
- **Limitation**: `RLVD` does not provide raw multi-clip camera IDs in its public release, so each clip is treated as its own camera group. Duplicate archive copy (`real life violence situations`) was excluded to prevent cross-split scene leakage.

---

## 4. Verified Split Distribution (`2,000` Unique Cameras, Zero Leakage)

| Split | Total Clips | Unique Cameras | `normal` | `violence` |
| --- | ---: | ---: | ---: | ---: |
| `train` | 1,441 | 1,441 | 728 | 713 |
| `val` | 273 | 273 | 135 | 138 |
| `test` | 286 | 286 | 137 | 149 |
| **Total** | **2,000** | **2,000** | **1,000** | **1,000** |
