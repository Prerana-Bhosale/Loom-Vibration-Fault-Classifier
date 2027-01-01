# Field notes

This file preserves the task's field-note context used by the analysis. See the original supplied task ZIP for the authoritative source notes and raw recordings.

The workflow normalizes fault labels before modelling, extracts time-domain and frequency-domain features from vibration signals, and evaluates both ordinary stratified splits and splits grouped by loom identity.

Important interpretation rule: recordings from the same loom can share machine-specific characteristics. A random split may therefore produce an optimistic score. GroupKFold by loom is a more realistic test of performance on an unseen loom.

Do not treat model predictions as maintenance decisions without inspection and validation by qualified personnel.
