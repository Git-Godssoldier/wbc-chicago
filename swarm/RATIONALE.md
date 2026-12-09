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
   chosen, the rule that chose each, and the reasoning. Newest first.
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

_No runs recorded yet._
