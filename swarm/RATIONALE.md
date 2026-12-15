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
- **LanzaTech — Clean Energy, issue #15.** Rule 3 (least recently swarmed): `last_swarmed: never`, `swarm_count: 0`, first still-eligible Clean Energy name in seed order. Hunts: partner portal authentication and cross-plant telemetry isolation; licensing data-room document access control and share-link expiry; investor site CMS upload paths and third-party 