---
name: geonemo-osint-pad-confirm
description: Confirm open-source claims against authoritative EO imagery and structured pad cues. Use when a social/news report names a place, when a user asks to verify activity at a pad/base/airfield/yard from open sources, or when packing multi-cue evidence (imagery shortlist, change, nearby thermal/news) before a human writes an OSINT post. Do not use for targeting, weapons employment, social-media draft writing, unverified facial ID, or inventing detections without catalog evidence.
metadata:
  author: GeoNeMo fork (hamzahelhafdaoui) — procedures adapted from public OSINT/geo patterns
---

<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# GeoNeMo OSINT pad confirm

Help a human locate a place from an open claim and assemble **confirmable** imagery + cue
packs. The human writes any public post. This skill never drafts social copy and never claims
identification of people, units, or intent without evidence in host results.

Inspiration (procedure only — no vendored code): claim→place→imagery hunts; multi-analyst
morphology checklists and consensus scoring; STAC/spectral change cues for burn/scar windows;
multi-domain telemetry as optional corroboration, never as sole proof.

## When to load sibling skills

| Need | Load |
|---|---|
| Catalog shortlist / footprint overlap | `geonemo-imagery-discovery` |
| Two-date optical change / material regions | `geonemo-change-analysis` |
| Exact-read prior GKB findings | `geonemo-gkb-research` |
| Durable publish of an observation (explicit ask + `gkb.write`) | `geonemo-gkb-publish` |

## Workflow

1. **Parse the claim.** Extract place names, dates, and alleged activity. Prefer coordinates
   when present. Do not invent a place. If several places appear, list them in claim order and
   confirm **one pad at a time**.
2. **Resolve location.** Use host geocode/catalog place capabilities when advertised; otherwise
   require the user to supply WGS84 `lat, lon` or a bbox. Report `[west, south, east, north]`
   envelopes explicitly. Never invent a country or city name the host did not return.
3. **Shortlist imagery.** Follow `geonemo-imagery-discovery`: bounded `catalog_search` (prefer
   optical EO such as Sentinel-2 L2A), exact-read selected records, preserve
   `{collection, record_id, asset_id}`. Prefer low cloud cover and dates nearest the claim
   window. If the claim alleges fire/scorch, shortlist a **pre** and **post** pair for
   `geonemo-change-analysis` (NBR/dNBR-style burn windows are a change question, not a caption).
4. **Pad morphology checklist (observation only).** Against staged browse or host vision
   compare, work the checklist in [pad-checklist.md](references/pad-checklist.md). Record
   findings with per-item confidence 1–10. Prefer multi-pass consensus: a cue counts as
   **high-consensus** only if ≥3 independent checklist passes (or ≥3 host analyst results when
   available) agree and mean confidence ≥7. Contested cues stay contested.
5. **Corroborating open cues.** When the host exposes thermal, news, AIS/ADS-B, or archive
   layers, pack nearby hits with distance and provenance. Absence of FIRMS/thermal is **not**
   proof of inactivity. Telemetry never overrides EO evidence.
6. **Commander-style synthesis.** Emit a structured confirm pack (see
   [confirm-pack.md](references/confirm-pack.md)): place, coords, imagery refs, consensus findings,
   contested findings, threat/activity band as `HIGH|MEDIUM|LOW|UNKNOWN` for **observational
   activity only**, recommended next imagery actions (`zoom-in`, alternate date, SAR if optical
   cloudy), limitations. Do **not** write a social media post.
7. **Publish only on request.** If the user asks to persist the pack and `gkb.write` is in
   scope, follow `geonemo-gkb-publish` with `observation` (or `inference` when clearly labeled),
   geometry, confidence, `derived_from` imagery IDs, and a stable idempotency key.

Read [examples.md](references/examples.md) for a worked claim→confirm pack. Read
[tool contracts](references/tool-contracts.md) before calling host capabilities.

## Safety boundary

Documentation / open-source confirmation only. No targeting, no strike recommendations, no
person identification, no credential or URL injection into scripts. Bundled scripts (if any)
stay offline. Missing catalog, media, or geocode capabilities must be stated — never filled with
web scrapes or guessed scenes. Social post drafting is out of scope: return the confirm pack and
stop.
