---
name: cohort-and-leakage
description: Cohort construction, 12h observation windowing, 48h deterioration labeling, and temporal leakage prevention.
---

# Cohort Definition & Leakage Prevention

## Temporal Windowing Rules
- **Index Time ($T_0$):** Explicitly define $T_0$ (e.g., hospital `admittime` or ED triage time) and document it in code and text.
- **Observation Window ($[T_0, T_0 + 12\text{h}]$):** Extract vitals, labs, and demographics strictly with `charttime <= T_0 + 12 hours`. Never use `storetime`-only records that reflect post-12h events, and never include discharge diagnoses (`diagnoses_icd`) as predictors—they are coded *after* discharge and cause severe target leakage.
- **Outcome Window ($(T_0 + 12\text{h}, T_0 + 48\text{h}]$):** Define clinical deterioration (e.g., unplanned ICU transfer, in-hospital mortality, or composite endpoint) strictly *after* the 12-hour mark.
- **Exclusions:** Exclude patients who already experienced the outcome, were admitted directly to the ICU, or were discharged/died *before* $T_0 + 12\text{h}$. Log exact counts at every step for a CONSORT-style cohort flow diagram.

## Splitting & Preprocessing
1. **Patient-Level Splits Only:** Split train/validation/test sets by `subject_id` using `GroupShuffleSplit` or `StratifiedGroupKFold`. A patient with multiple admissions (`hadm_id`) must NEVER appear in both train and test.
2. **Fit-on-Train Only:** Fit all scalers, imputers, and encoders strictly on the training fold inside a `scikit-learn` `Pipeline`.
3. **Clinical Outliers & Missingness:** Clip physiologically impossible values (document thresholds) and add missingness indicator flags for labs—in clinical data, whether a lab was ordered is informative.