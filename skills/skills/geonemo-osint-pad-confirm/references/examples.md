<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Worked example — claim to confirm pack

## What this demonstrates

Locating a place named in an open claim, shortlisting EO, applying the pad checklist, and
returning a confirm pack **without** drafting a social post.

## Example input

> Heavy fighting reported west of Nyala overnight; smoke near the periurban belt.

User supplies or host geocodes: Nyala ≈ `12.0489° N, 24.8807° E`.

## Workflow

1. Load `geonemo-osint-pad-confirm`, then `geonemo-imagery-discovery`.
2. `catalog_search` over a tight bbox around Nyala for Sentinel-2 L2A near the claim date.
3. Exact-read the clearest record; optionally pull a pre-smoke pair for change analysis.
4. Run the pad checklist; mark consensus vs contested.
5. Emit the confirm pack with `draft_post: null`.

## Example output

```json
{
  "place": "Nyala",
  "lat": 12.0489,
  "lon": 24.8807,
  "imagery": [
    {
      "collection": "sentinel-2-l2a",
      "record_id": "S2A-001",
      "asset_id": "visual",
      "date": "2026-12-03",
      "role": "primary"
    }
  ],
  "high_consensus_findings": [],
  "contested_findings": ["possible apron object cluster — single pass only"],
  "activity_band": "UNKNOWN",
  "corroboration": [],
  "recommended_next_actions": ["zoom-in on western periurban belt", "add pre/post if smoke claim holds"],
  "limitations": ["single optical date", "no FIRMS in 40 km this window"],
  "draft_post": null
}
```

## Human-readable result

Confirm pack for Nyala with one EO record and no high-consensus morphology yet. Ready for a
human to open Copernicus / EO Browser on the same pin and write their own post.

## Limitations

Catalog may lack the claim-day scene; checklist without multi-pass stays contested; activity
band is observational only.

## Reproduce

Offline: replay the skill contract scenarios under `evals/scenarios.json`. Online: invoke an
agent that loads this skill with catalog scope over a Nyala bbox.
