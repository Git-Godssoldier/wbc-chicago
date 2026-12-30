---
company: CIBC
slug: cibc
sector: Finance & Insurance
wbc_priority_industry: 4.4 Finance & Insurance
tracking_issue: 5
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-30
swarm_count: 2
open_findings: 0
---

# CIBC

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.4 Finance & Insurance. Issue #5 is the tracking record.

## Scoped surface (confirm on first swarm)

- US digital banking surfaces
- wealth and investor portals
- open banking endpoints

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-30

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: 2026-12-13`, `swarm_count: 1`, 17 days out and the oldest Finance & Insurance note in the oldest eligible batch, filling Finance & Insurance's second of the two slots rule 4 allows; rules 1, 2 and 5 left it tied.
- **What to hunt:** 1) US digital banking — session handling and OTP/MFA fallback paths; 2) wealth and investor portals — cross-account document access by unscoped identifier; 3) open banking endpoints — consent scope enforcement and token reuse across consents.
- **What it means for WBC:** CIBC is the direct-to-consumer edge of the region's banking employment base, where a session bug is customer-visible.

### 2026-12-13

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, second Finance & Insurance name in seed order, filling the second slot rule 4 allows.
- **What to hunt:** 1) US digital banking — session handling and OTP/MFA fallback paths; 2) wealth and investor portals — cross-account document access; 3) open banking endpoints — consent scope enforcement and token reuse.
- **What it means for WBC:** CIBC is the direct-to-consumer edge of the region's banking employment base, where a session bug is customer-visible.

## Findings

Tracked as checkboxes on issue #5. Nothing open.
