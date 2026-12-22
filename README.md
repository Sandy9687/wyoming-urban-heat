# Summer surface heat in Cheyenne and Casper, 1985 to 2025

Forty summers of Landsat land surface temperature for Wyoming's two largest cities. Each scene compares built-up land inside the city limits with open grass, shrub and bare land 1 to 6 km outside, so the weather of each day cancels out. A 2021 to 2025 composite maps heat at 30 m and by block group, next to greenness (NDVI) and income. A Leaflet map shows it all.

## Main results

| Result | Cheyenne | Casper |
|---|---|---|
| Usable clear summer scenes, 1985 to 2025 | 458 | 226 |
| Built-up city minus open land, median per scene | −3.1 °C | −2.9 °C |
| Scenes where the city was warmer | 113 of 684 for both cities together (17%) | |
| Trend per decade (95% range) | −0.15 (−0.54 to +0.46), p = 0.59 | −0.25 (−0.71 to +0.11), p = 0.17 |
| Watered green cells (NDVI > 0.5) vs open land, 2021 to 2025 | −5.3 °C | −7.7 °C |
| Block group heat vs NDVI, Spearman rho | −0.48 (48 block groups) | −0.85 (35 block groups) |
| Block group heat vs median household income, rho | −0.15 | −0.41 |

The cities form an "urban cool island": watered lawns and trees stay cooler in the morning sun than dry rangeland.

## Data

| Data | Source | Access |
|---|---|---|
| Surface temperature, red and near-infrared | Landsat 4, 5, 7, 8 and 9 Collection 2 Level-2, Microsoft Planetary Computer | Public, no key |
| Land cover | ESA WorldCover 2021, Microsoft Planetary Computer | Public, no key |
| City limits, block groups | Census TIGER/Line 2023 | Public download |
| Population, income | Census ACS 2019 to 2023 5-year | Census API key, read from a private file outside the repo |

## Run it

1. `pip install -r requirements.txt`
2. Put a Census API key in `../../../.secrets/census_key.txt`, or edit the `KEY` line.
3. Run `urban_heat.ipynb`. It reads about 1,700 Landsat scenes over the network; results are cached in `data/raw/`.
4. Open `index.html`; its data is in `data/data.js` and the two heat images in `data/`.

## Method notes

- Temperature (°C) = value × 0.00341802 + 149 − 273.15. Clouds, dilated clouds, shadows, snow and water are masked with QA_PIXEL bits 0, 1, 3, 4, 5 and 7.
- A scene counts if at least 60% of both the urban and the rural sample are clear. Years need two or more scenes.
- Urban = WorldCover built-up inside city limits; rural = grass, shrub or bare land 1 to 6 km outside. The 2021 land cover mask is used for all years.
- Trends: Theil-Sen slope and Kendall tau. Landsat 5 and 7 have different thermal sensors from Landsat 8 and 9.
- Landsat passes at about 10:30 a.m.; this is surface temperature, not air temperature.
