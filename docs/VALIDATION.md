# Validation and reproducibility

## What the notebook computes

The cleaned notebook loads the five supplied files, extracts time, spectral, harmonic, envelope, bearing-frequency, wavelet, and PSD features, then trains LightGBM, CatBoost, and XGBoost across stratified folds. It emits OOF base probabilities and can create a test submission.

## Stacking caveat

A second CV split over a precomputed level-0 OOF matrix is not sufficient for unbiased level-1 validation. Base predictions for meta-training rows may come from base models trained on labels in the meta-validation fold. The cleaned notebook now labels this historical procedure a development diagnostic and does not call its score leakage-free.

A valid estimate requires nested cross-fitting: for each outer fold, build the complete level-0 OOF training matrix using only the outer-training partition; fit the meta-model on that matrix; then generate outer-validation base probabilities using models trained solely within outer training, and score the untouched outer-validation rows. Any feature selection, calibration, or blend-weight search must also remain inside outer training. The expensive nested procedure has not been run here.

## Reproduction status

This workspace contains no dataset files. Consequently, data schema checks beyond notebook code inspection, feature extraction, dependency compatibility against real inputs, model training, metric reproduction, and submission generation could not be run. Historical values in `logs/historical-results.csv` are copied from saved outputs in the original notebook; they are not reproduced measurements.

## Before claiming results

1. Obtain the exact dataset version and verify its use/distribution terms.
2. Install the declared requirements in a clean Python 3.10–3.12 environment.
3. Set `FACTORY_DOCTOR_DATA_DIR`, restart the kernel, and run the cleaned notebook top-to-bottom.
4. Run nested validation for any stacking generalization claim; report fold scores and aggregate Macro F1, plus class-wise metrics and confusion matrix.
5. Record hardware, package versions, random seeds, dataset checksum, and run date with reproduced metrics.
