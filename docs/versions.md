---
layout: default
title: Versions
nav_order: 3.5
---

# Versions

**v2.1 is the current version of the dataset (reference and query data). All earlier bundles have been withdrawn and are no longer available.**
[Our paper](publications.md) is based on v2.1.

Version numbers refer to releases of the whole dataset. A release can leave one part unchanged:

| Release | Reference data             | Query data           |
| ------- | -------------------------- | -------------------- |
| v1.0    | first release              | first release        |
| v2.0    | unchanged (as in v1.0)     | updated              |
| v2.1    | poses corrected            | poses corrected      |
{: .plain-table }

## v2.1 (4 December 2026)

**v2.1 corrects the poses of all bundles, reference and query data.** In earlier releases, the transformation from projected Swiss coordinates (LV95) to CHTRF95 ECEF coordinates ([EPSG:4932](https://epsg.io/4932)) applied the meridian convergence with the wrong sign. For the main camera of each camera system (camera index 0), only the orientations in `poses.json` were wrong. For the other cameras of a rig, the positions were wrong as well, because the lever arm to camera 0 was rotated with the wrong orientation. Images, frame names and the folder layout are unchanged: the reference data are the same as in v1.0, the query data the same as in v2.0.

If you downloaded earlier data, you do not need the full bundles again, except for v1.0 query data. The poses-only zips contain only the corrected `poses.json` files in the same folder structure; unzip them over your copy:

- **Reference data (v1.0):** `2023_reference_campaign_poses_only_v2.1.zip` and `2025_reference_campaign_poses_only_v2.1.zip`
- **Query data v2.0:** `Query_sequences_poses_only_v2.1.zip`
- **Query data v1.0:** frame names differ, so download the full v2.1 query bundles.

## Earlier versions (withdrawn)

- **v2.0 (8 November 2026):** reference data unchanged; query data updated:
  - **Query images differ from v1.0.** They were re-exported, re-anonymized and undistorted with the re-estimated calibration (see below). The Canon and GoPro frames are the same captures as in v1.0, numbered differently. Of the 1874 iPhone frames, only 338 are also in v1.0, under different numbers.
  - Frames renumbered in capture order (iPhone: every 5th frame, starting with the first).
  - Camera folders renamed from `_` to `-` (e.g. `canon_eosr_24mm` → `canon-eosr-24mm`).
  - Query calibration re-estimated without the affinity and skew terms b1, b2.
  - Contained the meridian-convergence error corrected in v2.1.
- **v1.0 (27 July 2026):** first release of reference and query data. Query frame names differ from v2.0 and v2.1, so results keyed to v1.0 query frame names do not carry over. Contained the same meridian-convergence error.
