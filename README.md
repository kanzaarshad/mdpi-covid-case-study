# US COVID-19 Daily Case Forecasting — Case Study

![Python](https://img.shields.io/badge/Python-3.14-blue)
![pandas](https://img.shields.io/badge/pandas-3.0-orange)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

A reproducible time-series forecasting case study on **US daily COVID-19 cases**, built from the Johns Hopkins University CSSE global confirmed-cases dataset. The project cleans the raw cumulative series, derives a 7-day smoothed daily target, constructs supervised learning datasets at multiple forecast horizons, and benchmarks against naive baselines.

**Author:** Kanza Arshad

---

## 📊 Dataset

| Item | Value |
|---|---|
| Source | [JHU CSSE COVID-19 Global Time Series](https://github.com/CSSEGISandData/COVID-19) |
| File | `time_series_covid19_confirmed_global.csv` |
| Coverage | 2020-01-22 → 2023-03-09 (1,143 daily observations) |
| Scope | US national aggregate (single row in global file) |
| Final US cumulative | 103,802,702 cases |

---

## 🔧 Pipeline

1. **Extract** — pull the US row from the JHU global cumulative file (2 ID columns + 1,143 date columns).
2. **Reshape** — pivot wide → long to produce `date`, `cumulative_cases`.
3. **First difference** — compute `daily_cases = C_t − C_(t−1)`; note 1 negative revision (2023-03-05) which is retained for transparency.
4. **Smooth** — apply a 7-day trailing moving average → `smoothed_cases` (the forecasting target). Final: **1,136 rows**, 2020-01-29 → 2023-03-09.
5. **Supervised datasets** — build lag-feature datasets at horizons **h = 1, 7, 14** using 7 lag features (`lag_0 … lag_6`).
6. **Strict train/test split** — split date **2022-07-25**; every training row satisfies `origin_date < split AND target_date < split` (no leakage).
7. **Baselines** — persistence (`ŷ = y_t`) and seasonal-naive (most recent same-weekday observation).

### Split summary

| Horizon | Total rows | Train origins | Test origins |
|---|---|---|---|
| h = 1  | 1,129 | 901 | 227 |
| h = 7  | 1,123 | 895 | 221 |
| h = 14 | 1,116 | 888 | 214 |

---

## 📈 Results — Baseline models

| Horizon | Model | MAE | RMSE | R² | MAE ratio vs persistence |
|---|---|---|---|---|---|
| 1  | persistence    | 2,162.57  | 3,257.62  | 0.98 | 1.00 |
| 1  | seasonal-naive | 10,166.37 | 12,724.25 | 0.75 | 4.70 |
| 7  | persistence    | 7,796.29  | 10,381.55 | 0.79 | 1.00 |
| 7  | seasonal-naive | 10,381.54 | 12,887.88 | 0.67 | 1.33 |
| 14 | persistence    | 10,455.98 | 12,992.51 | 0.58 | 1.00 |
| 14 | seasonal-naive | 14,893.89 | 18,691.91 | 0.12 | 1.42 |

**Takeaway:** persistence dominates seasonal-naive at every horizon; forecast error roughly triples from h=1 to h=14, consistent with the volatility of pandemic waves.

---

## 🗂️ Repository layout
