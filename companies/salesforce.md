---
company: Salesforce
slug: salesforce
sector: Digital Tech & AI
wbc_priority_industry: 4.6 Digital Tech & AI
tracking_issue: 17
status: active
priority: 0
cadence_days: 14
last_swarmed: 2026-12-27
swarm_count: 2
open_findings: 0
---

# Salesforce

**Why tracked:** named in the acknowledgments roster of the World Business Chicago *Chicago 2050*
plan (300+ regional leaders consulted), filed under 4.6 Digital Tech & AI. Issue #17 is the tracking record.

## Scoped surface (confirm on first swarm)

- Lightning platform surface
- Commerce Cloud storefronts
- MuleSoft integration endpoints

These are sector-level hypotheses about the publicly reachable surface, not confirmed assets. The
first swarm replaces this list with what it actually finds; every later swarm reads it first.

## Swarm rationale

One dated entry per selection, newest first: why this company, what to hunt, what it means for WBC.

### 2026-12-27

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: 2026-12-11`, `swarm_count: 1`, 16 days out past the 14-day cadence, first Digital Tech & AI name in the freed batch (issue #17); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** Experience Cloud guest-user Apex and sharing-rule gaps; Commerce Cloud cart and price-book APIs plus OAuth callback redirect validation; Anypoint public API portal contract exposure and client-credential token scope.
- **What it means for WBC:** Digital Tech & AI is the region's fastest-growing priority industry, and Salesforce anchors its enterprise layer.

### 2026-12-11

- **Why this company:** rule 3, least recently swarmed — `last_swarmed: never`, `swarm_count: 0`, first Digital Tech & AI name in seed order (issue #17); rules 1, 2 and 5 left it tied, and rule 4's sector spread gave it its sector's slot.
- **What to hunt:** 1) Experience and Community Cloud guest-user exposure and object-level access; 2) Commerce Cloud storefront checkout and OAuth callback handling; 3) MuleSoft endpoint authentication and exposed Anypoint API contracts.
- **What it means for WBC:** Digital Tech & AI is the region's fastest-growing priority industry, and Salesforce anchors its enterprise layer.

## Findings

Tracked as checkboxes on issue #17. Nothing open.
