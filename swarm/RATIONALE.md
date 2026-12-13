# Security swarm rationale

The standing rubric for the morning swarm suggestion. The daily routine reads this file, applies it,
and appends a dated entry per run to **Run log** at the bottom. Nothing here is a one-off decision;
it is the contract, so edit it when the priority order should change.

## What this is for

World Business Chicago's roster of 300+ regional leaders is the regional economy in one list. A
security swarm over one company's public surface answers a question WBC has to answer anyway when it
recruits, retains or vouches for a company: **is this firm's externally reachable software sound?**
The suggestion is the deliverable. The swarm itself is a separate, larger run.

## Roster

`companies/` holds one note per company, each with a matching tracking issue. Only companies with a
note are candidates. The seed roster is the 25 highest-signal names from the *Chicago 2050*
acknowledgments list, chosen for sector coverage across all eight priority industries plus the size
of their public surface. `roster/TOPUPS.md` lists the remaining names from the plan for when the
roster needs to grow.

## How the five are chosen each morning

Apply in order. The first rule that separates candidates decides; never skip ahead.

1. **Eligibility.** `status: active`, and either never swarmed or `last_swarmed` at least
   `cadence_days` (default 14) ago.
2. **Company request.** A `priority: N` above zero, or an open issue labelled `swarm-now`, jumps the
   queue and consumes the slot. Highest priority number first.
3. **Least recently swarmed.** Sort by `last_swarmed` ascending, then by `swarm_count` ascending.
   Never-swarmed companies outrank previously-swarmed ones, which is why the first five mornings walk
   the newly seeded roster before anything repeats.
4. **Sector spread.** Of the eligible set, do not pick more than two from the same `sector` when a
   third eligible company from another sector exists. This keeps coverage across WBC's priority
   industries and stops a swarm from becoming a banking-and-airlines habit.
5. **Surface size as the tiebreak.** When still tied, prefer the company whose note lists the larger
   reachable surface, because a bigger surface makes a better swarm.

If fewer than five companies are eligible, suggest only those; do not stretch the cadence to fill the
slate. A short slate is the signal to grow the roster, not to repeat a company early.

## What each suggestion must contain

Per company, in this order:

- **Why this company**: the rule that selected it (cadence, request, sector spread) with the note's
  actual `last_swarmed` value as evidence.
- **What to hunt**: three concrete hunts aimed at that company's own surface, taken from the
  `Scoped surface` section of its note and made specific. Not "check for vulnerabilities".
- **What it means for WBC**: one line tying the exposure to a WBC priority industry, so the output is
  usable in an economic-development conversation and not just a pentest queue.

## Where the rationale is saved

Three places, written every run, so no single edit can lose it:

1. `swarm/RATIONALE.md` (this file), **Run log** section: one dated entry per morning with the five
   chosen, the rule that chose each, and the reasoning.
2. `companies/<slug>.md`, **Swarm rationale** section: the entry for that company, with the dated
   hunts and the WBC tie-in.
3. The company's tracking issue: a comment with the same rationale, so the reasoning is visible to
   anyone who works from issues rather than the repo.

## State the routine maintains

Per company note frontmatter:

| field | meaning |
|---|---|
| `last_swarmed` | date a suggestion was issued for it; the cool-off clock |
| `swarm_count` | suggestions issued, including ones never executed |
| `open_findings` | mirrors the checkbox list on its issue |
| `priority` | manual override, `0` for normal rotation |
| `status` | `active`, `paused` (out of rotation, issue stays open), or `retired` |

Never close a company issue for a finished swarm. Closing means out of scope.

## Boundaries

The suggestion is read-only reconnaissance planning plus note and issue writes in this repository. A
swarm that actually probes a third-party system is a separate authorized run, and only ever against
surface the company already exposes publicly.

## Run log

Newest first. `never` means the roster was seeded and no suggestion has been issued yet.

### 2026-12-13

Five picks, rules 1-5 applied in order: cool-offs leave 10 of 25 eligible, all tied on rules 2, 3 and 5, so Rule 4's sector cap sets the slate. Full hunts are in each note and its issue comment.

- **Cboe Global Markets — Finance & Insurance, #4.** Rule 3 (`never`, `0`, first seed order).
- **CIBC — Finance & Insurance, #5.** Rule 3 (second Finance slot).
- **Meta — Digital Tech & AI, #19.** Rule 3 (first seed order).
- **Hyatt Hotels Corporation — Vibrancy: Sports, Arts & Tourism, #23.** Rule 3 (only eligible).
- **Jones Lang LaSalle — Professional Services, #24.** Rule 3 (first seed order).

**Strongest company skipped:** SDI Presence (#20) — identical `never`/`0`; its Digital Tech slot lost to Finance on seed order.
### 2026-12-12

Five picks, rules 1-5 applied in order. The five suggested on 2026-12-11 (Bank of America, Mars Wrigley, Link Logistics, Invenergy, Salesforce) stay inside their 14-day cool-off until 2026-12-25, and the five from 2026-12-10 (BMO Bank N.A., AAR Corp., BNSF, ComEd, PsiQuantum) until 2026-12-24, so 15 of 25 notes are eligible. All 15 are `status: active` with `last_swarmed: never` and `swarm_count: 0`, none has `priority` above 0 or an issue labelled `swarm-now`, and every note's Scoped surface lists three items, so rules 2, 3 and 5 leave all 15 tied. Rule 4's sector cap sets the slate as one company per priority industry, earliest seed (lowest tracking issue) first inside each sector.

- **JPMorgan Chase — Finance & Insurance, issue #3.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Finance & Insurance name in seed order. Hunts: merchant onboarding API authorization and cross-merchant object access; Chase mobile web session handling, OTP/MFA fallback and deep-link redirect validation; developer sandbox API-key scope and the sandbox-to-production boundary. WBC: Finance & Insurance is the region's densest priority-industry cluster, and JPMorgan Chase runs one of its largest technology and operations presences.
- **Freedman Seating Company — Manufacturing, issue #9.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Manufacturing name in seed order. Hunts: product configurator and spec-sheet builder parameter tampering and saved-configuration IDOR; dealer portal authentication and cross-dealer pricing and order access; public quote request form injection, file upload and lead-notification flow. WBC: Manufacturing's supplier tier is small firms running exactly these dealer and quote portals, so the exposure is regional, not enterprise-scale.
- **Eve International Logistics — Transportation, Distribution & Logistics, issue #12.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Transportation name in seed order. Hunts: freight quote engine rate and accessorial tampering; shipment tracking number enumeration for other customers' consignments; customer shipping portal authentication and bill-of-lading and customs document access control. WBC: Logistics is where the region's rail and intermodal advantage becomes white-collar jobs, and the quote-to-portal flow is the software it runs on.
- **LanzaTech — Clean Energy, issue #15.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Clean Energy name in seed order. Hunts: partner portal authentication and cross-plant telemetry isolation; licensing data-room document access control and share-link expiry; investor site CMS upload paths and third-party embed integrity. WBC: Gas-fermentation licensing is one of the region's clean-energy IP exports, and the data room is the asset itself.
- **Google — Digital Tech & AI, issue #18.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Digital Tech & AI name in seed order. Hunts: API key and OAuth client exposure in published developer samples and SDK artifacts; Workspace identity surfaces, specifically OAuth consent and callback redirect validation; Cloud console project-switch and deep-link parameter handling. WBC: Digital Tech & AI is the region's fastest-growing priority industry, and Google Cloud is the platform much of its smaller firms build on.

**Strongest company skipped:** Cboe Global Markets (issue #4) — identical `last_swarmed: never`, `swarm_count: 0` and a three-item scoped surface, and the next eligible name in seed order after these five; held out only because JPMorgan Chase took the single Finance & Insurance slot.

### 2026-12-11

Five picks, rules 1-5 applied in order. The five suggested on 2026-12-10 (BMO Bank N.A., AAR Corp., BNSF, ComEd, PsiQuantum) stay inside their 14-day cool-off until 2026-12-24, so 20 of 25 notes are eligible. All 20 are `status: active` with `last_swarmed: never` and `swarm_count: 0`, none has `priority` above 0 or an issue labelled `swarm-now`, and every note's Scoped surface lists three items, so rules 2, 3 and 5 leave all 20 tied. Rule 4's sector cap sets the slate as one company per priority industry, earliest seed (lowest tracking issue) first inside each sector.

- **Bank of America — Finance & Insurance, issue #2.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Finance & Insurance name in seed order. Hunts: CashPro treasury API token issuance, refresh and payment-initiation authorization boundaries; cardholder and rewards portal account enumeration and points-transfer flows; developer sandbox API-key scope and the sandbox-to-production boundary. WBC: Finance & Insurance is the region's densest priority-industry cluster, and Bank of America runs a major Chicago technology and trading presence.
- **Mars Wrigley — Manufacturing, issue #8.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Manufacturing name in seed order. Hunts: brand e-commerce storefront cart, coupon and price-tampering paths; retailer B2B ordering portal authentication and cross-distributor order injection; trade-promotion platform claim upload and payout-approval workflow. WBC: Consumer packaged goods manufacturing anchors the region's industrial base and the supplier tier beneath it.
- **Link Logistics — Transportation, Distribution & Logistics, issue #11.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Transportation, Distribution & Logistics name in seed order. Hunts: availability API enumeration for tenant and rent-roll data; tenant portal lease-document access control across tenants; billing surface pay flow and invoice tampering. WBC: Industrial real estate is the inventory backbone the region sells to every logistics tenant it recruits.
- **Invenergy — Clean Energy, issue #14.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Clean Energy name in seed order. Hunts: asset operations dashboard authentication and cross-project telemetry exposure; PPA project microsite document exposure and counterparty data; public project portal community-input form injection and file upload. WBC: Clean energy project pipeline is the region's grid-capacity and jobs bet.
- **Salesforce — Digital Tech & AI, issue #17.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Digital Tech & AI name in seed order. Hunts: Experience and Community Cloud guest-user exposure and object-level access; Commerce Cloud storefront checkout and OAuth callback handling; MuleSoft endpoint authentication and exposed Anypoint API contracts. WBC: Digital Tech & AI is the region's fastest-growing priority industry, and Salesforce anchors its enterprise layer.

**Strongest company skipped:** Hyatt Hotels Corporation (issue #23) — identical `last_swarmed: never`, `swarm_count: 0` and a three-item scoped surface, and sixth in seed order after these five; held out only because the slate is five and its sector's slot came up sixth.

### 2026-12-10

Five picks, rules 1-5 applied in order. All 25 notes are `status: active` with `last_swarmed: never` and `swarm_count: 0`, none has `priority` above 0 or an issue labelled `swarm-now`, and every note's Scoped surface lists three items, so rule 3's sort and rule 5's surface tiebreak leave all 25 tied. Rule 4's sector cap then sets the slate as one company per priority industry, earliest seed (lowest tracking issue) first inside each sector.

- **BMO Bank N.A. — Finance & Insurance, issue #1.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Finance & Insurance name in seed order. Hunts: treasury and commercial card API auth on token issuance, refresh and revocation; mortgage origination funnel PII and session handling across the multi-step application; online/mobile banking MFA fallback and session timeout. WBC: Finance & Insurance is the region's densest priority-industry cluster and BMO runs its US bank from Chicago.
- **AAR Corp. — Manufacturing, issue #7.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Manufacturing name in seed order. Hunts: parts marketplace parameters for cross-tenant inventory and pricing leaks; MRO EDI gateway certificate and order-injection checks; investor-site CMS upload path and third-party embeds. WBC: Aviation MRO anchors the region's manufacturing base and runs on partner-facing EDI.
- **BNSF — Transportation, Distribution & Logistics, issue #10.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Transportation name in seed order. Hunts: shipment tracking waybill enumeration across customers; EDI gateway credential and mTLS posture on the public endpoint; intermodal booking rate and quote tampering. WBC: Freight rail is the distribution backbone the region sells to logistics tenants.
- **ComEd — Clean Energy, issue #13.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Clean Energy name in seed order. Hunts: unauthenticated outage reporting and address-to-account enumeration; my-account billing session and guest pay-link flows; DER/interconnection portal uploads and applicant identity. WBC: Grid reliability is the clean-energy bet's prerequisite, and outage data is public infrastructure signal.
- **PsiQuantum — Quantum, issue #16.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`. Hunts: partner and researcher portal invite-token and role escalation; cloud quantum access API key issuance and job-queue isolation; published SDK and docs dependency integrity. WBC: Quantum is a named Chicago 2050 big bet, and the state's quantum campus is the anchor.

**Strongest company skipped:** Bank of America (issue #2) — identical `last_swarmed: never`, `swarm_count: 0` and a three-item scoped surface, held out only because BMO took the single Finance & Insurance slot in the sector spread.
