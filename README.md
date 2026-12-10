# Insider Threat Detection on Imbalanced Behaviour Logs

A controlled comparison of six class-imbalance handling techniques for
insider-threat detection, evaluated on two versions of the CMU CERT
Insider Threat Test Dataset whose imbalance differs by a factor of 55.

MSc Big Data and Data Science dissertation, Northumbria University, 2026.

## What this does

Published studies evaluate a single imbalance technique, on a single
dataset version, with a single classifier, under protocols that differ
between studies, so their results are not comparable. This project holds
the feature set, classifier, partition and evaluation protocol constant
and varies only the handling technique, across 60 runs.

| | r4.2 | r6.2 |
|---|---|---|
| Events | 5,428,194 | 21,667,330 |
| Malicious events after filtering | 4,993 | 363 |
| Imbalance | 1 : 1,086 | 1 : 59,690 |
| Insiders | 70 | 5 |

Six configurations: no handling, SMOTE, Borderline-SMOTE, ADASYN, CTGAN,
and cost-sensitive weighting. Five seeds each, on both versions.

## Headline findings

- Accuracy exceeded 99.88% for every configuration while detecting almost
  nothing. At the default 0.5 threshold on r6.2, 29 of 30 runs found zero.
- Judged by ranking quality, the order of techniques largely reversed
  between versions (rank correlation −0.60).
- On r4.2 the best technique depended on daily alert capacity; combining
  techniques added up to 58 malicious events at 1,000 alerts a day.
- CTGAN's 42.3% apparent recall on r6.2 belongs to one of two test
  insiders; no configuration detected the other at any threshold.

## Data

Not included here. Obtain the CERT Insider Threat Test Dataset from
Carnegie Mellon University: https://doi.org/10.1184/R1/12841247
(CC BY licence). Versions r4.2 and r6.2 are used.

Note: the repository blocks scripted downloads, returning 403 to
automated requests. The archive must be retrieved through a browser.

## Notebooks

Run in this order. Original filenames are kept, so some numbers repeat.

| Order | Notebook | Purpose |
|---|---|---|
| 1 | `01_dataset_exploration.ipynb` | r4.2 exploration, class distribution, granularity comparison |
| 2 | `02_event_level_features.ipynb` | 24 event-level features, channel merge, web filter |
| 3 | `03_event_level_baseline.ipynb` | Untreated baseline |
| 4 | `04_smote_experiment.ipynb` | SMOTE |
| 5 | `05_borderline_smote_experiment.ipynb` | Borderline-SMOTE |
| 6 | `06_adasyn_experiment.ipynb` | ADASYN |
| 7 | `07_gan_experiment.ipynb` | CTGAN, sampling-ratio sweep |
| 8 | `08_consolidated_comparison.ipynb` | r4.2 comparison across techniques |
| 9 | `05_multiseed_comparison.ipynb` | Full six-configuration matrix, five seeds |
| 10 | `06_threshold_and_budget_analysis.ipynb` | Threshold sweep and alert budgets |
| 11 | `08_ctgan_discrete_column_diagnostic.ipynb` | Discrete-column declaration diagnostic |
| 12 | `09_r6.2_pipeline.ipynb` | r6.2 extraction, filtering, features, experiments |
| 13 | `10_r4.2_rerun.ipynb` | r4.2 re-run on pinned libraries, cross-version analysis |

`superseded/` holds two earlier notebooks using user-level aggregation,
an approach rejected because aggregate features recover the construction
rules of the synthetic dataset rather than learning behavioural anomaly.

## Results

`results/` holds the data behind every figure in the dissertation.

- `all_runs_summary.csv` — 60 rows, one per run
- `threshold_sweep.csv` — 600 rows, ten thresholds
- `alert_budget.csv` — 480 rows, eight daily budgets
- `ensemble_results.csv` — 1,280 rows, all combinations
- `per_insider_r62.csv` — 60 rows, detection per insider
- `verification_log.txt` — 69 checks, all passing, with MD5 fingerprints

## Environment

See `environment.txt`. Versions are pinned: an earlier unpinned run could
not be reproduced, which is documented in the dissertation.

## Licence

Code released under the MIT Licence. The CERT dataset is licensed
separately by Carnegie Mellon University under CC BY.
