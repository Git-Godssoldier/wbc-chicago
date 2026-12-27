---
company: Link Logistics
slug: link-logistics
sector: Transportation, Distribution & Logistics
wbc_priority_industry: 4.2 Transportation, Distribution & Logistics
tracking_issue: 11
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-27
swarm_count: 2
open_findings: 0
---

# Link Logistics

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.2 Transportation, Distribution & Logistics. Issue #11 is the tracking record.

## Scoped surface (confirm on first swarm)

- property search and tenant portals
- lease and billing surfaces
- availability APIs

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-27

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: 2026-12-11`, `swarm_count: 1`, 16 days out past the 14-day cadence, first Transportation, Distribution & Logistics name in the freed batch (issue #11); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** availability API rate and volume exposure plus saved-search data leakage; tenant portal cross-tenant lease-document IDOR and e-signature flow; invoice PDF generation and remittance-detail tampering.
- **What it means for WBC:** Industrial real estate is the inventory backbone the region sells to every logistics tenant it recruits.

### 2026-12-11

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, first Transportation, Distribution & Logistics name in seed order (issue #11); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** 1) availability API enumeration for tenant and rent-roll data; 2) tenant portal lease-document access control across tenants; 3) billing surface pay flow and invoice tampering.
- **What it means for WBC:** Industrial real estate is the inventory backbone the region sells to every logistics tenant it recruits.

## Findings

Tracked as checkboxes on issue #11. Nothing open.
