# Where Austin is permitting new homes (housing permits dataset)

New-home building permits issued by the City of Austin, 2023-12 through 2026-11
(36 complete months): homes permitted by month, and by zip code and council district for the
last 12 months (2025-12 to 2026-11) against the 12 before
(2024-12 to 2025-11). Counts only: no permit numbers, addresses, map points or names.

- Tool page: https://markallenlakins.com/tool-permit-pipeline
- Data through: 2026-12-04 (source updated 2026-12-07); tool file built 2026-12-24; CSVs built 2026-12-24

## Files

| file | rows | one row is |
|---|---|---|
| `austin_new_housing_permits_by_month.csv` | 36 | one month (by issue date) |
| `austin_new_housing_permits_by_zip.csv` | 44 | one zip code |
| `austin_new_housing_permits_by_council_district.csv` | 10 | one council district |

`homes_*` columns are housing units; `trend` is rising or falling when homes moved at least
15% and at least 5 homes, last 12 months against the 12 before, else steady.
`median_days_*` = median days from the permit's applied date (original plan review submittal) to its issue
date, for permits issued that month with both dates.

## Source

- City of Austin Open Data Portal, Issued Construction Permits, dataset 3syk-w9eu, https://data.austintexas.gov/d/3syk-w9eu (Austin Development Services).
- City of Austin Open Data Portal, Affordable Housing Inventory, dataset ifzc-3xz8, https://data.austintexas.gov/d/ifzc-3xz8, read only to check project totals (see method); none of its records are in these files.

## Method (condensed from the tool page)

- Kept: building permits (type BP), work class New or Shell, in five housing classes: R-101 Single Family Houses, R-102 Secondary Apartment, R-103 Two Family Bldgs, C-104 Three & Four Family Bldgs, C-105 Five or More Family Bldgs. Trade permits for the same house are left out.
- Dropped: of 7,157 records pulled, 7,033 are kept (5 temporary shell permit, 21 remodel or addition filed as new, 1 shell permit altering an existing building, 60 status void or withdrawn, 2 elevator-shaft shell permit, 13 accessory structure filed in a housing class, 1 garage filed in a housing class, 1 temporary slab-only permit replaced by the full permits, 1 shell of a building a new permit already counts, 19 re-permit of an address already counted). Of the kept permits, 6,977 were issued in the 36 months.
- One project, counted once: permits sharing the city's master permit number are one project (5,190 in the 36 months). The same address and class issued again later is a re-permit and not counted twice.
- Homes: the permit's housing-units field, corrected where the city record repeats a number or a permit's own description gives fewer homes:
  - a building filed as several fire-area or unit permits that each carry the building total is counted once (85 repeat permits counted 0); where the permits at one building carry different numbers, equal numbers are separate fire areas or phases and each is counted (15 permits);
  - "1 of N unit" townhome permits count one each (20);
  - duplex halves at neighbouring addresses each carrying 2 count 2 once (5 halves counted 0), and a house on the same lot as a duplex is counted beside it (10);
  - where one permit carries the whole project's total, the project is counted at that total (3 projects, 13 permits inside them counted 0), unless the city's Affordable Housing Inventory lists the address at exactly the permits added up, when they are added (8 permits);
  - a permit whose description gives fewer homes in the building than the field ("4 Plex", "Fire Area 2: includes 20 dwelling units") is counted at the description's number (6), and a one-unit house permit carrying 2 beside siblings carrying 1 counts 1 (1).
  - apartment buildings the city files as "Shell" permits are counted like new buildings, in every month; their later finish-out permits are not added, so nothing counts twice. Where a shell's own number was far below its floor permits, the floors' total is used (3).
  Result: 29,158 homes over 36 months, against 30,611 if the field were simply added up. Treat it as close, not exact.
- Areas: a permit's zip and council district come from the city record.

## Known gaps

- A permit is not a home: it is approval to start building. Permits that later expire stay in the count; completions are not recorded.
- One large apartment permit can swing a month or make an area "rising" on its own.
- No developer, sale or rent information. The record names a contractor, not the owner or developer.
- The partial month (2026-12) is not included.
- Permits with no council district are in no district row, so the district rows add to 29,130 homes over 36 months, not 29,158.
- Where an area had 0 homes in the prior 12 months, `homes_change_pct` is blank and `trend` can still read rising.

## How to cite

Mark Allen Lakins, "where austin is permitting new homes," https://markallenlakins.com/data#austin-new-housing-permits, accessed [date].

Please also credit the original publisher(s) named under Source.

## License

These derived files are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). You may copy, share and adapt them, including commercially, if you credit Mark Allen Lakins and link to https://markallenlakins.com/. The source data keeps its own terms (see Source terms below).

Source terms: the City of Austin publishes Issued Construction Permits (3syk-w9eu) as 'Public Domain U.S. Government' and the Affordable Housing Inventory (ifzc-3xz8, Austin Housing) under CC BY-SA 4.0; none of the inventory's records are in these files. The city's Open Data Terms of Use (https://data.austintexas.gov/stories/s/ranj-cccq) ask that credit go to both the City of Austin and the source department; the city makes no warranty and asks users not to re-identify individuals.

## Disclaimer

A reading of public records, counted by a script. Not a forecast, not a schedule promise, and not professional, construction or investment advice. Check anything you rely on against the publisher's own record. Provided as is, with no warranty.

Built by a script from the same data files the tool page reads; CSVs built 2026-12-24.
