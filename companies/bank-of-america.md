---
company: Bank of America
slug: bank-of-america
sector: Finance & Insurance
wbc_priority_industry: 4.4 Finance & Insurance
tracking_issue: 2
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-27
swarm_count: 2
open_findings: 0
---

# Bank of America

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.4 Finance & Insurance. Issue #2 is the tracking record.

## Scoped surface (confirm on first swarm)

- CashPro treasury APIs
- cardholder and rewards portals
- developer sandbox

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-27

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: 2026-12-11`, `swarm_count: 1`, 16 days out past the 14-day cadence, earliest expiry in the roster and first Finance & Insurance name in the freed batch (issue #2); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** CashPro payment-initiation idempotency and dual-control approval-chain bypass; rewards portal points-transfer race and recipient enumeration; developer sandbox token reuse across the sandbox-to-production boundary.
- **What it means for WBC:** Finance & Insurance is the region's densest priority-industry cluster, and Bank of America runs a major Chicago technology and trading presence.

### 2026-12-11

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, first Finance & Insurance name in seed order (issue #2); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** 1) CashPro treasury API token issuance, refresh and payment-initiation authorization boundaries; 2) cardholder and rewards portal account enumeration and points-transfer flows; 3) developer sandbox API-key scope and the sandbox-to-production boundary.
- **What it means for WBC:** Finance & Insurance is the region's densest priority-industry cluster, and Bank of America runs a major Chicago technology and trading presence.

## Findings

Tracked as checkboxes on issue #2. Nothing open.
