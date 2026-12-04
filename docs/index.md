---
layout: default
title: Home
nav_order: 1
---

# FHNW Muttenz visual localization dataset

**A large-scale, real-world high-resolution street-level visual localization dataset with 6-DoF ground-truth poses accurate to 6–9 mm in position and below 0.1° in orientation — built to test whether visual localization can match survey-grade GNSS positioning (< 5 cm accuracy under favorable conditions).**

{: .important }
> **Corrected poses (v2.1, 4 December 2026).** Earlier releases contained an error in the transformation to ECEF coordinates, which affected the orientations of all images and, for rig cameras other than camera 0, also their positions. If you downloaded the dataset before 4 December 2026, update your copy. Small poses-only files are available for this. See [Versions](versions.md#v21-4-december-2026).

[![Study area overview: street network covered by the reference mapping campaigns in Muttenz, with representative images](assets/images/study_area_web.jpg)](assets/images/study_area.jpg)

*The study area in Muttenz near Basel, Switzerland: street network covered by the reference mapping campaigns, locations of the query scenes and representative images. Background map: © OpenStreetMap contributors*

<div class="btn-row" markdown="1">
[Explore the Dataset](dataset.md){: .btn .btn-primary } [Download](download.md){: .btn .btn-primary } [Read the Paper](publications.md){: .btn .btn-primary } [What's next?](roadmap.md){: .btn .btn-primary }
</div>

## At a glance

| Coverage                     | Contiguous street network, ~10 km             |
| Reference mapping campaigns  | 2 (2023, 2025; ~1.5 years apart)               |
| Query sequences       | 20 (5 scenes each captured with 4 cameras)                                              |
| Query images          | 5399                                         |
| Ground-truth pose accuracy (co-registration) | 6–9 mm in position, < 0.1° in orientation |
| Georeferencing accuracy      | 2.5 cm                                        |
{: .plain-table }

---

For questions [open an issue on GitHub](https://github.com/FHNW-Muttenz-vl-dataset/FHNW-Muttenz-vl-dataset.github.io).
