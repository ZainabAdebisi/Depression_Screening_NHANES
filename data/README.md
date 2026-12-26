# Data

The raw data files are **not stored in this repository**. They are large, and they are public, so download them from the source below.

## Source

**National Health and Nutrition Examination Survey (NHANES), 2013-2014**, published by the US Centers for Disease Control and Prevention (CDC), National Center for Health Statistics.

- CDC overview of the 2013-2014 cycle: <https://wwwn.cdc.gov/nchs/nhanes/ContinuousNhanes/overview.aspx?BeginYear=2013>
- CDC data files and documentation (codebooks): <https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?BeginYear=2013>
- Kaggle copy used in this project (six CSV files): <https://www.kaggle.com/datasets/cdc/national-health-and-nutrition-examination-survey>

Please check the CDC and Kaggle pages for the current terms of use.

## Files used

| File | Contents | Rows x columns |
|---|---|---|
| `demographic.csv` | Age, sex, race/ethnicity, education, marital status, income | 10,175 x 47 |
| `questionnaire.csv` | Interview answers: PHQ-9 (`DPQ...`), sleep, smoking, alcohol, physical activity, medical conditions | 10,175 x 953 |
| `examination.csv` | Body measurements (BMI, waist) and more | 9,813 x 224 |
| `diet.csv` | Food and nutrient intake (loaded, not used) | 9,813 x 168 |
| `labs.csv` | Laboratory results (loaded, not used) | 9,813 x 424 |
| `medications.csv` | Medications, one row per medicine (loaded, not used; needs `encoding="latin-1"`) | 20,194 x 13 |

All files are linked by the participant ID `SEQN`.

## Where to put them

Put the six CSV files in one folder (for example in Google Drive) and point the notebook's "Load the data" cell to it. See the main README for the steps.

## Study sample

Adults (age 18 or over) with all nine PHQ-9 answers: **5,372 people**, of whom 511 (9.5%) score 10 or more on the PHQ-9. The column definitions are in the notebook's "Column dictionary" section.
