# Decision memo — loom-health model drift

**To:** Maintenance Head, Tantuvi Textiles  
**From:** Prerana Bhosale  
**Subject:** Root causes, data repair, model comparison and monitoring

Do not replace v1 with v2 yet. Correct the firmware conversion, inspect Hall A belts, and treat Hall C RL-9 as a new population.

Hall B changed from 5 October 2026, when firmware 2.3 doubled logger counts per g but the gateway retained the old conversion. Mean rms_g rose from 0.3105 in weeks 1–4 to 0.6326 in week 5, with g² energy features also inflated. Hall C changed from 26 October, when six RL-9 looms were commissioned despite an RL-6-only reference. Hall A's new belt supplier lot arrived on 2 November; verified belt-slip labels increased from 1.9% in weeks 1–8 to 24.6% in weeks 9–12. Hall A's firmware 2.3 rollout on 30 November creates a separate week-13 scaling alert.

Correct firmware 2.3 amplitude features by ×0.5 and squared-energy features by ×0.25 for affected Hall A and Hall B records, after validating raw logger counts. On the same 315 audited readings from weeks 10–12, logged v1 scored 69.2% accuracy / 0.663 macro-F1; corrected-input v1 scored 89.2% / 0.758; v2 scored 84.1% / 0.706. V2 was trained on 772 audited readings through week 9 only. It did not beat corrected-input v1 and is not approved for replacement. All 37 RL-9 holdout labels are normal, so fault-class performance is not estimable.

The week-13 monitor found 644 unique readings, 9 rows with missing features (1.4%), no duplicate IDs, and unseen firmware 2.3 and RL-9 categories. Hall A/B show large amplitude and energy PSI alarms consistent with firmware scaling; Hall C shows drift consistent with the new loom family. Run the monitor weekly. PSI thresholds (watch ≥0.10; alarm ≥0.25) are investigation triggers, not fault diagnoses. Assign an owner to review alerts within one working day. Retrain only after a confirmed pipeline/population change and enough fresh technician labels; promote a model only if it beats the corrected baseline on a later untouched time window and relevant segments.
