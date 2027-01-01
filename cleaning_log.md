# Cleaning and label-normalization log

- Loaded the recording metadata and associated waveform files from the supplied task archive.
- Standardized the four target fault labels into consistent class names.
- Matched metadata entries to available recordings.
- Excluded 18 unusable/incomplete entries; details are recorded in cleaning_log.csv.
- Retained 201 labelled recordings for supervised modelling.
- Kept 6 unlabelled entries for prediction rather than assigning them training labels.
- Extracted 12 signal features per usable recording.

The CSV log is the row-level audit companion. Recheck exclusions against the original audio and field notes before any operational use.
