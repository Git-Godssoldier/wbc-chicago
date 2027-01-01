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

### 2027-01-01

Four picks, rules 1-5 in order. Five notes are past cool-off today and all five are the 2026-12-15 batch at 17 days out. Rule 4 binds it as last run predicted: three are Digital Tech & AI, so the two-per-sector cap keeps two and the slate is four. Every eligible note is `priority: 0`, no issue carries `swarm-now` (rule 2), and equal surfaces leave rule 5 unused.

- **Cabrera Capital Markets, LLC — Finance & Insurance, issue #6.** Rule 3: `last_swarmed: 2026-12-15`, `swarm_count: 1`, 17 days out and the batch's only Finance & Insurance note. Hunts: deal and research portal authentication and cross-client document access; client onboarding form injection, upload and PII handling; municipal finance microsite CMS uploads and embed integrity. WBC: Finance & Insurance is the region's densest priority-industry cluster, and Cabrera is one of its few minority-owned municipal finance firms with a public client surface.
- **SDI Presence, LLC — Digital Tech & AI, issue #20.** Rules 3-4: `last_swarmed: 2026-12-15`, `swarm_count: 1`, 17 days out and first of the batch's three Digital Tech & AI notes in seed order. Hunts: managed-service and citizen portal authentication and cross-tenant document access; staff augmentation intake and resume upload handling; public IT support ticket enumeration and unauthenticated creation. WBC: Digital Tech & AI is the region's fastest-growing priority industry, and citizen portals are its government-facing layer.
- **Alligatortek — Digital Tech & AI, issue #21.** Rules 3-4: same date and count, second in seed order, taking the last Digital Tech & AI slot. Hunts: client Salesforce and CRM guest-user object access and sharing-rule gaps; public web app builds for dependency and client-side secret exposure; partner integration endpoint authentication and cross-partner payload injection. WBC: small-firm Digital Tech delivery is how the region's mid-market companies get their software built.
- **Gensler — Professional Services, issue #25.** Rule 3: `last_swarmed: 2026-12-15`, `swarm_count: 1`, 17 days out and the batch's only Professional Services note. Hunts: portfolio microsite CMS upload paths and deep-link parameter handling; public asset and spec library enumeration for client-only material; collaboration portal invite-token and cross-project access control. WBC: Professional Services carries the region's design and build economy, and the portfolio microsite is where it advertises itself.

**Strongest company skipped:** Burwood Group (#22) — `last_swarmed: 2026-12-15`, `swarm_count: 1`, 17 days out, third of three Digital Tech & AI notes in seed order, so rule 4's cap drops it; it stays the oldest eligible note and leads the next run.

### 2026-12-30

Five picks, rules 1-5 in order. Ten notes were past cool-off; the 2026-12-13 batch was oldest at 17 days and spans five sectors with only two in Finance & Insurance, so rule 4 never bound; every note is `priority: 0`, no issue carries `swarm-now` and equal surfaces left rule 5 unused. Picks by rule 3, all `last_swarmed: 2026-12-13`, `swarm_count: 1`: Cboe Global Markets #4, CIBC #5, Meta #19, Hyatt Hotels #23, Jones Lang LaSalle #24. Skipped: Cabrera #6, three days newer, leading the 2026-12-15 batch.

### 2026-12-29

Five picks, rules 1-5 in order. Fifteen notes were past cool-off; the 2026-12-12 batch was oldest and spans five sectors, so rule 4 never bound; rule 2 never fired and equal surfaces left rule 5 unused. Picks by rule 3, all `last_swarmed: 2026-12-12`, `swarm_count: 1`: Eve International Logistics #12, Freedman Seating #9, Google #18, JPMorgan Chase #3, LanzaTech #15. Skipped: Cboe #4, a day newer.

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

_2026-12-10 through 2026-12-27 condensed 2026-12-29, then 2026-12-29 and 2026-12-30 condensed 2027-01-01, for the 16 KB write cap; full text in git history._
