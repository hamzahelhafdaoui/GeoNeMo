<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Host capabilities used by OSINT pad confirm

Prefer documented GeoNeMo Services MCP tools. Typical sequence:

1. `load_skill` → `geonemo-osint-pad-confirm` (then imagery / change siblings as needed)
2. `catalog_search` / `catalog_get_record` (via imagery-discovery workflow)
3. Optional: change-analysis script path through `run_skill_script` on
   `geonemo-change-analysis` / `analyze_change.py`
4. Optional: `gkb_search` / `gkb_read` for prior findings
5. Optional: `gkb_publish` only with explicit user intent and write scope

If a capability is missing, stop with a clear gap — do not scrape the public web from a skill
script.
