# Exploratory Data Analysis & Feature Engineering — Cardiovascular Disease Dataset

**USN:** `4SF25CI156`  
**Class / Section:** `3B`  
**Repository Name:** `4SF25CI156_3B`

## Project Overview

This repository contains a clean, reproducible Jupyter Notebook performing Exploratory Data
Analysis (EDA) and Feature Engineering on a real-world clinical dataset of **70,000 patient
examination records** (`cardio_train.csv`). It covers data loading, inspection, data quality
auditing, conservative physiological cleaning, univariate / bivariate / multivariate analysis,
**12 non-redundant engineered features** (zero target leakage), visualisations, and verified CSV
exports.

Every statistic in this README is taken directly from the executed notebook outputs.

## Dataset Source and Attribution

- **File:** `cardio_train.csv` (semicolon-delimited `;`, original file kept unchanged)
- **Source:** [Kaggle — Cardiovascular Disease dataset](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset) (Svetlana Ulianova)
- **Original shape:** **70,000 rows × 13 columns** (6.94 MB in RAM, 2.81 MB on disk)
- **Target balance:** `cardio = 0`: **35,021 (50.0%)**, `cardio = 1`: **34,979 (50.0%)** (`49.97%` positive)

### Original Columns

| Column | Type | Description |
|---|---|---|
| `id` | Identifier | Unique patient record ID (excluded from profile deduplication & modeling) |
| `age` | Objective | Patient age in **days** |
| `gender` | Objective | Coded sex (`1` = Female, `2` = Male — verified via height/smoking stats) |
| `height` | Objective | Height in centimeters (`cm`) |
| `weight` | Objective | Weight in kilograms (`kg`) |
| `ap_hi` | Examination | Systolic blood pressure (`mmHg`) |
| `ap_lo` | Examination | Diastolic blood pressure (`mmHg`) |
| `cholesterol` | Examination | `1`: Normal, `2`: Above normal, `3`: Well above normal |
| `gluc` | Examination | `1`: Normal, `2`: Above normal, `3`: Well above normal |
| `smoke` | Subjective | Binary indicator: smokes (`1`) or not (`0`) |
| `alco` | Subjective | Binary indicator: consumes alcohol (`1`) or not (`0`) |
| `active` | Subjective | Binary indicator: physically active (`1`) or not (`0`) |
| `cardio` | Target | Presence (`1`) or absence (`0`) of cardiovascular disease |

## Objectives

1. Load and inspect the semicolon-delimited CSV dataset with Pandas (shape, columns, dtypes, memory, sample rows).
2. Assess data quality: missing values, duplicates, category validity, impossible physiological values, and IQR outliers.
3. Clean the data with justified, conservative rules while keeping `cardio_train.csv` untouched.
4. Perform univariate, bivariate, and multivariate analysis with clear visualisations.
5. Engineer **12 meaningful, non-redundant, non-leaking features** and validate each one.
6. Document **12 evidence-backed insights** and export verified cleaned and engineered CSV files.

## Technologies Used

Python 3, Pandas (`3.0.6`), NumPy (`2.5.3`), Matplotlib (`3.11.2`), Seaborn (`0.13.2`), Jupyter Notebook (`ipykernel`).

## Repository Contents

| File | Dimensions | Size | Description |
|---|---:|---:|---|
| `Cardiovascular_Disease_EDA_FE.ipynb` | 28 cells (17 code) | 1.56 MB | Simplified, executed notebook with all outputs and 11 inline charts |
| `cardio_train.csv` | 70,000 × 13 | 2.81 MB | Original raw dataset (untouched, `sep=';'`) |
| `cleaned_cardio.csv` | 68,586 × 13 | 2.75 MB | Cleaned dataset after conservative clinical filtering |
| `engineered_cardio.csv` | 68,586 × 25 | 6.41 MB | Cleaned dataset plus 12 engineered features |
| `README.md` | — | — | Project overview, methodology, findings |

## Notebook Structure

1. **Introduction** — overview, problem statement, objectives, dataset source, column dictionary.
2. **Data Loading and Initial Inspection** — raw load (`sep=';'`), shape, memory, head/tail, `info()`, descriptive stats, class counts.
3. **Data Quality Assessment and Cleaning** — missing values, duplicates (incl. conflicting labels), category checks, gender-code verification, physiological validity audit, IQR outliers, conservative filtering, before/after table, integrity checks.
4. **Univariate Analysis** — descriptive stats + skew, histograms, boxplots, categorical bar charts, target pie chart.
5. **Bivariate Analysis** — continuous boxplots & summary vs `cardio`, CVD prevalence bar charts, `ap_hi` vs `ap_lo` and `height` vs `weight` scatter plots.
6. **Multivariate Analysis** — correlation heatmap, `cholesterol × gluc` CVD-rate & count heatmaps.
7. **Feature Engineering** — 12 non-redundant, non-leaking features with validation table and assertions.
8. **Analysis Using Engineered Features** — 4-panel risk-tier charts, `age_group × bp_category` heatmap, engineered feature correlation bar chart, and summary tables.
9. **Key Insights** — 12 evidence-backed findings with exact statistics and section references.
10. **Final Summary** — dimensions table, cleaning & FE value, assumptions/limitations, conclusion.
11. **Export and Verification** — save `cleaned_cardio.csv` and `engineered_cardio.csv` (`index=False`), re-read and verify shapes & zero nulls.

## Cleaning Decisions

| Rule | Rows Removed | Rationale |
|---|---:|---|
| Missing values | 0 | No null cells in the raw dataset. |
| Duplicate clinical profiles (excl. `id`) | 24 | Identical across all 12 clinical/lifestyle/target columns; first occurrence kept. |
| Invalid blood pressure | 1,334 (sequential) | Enforces `ap_hi` in `[70, 250]`, `ap_lo` in `[40, 150]`, and `ap_hi > ap_lo`. Extreme errors (e.g., `-150`, `16020`) are removed rather than guessed via sign flips or dividing by 10. |
| Invalid height / weight | 56 (sequential) | Enforces adult bounds `height` in `[120, 220]` cm and `weight` in `[30, 200]` kg. |
| **Total removed** | **1,414 (2.02%)** | **68,586 rows retained** (`49.48%` CVD-positive vs `49.97%` raw). |

Remaining statistical outliers (e.g., hypertensive or obese patients) are **kept** because they are valid high-risk clinical records.

## Engineered Features (12 Total — Zero Target Leakage)

None of the engineered features reference `cardio`. All 12 passed completeness (`0` missing), dtype, and range checks.

| # | Feature | Calculation / Logic | Purpose |
|---:|---|---|---|
| 1 | `age_years` | `age / 365.25` | Interpretable patient age in years |
| 2 | `bmi` | `weight / (height / 100) ** 2` | Body Mass Index (kg/m²) |
| 3 | `pulse_pressure` | `ap_hi - ap_lo` | Arterial stiffness / pressure gap (mmHg) |
| 4 | `mean_arterial_pressure` | `ap_lo + pulse_pressure / 3` | Average perfusion pressure (mmHg) |
| 5 | `bp_ratio` | `ap_hi / ap_lo` (zero-safe) | Systolic-to-diastolic proportionality |
| 6 | `age_group` | `<40`, `40-49`, `50-59`, `60+` | Decade-based clinical age cohorts |
| 7 | `bmi_category` | WHO bins: Underweight / Normal / Overweight / Obese | Standardized weight risk tiers |
| 8 | `bp_category` | AHA staging: Normal → Hypertensive Crisis | Actionable hypertension severity |
| 9 | `hypertension_flag` | `1` if `ap_hi >= 130` or `ap_lo >= 80` else `0` | AHA Stage 1+ hypertension flag |
| 10 | `lifestyle_risk_score` | `smoke + alco + (1 - active)` (0–3) | Cumulative modifiable lifestyle index |
| 11 | `metabolic_risk_flag` | `1` if `cholesterol >= 2` and `gluc >= 2` else `0` | Combined dyslipidemia + elevated glucose |
| 12 | `clinical_risk_count` | High chol + high gluc + hypertension + obese (0–4) | Multi-factor clinical risk burden |

## Key Findings

1. **Balanced & complete:** 70,000 × 13 raw records (0 missing cells), 49.97% CVD-positive raw → 49.48% after cleaning.
2. **BP data cleaning impact:** Removing 1,414 rows (2.02%) cut `ap_hi` std from **154.01 → 16.68 mmHg** (`ap_lo`: **188.47 → 9.42 mmHg**).
3. **Strongest raw predictors:** `ap_hi` (`r = 0.428`) and `ap_lo` (`r = 0.341`), correlated at `r = 0.735`.
4. **AHA BP staging (nearly 4× jump):** **22.13%** (Normal) → **32.31%** (Elevated) → **38.47%** (Stage 1) → **77.63%** (Stage 2) → **86.64%** (Hypertensive Crisis).
5. **Hypertension flag:** **55.09%** CVD rate when `1` vs **24.63%** when `0`.
6. **Top engineered predictors:** `mean_arterial_pressure` (`r = 0.410`), `pulse_pressure` (`r = 0.337`), and `clinical_risk_count` (`r = 0.288`).
7. **Age progression (nearly 3×):** **23.53%** (`<40`) → **37.50%** (`40-49`) → **51.33%** (`50-59`) → **66.69%** (`60+`).
8. **Cholesterol & glucose:** Cholesterol climbs **43.55% → 59.63% → 76.26%**; glucose climbs **47.56% → 58.85% → 61.79%**; `metabolic_risk_flag == 1` reaches **65.77%** vs **47.73%**.
9. **WHO BMI tiers:** **27.46%** (Underweight) → **39.73%** (Normal) → **50.55%** (Overweight) → **62.47%** (Obese).
10. **Clinical risk count (54-pt spread):** **20.26%** (0) → **43.83%** (1) → **61.04%** (2) → **69.68%** (3) → **74.30%** (4).
11. **Age × BP interaction (>10×):** `<40` with Normal BP is **8.4%** vs **86.9%** (`60+`, Hypertensive Crisis) and **90.5%** (`40-49`, Hypertensive Crisis).
12. **Lifestyle paradox & gender parity:** Inactive patients show higher CVD (**53.28% vs 48.55%**), while self-reported smoking (**46.84% vs 49.73%**) and alcohol (**47.66% vs 49.58%**) appear slightly lower unadjusted; gender rates are nearly equal (**49.22%** Female vs **49.96%** Male).

## Limitations and Assumptions

- Extreme BP corruptions were dropped rather than heuristically rescaled or sign-flipped.
- BP values cluster sharply at multiples of 10 mmHg (digit preference / rounding).
- `17` duplicate feature-vector pairs carry conflicting `cardio` labels; kept conservatively.
- `2` rows with `BMI < 12`, `23` rows with `BMI > 60`, and `2` rows with pulse pressure `< 10 mmHg` remain inside the physiological bounds and are documented.
- Cross-sectional data with no examination dates; calendar time-series analysis is not applicable.
- Observational associations do not imply causality; self-reported lifestyle flags may reflect under-reporting or reverse causation.

## Submission Details

- **Repository:** `4SF25CI156_3B` 
- **USN:** `4SF25CI156`
- **Class / Section:** `3B`
- **Files included** 
  - `Cardiovascular_Disease_EDA_FE.ipynb`
  - `cardio_train.csv`
  - `cleaned_cardio.csv`
  - `engineered_cardio.csv`
  - `README.md`
