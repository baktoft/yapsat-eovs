# yaPSAT EOV data

Daily sea surface temperature, sunrise and sunset times, and static bathymetry for the yaPSAT R package. The annual and static files are available as GitHub release assets. [Releases](https://github.com/baktoft/yapsat-eovs/releases)

## NOAA OISST coverage

Data version `noaa-oisst-v1.0.2` provides daily NOAA OISST, sunrise and sunset from **2017-01-01 through 2025-12-31**, inclusive. All three North Atlantic grids include static bathymetry. [NOAA manifest](https://github.com/baktoft/yapsat-eovs/releases/download/eov-noaa-oisst-v1.0.2/manifest.csv)

| Grid ID | Grid spacing | Longitude × latitude cells |
| --- | ---: | ---: |
| `north_atlantic_1deg` | 1° | 145 × 80 |
| `north_atlantic_0p5deg` | 0.5° | 290 × 160 |
| `north_atlantic_0p25deg` | 0.25° | 580 × 320 |

## Load in yaPSAT

Use a grid ID from the table and specify the desired inclusive date range.

```r
eov <- yaPSAT::getEov(
  grid_id = "north_atlantic_1deg",
  start = "2024-12-30",
  end = "2025-01-02",
  data_version = "noaa-oisst-v1.0.2"
)
```

The manifest lists asset names, inclusive date ranges, and SHA-256 checksums. `getEov()` caches downloaded files locally and checks each data file against the manifest before use.

Daily arrays use longitude × latitude × day order. SST is in degrees Celsius. Sunrise and sunset are fractions of the UTC day, and days without an event contain `NA` for that event. Bathymetry is in metres in longitude × latitude order.

## C3S coverage

Data version `v1.0.4` indexes C3S SST for **2017–2024**, sunrise and sunset for **2017–2025**, and static bathymetry on the 1° grid. Use `data_version = "v1.0.4"` for a deployment with dates covered by the C3S SST series. [C3S manifest](https://github.com/baktoft/yapsat-eovs/releases/download/eov-v1.0.4/manifest.csv)

## Data sources

- NOAA SST was sampled from NOAA OISST v2.1. [NOAA dataset DOI](https://doi.org/10.25921/RE9P-PT57)
- C3S SST was sampled from the Copernicus Marine dataset `C3S-GLO-SST-L4-REP-OBS-SST`. Generated using E.U. Copernicus Marine Service Information. [C3S product DOI](https://doi.org/10.48670/moi-00169)
- Sunrise and sunset were computed from grid coordinates and calendar dates with the R package `suncalc`. [SunCalc](https://cran.r-project.org/package=suncalc)
- Bathymetry was sampled from GLORYS12V1 `deptho`. Generated using E.U. Copernicus Marine Service Information. [GLORYS product DOI](https://doi.org/10.48670/moi-00021)
