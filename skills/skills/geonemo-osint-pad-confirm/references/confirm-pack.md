<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Confirm pack schema

Return JSON-shaped Markdown (or structured host output) with these fields:

```json
{
  "place": "Nyala",
  "lat": 12.0489,
  "lon": 24.8807,
  "claim_excerpt": "…",
  "imagery": [
    {"collection": "sentinel-2-l2a", "record_id": "…", "asset_id": "…", "date": "YYYY-MM-DD", "role": "primary"}
  ],
  "high_consensus_findings": ["…"],
  "contested_findings": ["…"],
  "activity_band": "HIGH|MEDIUM|LOW|UNKNOWN",
  "corroboration": [{"kind": "firms|news|archive|ais|adsb", "note": "…", "km": 0.0}],
  "recommended_next_actions": ["zoom-in on apron", "pull pre/post for burn window"],
  "limitations": ["cloud on claim day", "no SAR this pass"],
  "draft_post": null
}
```

`draft_post` must remain `null`. `activity_band` describes **observable activity density**, not
threat-to-force or targeting priority.
