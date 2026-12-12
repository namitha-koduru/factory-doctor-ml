# Dataset notes

The notebook expects the files supplied for the Factory Doctor task:

| File | Contents used by the notebook |
| --- | --- |
| `train_machines.csv` | Training metadata and `label` column |
| `test_machines.csv` | Test metadata |
| `train_vibration.npy` | Training vibration waveforms, row-aligned with training metadata |
| `test_vibration.npy` | Test waveforms, row-aligned with test metadata |
| `bearings.csv` | Bearing characteristic-order reference table, inspected for context but not used as a model input |

Put the files in `data/raw/`, or set `FACTORY_DOCTOR_DATA_DIR` to the directory containing them. The notebook checks file presence, row alignment, shapes, and required columns before analysis. It assumes a 2,048 Hz sampling rate and 2,048 samples per waveform, inherited from the supplied task format; confirm these values against the data dictionary before interpreting frequencies.

The dataset used for the local notebook run is stored outside this repository and is excluded from Git. Redistribution rights have not been confirmed, so no data files are included here. Obtain the files from the authorized competition/team workspace and check the [event-specific rules](https://hack4hack.com/hackathons/ml-challenge-qg4o) and [Hack4Hack terms](https://hack4hack.com/terms) before sharing them. The event rules prohibit sharing code or predictions with other teams. Do not upload private test data, predictions, or credentials.
