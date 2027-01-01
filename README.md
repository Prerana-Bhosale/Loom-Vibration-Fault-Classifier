[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prerana-Bhosale/Loom-Vibration-Fault-Classifier/blob/main/loom_fault_classifier_baseline.ipynb)

# Loom Vibration Fault Classifier

Torodo AI & Machine Learning Internship — Task 2.

This repository contains a reproducible Google Colab notebook for the core task: normalize the technician labels, extract RMS amplitude, peak amplitude and peak/RMS from vibration WAV files, train a Random Forest using an 80:20 stratified split, and report accuracy plus a confusion matrix.

## Start here

1. Download the original task ZIP containing the metadata CSV and WAV files.
2. Open [loom_fault_classifier_baseline.ipynb](loom_fault_classifier_baseline.ipynb) in Google Colab.
3. Run all cells and upload the original ZIP when prompted.
4. Review the accuracy, classification report and confusion matrix.

## Supporting analysis

- [Cleaning log](cleaning_log.md) and [row-level cleaning CSV](cleaning_log.csv)
- [Grouped-fold error review](error_review.md) and [error review CSV](error_review.csv)
- [Predictions for unlabelled recordings](uninspected_predictions.csv)
- [Field notes](field-notes.md)
- [Python dependencies](requirements.txt)

## Extended analysis results

The extended analysis prepared with the project artifacts retained 201 labelled recordings, predicted 6 unlabelled recordings, and logged 18 exclusions. The 80:20 holdout accuracy was 97.56%; shuffled 5-fold CV macro-F1 was 0.964; GroupKFold by loom (4 folds) macro-F1 was 0.818; and the most-frequent baseline macro-F1 was 0.191.

The extended metrics are dataset-specific and should not be confused with a factory-validated result. The dataset covers only 24 looms. GroupKFold is the more conservative estimate for unseen looms. The 15-row error review is feature-based/automated, not a claim that each waveform was manually listened to. Predictions for unlabelled recordings require technician verification.

## Dependencies

Python 3.10+ recommended. Install with:

```bash
pip install -r requirements.txt
```

## Limitations

A random split can overestimate generalization when recordings from the same loom appear in both training and test sets. For deployment, collect more recordings across more looms, validate by loom and time period, inspect false positives/negatives with maintenance experts, and monitor model performance after deployment.


## Task 4 — Model Drift Diagnosis and Monitoring

The Task 4 analysis is published in [`task4-model-drift/`](task4-model-drift/README.md). It includes the root-cause analysis, maintenance decision memo, week-13 monitor report, and a Colab launcher notebook. The complete project ZIP (including data and the full executed notebook) must be uploaded to the launcher when prompted; the ZIP is available in the ChatGPT conversation where this repository was prepared.
