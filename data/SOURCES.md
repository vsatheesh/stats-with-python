# Data sources

Only datasets whose license allows redistribution are committed to `data/clean/`.
Re-download raw files with `uv run python scripts/fetch_data.py`.

| File | Dataset | Source | License | Fetched | Used in |
|---|---|---|---|---|---|
| `penguins.csv` | Palmer Archipelago (Antarctica) penguin data | https://github.com/allisonhorst/palmerpenguins | CC0 1.0 | 2026-11-21 | Season 1 |
| `nyc_weather.csv` | NOAA GHCN-Daily, station USW00094728 (New York, Central Park), 1951–2025 | https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily | US Government work, public domain | 2026-12-21 | Season 2 |

## Citations
- **Palmer Penguins**: Horst AM, Hill AP, Gorman KB (2020). *palmerpenguins: Palmer Archipelago (Antarctica) penguin data.* R package. doi:10.5281/zenodo.3960218. Data collected by Dr. Kristen Gorman and the Palmer Station LTER.
- **NYC weather**: Menne MJ, Durre I, Korzeniewski B, et al. (2012). *Global Historical Climatology Network – Daily (GHCN-Daily), Version 3.* NOAA National Centers for Environmental Information. doi:10.7289/V5D21VHZ. Station USW00094728, New York Central Park. Cleaned by `scripts/clean_data.py`: 1951–2025 only, metric units, values that failed a NOAA quality check set to missing.
