# How long a permit takes in Austin (permit timing dataset)

Calendar days from the day a building application was filed in the City of Austin to the
day the city issued the project's first building permit, for 23,251 projects
first issued 2023-12 through 2026-11 (36 complete months), by project type,
council district and size. Summary statistics only: no permit numbers, addresses or names.

- Tool page: https://markallenlakins.com/tool-permit-time
- Data through: 2026-12-04 (source updated 2026-12-05); tool file built 2026-12-05; CSVs built 2026-12-07
- Windows: last 12 months 2025-12 to 2026-11; prior 12 2024-12 to 2025-11; two years before 2023-12 to 2024-11

## Files

| file | rows | one row is |
|---|---|---|
| `austin_permit_time_by_type_district_size.csv` | 1,386 | one project type x council district (or all) x size band (or any) x 12-month window |
| `austin_permit_time_by_quarter.csv` | 1,452 | one project type x council district (or all) x quarter, any size |
| `austin_permit_time_review_split_last_12_months.csv` | 33 | one project type x segment (review / after review / total), all of Austin, last 12 months |

Columns: `median_days`, `p25_days`, `p75_days` are calendar days (weekends and holidays included);
`same_day_share` is the share issued the day they applied (0 to 1); `projects_n` counts projects
(permits sharing one master permit number are one project); `building_permits_n` counts the building
permits in them. Where `too_few_under_10` is true the cut has under 10 projects and no days are published.
Size bands and their labels are in the file (`size_band` = `any` means all sizes).

## Sources

- City of Austin Open Data Portal, Issued Construction Permits, dataset 3syk-w9eu, https://data.austintexas.gov/d/3syk-w9eu (Austin Development Services). 32,238 rows pulled.
- City of Austin Open Data Portal, Plan Review Cases, dataset n8ck-xkda, https://data.austintexas.gov/d/n8ck-xkda (Austin Development Services). 56,198 rows pulled; source updated 2026-12-05.

## Method (condensed from the tool page)

- Kept: building permits (type BP) in the city classes for each project type (house R-101 new; ADU R-102 new; duplex R-103 new; 3-4 unit C-104 new; apartments C-105 new/shell; mixed use C-106 new/shell; new commercial C-213 and C-318 to C-328 except C-321 new/shell; house addition R-434; house remodel R-435; commercial remodel/finish-out C-1000 to C-1002; commercial addition C-437). Trade permits, parking garages, demolitions and "structures other than buildings" are left out.
- One project, counted once: permits sharing the city's master permit number are one project. A master holding more than one type is counted once, as the first type in this order: apartments, mixed, plex, commercial, duplex, house, adu, com_addition, addition, com_remodel, remodel.
- The days: the project's earliest applied date to the issue date of its first building permit. The applied date on a building permit is the date the plan review application was filed.
- Dropped permits: 465 status void or withdrawn; 9 class or work type outside these project types; 13 accessory structure filed in a housing class; 103 re-permit of an address already counted. A re-permit is the same address and class issued again under a different master permit, for new buildings only. Dropped projects: 3,896 first permit issued before the window; 77 more than ten years from applied to issued.
- Window: projects counted by the month their first permit was issued.
- Figures: the median is the middle project; p25 to p75 is the middle half. Any cut under 10 projects shows its count only. Sizes are the square feet on the permits (for houses, the average house on the plan review).
- Review split: the master permit number is the folder number of the project's case in Plan Review Cases. Where that case's approval date falls between application and first permit, the span is split in two. 20,848 of 23,251 projects match; a case re-approved after a revision, which carries the later date, does not.

## Known gaps

- No review cycles: neither dataset records each review round, the comments, or who was waiting on whom. A long time can be a slow review or a slow answer.
- Not the steps before: zoning, subdivision and site plan cases are separate city cases and are not in these numbers.
- Only issued permits: an application still in review or withdrawn has no issue date and is not counted, so the latest quarter can look faster than it will once slow projects are issued.
- Projects are typed by the class the city filed them under; the ADU class is nearly empty in the last 12 months, so second homes on a lot are mostly not in the ADU numbers.
- 33 projects carry no council district; they are in "all" only.
- A median of past projects is not a schedule for the next one.

## How to cite

Mark Allen Lakins, "how long austin building permits take," https://markallenlakins.com/data#austin-permit-time, accessed [date].

Please also credit the original publisher(s) named under Sources.

## License

These derived files are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). You may copy, share and adapt them, including commercially, if you credit Mark Allen Lakins and link to https://markallenlakins.com/. The source data keeps its own terms (see Source terms below).

Source terms: the City of Austin publishes both datasets (3syk-w9eu and n8ck-xkda) as 'Public Domain U.S. Government'. The city's Open Data Terms of Use (https://data.austintexas.gov/stories/s/ranj-cccq) ask that credit go to both the City of Austin and the source department; the city makes no warranty and asks users not to re-identify individuals.

## Disclaimer

A reading of public records, counted by a script. Not a forecast, not a schedule promise, and not professional, construction or investment advice. Check anything you rely on against the publisher's own record. Provided as is, with no warranty.

Built by a script from the same data files the tool page reads; CSVs built 2026-12-07.
