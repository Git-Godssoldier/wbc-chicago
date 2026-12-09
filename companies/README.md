# Company ledger

One note per company in the WBC Chicago 2050 roster we track, one GitHub issue each. The morning
routine reads these notes and writes back to them; `../swarm/RATIONALE.md` holds the selection rules.

| # | Company | Sector | Note | Issue |
|---|---|---|---|---|
| 1 | BMO Bank N.A. | Finance & Insurance | [`bmo-bank-na.md`](bmo-bank-na.md) | #1 |
| 2 | Bank of America | Finance & Insurance | [`bank-of-america.md`](bank-of-america.md) | #2 |
| 3 | JPMorgan Chase | Finance & Insurance | [`jpmorgan-chase.md`](jpmorgan-chase.md) | #3 |
| 4 | Cboe Global Markets | Finance & Insurance | [`cboe-global-markets.md`](cboe-global-markets.md) | #4 |
| 5 | CIBC | Finance & Insurance | [`cibc.md`](cibc.md) | #5 |
| 6 | Cabrera Capital Markets, LLC | Finance & Insurance | [`cabrera-capital-markets.md`](cabrera-capital-markets.md) | #6 |
| 7 | AAR Corp. | Manufacturing | [`aar-corp.md`](aar-corp.md) | #7 |
| 8 | Mars Wrigley | Manufacturing | [`mars-wrigley.md`](mars-wrigley.md) | #8 |
| 9 | Freedman Seating Company | Manufacturing | [`freedman-seating.md`](freedman-seating.md) | #9 |
| 10 | BNSF | Transportation, Distribution & Logistics | [`bnsf.md`](bnsf.md) | #10 |
| 11 | Link Logistics | Transportation, Distribution & Logistics | [`link-logistics.md`](link-logistics.md) | #11 |
| 12 | Eve International Logistics | Transportation, Distribution & Logistics | [`eve-international-logistics.md`](eve-international-logistics.md) | #12 |
| 13 | ComEd | Clean Energy | [`comed.md`](comed.md) | #13 |
| 14 | Invenergy | Clean Energy | [`invenergy.md`](invenergy.md) | #14 |
| 15 | LanzaTech | Clean Energy | [`lanzatech.md`](lanzatech.md) | #15 |
| 16 | PsiQuantum | Quantum | [`psiquantum.md`](psiquantum.md) | #16 |
| 17 | Salesforce | Digital Tech & AI | [`salesforce.md`](salesforce.md) | #17 |
| 18 | Google | Digital Tech & AI | [`google.md`](google.md) | #18 |
| 19 | Meta | Digital Tech & AI | [`meta.md`](meta.md) | #19 |
| 20 | SDI Presence, LLC | Digital Tech & AI | [`sdi-presence.md`](sdi-presence.md) | #20 |
| 21 | Alligatortek | Digital Tech & AI | [`alligatortek.md`](alligatortek.md) | #21 |
| 22 | Burwood Group | Digital Tech & AI | [`burwood-group.md`](burwood-group.md) | #22 |
| 23 | Hyatt Hotels Corporation | Vibrancy: Sports, Arts & Tourism | [`hyatt-hotels.md`](hyatt-hotels.md) | #23 |
| 24 | Jones Lang LaSalle | Professional Services | [`jones-lang-lasalle.md`](jones-lang-lasalle.md) | #24 |
| 25 | Gensler | Professional Services | [`gensler.md`](gensler.md) | #25 |

## Frontmatter fields

`last_swarmed` and `swarm_count` drive selection, `cadence_days` is the cool-off before a company
is eligible again, `priority` above zero jumps the queue, and `open_findings` mirrors the checkbox
list on the issue. Set `status: paused` to keep a company out of rotation without closing its issue.

## Growing the roster

The seed is 25 of the 300+ names in the plan. `roster/TOPUPS.md` holds the rest, so a new company
is a note plus an issue, no research required.
