# Data Dictionary — `entsoe_clean.csv`

| Column | Type | Unit | Description |
|---|---|---|---|
| `timestamp` | datetime (ISO 8601, UTC) | — | Hourly timestamp of the observation, timezone-aware (`+00:00`). Note: the underlying market data is reported in Central European Time (CET/CEST); as a result the first and last rows of each yearly block appear under the adjacent UTC calendar year when the series is grouped by `timestamp.dt.year`. This is a timezone-labeling artifact, not a data-quality issue — the series itself is a continuous, gap-free hourly sequence. |
| `load_mw` | float | MW | Total system electricity load (demand). |
| `solar_mw` | float | MW | Solar photovoltaic generation. |
| `wind_mw` | float | MW | Wind generation (onshore + offshore combined). |
| `price_eur_mwh` | float | €/MWh | Day-ahead wholesale electricity price. |
| `net_load_mw` | float | MW | Residual load, computed as `max(load_mw - solar_mw - wind_mw, 0)`. |
| `country` | string | — | ISO country code: `DE` (Germany) or `ES` (Spain). |
| `wind_reliability_flag` | string | — | Data-quality flag for the wind series (`OK` for all rows in this release). |

## Coverage

- **Countries:** Germany (DE), Spain (ES)
- **Period:** 1 January 2021 – 31 December 2025 (local time), hourly resolution
- **Rows:** 87,648 (43,824 per country)
- **Missing values:** none
- **Duplicate timestamps:** none
- **Gaps:** none — verified as a continuous hourly sequence per country

## Validation notes

Internal consistency and plausibility checks performed prior to release:

- `net_load_mw` reconciles exactly with `load_mw - solar_mw - wind_mw` (clipped at zero) for every row.
- No negative values in `load_mw`, `solar_mw`, or `wind_mw`.
- Day-ahead price extremes are consistent with documented market events (e.g., the 2022 energy-crisis average for Germany, the EPEX day-ahead price floor of −500 €/MWh, and the December 2024 German "Dunkelflaute" price spike).
- Negative-price hour counts increase over the sample period in both countries, consistent with rising renewable penetration.
- Nighttime solar readings are negligible outside the expected dawn/dusk window in summer months.
