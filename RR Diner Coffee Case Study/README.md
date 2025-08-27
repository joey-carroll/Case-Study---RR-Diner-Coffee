# RR Diner Coffee — Tier 3 (Completed)

This repo contains the completed Tier 3 decision-tree case study. The notebook cleans the data, performs one‑hot encoding, splits train/test, builds four trees (entropy/gini ± max_depth=3), evaluates them, and finishes with a Random Forest. It also predicts Hidden Farm coffee buyers for rows with null `Decision` and calculates the overall buy rate.

## Files
- `RR Diner Coffee - Tier 3 (Completed) - Joey.ipynb` — executed notebook with all answers filled.
- `data/RRDinerCoffeeData.csv` — dataset used by the notebook.
- `requirements.txt` — minimal Python deps.

## Key results (test set)
- Entropy (no depth): accuracy 0.992, balanced 0.988
- Gini (no depth): accuracy 0.983, balanced 0.981
- Entropy (max_depth=3): accuracy 0.908, balanced 0.866
- Gini (max_depth=3): accuracy 0.975, balanced 0.969
- Random Forest (max_depth=5, n_estimators=300): accuracy 0.966, balanced 0.957

## Deal decision
- Known YES (survey): 303
- Predicted YES (null-Decision rows): 183
- Total YES: 486 of 702 → **69.23%** of surveyed customers would buy Hidden Farm.
- Threshold: 70%. **Decision: do not proceed with the deal** (falls just below the target).

> To rerun: open the notebook and `Run All`. The data path is `./data/RRDinerCoffeeData.csv`.
