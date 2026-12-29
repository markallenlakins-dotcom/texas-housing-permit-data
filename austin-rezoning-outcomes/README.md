# Where Austin is rezoning (zoning case outcomes dataset)

Outcomes of every City of Austin zoning case filed since 2015 (2,420 cases):
counts by request type, by year filed and by council district, with approval rates and median days
from filing to council decision. Aggregates only: no case numbers, addresses, request text or names.

- Tool page: https://markallenlakins.com/tool-rezoning-austin
- Downloads as of December 2026. The page's map is updated more often than these files, so its counts can be newer.
- Data through: 2026-12-23 (Zoning Cases updated 2026-12-24); tool file built 2026-12-25; CSVs built 2026-12-25
- Council results run through the meeting of 2026-12-03. Minutes read: 255 meetings, 2015-01-29 to 2026-11-19. Minutes not posted yet for 2026-12-03: read from the city's own results page, which the city calls tentative until the minutes are approved. Results pages were also used for 2018-02-15 and 2019-08-22, where no minutes were found on the city's site.

## Files

| file | rows | one row is |
|---|---|---|
| `austin_zoning_cases_by_type.csv` | 10 | one request type, plus an all-types row |
| `austin_zoning_cases_by_year_filed.csv` | 12 | one year filed |
| `austin_zoning_cases_by_council_district.csv` | 10 | one council district |

`approval_rate_pct` = approved / (approved + denied + withdrawn or expired), rounded. Withdrawn
cases count against it on purpose. `median_days_filing_to_decision` is calendar time including
postponements and the applicant's own delays. `decided` = approved + denied + withdrawn or expired.

## The files and the page

All three files use the same groups, with the same names, as the "show" switches above the page's map, and
in every row the ten groups add up to `cases`. The files count every case the page's data held on 2026-12-25, and
every number in this section is from that date. The page opens with three of the ten groups switched off: open
folder not counted (96), approved on file with no vote found (32) and capitol view height
case (133), 261 cases in all. So a total in a file can be higher than what the page shows at first: on that date
council district 1 was 319 cases here and 285 on the page until those three are switched on. The page's rates and
medians are not affected, because none of the three is a decided case.

## Sources

- City of Austin Open Data Portal, Zoning Cases, dataset edir-dcnf, https://data.austintexas.gov/d/edir-dcnf (Austin Planning).
- City of Austin Open Data Portal, Zoning Ordinance, dataset xt8n-xrjg, https://data.austintexas.gov/d/xt8n-xrjg (Austin Planning).
- City of Austin GIS, zoning review case layer, https://services.arcgis.com/0L95CJ0VTaxqcmED/arcgis/rest/services/PLANNINGCADASTRE_zoning_review_case/FeatureServer/0.
- Austin City Council agenda records, https://austintexas.legistar.com/Calendar.aspx, the city clerk's minutes, and the results page of a meeting whose minutes are not posted.

## Method (condensed from the tool page)

- Kept: every folder in Zoning Cases filed since 2015 (3 of them taken out of the city's dataset after council voted on them, and kept here) of case type zoning or neighborhood planning (rezonings, neighborhood plan amendments, historic zoning, PUDs, planned development agreements, capitol view corridor cases, restrictive covenant changes and MUDs).
- Outcomes: four city records are joined on the case number (council minutes, agenda records with 3,232 zoning items, the Zoning Ordinance layer, and the case record with its map layer). Approved = the minutes, or the city's results page where minutes are not posted, show the item adopted (1,735 cases, 13 of them from a results page), or an adopted ordinance for the case is in the ordinance layer (50 more), or the vote was found by hand in council's own papers (14 more, most of them utility districts, whose votes often do not print the case number). Denied = the minutes show a denial or failed motion as the last decision, or the city's status says denied. Unsettled = the city's own records contradict each other on what council did (1); counted neither as approved nor as denied, and in no rate. Withdrawn or expired = withdrawn, expired, aborted, cancelled or void, by the city's status or its own note on the case. Closed, no decision found = closed with no adoption or denial, including cases postponed indefinitely. Approved on file, no vote found = the city's status, map layer or an approval date says approved but no ordinance and no vote was found; never counted as approved. Pending = a numbered case with city or council action in the last 548 days. Just filed, no case number yet = filed in the last 181 days and not numbered by the city; not counted as pending. Open folder, not counted = no action for longer than that, no case number, a hearing postponed indefinitely, or a utility district with no council date found.
- Check: of 1,604 cases with a dated ordinance, the same meeting's minutes read as adopted for 1,553.
- Days to decision: filing date to the date in the ordinance number, else the council meeting that adopted or denied the case; median of 1,806 cases with both dates.

## Known gaps

- No vote detail, readings or conditions: approved with conditions, or to a lesser district than requested, reads as approved.
- Reading minutes by script can miss an item.
- A case the city did not put in its Zoning Cases dataset is not counted, even if council voted on it: some disannexations, and now and then a rezoning.
- Recent years are open: current and last year's rates will move as pending cases are decided.
- 203 cases carry no council district, so the district rows add to 2,217, not 2,420.
- Leave withdrawn cases out and the rate reads about 98%; count every approved-on-file case as approved and it reads about 88%.

## How to cite

Mark Allen Lakins, "how austin zoning cases turn out," https://markallenlakins.com/data#austin-rezoning-outcomes, accessed [date].

Please also credit the original publisher(s) named under Sources.

## License

These derived files are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). You may copy, share and adapt them, including commercially, if you credit Mark Allen Lakins and link to https://markallenlakins.com/. The source data keeps its own terms (see Source terms below).

Source terms: the City of Austin publishes Zoning Cases (edir-dcnf) as 'Public Domain'; Zoning Ordinance (xt8n-xrjg) has no license field and falls under the portal terms' public-domain default; the city's GIS zoning-case layer carries a use disclaimer and no license. Council minutes and agenda records were read only for what council did with each case and when. The city's Open Data Terms of Use (https://data.austintexas.gov/stories/s/ranj-cccq) ask that credit go to both the City of Austin and the source department; the city makes no warranty and asks users not to re-identify individuals.

## Disclaimer

A reading of public records, counted by a script. Not a forecast, not a schedule promise, and not professional, construction or investment advice. Check anything you rely on against the publisher's own record. Provided as is, with no warranty.

Built by a script from the same data files the tool page reads; CSVs built 2026-12-25.
