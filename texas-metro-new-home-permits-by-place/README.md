# Where Texas metros are permitting new homes, city by city (place dataset)

Single-family housing units authorized by building permits in each permit-issuing city and county of
the Austin area, Dallas-Fort Worth, Greater Houston and Greater San Antonio, for the latest 12 months
of the U.S. Census Bureau's Building Permits Survey against the 12 months before. City-level counts only.

- the austin area: census metro code(s) 12420 + 41700 (Comal, Guadalupe counties); last 12 = 2025-11 to 2026-10; tool page https://markallenlakins.com/tool-permit-pipeline-austin-metro; tool file built 2026-12-05; CSVs built 2026-12-24
- dallas-fort worth: census metro code(s) 19100; last 12 = 2025-11 to 2026-10; tool page https://markallenlakins.com/tool-permit-pipeline-dallas; tool file built 2026-12-05; CSVs built 2026-12-24
- greater houston: census metro code(s) 26420; last 12 = 2025-11 to 2026-10; tool page https://markallenlakins.com/tool-permit-pipeline-houston; tool file built 2026-12-05; CSVs built 2026-12-24
- greater san antonio: census metro code(s) 41700; last 12 = 2025-11 to 2026-10; tool page https://markallenlakins.com/tool-permit-pipeline-san-antonio; tool file built 2026-12-05; CSVs built 2026-12-24

## Files

| file | rows | one row is |
|---|---|---|
| `texas_metro_new_home_permits_by_place_last_12_months.csv` | 387 | one city or unincorporated county in one metro |

`place_id` is the place identifier the tool reads from the Census Bureau's place files.
`trend` is rising or falling at 15% and 5 homes or more, only for a place
with all 12 prior months in the census files; otherwise steady, or none for a place without them, whose
prior-12-months count and change are blank. `months_reported_*` = how many
of the 12 months the place itself reported; the rest are Census Bureau estimates or absent.
`outside_census_metro_corridor_place` marks comal and guadalupe counties shown with the
Austin area although the Census Bureau files them under its San Antonio metro; they therefore also appear
in the San Antonio rows.

## Source

- U.S. Census Bureau, Building Permits Survey, monthly place files, https://www.census.gov/construction/bps/ (https://www2.census.gov/econ/bps/Place/South%20Region/so{yymm}c.txt).

## Method (condensed from the tool pages)

- Every permit-issuing city in the metro and the unincorporated part of each county that permits there, by month. Single-family = homes in one-unit buildings; the rest are homes in buildings of two or more.
- Where a place didn't report a month, the Census Bureau's estimate for it, if there is one, is in the counts.
- Rising or falling: the last 12 months against the 12 before, only for a place with all 12 prior months in the files, because a missing month is not a zero.
- The tool pages also show a zip-code layer built from city and county permit records. That layer is not in this dataset.

## Known gaps

- Permits, not finished homes; expired permits stay in the count.
- Counties with no unincorporated row in the census files are missing those homes.
- The newest months are first reports and get revised.
- No addresses, builders, buyers or prices.

## How to cite

Mark Allen Lakins, "new-home permits by city in four texas metros," https://markallenlakins.com/data#texas-metro-new-home-permits-by-place, accessed [date].

Please also credit the original publisher(s) named under Source.

## License

These derived files are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). You may copy, share and adapt them, including commercially, if you credit Mark Allen Lakins and link to https://markallenlakins.com/. The source data keeps its own terms (see Source terms below).

Source terms: the Building Permits Survey is a work of the U.S. federal government (no U.S. copyright, 17 U.S.C. 105); the Census Bureau asks users to cite it as the source of the original data only (https://www.census.gov/about/policies/citation.html).

## Disclaimer

A reading of public records, counted by a script. Not a forecast, not a schedule promise, and not professional, construction or investment advice. Check anything you rely on against the publisher's own record. Provided as is, with no warranty.

Built by a script from the same data files the tool page reads; CSVs built 2026-12-24.
