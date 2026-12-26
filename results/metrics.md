# Evaluation results

All numbers come from the saved outputs of `notebooks/Depression_Prediction_NHANES.ipynb`.

- **Sample:** 5,372 adults with a complete PHQ-9; 511 (9.5%) score 10 or more.
- **Split:** 80% training (4,297 people), 20% test (1,075 people, 102 positive). The test set was used once, at the end.
- **Target:** `depressed` = 1 if the PHQ-9 total is 10 or more.
- **Seeds:** split, cross-validation, XGBoost, Optuna (`TPESampler(seed=42)`) and bootstrap all use fixed seeds.

## 1. Model comparison (training set, 5-fold stratified cross-validation)

| Model | ROC-AUC | PR-AUC | Recall (at the default 0.5 cut-off) |
|---|---|---|---|
| Dummy (always the base rate) | 0.500 | 0.095 | 0.00 |
| Logistic regression (balanced class weights) | 0.756 | 0.275 | 0.68 |
| XGBoost (default settings) | 0.687 | 0.244 | 0.20 |
| **XGBoost (tuned with Optuna)** | **0.758** | **0.289** | **0.64** |

Imbalance was handled with `class_weight='balanced'` (logistic regression) and `scale_pos_weight` of about 9.5 (XGBoost).

**Best Optuna settings** (30 trials, maximising cross-validated PR-AUC = 0.289):
`n_estimators` = 462, `max_depth` = 2, `learning_rate` = 0.0202, `subsample` = 0.807, `colsample_bytree` = 0.611, `min_child_weight` = 10.

## 2. Decision threshold (chosen on training data only)

Out-of-fold predictions on the training set, first threshold that reaches at least 80% sensitivity:

| Threshold | Sensitivity | Specificity |
|---|---|---|
| 0.364 | 0.802 | 0.538 |

## 3. Final test-set performance (1,075 people, threshold 0.364)

| | Predicted 0 | Predicted 1 |
|---|---|---|
| **Truly 0** | 503 | 470 |
| **Truly 1** | 15 | 87 |

| Metric | Test result | 95% bootstrap interval (1,000 resamples) |
|---|---|---|
| Sensitivity (recall) | 0.853 | 0.784 to 0.922 |
| Specificity | 0.517 | 0.485 to 0.546 |
| Precision | 0.156 | 0.126 to 0.187 |
| F1 | 0.264 | not computed |
| ROC-AUC | 0.777 | 0.733 to 0.819 |
| PR-AUC | 0.289 | 0.219 to 0.389 |

Of the 518 people not flagged, 503 (97%) truly screen negative. Only about 1 in 6 flagged people truly screens positive.

## 4. Calibration (test set)

| | Brier score |
|---|---|
| Raw model scores | 0.185 |
| After recalibration (logistic regression fitted on training out-of-fold scores) | 0.077 |

For reference, always predicting the base rate (9.5%) gives a Brier score of about 0.086. The raw scores overstate the risk (a predicted risk of about 0.77 corresponded to an actual rate of about 0.30). After recalibration the points lie on the ideal line, and the highest-risk group has an actual rate of about 0.30. Recalibration does not change the ranking, the AUCs or the flagged people.

## 5. Subgroup analysis (test set, same threshold for everyone)

| Group | n | Positives | Sensitivity | Specificity |
|---|---|---|---|---|
| Men | 526 | 33 | 0.76 | 0.63 |
| Women | 549 | 69 | 0.90 | 0.40 |
| Age 18-39 | 411 | 35 | 0.77 | 0.59 |
| Age 40-59 | 340 | 32 | 0.88 | 0.52 |
| Age 60+ | 324 | 35 | 0.91 | 0.42 |
| Below poverty line (income ratio up to 1) | 224 | 30 | 0.93 | 0.25 |
| Middle income (1 to 3) | 398 | 48 | 0.90 | 0.35 |
| High income (above 3) | 370 | 15 | 0.60 | 0.84 |
| Race/ethnicity 1 (Mexican American) | 141 | 14 | 0.86 | 0.42 |
| Race/ethnicity 2 (Other Hispanic) | 85 | 11 | 0.82 | 0.46 |
| Race/ethnicity 3 (Non-Hispanic White) | 478 | 43 | 0.81 | 0.51 |
| Race/ethnicity 4 (Non-Hispanic Black) | 226 | 25 | 0.88 | 0.43 |
| Race/ethnicity 6 (Non-Hispanic Asian) | 118 | 3 | 1.00 | 0.86 |
| Race/ethnicity 7 (Other/multiracial) | 27 | 6 | 1.00 | 0.38 |

Several groups have very few positive people (3 to 15), so their estimates are unreliable. Confidence intervals were not computed per subgroup. The income groups leave out people with a missing income ratio.

## 6. Error analysis (people who truly screen positive, test set)

| | Caught (87) | Missed (15) |
|---|---|---|
| Median PHQ-9 score | 13 | 14 |
| Highest PHQ-9 score | 24 | 25 |
| Median age (years) | 54 | 39 |
| Median income ratio | 1.2 | 2.8 |
| Median sleep (hours) | 6 | 7 |
| Median BMI | 31.9 | 28.3 |
| Median waist (cm) | 105.8 | 93.4 |

The missed people were not just borderline cases. They were younger, better off, slept more normally and had a lower BMI than the typical positive person.

## 7. Most influential features (SHAP, tuned XGBoost, test set)

In order of average impact: income ratio, arthritis, smoking, sleep hours, sex, BMI, physical activity, hypertension, marital status, age, waist size. Lower income, arthritis, smoking, short sleep, female sex, higher BMI, physical inactivity and hypertension push the predicted risk up. Older age pushes it down once the other features are accounted for.

See `figures/` for the plots.
