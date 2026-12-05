# Weather Forecast Accuracy — Torrevieja, Spain

Generated automatically: **2026-12-05 01:45 UTC**.

## Business question

Which forecast provider is most accurate for daily maximum temperature in Torrevieja at D+3?

## Method

The pipeline stores daily provider forecasts, stores observed daily maximum temperatures, matches `target_date` to the actual observation date, and ranks providers by MAE.

Lower MAE means a more accurate provider for this location and horizon.

## Current result

Best provider so far: **open-meteo** with MAE **0.94°C**.

| Metric | Value |
| --- | --- |
| Providers compared | 3 |
| Completed comparisons | 253 |
| Target-date range | 2026-08-09 → 2026-12-04 |

## Provider ranking

| rank | provider | observations_count | mae_c | bias_c |
| --- | --- | --- | --- | --- |
| 1 | open-meteo | 106 | 0.94 | -0.35 |
| 2 | weatherapi | 40 | 1.03 | -0.82 |
| 3 | openweathermap | 107 | 1.45 | -1.18 |

## Daily wins

| provider | daily_wins |
| --- | --- |
| open-meteo | 65 |
| openweathermap | 31 |
| weatherapi | 11 |

## Public data files

- `reports/data/forecasts.csv`
- `reports/data/actuals.csv`
- `reports/data/evaluation_detailed.csv`
- `reports/data/evaluation_mae.csv`

## Limitations

This result is specific to one location, one forecast horizon, and the available sample size. It should be treated as an empirical local benchmark, not as a universal ranking of weather providers.
