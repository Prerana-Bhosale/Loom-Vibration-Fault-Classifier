# Week 13 drift monitor report

- Raw and unique rows: **644**; duplicate reading IDs: **0**.
- Rows with at least one missing feature: **9 (1.4%)**.
- Unseen categories: firmware **2.3**; loom model **RL-9**.
- Thresholds: OK <0.10; WATCH 0.10–0.25; ALARM ≥0.25. PSI is a distribution alert, not a mechanical diagnosis.

## Hall A

- Rows: 196; missing-feature rows: 2 (1.0%).
- ALARM: rms_g 12.423; peak_g 10.223; running_speed_hz 0.260; band_low_g2 9.425; band_mid_g2 10.357; band_high_g2 9.181. WATCH: speed_jitter_pct 0.244.
- Prediction mix: NO_SCORE 1.0%; bearing_wear 7.7%; belt_slip 12.8%; misalignment 51.0%; normal 27.6%.
- Summary 1 — drift: 7 features at WATCH/ALARM, led by amplitude and energy.
- Summary 2 — data quality: 2 rows contain missing features.
- Summary 3 — action: verify firmware scaling; inspect belts separately after correcting inputs.

## Hall B

- Rows: 196; missing-feature rows: 1 (0.5%).
- ALARM: rms_g 11.447; peak_g 9.488; band_low_g2 10.310; band_mid_g2 11.294; band_high_g2 9.884.
- Prediction mix: NO_SCORE 0.5%; bearing_wear 10.2%; belt_slip 7.7%; misalignment 55.1%; normal 26.5%.
- Summary 1 — drift: 5 features at ALARM, all amplitude/energy features.
- Summary 2 — data quality: 1 row contains missing features.
- Summary 3 — action: confirm firmware 2.3 conversion and backfill only after raw-count validation.

## Hall C

- Rows: 252; missing-feature rows: 6 (2.4%).
- ALARM: rms_g 0.609; peak_g 0.515; running_speed_hz 0.668; band_low_g2 0.631; band_mid_g2 0.548; band_high_g2 0.339.
- Prediction mix: NO_SCORE 2.4%; belt_slip 1.2%; misalignment 26.2%; normal 70.2%.
- Summary 1 — drift: 6 features at ALARM, including running speed.
- Summary 2 — data quality: 6 rows contain missing features.
- Summary 3 — action: treat as RL-9 population drift; gather technician labels, do not rescale away.
