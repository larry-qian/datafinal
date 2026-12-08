---
name: modeling-and-eval
description: Reproducible clinical ML modeling, evaluation, and Jupyter notebook standards.
---

# Reproducible Clinical Modeling & Evaluation

## Notebook & Reproducibility Standards
- Pin random seeds (`SEED = 42`) across Python, NumPy, and ML libraries.
- Log Python version, key package versions (`pandas`, `duckdb`, `scikit-learn`, `lightgbm`/`xgboost`), and dataset row counts in Cell 1.
- Keep heavy SQL/feature logic in modular `src/` Python/SQL files imported by the notebook, so the notebook stays clean and re-runnable top-to-bottom (`Restart & Run All` must pass with zero errors).

## Modeling & Metrics
1. **Always Include a Simple Baseline:** Compare tree models (LightGBM / XGBoost / Random Forest) against a regularized Logistic Regression baseline (and, if feasible, a standard clinical score like NEWS2/MEWS).
2. **Required Metrics (with 95% CIs via bootstrapping):**
   - **Discrimination:** AUROC and **AUPRC** (critical because 48h deterioration is typically class-imbalanced).
   - **Calibration:** Brier score + calibration curve (clinical risk models must be well-calibrated, not just rank-ordered).
   - **Clinical Utility:** Sensitivity, Specificity, PPV, NPV at a clinically meaningful threshold (e.g., top 10% risk or 80% sensitivity).
3. **Explainability:** Generate SHAP summary plots or standardized coefficients to verify top predictors make clinical sense (and to catch hidden leakage).
4. **Publication Figures:** Export figures directly from the notebook to `figures/` at 300 DPI (`.png` or `.pdf`) with readable font sizes and colorblind-safe palettes.