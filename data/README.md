# Input data

The notebooks expect the files below in this folder, under exactly these names. None of them
are distributed with the repository.

## Gridded data

| File | Dataset | Used by | Source |
|---|---|---|---|
| `GHS_BUILT_V_E2020_GLOBE_R2023A_4326_30ss_V1_0.tif` | GHS built-up volume, 2020, 30 arcsec (WGS84) | 01, 02 | [GHSL](https://human-settlement.emergency.copernicus.eu/download.php?ds=builtV) |
| `GHS_BUILT_S_E2020_GLOBE_R2023A_4326_30ss_V1_0.tif` | GHS built-up surface, 2020, 30 arcsec (WGS84) | 02 | [GHSL](https://human-settlement.emergency.copernicus.eu/download.php) |
| `GHS_BUILT_H_ANBH_E2018_GLOBE_R2023A_4326_3ss_V1_0.tif` | GHS average net building height, 2018, 3 arcsec (WGS84) | 02 | [GHSL](https://human-settlement.emergency.copernicus.eu/download.php?ds=builtH) |
| `VNL_v21_npp_2020_global_vcmslcfg_c202205302300.average_masked.dat.tif` | VIIRS nighttime lights v2.1, 2020 annual average (masked) | 02 | [Earth Observation Group](https://eogdata.mines.edu/products/vnl/) |
| `gpw_v4_population_count_rev11_2020_30_sec.tif` | GPW v4.11 population count, 2020, 30 arcsec | 01, 02 | [NASA SEDAC / Earthdata](https://search.earthdata.nasa.gov/search/granules?p=C3540918004-ESDIS) |

## Tables

| File | Contents | Used by | Source |
|---|---|---|---|
| `pwt110.xlsx` | Penn World Table 11.0 (`cn`, `pl_n`) | 01, 02 | [doi:10.34894/FABVLR](https://doi.org/10.34894/FABVLR) |
| `wealth_account_national_GDP.xls` | World Bank GDP, current US$ (`NY.GDP.MKTP.CD`), with the "Metadata - Countries" sheet | 01 | [World Bank](https://data.worldbank.org/indicator/NY.GDP.MKTP.CD) (Excel download) |
| `Subnational_GDP.xlsx` | Sub-national GDP (sheet `GDP`) | 02 | COMPASS (Paprotny, 2025), [doi:10.5281/zenodo.17572467](https://doi.org/10.5281/zenodo.17572467) |
| `National_exposure_all.xlsx` | Country lookup (sheet `Regions`): ISO codes, names, World Bank income group (FY2025), UN subregion | 01, 02 | COMPASS (Paprotny, 2025), [doi:10.5281/zenodo.17572467](https://doi.org/10.5281/zenodo.17572467) |
## Boundaries (`Admin/`)

| File | Contents | Used by | Source |
|---|---|---|---|
| `Admin/Global_OSM_boundaries_2024_v4.shp` | National boundaries | 01, 02 | COMPASS (Paprotny, 2025), [doi:10.5281/zenodo.17572467](https://doi.org/10.5281/zenodo.17572467) |
| `Admin/OSM_subnational_complete.shp` | Sub-national boundaries, same region codes as `Subnational_GDP.xlsx` | 02 | COMPASS (Paprotny, 2025), [doi:10.5281/zenodo.17572467](https://doi.org/10.5281/zenodo.17572467)  |
| `Admin/naturalearth/ne_10m_land.shp` | Land polygons (map basemap only) | 01 | [Natural Earth](https://www.naturalearthdata.com/downloads/10m-physical-vectors/) |
| `Admin/naturalearth/ne_10m_admin_0_boundary_lines_land.shp` | International borders (map basemap only) | 01 | [Natural Earth](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/) |

## Known data issue

`Subnational_GDP.xlsx` has the values of the Japanese prefectures JP-11 to JP-20 rotated by
two rows. `02_validation.ipynb` corrects this when it loads the file; the correction is
skipped automatically if the rows are not found.
