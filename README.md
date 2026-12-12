# Factory Doctor

A student machine learning study of five-class machine fault diagnosis using vibration signals and machine metadata. The notebook moves from data checks and signal inspection through feature engineering, syllabus-level models, and stratified cross-validation.

## Dataset and exploration

The local run used 20,000 labeled training rows and 10,000 unlabeled test rows. The training and test waveform arrays each contain 2,048 samples per row. Training metadata and waveforms aligned, all training labels and metadata fields were present, and the training waveforms contained finite values. The data remain outside this repository and are excluded from Git.

Class counts were healthy 5,821, imbalance 3,945, bearing fault 3,675, misalignment 3,553, and looseness 3,006. The largest-to-smallest ratio was 1.94. Median RMS ranged from 0.050 for healthy to 0.138 for imbalance; bearing-fault rows had a higher median spectral centroid (384.8 Hz) than the other classes in this run. These are descriptive summaries, not evidence of causation. No SMOTE was applied; class weighting was used where supported.

The notebook extracts 27 features from metadata and vibration signals, including time statistics, FFT band energy, shaft harmonics, and envelope RMS. It saves waveform, FFT, envelope, wavelet, class distribution, feature distribution/correlation, PCA/LDA, model comparison, confusion matrix, per-class performance, and permutation-importance plots as PNG files in `results/`.

## Cross-validation results

Models were compared using shuffled, stratified five-fold cross-validation with Macro F1 as the selection metric. Preprocessing, feature selection, and dimensionality reduction are fitted within training folds. Values below are fold means; the final column is the fold standard deviation of Macro F1.

The run used Python 3.11.9, NumPy 2.1.1, pandas 2.2.3, Matplotlib 3.9.2, SciPy 1.14.1, PyWavelets 1.8.0, and scikit-learn 1.9.1 with random seed 42.

| Model | Accuracy | Macro precision | Macro recall | Macro F1 | Macro F1 std |
| --- | ---: | ---: | ---: | ---: | ---: |
| Stacking | 0.9339 | 0.9405 | 0.9371 | **0.9387** | 0.0014 |
| Random Forest | 0.9321 | 0.9438 | 0.9318 | 0.9370 | 0.0043 |
| Decision Tree | 0.8706 | 0.8783 | 0.8775 | 0.8779 | 0.0058 |
| Soft Voting | 0.8689 | 0.8920 | 0.8599 | 0.8727 | 0.0035 |
| AdaBoost | 0.8613 | 0.8793 | 0.8573 | 0.8658 | 0.0072 |

Stacking ranked first by mean Macro F1, but its 0.0016 lead over Random Forest is small and fold scores overlap. It is selected by the stated metric, not presented as a decisive improvement. The per-class out-of-fold F1 scores were 0.9036 for healthy, 0.9225 for bearing fault, 0.9434 for imbalance, and 0.9619 for both looseness and misalignment. The confusion matrix most often confused bearing fault (304 rows) and imbalance (212 rows) with healthy.

Permutation importance on the first Stacking validation fold ranked harmonic 2, harmonic 4, harmonic 5, and spectral centroid highest. This is a single-fold diagnostic; detailed fold scores, class metrics, confusion matrices, and importance values are saved in `results/`.

![Five-fold model comparison](results/model_comparison.png)

![Stacking out-of-fold confusion matrix](results/confusion_matrix.png)

These are reproduced training cross-validation results, not scores on the unlabeled competition test set. Historical hackathon results remain separately recorded in `results/historical_hackathon_metrics.csv` and `docs/EXPERIMENTS.md`; they are not results of this simplified notebook.

## Run the notebook

Install `requirements.txt`, place authorized dataset files under `data/raw/` or set `FACTORY_DOCTOR_DATA_DIR` to their directory, and run `factory-doctor.ipynb` from top to bottom. The notebook expects `train_machines.csv`, `test_machines.csv`, `train_vibration.npy`, `test_vibration.npy`, and `bearings.csv`; see [dataset notes](docs/DATASET.md). A successful run regenerates the plots and CSV metrics under `results/`.

Dataset redistribution permission has not been confirmed, so no dataset files are included. The [Hack4Hack ML Challenge rules](https://hack4hack.com/hackathons/ml-challenge-qg4o) prohibit sharing code or predictions with other teams; check the event rules before sharing competition work. The original experimental notebook and advanced implementation backup remain local and excluded from Git. AI assistance was used to prepare the simplified notebook and repository presentation.
