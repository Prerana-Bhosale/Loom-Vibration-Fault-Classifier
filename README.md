# Loom Vibration Fault Classifier

Machine-learning workflow for classifying loom vibration recordings into four fault categories.

## Results

| Evaluation | Result |
|---|---:|
| Labelled recordings retained | 201 |
| Unlabelled recordings predicted | 6 |
| Exclusions recorded | 18 |
| Holdout accuracy (80:20) | 97.56% |
| Shuffled 5-fold CV macro-F1 | 0.964 |
| GroupKFold by loom (4 folds) macro-F1 | 0.818 |
| Most-frequent baseline macro-F1 | 0.191 |

**Interpretation:** the random holdout and shuffled folds indicate strong separation within this dataset. GroupKFold is a more conservative estimate for unseen looms. The data covers only 24 looms and appears synthetic/limited; these scores are not evidence of factory-level validation.

## Repository contents

- `features.csv` — extracted feature table.
- `loom_recordings_sep2026.csv` — recording metadata and labels.
- `cleaning_log.md` / `cleaning_log.csv` — exclusions and normalization notes.
- `error_review.md` / `error_review.csv` — feature-based review of grouped out-of-fold errors.
- `uninspected_predictions.csv` — predictions for unlabelled rows; these are not manually verified.
- `field-notes.md` — supplied cleaning/analysis notes.
- `requirements.txt` — Python dependencies.

The executed notebook is available as a separate downloadable artifact from the project handoff. Upload the original task ZIP in Google Colab to rerun the audio-processing pipeline.

## Reproducibility

Python 3.10+ is recommended. Install dependencies:

```bash
pip install -r requirements.txt
```

The notebook performs label normalization, waveform feature extraction, an 80:20 stratified holdout, confusion-matrix evaluation, shuffled stratified cross-validation, and GroupKFold validation by loom.

## Limitations

- Small dataset and limited number of distinct looms.
- Random splits can overestimate generalization when recordings from the same loom appear in both train and test sets.
- GroupKFold is the more relevant estimate for new looms, but four folds still provide limited statistical certainty.
- The error review is based on extracted signal features, not manual listening to every misclassified WAV.
- Unlabelled predictions require expert/maintenance verification before operational use.

## Task

Torodo AI & Machine Learning Internship — Task 2: Loom Fault Classifier from Vibration Data.
