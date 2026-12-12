# Experiment register: V1–V22

This register summarizes the experiment families and saved outputs in the local original notebook, which is intentionally excluded from public Git tracking. The source is exploratory and not every cell carries a clean version label; version assignments below follow its labels, variable names, and surrounding sequence. Exact historical values appear in `../logs/historical-results.csv` only where an output was available. Absence of a score means no reliable corresponding saved result was found, not a score of zero.

| Version | Experiment | Outcome recorded in source |
|---|---|---|
| V1 | CatBoost baseline on initial engineered features; model and submission export. | Historical validation recorded; baseline retained. |
| V2 | Advanced harmonic, envelope, and engineered feature expansion for CatBoost. | Historical comparison recorded. |
| V3 | LightGBM on expanded features. | Historical validation recorded; strong tree baseline. |
| V4 | XGBoost alternative on expanded features. | Historical validation recorded; below the best single model in the saved comparison. |
| V5 | Probability blend of CatBoost, LightGBM, and XGBoost with validation-tuned weights. | Saved score matched V3; no measured gain in that run. Weight search on the same validation split risks selection bias. |
| V6 | Optuna/hyperparameter optimization and stratified LightGBM OOF training. | Historical trials and fold metrics saved; optimized candidate did not clearly beat V3 in the recorded summary. |
| V7 | Final LightGBM refit and submission export. | Inference artifact recorded; no independent test labels for scoring. |
| V8 | Follow-on feature/model tuning in the exploratory sequence. | No separately attributable robust metric found. |
| V9 | Further model/feature variation. | No separately attributable robust metric found. |
| V10 | Further model/feature variation. | No separately attributable robust metric found. |
| V11 | Further model/feature variation. | No separately attributable robust metric found. |
| V12 | Further model/feature variation. | No separately attributable robust metric found. |
| V13 | Further model/feature variation. | No separately attributable robust metric found. |
| V14 | Further model/feature variation. | No separately attributable robust metric found. |
| V15 | Further model/feature variation. | No separately attributable robust metric found. |
| V16 | Further model/feature variation. | No separately attributable robust metric found. |
| V17 | Additional signal features (including wavelet/spectral shape), ablation, and denoising investigations. | Saved results mixed; ablation gains were marginal. Denoising/feature work did not establish a repeatable improvement. |
| V18 | Blend/ensemble using saved V6 LightGBM probabilities. | Historical OOF output exists; dependent on previously saved arrays and split alignment. |
| V19 | Level-1 stacking with Logistic Regression and XGBoost alternatives. | Source reports approximately 96.4% for logistic and 96.9964% for XGBoost, but the reported second-level evaluation is not independently unbiased. |
| V20 | Tuned XGBoost meta-classifier with grid-search selection. | Reported 96.3750%; tuned on the same OOF setup, so treat as development-only. |
| V21 | Level-1 LightGBM/CatBoost/XGBoost ensemble and weight search. | Reported 96.4094%; in-sample blend selection on OOF outputs is optimistic and not a final validation estimate. |
| V22 | Ultra feature set adding spectral shape and wavelet statistics, evaluated with LightGBM. | Saved five-fold OOF Macro F1 96.5559%; historical notebook output, not reproduced in this repository. |

## Unsuccessful or inconclusive branches

- Deep-learning vibration models (CNN/other neural experiments) had saved fold results materially below the tree baseline (roughly high-80s to mid-90s in the visible outputs); they were not adopted. The original notebook contains interrupted or partial result blocks, so do not treat every displayed fold as a completed comparable run.
- Feature ablation and denoising experiments produced small changes around the baseline and did not establish a durable improvement.
- The V5 blend did not improve the reported V3 validation result.
- Hyperparameter and blend-weight searches reuse validation/OOF information; their maximum scores are selection diagnostics, not independent confirmation.
- Several early V8–V16 cells are not explicitly labeled in the saved notebook. Their exact hypotheses and outcomes cannot be reconstructed reliably from the surviving version markers; no detailed claims are invented for them.
