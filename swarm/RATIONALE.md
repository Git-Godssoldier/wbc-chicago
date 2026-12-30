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

### 2026-12-30

Five picks, rules 1-5 in order. Ten notes are past cool-off today; the 2026-12-13 batch is the oldest at 17 days out and its five companies span five sectors with only two in Finance & Insurance, so rule 4's cap never binds. Every eligible note is `priority: 0` and none of the 25 open tracking issues carries `swarm-now` (labels are `company`, `security`, `swarm`), so rule 2 never fires; equal three-item surfaces leave rule 5 unused.

- **Cboe Global Markets — Finance & Insurance, issue #4.** Rule 3: `last_swarmed: 2026-12-13`, `swarm_count: 1`, 17 days out and the oldest Finance & Insurance note in the oldest eligible batch. Hunts: market data feeds and FIX gateways — session authentication and per-symbol entitlement checks replayed across sessions; BIDS and member portals — cross-member indication exposure and order-parameter tampering; public data dashboards — unauthenticated query-parameter tampering and bulk export. WBC: Finance & Insurance is the region's densest priority-industry cluster, and exchange-grade market data is the plumbing its trading firms run on.
- **CIBC — Finance & Insurance, issue #5.** Rule 3: `last_swarmed: 2026-12-13`, `swarm_count: 1`, 17 days out and the oldest Finance & Insurance note in the oldest eligible batch. Hunts: US digital banking — session handling and OTP/MFA fallback paths; wealth and investor portals — cross-account document access by unscoped identifier; open banking endpoints — consent scope enforcement and token reuse across consents. WBC: CIBC is the direct-to-consumer edge of the region's banking employment base, where a session bug is customer-visible.
- **Meta — Digital Tech & AI, issue #19.** Rule 3: `last_swarmed: 2026-12-13`, `swarm_count: 1`, 17 days out and the oldest Digital Tech & AI note in the oldest eligible batch. Hunts: Graph API and webhooks — object-level access checks and webhook endpoint hijack; business and ads portals — role escalation across business accounts; OAuth flows — redirect URI validation and token scope creep. WBC: Digital Tech & AI is the region's fastest-growing priority industry, and Graph plus OAuth is the integration layer its smaller firms build on.
- **Hyatt Hotels Corporation — Vibrancy: Sports, Arts & Tourism, issue #23.** Rule 3: `last_swarmed: 2026-12-13`, `swarm_count: 1`, 17 days out and the oldest Vibrancy: Sports, Arts & Tourism note in the oldest eligible batch. Hunts: booking engine and loyalty accounts — rate and award-redemption tampering; World of Hyatt APIs — token scope and cross-account reservation access; property microsites — upload paths and third-party embed integrity. WBC: Vibrancy is the region's visitor economy, and booking plus loyalty is the software it runs on.
- **Jones Lang LaSalle — Professional Services, issue #24.** Rule 3: `last_swarmed: 2026-12-13`, `swarm_count: 1`, 17 days out and the oldest Professional Services note in the oldest eligible batch. Hunts: property listing and tenant apps — cross-tenant lease-document access; research and data portals — unauthenticated report download and enumeration; client reporting surfaces — share-link expiry and counterparty data exposure. WBC: Professional Services is a named priority industry, and client reporting surfaces are where its counterparty data sits.

**Strongest company skipped:** Cabrera Capital Markets, LLC (#6) — `last_swarmed: 2026-12-15`, `swarm_count: 1`, three days newer under rule 3; it leads the 2026-12-15 batch (Cabrera #6, Alligatortek #21, Burwood Group #22, Gensler #25, SDI Presence #20), already eligible and oldest next run — with three Digital Tech & AI names in it, rule 4's cap will set that slate.

### 2026-12-29

Five picks, rules 1-5 in order. Fifteen notes are past cool-off today and the 2026-12-12 batch is the oldest, so rule 3 takes it whole; its five companies sit in five sectors, so rule 4's cap cannot bind. Every eligible note is `priority: 0` and none of the 25 open tracking issues carries a `swarm-now` label, so rule 2 never fires; equal three-item surfaces leave rule 5 unused.

- **Eve International Logistics — Transportation, Distribution & Logistics, issue #12.** Rule 3: `last_swarmed: 2026-12-12`, `swarm_count: 1`, 17 days out and the oldest Transportation note in the oldest eligible batch. Hunts: freight quote-engine rate and accessorial tampering replayed at booking; tracking-number enumeration exposing other shippers' consignments and delivery addresses; customer-portal BOL and customs documents fetched by unscoped ID, plus upload-path injection. WBC: logistics is where the region's rail and intermodal edge becomes white-collar jobs, and the quote-to-portal flow is the software it runs on.
- **Freedman Seating Company — Manufacturing, issue #9.** Rule 3: `last_swarmed: 2026-12-12`, `swarm_count: 1`, 17 days out and the oldest Manufacturing note in the oldest eligible batch. Hunts: configurator saved-configuration IDOR and spec-sheet export parameter tampering; dealer-portal cross-dealer pricing and open-order access; quote-request form injection, attachment handling and the lead-notification mail path. WBC: manufacturing's supplier tier is small firms running exactly these dealer and quote portals, so the exposure is regional rather than enterprise-scale.
- **Google — Digital Tech & AI, issue #18.** Rule 3: `last_swarmed: 2026-12-12`, `swarm_count: 1`, 17 days out and the oldest Digital Tech & AI note in the oldest eligible batch. Hunts: API keys and OAuth client secrets left in published SDK samples; Workspace OAuth consent and callback redirect validation; Cloud console deep-link and project-switch parameter handling for cross-project disclosure. WBC: Digital Tech & AI is the region's fastest-growing priority industry and Google Cloud is the platform its smaller firms build on.
- **JPMorgan Chase — Finance & Insurance, issue #3.** Rule 3: `last_swarmed: 2026-12-12`, `swarm_count: 1`, 17 days out and the oldest Finance & Insurance note in the oldest eligible batch. Hunts: merchant-onboarding API authorization and cross-merchant object access; mobile-web step-up covering OTP fallback paths and deep-link redirect validation; developer sandbox key scope and the sandbox-to-production boundary. WBC: Finance & Insurance is the region's densest priority-industry cluster and JPMorgan Chase runs one of its largest technology and operations presences.
- **LanzaTech — Clean Energy, issue #15.** Rule 3: `last_swarmed: 2026-12-12`, `swarm_count: 1`, 17 days out and the oldest Clean Energy note in the oldest eligible batch. Hunts: partner-portal authentication and cross-plant telemetry isolation; licensing data-room share-link expiry and document access control; investor-site CMS upload paths and third-party embed integrity. WBC: gas-fermentation licensing is one of the region's clean-energy IP exports, and the data room is the asset itself.

**Strongest company skipped:** Cboe Global Markets (#4) — `last_swarmed: 2026-12-13`, `swarm_count: 1`, the same three-item surface a day newer under rule 3; it leads the 2026-12-13 batch (Cboe #4, CIBC #5, Meta #19, Hyatt #23, Jones Lang LaSalle #24), already eligible and oldest next run.

### 2026-12-27

Five picks: Bank of America #2, Mars Wrigley #8, Link Logistics #11, Invenergy #14, Salesforce #17 — rule 3 on the 2026-12-11 batch, one per sector. Skipped: JPMorgan Chase #3, a day newer.

### 2026-12-26

Five picks: BMO Bank N.A. #1, AAR Corp. #7, BNSF #10, ComEd #13, PsiQuantum #16 — rule 3 on the 2026-12-10 batch.

### 2026-12-22

No picks: rule 1 empties the slate, all 25 notes in cool-off. Free from 2026-12-24.

### 2026-12-20

No picks: rule 1 empties the slate, all 25 notes in cool-off.

### 2026-12-16

No picks: all 25 notes inside the 14-day cool-off; expiries ran from 2026-12-24.

### 2026-12-15

Five picks: Cabrera Capital Markets #6, Gensler #25, SDI Presence #20, Alligatortek #21, Burwood Group #22 — the only five eligible, all never swarmed.

### 2026-12-13

Five picks: Cboe #4, CIBC #5, Meta #19, Hyatt #23, Jones Lang LaSalle #24 — rule 4 sector cap set the slate.

### 2026-12-12

Five picks: JPMorgan Chase #3, Freedman Seating #9, Eve International Logistics #12, LanzaTech #15, Google #18 — rule 4, one per priority industry.

### 2026-12-11

Five picks: Bank of America #2, Mars Wrigley #8, Link Logistics #11, Invenergy #14, Salesforce #17 — rule 4 in seed order.

### 2026-12-10

Five picks: BMO Bank N.A. #1, AAR Corp. #7, BNSF #10, ComEd #13, PsiQuantum #16 — rule 4 in seed order.

_2026-12-10 through 2026-12-27 condensed 2026-12-29 for the 16 KB write cap; full text in git history._
