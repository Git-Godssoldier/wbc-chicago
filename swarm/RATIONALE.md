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

### 2026-12-27

Five picks, rules 1-5 in order. All five were swarmed 2026-12-11 and freed 2026-12-25, so rule 3 took the earliest-expiring batch; no `priority` above 0, no `swarm-now` issue, one pick per sector, so rules 2, 4 and 5 never bound.

- **Bank of America — Finance & Insurance, issue #2.** Rule 3: `last_swarmed: 2026-12-11`, `swarm_count: 1`, 16 days out. Hunts: CashPro payment-initiation idempotency and dual-control approval bypass; rewards points-transfer race and recipient enumeration; sandbox token reuse at the prod boundary. WBC: the densest priority-industry cluster.
- **Mars Wrigley — Manufacturing, issue #8.** Rule 3: `2026-12-11`, `1`, first Manufacturing name freed. Hunts: coupon stacking and gift-card balance reuse; distributor-portal session sharing and credit-limit override; trade-promotion claim dedupe and proof-of-purchase parsing. WBC: CPG anchors the industrial base.
- **Link Logistics — Transportation, Distribution & Logistics, issue #11.** Rule 3: `2026-12-11`, `1`, first Transportation name freed. Hunts: availability API rate and volume exposure; cross-tenant lease-document IDOR and e-signature flow; invoice PDF and remittance-detail tampering. WBC: industrial real estate is the inventory backbone.
- **Invenergy — Clean Energy, issue #14.** Rule 3: `2026-12-11`, `1`, first Clean Energy name freed. Hunts: owner/operator/offtaker role separation in asset operations; unsigned PPA draft exposure; project-portal comment and upload paths writing stored XSS into county pages. WBC: clean energy is the grid-capacity bet.
- **Salesforce — Digital Tech & AI, issue #17.** Rule 3: `2026-12-11`, `1`, first Digital Tech name freed. Hunts: Experience Cloud guest-user Apex and sharing-rule gaps; Commerce Cloud cart and price-book APIs plus OAuth redirect validation; Anypoint contract exposure and token scope. WBC: the fastest-growing priority industry.

**Strongest company skipped:** JPMorgan Chase (#3) — `last_swarmed: 2026-12-12`, `swarm_count: 1`, a day newer than the batch; the slate filled one per sector first.

### 2026-12-26

Five picks, rules 1-5 in order. The five swarmed on 2026-12-10 are 16 days out, past the 14-day cadence, so rule 1 frees them and nothing newer competes: all `active`, `last_swarmed: 2026-12-10`, `swarm_count: 1`, `priority: 0`, three scoped surfaces each, and none of the 25 open tracking issues carries a `swarm-now` label. Rule 3 (least recently swarmed) sets the slate; the five sit in five distinct sectors, so rule 4's cap cannot bind and rule 5 never runs. Full hunts are in each note and its issue comment.

- **BMO Bank N.A. — Finance & Insurance, issue #1.** Rule 3: `2026-12-10`, `1`; earliest expiry in the roster. Hunts: online and mobile banking portals; treasury and commercial card APIs; mortgage origination funnels. WBC: Finance & Insurance is the region's densest priority-industry cluster and BMO runs its US bank from Chicago.
- **AAR Corp. — Manufacturing, issue #7.** Rule 3: `2026-12-10`, `1`; first Manufacturing note in seed order. Hunts: parts marketplace and inventory portals; MRO supply-chain EDI surfaces; investor site. WBC: Aviation MRO anchors the region's manufacturing base and runs on partner-facing EDI.
- **BNSF — Transportation, Distribution & Logistics, issue #10.** Rule 3: `2026-12-10`, `1`; first Transportation note in seed order. Hunts: shipment tracking and EDI; customer rail portals; intermodal booking. WBC: Freight rail is the distribution backbone the region sells to logistics tenants.
- **ComEd — Clean Energy, issue #13.** Rule 3: `2026-12-10`, `1`; first Clean Energy note in seed order. Hunts: outage map and reporting; my-account billing portal; DER and interconnection portals. WBC: Grid reliability is the clean-energy bet's prerequisite, and outage data is public infrastructure signal.
- **PsiQuantum — Quantum, issue #16.** Rule 3: `2026-12-10`, `1`; earliest expiry in the roster. Hunts: researcher and partner portals; cloud quantum access surfaces; public docs and SDKs. WBC: Quantum is a named Chicago 2050 big bet, and the state's quantum campus is the anchor.

**Strongest company skipped:** Bank of America (#2) — `last_swarmed: 2026-12-11`, `swarm_count: 1`, a surface the same size as BMO's, but a day behind it in rule 3; it leads the 2026-12-11 batch (Mars Wrigley #8, Link Logistics #11, Invenergy #14, Salesforce #17), all eligible since 2026-12-25.
### 2026-12-22

No picks: rule 1 empties the slate, all 25 notes in cool-off. Free from 2026-12-24.

### 2026-12-20

No picks: rule 1 empties the slate, all 25 notes in cool-off.

**Strongest company skipped:** BMO Bank N.A. (#1).

### 2026-12-16

No picks. Rule 1 empties the slate: all 25 notes are `active` but inside their 14-day cool-off, `last_swarmed` 2026-12-10 to 2026-12-15, `swarm_count: 1`. No `priority` above 0, no `swarm-now` issue, so rules 2-5 never run and the cadence is not stretched.

Cool-offs expire five at a time from 2026-12-24 (BMO #1, AAR #7, BNSF #10, ComEd #13, PsiQuantum #16), then 2026-12-25, -26, -27, -29; `roster/TOPUPS.md` is how to refill before then.

**Strongest company skipped:** BMO Bank N.A. (#1) — first of the five tied on the earliest expiry, lowest tracking issue.

### 2026-12-15

Five picks, rules 1-5 in order. The 20 notes swarmed 2026-12-10 to 2026-12-13 sat inside their 14-day cool-off, leaving exactly five eligible, all `active` with `last_swarmed: never` and `swarm_count: 0`, so rules 2, 3 and 5 left them tied and rule 4's cap never bound. Full hunts are in each note and its issue comment.

- **Cabrera Capital Markets, LLC — Finance & Insurance, issue #6.** Rule 3 (`never`, `0`; the only eligible Finance note).
- **Gensler — Professional Services, issue #25.** Rule 3 (`never`, `0`; the only eligible Professional Services note).
- **SDI Presence, LLC — Digital Tech & AI, issue #20.** Rule 3 (`never`, `0`; first Digital Tech note in seed order).
- **Alligatortek — Digital Tech & AI, issue #21.** Rule 3 (`never`, `0`; second Digital Tech note in seed order).
- **Burwood Group — Digital Tech & AI, issue #22.** Rule 3 (`never`, `0`; third Digital Tech note in seed order).

**Strongest company skipped:** BMO Bank N.A. (#1), AAR Corp. (#7), BNSF (#10), ComEd (#13) and PsiQuantum (#16) shared the earliest cool-off expiry, `last_swarmed: 2026-12-10`, free again 2026-12-24; held out purely by rule 1, not by any ranking.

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

- **JPMorgan Chase — Finance & Insurance, issue #3.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Finance & Insurance name in seed order. Full hunts are in the note and its issue comment.
- **Freedman Seating Company — Manufacturing, issue #9.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Manufacturing name in seed order. Full hunts are in the note and its issue comment.
- **Eve International Logistics — Transportation, Distribution & Logistics, issue #12.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Transportation name in seed order. Full hunts are in the note and its issue comment.
- **LanzaTech — Clean Energy, issue #15.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Clean Energy name in seed order. Full hunts are in the note and its issue comment.
- **Google — Digital Tech & AI, issue #18.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Digital Tech & AI name in seed order. Full hunts are in the note and its issue comment.

**Strongest company skipped:** Cboe Global Markets (issue #4) — identical `last_swarmed: never`, `swarm_count: 0` and a three-item scoped surface, and the next eligible name in seed order after these five; held out only because JPMorgan Chase took the single Finance & Insurance slot.

### 2026-12-11

Five picks, rules 1-5 in order: 20 of 25 eligible, all `active` with `last_swarmed: never` and `swarm_count: 0`, so rules 2, 3 and 5 left them tied; rule 4 set one company per priority industry, earliest seed first.

- Bank of America — Finance & Insurance, #2. Rule 3 (`never`, `0`).
- Mars Wrigley — Manufacturing, #8. Rule 3 (`never`, `0`).
- Link Logistics — Transportation, Distribution & Logistics, #11. Rule 3 (`never`, `0`).
- Invenergy — Clean Energy, #14. Rule 3 (`never`, `0`).
- Salesforce — Digital Tech & AI, #17. Rule 3 (`never`, `0`).

**Strongest company skipped:** Hyatt Hotels Corporation (#23) — identical `never`/`0`, sixth in seed order.

### 2026-12-10

Five picks, rules 1-5 in order: all 25 notes `active` with `last_swarmed: never` and `swarm_count: 0`, so rules 3 and 5 left them tied; rule 4 set one company per priority industry, earliest seed first.

- BMO Bank N.A. — Finance & Insurance, #1. Rule 3 (`never`, `0`).
- AAR Corp. — Manufacturing, #7. Rule 3 (`never`, `0`).
- BNSF — Transportation, Distribution & Logistics, #10. Rule 3 (`never`, `0`).
- ComEd — Clean Energy, #13. Rule 3 (`never`, `0`).
- PsiQuantum — Quantum, #16. Rule 3 (`never`, `0`).

**Strongest company skipped:** Bank of America (#2) — identical `never`/`0`; BMO took the single Finance & Insurance slot.

_2026-12-10 and 2026-12-11 condensed 2026-12-27 for the 16 KB write cap; full text in git history._
