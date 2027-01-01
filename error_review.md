# Error review

This review summarizes the 15 errors from the grouped out-of-fold evaluation.

The review is **feature-based and automated**: it compares the extracted signal features and predicted/true classes. It does not claim that a person listened to each misclassified waveform. See error_review.csv for the individual rows and notes.

Grouped evaluation is more demanding than a random split because each fold holds out loom identities. Errors may reflect overlap in vibration signatures between fault classes, differences among machines, limited examples, or recording variability.

Recommended next step: manually listen to and inspect the 15 corresponding WAV files with a domain expert, then document whether the original labels remain appropriate.
