---
company: Cboe Global Markets
slug: cboe-global-markets
sector: Finance & Insurance
wbc_priority_industry: 4.4 Finance & Insurance
tracking_issue: 4
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-30
swarm_count: 2
open_findings: 0
---

# Cboe Global Markets

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.4 Finance & Insurance. Issue #4 is the tracking record.

## Scoped surface (confirm on first swarm)

- market data feeds and FIX gateways
- BIDS and member portals
- public data dashboards

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-30

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: 2026-12-13`, `swarm_count: 1`, 17 days out and the oldest Finance & Insurance note in the oldest eligible batch and rule 4's sector spread gave it Finance & Insurance's first of two slots; rules 1, 2 and 5 left it tied.
- **What to hunt:** 1) market data feeds and FIX gateways — session authentication and per-symbol entitlement checks replayed across sessions; 2) BIDS and member portals — cross-member indication exposure and order-parameter tampering; 3) public data dashboards — unauthenticated query-parameter tampering and bulk export.
- **What it means for WBC:** Finance & Insurance is the region's densest priority-industry cluster, and exchange-grade market data is the plumbing its trading firms run on.

### 2026-12-13

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, first eligible Finance & Insurance name in seed order; rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it Finance & Insurance's first of two slots.
- **What to hunt:** 1) market data feeds and FIX gateway session authentication and per-symbol entitlement checks; 2) BIDS and member portals — cross-member indication exposure and parameter tampering; 3) public data dashboards — unauthenticated query parameter tampering and bulk export.
- **What it means for WBC:** Finance & Insurance is the region's densest priority-industry cluster, and exchange-grade market data is the plumbing its trading firms run on.

## Findings

Tracked as checkboxes on issue #4. Nothing open.
