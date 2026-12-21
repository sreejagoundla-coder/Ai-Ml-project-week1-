# ML & AI Course - Week 1: ML Fundamentals + Data Preprocessing

Covers: what ML is, loading/exploring data, handling missing values, encoding, scaling and train/test split.

## Structure
```
data/                         titanic.csv (raw), titanic_cleaned.csv (output), house_prices.csv (synthetic)
assignments/
  assignment_1_load_and_summarize.py   Pandas .info() / .describe()
  assignment_2_missing_data.py         mean / median imputation
  assignment_3_encoding.py             LabelEncoder & OneHotEncoder
mini_project_titanic/
  titanic_cleaning.py                  Mini Project 1: Titanic data cleaning
  age_distribution.png, age_by_survival.png
practice_set/
  generate_house_data.py               builds the synthetic dataset
  practice_set_solutions.py            Q1-Q4 solutions
outputs/                      saved console output of every script
```

## Run
```bash
pip install -r requirements.txt
python assignments/assignment_1_load_and_summarize.py
python assignments/assignment_2_missing_data.py
python assignments/assignment_3_encoding.py
python mini_project_titanic/titanic_cleaning.py
python practice_set/generate_house_data.py
python practice_set/practice_set_solutions.py
```

## Mini Project 1 - Titanic cleaning (summary)
| Step | Decision |
|---|---|
| Age (177 missing) | filled with the **median** (28) - robust to skew |
| Embarked (2 missing) | filled with the **mode** (S) |
| Cabin (687 missing, ~77%) | **dropped** - too sparse |
| Sex | LabelEncoder (female=0, male=1) |
| Embarked | OneHotEncoder (Embarked_C / _Q / _S) |
| Name, Ticket | dropped (free-text identifiers) |

Result: 891 rows x 11 columns, 0 missing values -> `data/titanic_cleaned.csv`.

Note: median imputation creates a spike at age 28 (see `age_distribution.png`); this is a known trade-off of simple imputation.

## Practice set results
Linear Regression (area -> price) on an 80/20 split: **R^2 = 0.963** on the test set.
`house_prices.csv` is synthetic (generated with a fixed seed) since the practice set provides no dataset.

## Dataset
Titanic data in the standard Kaggle `train.csv` format (891 passengers).
