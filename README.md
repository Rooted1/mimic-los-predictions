# Predicting Hospital Length of Stay with XGBoost + SHAP

A self-contained tutorial notebook that predicts hospital length of stay
(LOS) at admission time using structured MIMIC-III data, and explains
individual predictions with SHAP.

## What this is

- **Task**: regression — predict LOS in days from features known at
  admission time.
- **Data**: MIMIC-III `ADMISSIONS`, `PATIENTS`, `DIAGNOSES_ICD` tables only
  (no clinical notes).
- **Models**: Linear Regression baseline, tuned XGBoost as the main model.
- **Explainability**: SHAP summary plot, dependence plot, and individual
  force plot.

## Requirements

- Credentialed PhysioNet access to MIMIC-III (this notebook does not include
  or redistribute any MIMIC data — you must supply your own extracted CSVs).
- Python 3.9+, `pandas`, `numpy`, `scikit-learn`, `xgboost`, `shap`,
  `matplotlib`.
- Designed to run in Google Colab (uses `google.colab.files.upload()`), but
  works locally with a trivial swap to `pd.read_csv('path/to/file.csv')`.

## How to run

1. Open `notebooks/LOS_Prediction_Tutorial.ipynb` in Colab (or locally with
   Jupyter).
2. When prompted, upload `ADMISSIONS.csv`, `PATIENTS.csv`, and
   `DIAGNOSES_ICD.csv` from your own credentialed MIMIC-III extract.
3. Run all cells top to bottom.

## MIMIC-III data use

This project uses MIMIC-III data under the terms of the PhysioNet Credentialed
Health Data License. No raw MIMIC data, row-level patient data, or anything
that could be used to reconstruct it is included in this repository — only
code and aggregate/derived results.

## Limitations

See the final section of the notebook — in short: in-hospital deaths and
newborns are excluded, this is single-hospital-system data, and the
comorbidity feature is a simple diagnosis-code count rather than a validated
severity index.
