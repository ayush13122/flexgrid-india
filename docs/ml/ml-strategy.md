# Machine Learning Strategy — FlexGrid India

**Status:** Milestone 0 Design Specification (Model training starts in M5 after M1–M4 data audit & EDA)  
**Related:** [PRD](../product/PRD.md) | [SRS](../product/SRS.md) | [Testing Strategy](../testing/testing-strategy.md)

---

## 1. Scientific Scope & Lessons from Prior Reference (`Solar-Forecasting`)

FlexGrid India draws data-engineering and validation discipline from the read-only reference repository (`ayush13122/Solar-Forecasting`), while targeting Indian regional grids and Mode B plant scenarios:

1. **Historical Weather Reanalysis != Operational Future Forecast:** NASA POWER and ERA5 provide historical meteorological observations/reanalysis. Models trained using contemporaneous or historical reanalysis covariates evaluate *weather-to-generation mapping* or *retrospective intraday dynamics*—they must **never** be marketed as operational day-ahead forecasts unless wired to an actual numerical weather prediction (NWP) forecast feed.
2. **Weather-Only vs. Intraday Operating-State Separation:** Following `Solar-Forecasting`'s `Model 1` (weather/solar geometry only) vs. `Model 2` (weather + current operating state `T` predicting `T+1`), FlexGrid explicitly labels model input regimes and forecast horizons (`T+1h`, `T+4h`, `T+24h`).
3. **Never Claim Curtailment Prediction Without Verified Labels:** Curtailment prediction models will **only** be built if M1–M4 audits yield reliable, aligned, labelled curtailment targets at matching spatial/temporal granularity. Otherwise, FlexGrid provides **deterministic flexibility/surplus screening** (`simulated`) rather than an unsupported ML curtailment classifier.
4. **Honest Reporting of Validation-to-Confirmatory Gaps:** As demonstrated in `Solar-Forecasting`, gains on rolling validation windows do not always transfer to held-out confirmatory periods due to distribution shift (capacity additions, seasonal/grid changes). FlexGrid logs both rolling-CV and untouched confirmatory holdout metrics.

---

## 2. Candidate ML Use Cases & Conditional Gates

| Use Case ID | Target Variable | Granularity | Prerequisite Gate | Output Classification |
|---|---|---|---|---|
| **ML-01** | Regional Electricity Demand (`MW`) at `T+1h .. T+24h` | Regional / All-India | Mendeley / Grid-India hourly audit passes completeness & unit checks | `estimated` |
| **ML-02** | Regional Solar & Wind Generation (`MW`) | Regional / All-India | Verified hourly RE generation + NASA POWER `UTC` alignment | `estimated` |
| **ML-03** | Plant Intraday AC Power (`MW`/`kW`) at `T+1h` | User Plant (Mode B) | User uploads >= 6 months clean telemetry + site coordinates | `estimated` |
| **ML-04** | Regional Curtailment / Surplus-Risk Indicator | Regional / Daily or Hourly | **Gated:** Only if verified aligned curtailment labels exist in sufficient volume; otherwise disabled in favor of deterministic screening | `estimated` (if gated pass) else `simulated` screening |

---

## 3. Chronological Validation & Leakage Prevention Protocol

Random K-fold shuffling is **strictly prohibited** for all time-series tasks.

```text
|<-------------- Training Window -------------->|<-- Gap -->|<-- Rolling Val Folds -->|<-- Confirmatory Holdout -->|
t0                                              t_train     t_val_start               t_test_start               t_end
```

1. **Expanding / Rolling Origin Cross-Validation:** Multiple chronological folds separated by a purge gap `>= max_horizon` so lag features never bleed across split boundaries.
2. **Strict Confirmatory Holdout:** Final chronological block untouched during hyperparameter tuning and feature selection; `forecast_run` database constraint enforces `train_end_utc < eval_start_utc`.
3. **Leakage Guardrails:**
   - All rolling means, stds, lags, and scalers fit strictly on `t <= forecast_origin`.
   - Target-derived columns (e.g., future net load, same-hour curtailment reports published end-of-day) are forbidden as causal predictors.
   - Automated Pytest leakage tests inject synthetic future spikes at `t+1` and assert predictions at `t` remain bit-identical.

---

## 4. Feature Engineering & Model Progression

1. **Mandatory Naive & Simple Baselines (Must Beat Before Deployment):**
   - **Persistence:** $\\hat{y}_{t+h} = y_t$
   - **Seasonal Persistence (24h / 168h):** $\\hat{y}_{t+h} = y_{t+h-24}$
   - **Ridge / Linear Baseline** with calendar + solar geometry features (`pvlib` solar zenith/azimuth).
2. **Primary Tabular Models:**
   - **LightGBM** & **XGBoost** (`scikit-learn` pipeline wrappers) with cyclical time features (`sin/cos` hour-of-day, day-of-year), lagged generation/demand (`1h, 2h, 3h, 24h, 168h`), ramp features, and historical weather covariates (`GHI`, `T2M`, wind speed, cloud cover where available).
   - **Quantile / Conformal Prediction Intervals** (`P10`, `P50`, `P90`) where uncertainty bands inform conservative BESS reserve sizing.
3. **Evaluation & Explainability:**
   - **Metrics:** `MAE` (`MW`), `RMSE` (`MW`), `nMAE` (% of capacity/peak), `MAPE`/`sMAPE` (masked on daytime/non-zero intervals so zero nighttime solar does not explode denominator), and `R^2` (explicitly annotated as variance explained, not per-record accuracy).
   - **Error Slices:** Evaluate by hour-of-day, season/monsoon, ramp magnitude, and region.
   - **Explainability:** Global and local SHAP feature attributions stored alongside model cards (`forecast_run`).

---

## 5. Forecast Persistence & Scope Architecture

1. **Strict XOR Spatial Scope:** Every `forecast_run` targets **either** a `region_id` (`plant_id IS NULL`, `organization_id IS NULL`, covering `national` / `regional_grid` / `state` granularities) **or** a tenant-owned `plant_id` (`region_id IS NULL`, `organization_id IS NOT NULL`), enforced via PostgreSQL `CHECK` and composite tenant FKs.
2. **Versioned Run Metadata (`forecast_run`):** Records `model_name`, `model_version`, `target_metric`, `horizon_hours`, strict chronological bounds (`train_start_utc < train_end_utc < eval_start_utc <= eval_end_utc`), summary evaluation metrics (`metrics_json`), naive/seasonal baseline metrics (`baseline_metrics_json`), and `feature_list_json`.
3. **Interval Predictions (`forecast_prediction` + Optional Parquet Archive):**
   - Individual interval predictions (`origin_utc`, `target_interval_start_utc`, `horizon_hours`, `split_type` in `['validation', 'confirmatory_test', 'inference']`, `y_pred_p50`, optional `y_pred_p10`/`y_pred_p90`, `y_baseline`, `y_actual`, `unit`) persist in the relational `forecast_prediction` table with `UNIQUE (forecast_run_id, origin_utc, target_interval_start_utc)` for low-latency FastAPI serving, residual slicing, and Power BI evaluation joins.
   - Bulk research experiment arrays or large SHAP matrices (when generated during offline model development) may optionally be archived in versioned Parquet files outside Git and linked via `forecast_run.predictions_storage_uri`.
