# Root-cause analysis — evidence and decisions

| First date (IST) | Scope | Features / labels that moved | Stable features | Evidence and classification | Action |
|---|---|---|---|---|---|
| 5 Oct 2026 | Hall B, firmware 2.3 | Mean rms_g: 0.3105 (weeks 1–4) to 0.6326 (week 5); peak and g² band energies also jump | crest_factor, kurtosis, speed_jitter_pct and spectral shape | Vendor bulletin: counts/g changed 4096→8192; fixed gateway conversion doubled g and quadrupled g². Data-pipeline defect. | Correct amplitude ×0.5 and energy ×0.25 after raw-count verification. |
| 26 Oct 2026 | Hall C, six RL-9 looms C-13–C-18 | rms_g rises 0.3048 (weeks 5–7) to 0.3720 (weeks 8–10); running speed and band energies rise | crest_factor, kurtosis, speed_jitter_pct | Register confirms new RL-9s; reference has 40 RL-6 only. New population drift. | Do not rescale away; collect RL-9 technician labels and validate a segment model. |
| 2 Nov 2026 | Hall A, new belt supplier lot | Verified belt-slip labels rise from 5/259 (1.9%) in weeks 1–8 to 31/126 (24.6%) in weeks 9–12 | Aggregate rms_g has no clean upward step | Date aligns with label-rate change; physical belt fault is plausible. Real shop-floor change requiring inspection, not proven by means alone. | Inspect belt lot, tension, alignment and installation. Preserve signal. |
| 30 Nov 2026 | Hall A, firmware 2.3 | Week-13 amplitude and g² energy PSI are extremely high | Crest factor, kurtosis, spectral centroid comparatively stable | Firmware bulletin and Hall A rollout date match. Data-pipeline defect. | Apply verified 0.5 / 0.25 correction separately from belt inspection. |

## Ruled-out or unconfirmed changes

- 14 Sep LED replacement: no aligned abrupt feature signature.
- 21 Sep yarn change: no clean discontinuity on that date; Hall C shift aligns with RL-9 commissioning in week 8.
- 5 Oct gateway v4: coincides with Hall B firmware change; the firmware-specific scaling signature is the actionable cause. Validate gateway parsing with a controlled replay rather than assigning it as sole cause.
- 19 Oct attendance system: unrelated to loom telemetry.
- 16 Nov humidification service: no unique feature signature sufficient to assign causality.
- 8–10 Nov holiday closure: coverage/volume change, not calibration drift.

## Model evidence

On the same 315 audited weeks 10–12 readings: logged v1 accuracy 0.692 / macro-F1 0.663; corrected-input v1 0.892 / 0.758; v2 0.841 / 0.706. V2 used 772 audited rows through week 9 only. The RL-9 segment has 37 audited holdout records, all labelled normal; fault-class recall cannot be estimated.
