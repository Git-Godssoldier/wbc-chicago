---
company: BNSF
slug: bnsf
sector: Transportation, Distribution & Logistics
wbc_priority_industry: 4.2 Transportation, Distribution & Logistics
tracking_issue: 10
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-26
swarm_count: 2
open_findings: 0
---

# BNSF

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.2 Transportation, Distribution & Logistics. Issue #10 is the tracking record.

## Scoped surface (confirm on first swarm)

- shipment tracking and EDI
- customer rail portals
- intermodal booking

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-26

- **Why this company:** rule 3, least recently swarmed — was `last_swarmed: 2026-12-10`, `swarm_count: 1`, tied on the roster's earliest cool-off expiry and first Transportation note in seed order. No priority override and no `swarm-now` label on issue #10.
- **What to hunt:** 1) shipment tracking waybill enumeration and predictable-ID scraping across customers; 2) EDI gateway credential and mTLS posture on the public endpoint; 3) intermodal booking rate and quote tampering with replayed confirmation tokens.
- **What it means for WBC:** Freight rail is the distribution backbone the region sells to logistics tenants.

### 2026-12-10

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, first Transportation name in seed order. No priority override on the issue.
- **What to hunt:** 1) shipment tracking waybill enumeration across customers; 2) EDI gateway credential and mTLS posture on the public endpoint; 3) intermodal booking rate and quote tampering.
- **What it means for WBC:** Freight rail is the distribution backbone the region sells to logistics tenants.

## Findings

Tracked as checkboxes on issue #10. Nothing open.
