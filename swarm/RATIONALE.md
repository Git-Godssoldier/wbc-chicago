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

Five picks, rules 1-5 in order. The 20 notes swarmed 2026-12-10 to 2026-12-13 are inside their 14-day cool-off (free 2026-12-24 to 2026-12-27), leaving exactly five eligible: all `active`, `last_swarmed: never`, `swarm_count: 0`, no priority override, no `swarm-now` label, three scoped surfaces each. Rules 2, 3 and 5 leave all five tied, so the slate is the whole eligible set and rule 4's sector cap never binds. Full hunts are in each note and its issue comment.

- **Cabrera Capital Markets, LLC — Finance & Insurance, issue #6.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`; the roster's only eligible Finance & Insurance note. Hunts: public deal and research portal authentication and cross-client document access; client onboarding form injection, file upload and PII handling; municipal finance microsite CMS uploads and third-party embed integrity. WBC: Finance & Insurance is the region's densest priority-industry cluster, and Cabrera is one of its few minority-owned municipal finance firms with a public client surface.
- **Gensler — Professional Services, issue #25.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`; the only eligible Professional Services note. Hunts: project and portfolio microsite CMS upload paths and deep-link parameter handling; public asset and spec library enumeration for client-only material; client collaboration portal invite-token and cross-project access control. WBC: Professional Services carries the region's design and build economy, and the portfolio microsite is where it advertises itself.
- **SDI Presence, LLC — Digital Tech & AI, issue #20.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`; first Digital Tech & AI note in seed order. Hunts: managed-service and citizen portal authentication and cross-tenant document access; staff augmentation microsite application intake and resume upload handling; public IT support endpoint ticket enumeration and unauthenticated ticket creation. WBC: Digital Tech & AI is the region's fastest-growing priority industry, and SDI's citizen portals are its government-facing layer.
- **Alligatortek — Digital Tech & AI, issue #21.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`; second Digital Tech & AI note in seed order. Hunts: client Salesforce and CRM app guest-user object access and sharing-rule gaps; public web app builds for dependency and client-side secret exposure; partner integration endpoint authentication and cross-partner payload injection. WBC: Small-firm Digital Tech delivery is how the region's mid-market companies get their software built, and Alligatortek is that tier's Salesforce shop.
- **Burwood Group — Digital Tech & AI, issue #22.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`; third Digital Tech & AI note in seed order, taken because the sector cap holds back no company from a waiting sector. Hunts: client cloud and network portal authentication and cross-client inventory visibility; consulting microsite lead-intake and content injection; managed-service endpoint exposure and stale integration credentials. WBC: Managed cloud and network services are the infrastructure layer Digital Tech & AI promises, and the client portal is where that trust is exposed.

**Strongest company skipped:** BMO Bank N.A. (#1), AAR Corp. (#7), BNSF (#10), ComEd (#13) and PsiQuantum (#16) share the earliest cool-off expiry, `last_swarmed: 2026-12-10`, free again 2026-12-24; held out purely by rule 1, not by any ranking.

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

Five picks, rules 1-5 applied in order. The five suggested on 2026-12-10 (BMO Bank N.A., AAR Corp., BNSF, ComEd, PsiQuantum) stay inside their 14-day cool-off until 2026-12-24, so 20 of 25 notes are eligible. All 20 are `status: active` with `last_swarmed: never` and `swarm_count: 0`, none has `priority` above 0 or an issue labelled `swarm-now`, and every note's Scoped surface lists three items, so rules 2, 3 and 5 leave all 20 tied. Rule 4's sector cap sets the slate as one company per priority industry, earliest seed (lowest tracking issue) first inside each sector.

- **Bank of America — Finance & Insurance, issue #2.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Finance & Insurance name in seed order. Full hunts are in the note and its issue comment.
- **Mars Wrigley — Manufacturing, issue #8.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Manufacturing name in seed order. Full hunts are in the note and its issue comment.
- **Link Logistics — Transportation, Distribution & Logistics, issue #11.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Transportation, Distribution & Logistics name in seed order. Full hunts are in the note and its issue comment.
- **Invenergy — Clean Energy, issue #14.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Clean Energy name in seed order. Full hunts are in the note and its issue comment.
- **Salesforce — Digital Tech & AI, issue #17.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Digital Tech & AI name in seed order. Full hunts are in the note and its issue comment.

**Strongest company skipped:** Hyatt Hotels Corporation (issue #23) — identical `last_swarmed: never`, `swarm_count: 0` and a three-item scoped surface, and sixth in seed order after these five; held out only because the slate is five and its sector's slot came up sixth.

### 2026-12-10

Five picks, rules 1-5 applied in order. All 25 notes are `status: active` with `last_swarmed: never` and `swarm_count: 0`, none has `priority` above 0 or an issue labelled `swarm-now`, and every note's Scoped surface lists three items, so rule 3's sort and rule 5's surface tiebreak leave all 25 tied. Rule 4's sector cap then sets the slate as one company per priority industry, earliest seed (lowest tracking issue) first inside each sector.

- **BMO Bank N.A. — Finance & Insurance, issue #1.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Finance & Insurance name in seed order. Full hunts are in the note and its issue comment.
- **AAR Corp. — Manufacturing, issue #7.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Manufacturing name in seed order. Full hunts are in the note and its issue comment.
- **BNSF — Transportation, Distribution & Logistics, issue #10.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Transportation name in seed order. Full hunts are in the note and its issue comment.
- **ComEd — Clean Energy, issue #13.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first Clean Energy name in seed order. Full hunts are in the note and its issue comment.
- **PsiQuantum — Quantum, issue #16.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`. Full hunts are in the note and its issue comment.

**Strongest company skipped:** Bank of America (issue #2) — identical `last_swarmed: never`, `swarm_count: 0` and a three-item scoped surface, held out only because BMO took the single Finance & Insurance slot in the sector spread.
