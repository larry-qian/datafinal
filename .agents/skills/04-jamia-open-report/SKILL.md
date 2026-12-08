---
name: jamia-open-report
description: Draft a manuscript conforming to JAMIA Open Brief Communications guidelines.
---

# JAMIA Open Brief Communications Format

## Strict Length & Asset Limits
- **Structured Abstract:** Max **150 words**. Must use exact headings: `Objectives`, `Materials and Methods`, `Results`, `Discussion`, `Conclusion`.
- **Lay Summary:** Max **200 words**, placed before the main text, no citations, define all abbreviations.
- **Main Manuscript:** Max **2,000 words**. Must include `Background and Significance` plus sections matching the abstract headings.
- **Tables & Figures:** Max **2 tables** and **3 figures**. Cite all in numerical order.
  - *Recommended layout:* Table 1 = Cohort Baseline Characteristics (deteriorated vs. non-deteriorated); Table 2 = Model Performance Comparison (AUROC, AUPRC, Brier, 95% CIs). Figure 1 = Cohort Flow Diagram; Figure 2 = ROC/PR & Calibration Curves; Figure 3 = SHAP Feature Importance.
- **Alt Text:** Include a concise alt-text description directly beneath every figure legend.

## Academic & Integrity Guardrails
1. **Zero Fabricated Numbers:** Every metric, sample size, p-value, and CI in the text must be pulled verbatim from saved notebook output JSON/CSV files.
2. **AI Disclosure:** Draft a brief note for the cover letter disclosing local LLM assistance in coding/drafting, as required by JAMIA Open.
3. **Reproducibility Statement:** Reference the exact notebook, environment file (`requirements.txt`/`pyproject.toml`), and PhysioNet credentialing requirement for MIMIC-IV data access.