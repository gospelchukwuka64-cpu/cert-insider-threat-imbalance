Appendix D evidence files. Run-level values are at the default 0.5 threshold unless stated.
all_runs_summary.csv : one row per run (60). Precision is 0 when a run flags nothing. Report standard deviations use n-1.
threshold_sweep.csv  : a malicious event is flagged when probability >= threshold (the 10-threshold grid of Figure 4.7).
alert_budget.csv     : alerts = alerts_per_day x test days (r4.2 153, r6.2 168); precision_at_budget = malicious_found / alerts.
ensemble_results.csv : rank-average of the members' probabilities (ties averaged); best_single_found = best of the six configurations for that seed and budget.
per_insider_r62.csv  : events_detected = events with probability >= detection_threshold (0.01). configuration 'ctgan' = the files named 'gan'.
Default threshold: an event is flagged at probability >= 0.5 (confirmed against all 60 stored runs).
n_synthetic is the count each run stored. ADASYN differs slightly from the 10% target (383,730 on r4.2; 1,478,867 on r6.2); the other approaches match it exactly.
runtime_s is wall-clock seconds for one run. The r6.2 matrix was interrupted once and completed in a later session, so run times are not comparable across runs.
auc_pr is the value stored by each run. Recomputing it from the saved probability files agrees to within 3e-7 in all 60 runs (largest gap: r4.2 baseline seed 42); no value reported at five decimal places is affected.
The 14 r6.2 runs completed before the interruption took 2.3 to 2.6 times longer than the other 16, in every configuration, so r6.2 run time reflects the session, not the method. r4.2 run times come from one session and are comparable.
Probabilities are saved as float32, and the threshold, budget and ensemble files are computed from those saved arrays. At the default threshold this reproduces all four stored metrics exactly in all 60 runs.
Ensemble found counts follow the single-model rule: alerts beyond the last event with a non-zero score from any member add nothing.
