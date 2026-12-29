---
company: Google
slug: google
sector: Digital Tech & AI
wbc_priority_industry: 4.6 Digital Tech & AI
tracking_issue: 18
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-29
swarm_count: 2
open_findings: 0
---

# Google

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.6 Digital Tech & AI. Issue #18 is the tracking record.

## Scoped surface (confirm on first swarm)

- Cloud console and APIs
- workspace and identity surfaces
- developer SDKs

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-29

- **Why this company:** rule 3 (least recently swarmed) — `last_swarmed: 2026-12-12`, `swarm_count: 1`, 17 days out and the oldest Digital Tech & AI note in the oldest eligible batch; rules 2, 4 and 5 never bound.
- **What to hunt:** API keys and OAuth client secrets left in published SDK samples; Workspace OAuth consent and callback redirect validation; Cloud console deep-link and project-switch parameter handling for cross-project disclosure.
- **What it means for WBC:** Digital Tech & AI is the region's fastest-growing priority industry and Google Cloud is the platform its smaller firms build on.

### 2026-12-12

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, first still-eligible Digital Tech & AI name in seed order (issue #18); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** 1) API key and OAuth client exposure in published developer samples and SDK artifacts; 2) Workspace identity surfaces, specifically OAuth consent and callback redirect validation; 3) Cloud console project-switch and deep-link parameter handling.
- **What it means for WBC:** Digital Tech & AI is the region's fastest-growing priority industry, and Google Cloud is the platform much of its smaller firms build on.

## Findings

Tracked as checkboxes on issue #18. Nothing open.
