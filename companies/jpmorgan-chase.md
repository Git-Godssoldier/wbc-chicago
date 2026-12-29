---
company: JPMorgan Chase
slug: jpmorgan-chase
sector: Finance & Insurance
wbc_priority_industry: 4.4 Finance & Insurance
tracking_issue: 3
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-29
swarm_count: 2
open_findings: 0
---

# JPMorgan Chase

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.4 Finance & Insurance. Issue #3 is the tracking record.

## Scoped surface (confirm on first swarm)

- Payments API and merchant onboarding
- Chase mobile web
- developer.jpmorgan.com sandbox

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-29

- **Why this company:** rule 3 (least recently swarmed) — `last_swarmed: 2026-12-12`, `swarm_count: 1`, 17 days out and the oldest Finance & Insurance note in the oldest eligible batch; rules 2, 4 and 5 never bound.
- **What to hunt:** merchant-onboarding API authorization and cross-merchant object access; mobile-web step-up covering OTP fallback paths and deep-link redirect validation; developer sandbox key scope and the sandbox-to-production boundary.
- **What it means for WBC:** Finance & Insurance is the region's densest priority-industry cluster and JPMorgan Chase runs one of its largest technology and operations presences.

### 2026-12-12

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, first still-eligible Finance & Insurance name in seed order (issue #3); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** 1) merchant onboarding API authorization and cross-merchant object access; 2) Chase mobile web session handling, OTP/MFA fallback and deep-link redirect validation; 3) developer sandbox API-key scope and the sandbox-to-production boundary.
- **What it means for WBC:** Finance & Insurance is the region's densest priority-industry cluster, and JPMorgan Chase runs one of its largest technology and operations presences.

## Findings

Tracked as checkboxes on issue #3. Nothing open.
