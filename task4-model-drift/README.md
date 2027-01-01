# Task 4: Model Drift Diagnosis and Monitoring

**Prerana Bhosale | AI & Machine Learning | TOR-2612-VV0PW8**

This folder contains the Task 4 evidence and decision outputs for the fictional Tantuvi Textiles loom-health model. The full package includes the data, training code, executed analysis notebook and test suite; upload the project ZIP to the Colab launcher below to execute the full notebook and display its charts.

[Open Task 4 Colab launcher](https://colab.research.google.com/github/Prerana-Bhosale/Loom-Vibration-Fault-Classifier/blob/main/task4-model-drift/Task4_Model_Drift_Diagnosis.ipynb)

## Findings

- Hall B: firmware 2.3 from 5 Oct 2026 doubled counts/g while the old gateway conversion remained; amplitude features were doubled and squared-energy features quadrupled.
- Hall C: six RL-9 looms were commissioned on 26 Oct; the reference population contained RL-6 only. Treat this as new-population drift, not a scaling defect.
- Hall A: verified belt-slip labels rose from 1.9% (weeks 1–8) to 24.6% (weeks 9–12) after the 2 Nov belt supplier change. Inspect the belt lot, tension and alignment.
- Hall A: firmware 2.3 was also installed on 30 Nov and creates a separate week-13 scaling alert.

## Model comparison (same 315 audited weeks 10–12 readings)

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| Logged v1 | 0.692 | 0.663 |
| v1 after firmware correction | **0.892** | **0.758** |
| Retrained v2 (trained only through week 9) | 0.841 | 0.706 |

The correction is the major improvement. V2 did not beat corrected-input v1 and is not recommended for production replacement. RL-9 has 37 holdout labels, all normal; this is insufficient to measure RL-9 fault-class recall.

## Monitoring

Week 13 contains 644 unique rows, 9 rows with missing features (1.4%), zero duplicate IDs, and unseen firmware 2.3 / loom model RL-9. PSI levels are screening thresholds: OK <0.10, WATCH 0.10–0.25, ALARM ≥0.25. PSI is not proof of a mechanical fault.

- [Root-cause analysis](root_causes.md)
- [Maintenance decision memo](memo.md)
- [Week 13 monitor report](reports/week13.md)
- [Model comparison](reports/model_comparison.md)

## Reproduce from the full project ZIP

```bash
python -m pip install -r requirements.txt
python model/train_v2.py
python model/evaluate_models.py
python monitor.py --reference data/reference_window.csv --current data/incoming_week13.csv --out reports/week13.md --register data/loom_register.csv
pytest -q
```

Five local pytest tests pass. Confirm the GitHub Actions run after the files are pushed. The scenario is fictional and results are training-dataset-specific, not factory certification.
