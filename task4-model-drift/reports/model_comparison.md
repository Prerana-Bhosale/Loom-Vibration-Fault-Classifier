# Time-based model comparison

Training cutoff: end of week 9. Holdout: audited weeks 10–12, 315 readings. Same rows for all three models.

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| Logged v1 | 0.692 | 0.663 |
| v1 after firmware correction | **0.892** | **0.758** |
| Retrained v2 | 0.841 | 0.706 |

V2 training: 772 audited rows through week 9 only (665 normal, 61 bearing_wear, 30 belt_slip, 16 misalignment). No holdout/week-13 leakage.

| Segment | n | Logged v1 acc/F1 | Corrected v1 acc/F1 | v2 acc/F1 |
|---|---:|---:|---:|---:|
| Hall B | 89 | 0.292 / 0.459 | 0.978 / 0.622 | 0.854 / 0.536 |
| RL-9 | 37 | 0.432 / 0.151 | 0.432 / 0.151 | 0.432 / 0.151 |

All 37 RL-9 holdout labels are normal. The models over-predict faults on this segment, but there are no fault-class examples to estimate fault recall. Collect more RL-9 labels. V2 did not beat corrected-input v1; do not promote it.
