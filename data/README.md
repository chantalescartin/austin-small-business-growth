# Data

## Included (public)

| File | Source | Notes |
|---|---|---|
| `census_five_counties.csv` | [U.S. Census Bureau, 2023 Nonemployer Statistics](https://www.census.gov/data/datasets/2023/econ/nonemployer-statistics/2023-ns.html), county file `nonemp23co.txt` | Published industry rows and totals for Bastrop, Caldwell, Hays, Travis and Williamson counties. `RCPTOT` is in thousands of dollars. |
| `austin_permits.csv` | [Texas Comptroller, Active Sales Tax Permit Holders](https://data.texas.gov/Government-and-Taxes/Active-Sales-Tax-Permit-Holders/jrea-zgmq/about_data), extract dated September 25, 2026 | Outlets with Austin, TX postal addresses. One row is one taxpayer–outlet pair. The `Taxpayer Number` column holds stable group numbers that replace the real taxpayer numbers. No business names or street addresses. |
| `zip_centers.csv` | [City of Austin GIS, ZIP areas](https://maps.austintexas.gov/gis/rest/Shared/BoundariesGrids_1/MapServer/5) | Centers of the 49 mapped ZIP areas, in Web Mercator kilometres relative to a common origin. |
| `austin_boundary.json` | [City of Austin GIS, jurisdiction boundaries](https://maps.austintexas.gov/arcgis/rest/services/Shared/Property/MapServer/6) | Full-purpose city boundary, simplified for the map, in the same coordinates. Retrieved September 26, 2026. |

## Not included (licensed)

These come from subscription databases (often available through a university library), so they are not shared here. To re-run every cell, save your own exports in `data/licensed/`, which git ignores:

| File | Source | How to recreate it |
|---|---|---|
| `directory_by_zip.tsv` | Data Axle Reference Solutions | Search Austin businesses with annual sales below $500,000 and $500,000–$1 million, verified and unverified, closed businesses excluded. Export the summary by primary NAICS and location ZIP as a tab-delimited file with the columns `Primary Naics`, `Location ZIP Code`, `Record Count`. The original export is from September 25, 2026. |
| `verified_directory_sectors.csv` | Data Axle Reference Solutions | The same search with verified listings only, summed by two-digit NAICS sector (31–33 as `31`, 44–45 as `44`, 48–49 as `48`). Columns `sector`, `count`. |
| `simplyanalytics_employers.csv` | SimplyAnalytics | 2023 employer-establishment counts for the same 49 ZIPs. Columns `zip`, `employer_sites`. Leave a blank where no count is published. |

Without these files, the Census section runs from the public data alone. The ZIP rankings, maps and permit comparisons need `directory_by_zip.tsv`, because the notebook loads the directory and permit tables together.
