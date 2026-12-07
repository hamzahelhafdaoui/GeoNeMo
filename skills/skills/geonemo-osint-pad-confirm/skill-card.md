<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# GeoNeMo OSINT pad confirm skill card

- **Owner:** GeoNeMo fork maintainers (hamzahelhafdaoui)
- **Version / license:** 1.0.0 / Apache-2.0
- **Purpose:** Turn an open claim or named pad into a structured imagery + cue confirm pack
  for a human analyst; never draft social posts or invent detections.
- **Dependencies:** Host catalog/media/GKB capabilities; sibling skills
  `geonemo-imagery-discovery`, `geonemo-change-analysis`, optional `geonemo-gkb-research` /
  `geonemo-gkb-publish`. No new third-party packages.
- **Network / credentials:** Host-owned only. This skill adds no scripts that dial out.
- **Outputs:** Confirm pack (place, coords, imagery refs, consensus/contested findings,
  observational activity band, next actions, limitations); optional durable GKB observation
  when explicitly authorized.
- **Risks:** Place-name ambiguity, cloudy EO gaps, over-reading morphology, treating missing
  thermal as proof of calm, sliding into targeting language.
- **Mitigations:** Claim-order place list, exact catalog refs, multi-pass consensus thresholds,
  forbidden targeting claims in evals, human review before any public use.
- **Trust tier:** Testing and static scanning; no NVIDIA verification or signature is claimed.
  Procedure patterns adapted from public OSINT/geo projects; no third-party source code is
  vendored.

Human review is required before operational use.
