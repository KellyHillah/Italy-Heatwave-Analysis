# Heatwave Analysis for Italy — Summer 2022

![Python](https://img.shields.io/badge/Python-3.x-blue) ![R](https://img.shields.io/badge/R-4.x-lightblue)

Replication and extension of Ballester et al. (2023) — quantifying excess mortality during the 2022 European heatwave using national-level data for Italy.

---

## Overview

This project combines ERA5 reanalysis temperature data with all-cause weekly mortality records to estimate excess deaths attributable to the summer 2022 heatwave in Italy. A pre-COVID baseline regression model (2015–2019) isolates the heat signal, and a binned scatter plot characterises the underlying mortality–temperature relationship.

---

## Data Sources

- **Temperature** — ERA5 2m surface temperature via the Copernicus CDS API; hourly, 0.25° grid, bounding box `[46, 9, 37, 18.5]`
- **Mortality** — World Mortality Dataset (Karlinsky & Kobak); all-cause weekly deaths, Italy (`ITA`), 2015–2024

---

## Methodology

- Hourly ERA5 data aggregated to daily means, spatially averaged with cosine-latitude weighting, then collapsed to weekly means
- Baseline model estimated on pre-COVID data (`start_date < 2020-03-01`): `mortality ~ year + factor(week)` — captures long-run trend and seasonal pattern
- Excess mortality = observed − predicted for summer 2022 (weeks 22–35)
- Mortality–temperature relationship visualised as a binned scatter plot (10 bins, SE-scaled tangent segments)

---

## Key Result

~**27,525 excess deaths** in Italy over summer 2022. The mortality–temperature curve is U-shaped, with a minimum around 20–23°C, consistent with Ballester et al. (2023).


---

## Requirements

**Python** — `xarray`, `numpy`, `pandas`, `matplotlib`, `cartopy`, `cdsapi`, `statsmodels`, `rpy2`

**R** — `tidyverse`

---

## Reference

Ballester, J. et al. (2023). Heat-related mortality in Europe during the summer of 2022. *Nature Medicine*.
