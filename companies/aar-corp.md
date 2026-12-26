---
company: AAR Corp.
slug: aar-corp
sector: Manufacturing
wbc_priority_industry: 4.1 Manufacturing
tracking_issue: 7
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-26
swarm_count: 2
open_findings: 0
---

# AAR Corp.

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.1 Manufacturing. Issue #7 is the tracking record.

## Scoped surface (confirm on first swarm)

- parts marketplace and inventory portals
- MRO supply-chain EDI surfaces
- investor site

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-26

- **Why this company:** rule 3, least recently swarmed — was `last_swarmed: 2026-12-10`, `swarm_count: 1`, tied on the roster's earliest cool-off expiry and first Manufacturing note in seed order. No priority override and no `swarm-now` label on issue #7.
- **What to hunt:** 1) parts marketplace query parameters for cross-tenant inventory and pricing leakage; 2) MRO EDI gateway certificate rotation and unsigned order injection; 3) investor-site CMS upload path and third-party embed integrity.
- **What it means for WBC:** Aviation MRO anchors the region's manufacturing base and runs on partner-facing EDI.

### 2026-12-10

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, first Manufacturing name in seed order. No priority override on the issue.
- **What to hunt:** 1) parts marketplace parameters for cross-tenant inventory and pricing leaks; 2) MRO EDI gateway certificate and order-injection checks; 3) investor-site CMS upload path and third-party embeds.
- **What it means for WBC:** Aviation MRO anchors the region's manufacturing base and runs on partner-facing EDI.

## Findings

Tracked as checkboxes on issue #7. Nothing open.
