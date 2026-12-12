# Factory Doctor

A student project exploring five-class machine fault diagnosis from vibration signals and machine metadata. The notebook moves from data checks and signal inspection through feature engineering, model comparisons, and validation limits.

AI assistance was used to organize and review the presentation of the notebook and README. The experiments and historical results come from the project work; they were not rerun during this publication review.

## Files

- `factory-doctor-github.ipynb` — organized exploration and evaluation notebook.
- `docs/EXPERIMENTS.md` — V1–V22 register, including gaps in the surviving experiment record.
- `docs/VALIDATION.md` — reproduction notes and stacking caveat.
- `logs/historical-results.csv` — saved historical metrics, not reproduced results.
- `requirements.txt` — Python dependencies.

The original experimental notebook remains in the local workspace and is intentionally excluded from public Git tracking.

## Data and reproduction

Provide `train_machines.csv`, `test_machines.csv`, `train_vibration.npy`, `test_vibration.npy`, and `bearings.csv` in `data/raw/`, or set `FACTORY_DOCTOR_DATA_DIR` to their directory. Install `requirements.txt` with Python 3.10–3.12 and run `factory-doctor-github.ipynb` from top to bottom. Feature extraction and five-fold training may take time.

Full execution has not been verified in this workspace: the datasets are absent and the updated plots and metrics have not been regenerated. Historical results are labeled separately and are not reproduced measurements.

## Competition sharing

The dataset/task appears consistent with Hack4Hack's Factory Doctor ML Challenge, though the project files do not identify the event. Hack4Hack's [terms](https://hack4hack.com/terms) prohibit sharing code or predictions with other teams in leaderboard/ML challenges. Its [event rules](https://hack4hack.com/hackathons/ml-challenge-qg4o) describe submitting a repository or notebook to organizers for code verification. A public GitHub release is not confirmed as permitted while the no-sharing rule applies; check the event-specific terms or obtain organizer confirmation before making this repository public.

Dataset files, credentials, model artifacts, and submissions are excluded by `.gitignore`. Verify dataset distribution rights before including any data. No files have been committed or pushed.
