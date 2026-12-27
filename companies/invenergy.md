---
company: Invenergy
slug: invenergy
sector: Clean Energy
wbc_priority_industry: 4.7 Big Bets: Clean Energy and Quantum
tracking_issue: 14
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-27
swarm_count: 2
open_findings: 0
---

# Invenergy

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.7 Big Bets: Clean Energy and Quantum. Issue #14 is the tracking record.

## Scoped surface (confirm on first swarm)

- asset operations dashboards
- PPA and project microsites
- public project portals

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-27

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: 2026-12-11`, `swarm_count: 1`, 16 days out past the 14-day cadence, first Clean Energy name in the freed batch (issue #14); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** asset operations dashboard role separation between owner, operator and offtaker; PPA microsite document versioning and unsigned-draft exposure; public project-portal comment and upload paths writing stored XSS into county-facing pages.
- **What it means for WBC:** Clean energy project pipeline is the region's grid-capacity and jobs bet.

### 2026-12-11

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, first Clean Energy name in seed order (issue #14); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** 1) asset operations dashboard authentication and cross-project telemetry exposure; 2) PPA project microsite document exposure and counterparty data; 3) public project portal community-input form injection and file upload.
- **What it means for WBC:** Clean energy project pipeline is the region's grid-capacity and jobs bet.

## Findings

Tracked as checkboxes on issue #14. Nothing open.
