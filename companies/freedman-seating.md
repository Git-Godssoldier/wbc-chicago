---
company: Freedman Seating Company
slug: freedman-seating
sector: Manufacturing
wbc_priority_industry: 4.1 Manufacturing
tracking_issue: 9
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-29
swarm_count: 2
open_findings: 0
---

# Freedman Seating Company

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.1 Manufacturing. Issue #9 is the tracking record.

## Scoped surface (confirm on first swarm)

- product configurator and spec sheets
- dealer portals
- public quote request flow

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-29

- **Why this company:** rule 3 (least recently swarmed) — `last_swarmed: 2026-12-12`, `swarm_count: 1`, 17 days out and the oldest Manufacturing note in the oldest eligible batch; rules 2, 4 and 5 never bound.
- **What to hunt:** configurator saved-configuration IDOR and spec-sheet export parameter tampering; dealer-portal cross-dealer pricing and open-order access; quote-request form injection, attachment handling and the lead-notification mail path.
- **What it means for WBC:** manufacturing's supplier tier is small firms running exactly these dealer and quote portals, so the exposure is regional rather than enterprise-scale.

### 2026-12-12

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, first still-eligible Manufacturing name in seed order (issue #9); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** 1) product configurator and spec-sheet builder parameter tampering and saved-configuration IDOR; 2) dealer portal authentication and cross-dealer pricing and order access; 3) public quote request form injection, file upload and lead-notification flow.
- **What it means for WBC:** Manufacturing's supplier tier is small firms running exactly these dealer and quote portals, so the exposure is regional rather than enterprise-scale.

## Findings

Tracked as checkboxes on issue #9. Nothing open.
