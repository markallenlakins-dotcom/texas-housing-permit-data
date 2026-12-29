# New homes since 2015 in Texas' three big metros (housing trend dataset)

Housing units authorized by building permits, every month from 2015-01 to 2026-10 and every
full year 2015 to 2025, for the Austin, Dallas-Fort Worth and Greater
Houston metro areas and for each permit-issuing city and county in them, from the U.S. Census Bureau's
Building Permits Survey. Single-family = units in one-unit buildings; 2+ = units in buildings of two or more.

- Tool page: https://markallenlakins.com/tool-housing-trend
- Data through: 2026-10-31; tool file built 2026-12-12; CSVs built 2026-12-24
- Metros: austin = Austin-Round Rock-San Marcos (Bastrop, Caldwell, Hays, Travis, Williamson); dallas-fort worth = Dallas-Fort Worth-Arlington (Collin, Dallas, Denton, Ellis, Hunt, Johnson, Kaufman, Parker, Rockwall, Tarrant, Wise); greater houston = Houston-Pasadena-The Woodlands (Austin, Brazoria, Chambers, Fort Bend, Galveston, Harris, Liberty, Montgomery, San Jacinto, Waller)

## Files

| file | rows | one row is |
|---|---|---|
| `metro_housing_units_permitted_by_month.csv` | 426 | one metro x month (monthly files) |
| `metro_housing_units_permitted_by_year.csv` | 33 | one metro x full year (annual files) |
| `place_housing_units_permitted_by_month.csv` | 49,700 | one city or county x month (monthly files) |
| `place_housing_units_permitted_by_year.csv` | 3,850 | one city or county x full year (annual files) |

`place_id` is the place identifier the tool reads from the Census Bureau's place files.
`month_status`: reported, estimated by census bureau (imputed), no report and no estimate (the place filed
nothing and the Census Bureau made no estimate), or absent from file. The last two have blank counts, which
are not zero. A blank in the by-year files is not a zero: the place has no row in that year's annual file, or a row with zero months reported and no figure. `single_family_share_reported_not_estimated` is the share of a metro's single-family count
that places reported rather than the Census Bureau estimated. A county row is the unincorporated part of
that county only, so a county row and its cities never overlap.

## Source

- U.S. Census Bureau, Building Permits Survey, https://www.census.gov/construction/bps/; files https://www2.census.gov/econ/bps/Place/South%20Region/soYYMMc.txt (monthly place files), soYYYYa.txt (annual files).

## Method (condensed from the tool page)

- Reads the monthly place files for the South region and the annual place files for each full year, and keeps the places in the Census Bureau's Austin, Dallas-Fort Worth and Houston metro areas (the 2023 county lists, applied to every year, so no city drops out when a boundary changes).
- Single-family and 2+: 2+ adds buildings of two, three to four, and five or more units, so one apartment building can be hundreds of units in one month.
- Monthly vs annual: monthly files are first reports and leave some places out; the annual file carries late reports and replaces estimates. Across 33 metro-years the sum of the months missed the annual file's single-family count by as much as 10.7% (dallas-fort worth, 2023); 450 of 1,314 place-years with 100 single-family units or more in either count missed by over 5%.

## Known gaps

- Permits, not homes: not starts, completions or sales; some permitted homes are never built, and an expired permit stays in the count.
- No addresses, builders or prices; nothing says where in a city the homes are.
- Counties with no unincorporated row in the files (homes built outside the cities there are not counted): austin: Williamson; dallas-fort worth: Collin, Hunt, Parker, Rockwall, Tarrant, Wise; greater houston: Waller.
- A place is its permit office: a city straddling two counties is counted once, under one county.
- The newest two or three months are first reports and get revised.

## How to cite

Mark Allen Lakins, "new homes permitted since 2015 in austin, dallas-fort worth and houston," https://markallenlakins.com/data#texas-metro-housing-permits-2015, accessed [date].

Please also credit the original publisher(s) named under Source.

## License

These derived files are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). You may copy, share and adapt them, including commercially, if you credit Mark Allen Lakins and link to https://markallenlakins.com/. The source data keeps its own terms (see Source terms below).

Source terms: the Building Permits Survey is a work of the U.S. federal government (no U.S. copyright, 17 U.S.C. 105); the Census Bureau asks users to cite it as the source of the original data only (https://www.census.gov/about/policies/citation.html).

## Disclaimer

A reading of public records, counted by a script. Not a forecast, not a schedule promise, and not professional, construction or investment advice. Check anything you rely on against the publisher's own record. Provided as is, with no warranty.

Built by a script from the same data files the tool page reads; CSVs built 2026-12-24.
