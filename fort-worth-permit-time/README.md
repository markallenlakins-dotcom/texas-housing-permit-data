# How long a new-home permit takes in Fort Worth (permit timing dataset)

Calendar days from filing to issue for new single-family house, townhouse and duplex building
permits in the City of Fort Worth, 2026-08 through 2026-11 (4 complete months,
1,549 permits), by home type, zip code and size, with a split by whether the permit
names third-party plan review. Summary statistics only: no permit numbers, addresses or names.

- Tool page: https://markallenlakins.com/tool-permit-time-fort-worth
- Data through: 2026-12-04 (layer updated 2026-12-04); tool file built 2026-12-05; CSVs built 2026-12-07
- Months covered so far: 2026-08, 2026-09, 2026-10, 2026-11. Not yet covered: 2025-12, 2026-01, 2026-02, 2026-03, 2026-04, 2026-05, 2026-06, 2026-07. The series grows to 12 months as monthly snapshots accumulate.

## Files

| file | rows | one row is |
|---|---|---|
| `fort_worth_new_home_permit_time_by_type_zip_size.csv` | 156 | one home type x zip code (or all) x size band (or any), whole window |
| `fort_worth_new_home_permit_time_by_month.csv` | 12 | one home type x month issued, all of Fort Worth |
| `fort_worth_new_home_permit_time_by_review_route.csv` | 96 | one home type x zip code (or all) x review route, any size |

Columns: days are calendar days filing to issue; `share_within_30_days`, `share_over_90_days` and
`same_day_share` are 0 to 1; `permits_n` counts permits (Fort Worth files one building permit per house;
a duplex permit is one building of two units). Where `too_few_under_10` is true the cut has under
10 permits and no days are published.

## Source

- City of Fort Worth open data, CFW Development Permits (https://data.fortworthtexas.gov/; layer https://mapit.fortworthtexas.gov/ags/rest/services/CIVIC/Permits/MapServer/0), filter: Permit_Type 'Residential Building Permit', Permit_SubType 'New'. 9,318 rows read this run.

## Method (condensed from the tool page)

- Kept: residential building permits of subtype New, by use type: house = Single Family Residence or Single Family Residence - Model Home; townhouse = Townhouse; duplex = Duplex. Permits with no use type, three or more units, or triplex/fourplex wording are left out.
- The days: the permit's filing date to its issue date, in calendar days.
- Capturing the issue date: the open data has no issue-date column. While a permit's status is "issued", its status date is the issue date; once the home is finaled that date is replaced. A script takes a snapshot each month and keeps, for every permit seen in status issued, the filing date and that issue date. 3,064 permits captured across 5 snapshots, the first on 2026-10-30. A month counts only when a snapshot was taken within 62 days of its end; a missed snapshot leaves its month out rather than guessing.
- Dropped: 1,734 duplicate rows among the 9,318 read. Of the captured permits issued in the four covered months, 1 re-permit of an address already counted and 1 with 3 or more units. A re-permit is the same address and type issued again; the first issue is kept.
- Third-party review: a permit is in the third-party group when its description names third-party plan review. The data has no field for who reviewed the plans, so the other group may hold some third-party permits too.
- Figures: median and the 25th to 75th percentile; any cut under 10 permits shows its count only.

## Known gaps

- Baseline months and the slow tail: 2026-08, 2026-09, 2026-10 were captured in the first snapshot. When a permit is revised after issue the city marks it issued again and the open data keeps only the later date. A check on the city's permit portal on 2026-10-31 read 10 permits: all 5 under 90 days matched to the day; of 5 over 90 days, 3 were re-issues after a plan revision and 2 were genuinely slow. So in the baseline months `share_over_90_days` is an upper bound. Dropping every house over 90 days would move the house median from 20 to 19 days and the share within 30 days from 70% to 75%.
- No review cycles, comments or who was waiting on whom.
- Not the steps before: platting, zoning and site cases are separate and not counted.
- Only issued permits; new homes only (no apartments, additions, remodels or commercial).
- Short series: 4 months so far. Read it as a first reading, not a trend.

## How to cite

Mark Allen Lakins, "how long fort worth new-home permits take," https://markallenlakins.com/data#fort-worth-permit-time, accessed [date].

Please also credit the original publisher(s) named under Source.

## License

These derived files are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). You may copy, share and adapt them, including commercially, if you credit Mark Allen Lakins and link to https://markallenlakins.com/. The source data keeps its own terms (see Source terms below).

Source terms: the City of Fort Worth licenses the CFW Development Permits layer under CC BY 4.0 (ArcGIS item 12ca73741a5545bf87ead3f9a1c8c0e7, 'CFW Development Permits Points', on data.fortworthtexas.gov); credit: City of Fort Worth Development Services Department. The files here are aggregated and modified from the original records.

## Disclaimer

A reading of public records, counted by a script. Not a forecast, not a schedule promise, and not professional, construction or investment advice. Check anything you rely on against the publisher's own record. Provided as is, with no warranty.

Built by a script from the same data files the tool page reads; CSVs built 2026-12-07.
