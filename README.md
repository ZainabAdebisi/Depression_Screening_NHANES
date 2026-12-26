# Screening for Depression from Routine Health Information

**An end-to-end machine learning project on NHANES 2013-2014 (classification, XGBoost + Optuna + SHAP)**

Can everyday health information (age, income, sleep, weight, smoking, chronic illnesses) help decide who should be asked about depression first? This project builds and evaluates a model that predicts whether an adult **screens positive for depression** (PHQ-9 score of 10 or more) and checks how reliable, calibrated and fair it is.

> **Not a diagnostic tool and not clinically validated.** It was trained and tested on a single survey (US, 2013-2014) and is a learning and portfolio project. A flag from this model means "worth a closer look", not "has depression".

## Contents

- [The problem](#the-problem)
- [Dataset](#dataset)
- [What was done](#what-was-done)
- [Key results](#key-results)
- [What drives the predictions](#what-drives-the-predictions)
- [Limitations, external validity and dataset shift](#limitations-external-validity-and-dataset-shift)
- [Summary in plain language](#summary-in-plain-language)
- [Repository structure](#repository-structure)
- [How to reproduce](#how-to-reproduce)
- [Sources](#sources)

## The problem

Depression is a common medical condition in which low mood or loss of interest lasts for weeks and gets in the way of daily life. The World Health Organization estimates that about 322 million people were living with depression in 2023. Doctors have a quick screening questionnaire, the **PHQ-9**, but asking everyone takes time that busy clinics often do not have.

**Task:** predict, for each adult, whether their PHQ-9 total score is **10 or more** (`depressed` = 1), using only routine information. The PHQ-9 questions themselves are **excluded** from the features, otherwise the model would simply read the answer (target leakage).

**Intended use:** a screening aid to prioritise who should be assessed first. Because missing someone costs more than a false alarm, the decision threshold was chosen to catch about 80% of positive people, accepting more false alarms.

## Dataset

**NHANES 2013-2014** (US National Health and Nutrition Examination Survey, CDC), downloaded as six CSV files from Kaggle. The raw files are **not** included in this repository; see [`data/README.md`](data/README.md) for the sources and file descriptions.

- **Sample:** 5,372 adults (18 and over) with all nine PHQ-9 answers; 511 (9.5%) screen positive.
- **Features (17):** age, sex, race/ethnicity, education, marital status, income-to-poverty ratio, sleep hours, BMI, waist circumference, smoking status, alcohol use, physical activity, and doctor-diagnosed hypertension, diabetes, asthma, arthritis and heart disease.
- **Target:** `depressed` = 1 if the PHQ-9 total (0 to 27) is 10 or more.

The notebook contains a full column dictionary explaining every variable, its NHANES code and how combined features were built.

## What was done

The notebook follows the full workflow:

1. Problem definition and real-world significance
2. Data inspection, cleaning (NHANES "refused" and "don't know" codes) and feature engineering
3. Exploratory data analysis
4. 80/20 stratified train/test split; 5-fold cross-validation inside the training set; the test set is untouched until the final evaluation
5. Leak-free preprocessing with `Pipeline` and `ColumnTransformer` (median/most-frequent imputation, scaling, one-hot encoding learned from training folds only)
6. Class imbalance handled with class weights (`class_weight='balanced'`, `scale_pos_weight`)
7. Baselines: dummy classifier and logistic regression
8. XGBoost, then hyperparameter tuning with Optuna (30 trials, PR-AUC objective, seeded)
9. Evaluation: confusion matrix, sensitivity, specificity, precision, F1, ROC-AUC, precision-recall curve
10. Threshold tuning on out-of-fold training predictions (validation data), not on the test set
11. Calibration (Brier score, calibration curves) and recalibration
12. Bootstrap 95% confidence intervals (1,000 resamples)
13. Subgroup analysis (sex, age, income, race/ethnicity) and error analysis
14. SHAP explanations
15. External validity, dataset shift and limitations
16. Summary for clinical and non-clinical readers

## Key results

Test set: 1,075 people (102 positive), threshold 0.364. Full tables are in [`results/metrics.md`](results/metrics.md).

| Metric | Test result | 95% bootstrap interval |
|---|---|---|
| Sensitivity (recall) | 0.853 | 0.784 to 0.922 |
| Specificity | 0.517 | 0.485 to 0.546 |
| Precision | 0.156 | 0.126 to 0.187 |
| F1 | 0.264 | n/a |
| ROC-AUC | 0.777 | 0.733 to 0.819 |
| PR-AUC | 0.289 | 0.219 to 0.389 |

Confusion matrix: 503 true negatives, 470 false positives, 15 false negatives, 87 true positives.

**Model comparison** (training set, 5-fold cross-validation):

| Model | ROC-AUC | PR-AUC | Recall (at 0.5) |
|---|---|---|---|
| Dummy | 0.500 | 0.095 | 0.00 |
| Logistic regression | 0.756 | 0.275 | 0.68 |
| XGBoost (default) | 0.687 | 0.244 | 0.20 |
| **XGBoost (tuned)** | **0.758** | **0.289** | **0.64** |

**Takeaways**

- Tuning rescued XGBoost (default settings overfit), but the tuned model and the simple logistic regression perform almost the same. On a small tabular dataset, tuning mattered more than the choice of model.
- The model catches most people who screen positive, but only about 1 in 6 flagged people truly screens positive, which is expected for an uncommon condition. A "not flagged" result is fairly reassuring (503 of 518, or 97%, were truly negative).
- The raw risk scores are **too high** (Brier score 0.185). After recalibration the Brier score falls to 0.077 and the points lie on the ideal line.
- The false-alarm burden is not equal: specificity is lowest for women, older adults and people below the poverty line. The model more often misses people who are younger, better off and sleeping normally.

<p>
  <img src="figures/20_confusion_matrix.png" width="32%" alt="Confusion matrix">
  <img src="figures/21_roc_curve.png" width="32%" alt="ROC curve">
  <img src="figures/22_precision_recall_curve.png" width="32%" alt="Precision-recall curve">
</p>
<p>
  <img src="figures/23_calibration_before.png" width="32%" alt="Calibration before recalibration">
  <img src="figures/24_calibration_after.png" width="32%" alt="Calibration after recalibration">
</p>

## What drives the predictions

SHAP (tuned XGBoost, test set), in order of average impact: **income ratio, arthritis, smoking, sleep hours, sex, BMI, physical activity, hypertension, marital status**. Lower income, arthritis, smoking, short sleep, female sex, higher BMI, physical inactivity and hypertension push the predicted risk up. These are associations, not causes. Older age pushes risk down once the other features are accounted for, because age overlaps with arthritis, hypertension and income.

<p>
  <img src="figures/25_shap_summary_dot.png" width="48%" alt="SHAP summary plot">
  <img src="figures/26_shap_importance_bar.png" width="48%" alt="SHAP feature importance">
</p>

All other charts (class balance, missing values, feature distributions) are in [`figures/`](figures/).

## Limitations, external validity and dataset shift

- The target is a **screening score**, not a diagnosis. Results show **associations, not causes**, and most features are self-reported.
- Everything was trained and tested on **one survey cycle**. The model was **not** validated on another year, country or clinical setting, so performance elsewhere is unknown.
- Performance could change with **time** (data from before the COVID-19 pandemic), **population** (NHANES covers the US civilian, non-institutionalised population only), **setting** (a population survey with 9.5% positives is not a clinic; precision changes with prevalence and scores need recalibrating) and **variable definitions** (some NHANES columns change between cycles).
- NHANES **survey weights were not used**, so results describe this sample, not the whole US population.
- Only adults who completed the PHQ-9 are included, and the test set contains only 102 positive people, so metrics and especially subgroup results are uncertain.
- The best Optuna score is the best of 30 trials, so it is slightly optimistic.
- Good performance on one dataset does **not** show that the model is ready for clinical use. Before any real use it would need validation on other populations and settings, recalibration, a re-chosen threshold, and an ethical review of its unequal false-alarm burden.

## Summary in plain language

We used a large US health survey with 5,372 adults who had answered a nine-question depression checklist (the PHQ-9). People who scored 10 or more were counted as "screening positive", about 1 in 10. We trained a computer model to spot them using only simple information such as age, income, sleep, weight, smoking and common illnesses. It never saw the depression questions.

We tested it once on 1,075 people it had never seen. Of the 102 who screened positive, it flagged 87 (about 85%) and missed 15. But only about 1 in 6 flagged people truly screened positive, so a flag means "look closer", not "has depression". If the model did not flag someone, they were very likely negative (about 97 in 100).

Lower income, arthritis, smoking, short sleep, being female, higher BMI and physical inactivity mattered most. The model more often missed younger, better-off people and raised more false alarms for women, older adults and lower-income people. It could work as a first-step prompt to decide who should be asked the full questionnaire, but it is not a diagnosis and would need testing and adjusting in other places before any real use.

## Repository structure

```
Depression_Screening_NHANES/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── Depression_Prediction_NHANES.ipynb   # the full project, with outputs
├── figures/                                  # all charts as PNG files
├── results/
│   └── metrics.md                            # every evaluation table
└── data/
    └── README.md                             # data sources and file descriptions
```

## How to reproduce

The notebook was written and run in **Google Colab**, reading the data from Google Drive.

**Option A: Google Colab (recommended)**

1. Download the six CSV files (`demographic`, `questionnaire`, `examination`, `diet`, `labs`, `medications`) from the [Kaggle dataset](https://www.kaggle.com/datasets/cdc/national-health-and-nutrition-examination-survey) and upload them to one folder in your Google Drive.
2. Open `notebooks/Depression_Prediction_NHANES.ipynb` in Colab (upload it, or open it from GitHub).
3. In the **Load the data** section, change the folder in the six `pd.read_csv(...)` paths to your Drive folder.
4. Run **Runtime > Run all**. The slowest step is the Optuna search (30 trials with 5-fold cross-validation).

**Option B: run locally**

1. Download the six CSV files into a local folder.
2. Create an environment and install the requirements: `pip install -r requirements.txt` (Python 3.13 was used).
3. In the notebook, remove `from google.colab import drive` from the imports cell and skip the Drive-mounting cell, then change the six `pd.read_csv(...)` paths to your local folder.
4. Run all cells.

**Reproducibility notes**

- The train/test split, cross-validation, XGBoost, the Optuna sampler (`TPESampler(seed=42)`) and the bootstrap all use fixed seeds, so the same library versions should give the same results. Small differences are possible across library versions or hardware.
- The versions used for the reported results are pinned in `requirements.txt` (printed by the notebook's version cell).
- The optional cells that save the cleaned table to CSV are commented out.

## Sources

- **Data:** [NHANES 2013-2014](https://wwwn.cdc.gov/nchs/nhanes/ContinuousNhanes/overview.aspx?BeginYear=2013), CDC National Center for Health Statistics; [Kaggle copy](https://www.kaggle.com/datasets/cdc/national-health-and-nutrition-examination-survey); [CDC data files and codebooks](https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?BeginYear=2013).
- **Depression statistics:** [WHO fact sheet: Depressive disorder (depression)](https://www.who.int/news-room/fact-sheets/detail/depression) and [WHO fact sheet: Mental disorders](https://www.who.int/news-room/fact-sheets/detail/mental-disorders).
- **PHQ-9:** Patient Health Questionnaire (9 items), a standard depression screening and severity questionnaire.

**Author:** Zainab Salman
