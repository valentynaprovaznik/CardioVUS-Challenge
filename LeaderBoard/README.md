# CardioVUS Challenge — hidden-test leaderboard

**Computer-Aided Medical Diagnostics (MPA-PRM) · FEEC BUT · 2026/27 · Original evaluation 1 December 2026; KriSeb evaluated 9 December 2026**

**13 student teams evaluated on the same hidden test set (155 variants, including 59 provisionally pathogenic/likely pathogenic reference labels).**

| Rank | Team | Combined S | nDCG@50 | Average precision | Algorithm |
|---:|---|---:|---:|---:|---|
| 1 | **KaneOlise** | **0.999778** | 1.000000 | 0.999444 | Shallow gradient boosting (decision stumps) |
| 2 | **SarcoLinMax** | **0.999440** | 1.000000 | 0.998600 | Four-model ensemble: LR, ExtraTrees, XGBoost, LightGBM |
| 3 | **StisHik** | **0.998799** | 1.000000 | 0.996997 | Evidence-based elastic-net logistic regression |
| 4 | **Cardio_vus** | **0.997667** | 1.000000 | 0.994167 | CatBoost + HistGB + logistic regression ensemble |
| 5 | **zelnicek-vavrousek** | **0.990030** | 0.986118 | 0.995900 | Tuned histogram gradient boosting |
| 6 | **KriSeb** | **0.980234** | 0.985798 | 0.971886 | Logistic regression + HistGB + Random Forest ensemble |
| 7 | **BachOri** | **0.980119** | 0.986262 | 0.970903 | Logistic regression + HistGB with interactions |
| 8 | **Fik&Bejk** | **0.956885** | 0.957847 | 0.955442 | HistGB + logistic regression ensemble |
| 9 | **Eminem** | **0.921188** | 0.939174 | 0.894210 | Logistic regression on engineered features |
| 10 | **AppIV-Bio** | **0.900840** | 0.904060 | 0.896011 | Logistic regression + HistGB ensemble |
| 11 | **Dřez** | **0.886931** | 0.891220 | 0.880497 | Logistic regression + HistGB ensemble |
| 12 | **Seiros-genes** | **0.872859** | 0.877798 | 0.865449 | Tuned CatBoost |
| 13 | **HiJack_CardioVUS** | **0.870192** | 0.867597 | 0.874086 | HistGB with engineered sequence/AF features |

**Winner:** KaneOlise (S = 0.999778). **Top quarter:** places 1–4 (4 of 13). **Upper half:** places 1–7 (7 of 13).

### How to interpret the results

The competition metric is **S = 0.60 × nDCG@50 + 0.40 × Average Precision**, with provisional P/LP variants treated as positive. Higher is better. nDCG@50 rewards placing known-positive examples early in the top-50 review queue; average precision evaluates the complete ranked batch. The table shows computed metrics, **not course grades**.

The 155-variant hidden set is identical for every team; inputs to all algorithms were restricted to the permitted CSV schema. Each team also submitted a separate ranking of all **4,185 VUS**; that VUS set is intentionally **not labeled or benchmark-scored**.

**Scientific limitation:** This is an educational ranking challenge based on **provisional, automatically screened ClinVar-derived labels**, not a clinical classification benchmark. High hidden-test scores do not establish clinical pathogenicity or validate reclassification of VUS.

### Grading and reproducibility

Individual course grades are **not** shown here. The private 0–10-point grade additionally includes reproducibility (15 rubric points), methodology (10) and the report (5), alongside the hidden score (70 × S).

All 13 submitted models generated valid hidden predictions. KriSeb's submitted model was run on the 155 hidden variants and independently reproduced **all 4,185** of its submitted VUS scores exactly, despite a scikit-learn minor-version difference in the instructor environment. Some of the original 12 submissions required compatibility handling; full environment-exact reruns remain advisable for formal appeals.

[**Open the styled leaderboard**](https://valentynaprovaznik.github.io/CardioVUS-Challenge/LeaderBoard/) · [**Download results CSV**](results.csv) · [**Project instructions**](https://github.com/valentynaprovaznik/CardioVUS-Challenge)

*Only team names, summary method descriptions and public performance metrics are published; individual student grades, private repository addresses, model artifacts and hidden reference labels remain private.*
