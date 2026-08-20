# VeriFact: Fake News Data Audit and Missing-Value Handling

This project contains two related tasks for the WELFake fake-news dataset:

1. Task 1 — Initial data audit and quality assessment
2. Task 2 — Missing-value handling and data cleaning strategy

Together they form a complete preprocessing workflow for preparing the dataset before modeling.

## Dataset
The project uses the WELFake Fake News Classification Dataset from Kaggle.

- Source: https://www.kaggle.com/datasets/saurabhshahane/fake-news-classification
- Rows: 72,134
- Columns: 4 (`Unnamed: 0`, `title`, `text`, `label`)
- Target: binary label (`0` = Fake, `1` = Real)

> The raw `WELFake_Dataset.csv` file is not included in this repository because of its size. Download it from the Kaggle link above and place it in the corresponding notebook folder before running the notebooks.

## Project Structure
```
Task-01/
├── README.md
├── requirements.txt
├── notebook/
│   ├── WELFake_Dataset.csv
│   └── task_01_data_audit.ipynb
├── results/
│   ├── missing_value_analysis.csv
│   └── audit_summary.csv
├── Task-02-Missing-Values/
│   ├── README.md
│   ├── requirements.txt
│   ├── data/
│   │   └── data_cleaned_task2.csv
│   ├── notebook/
│   │   └── task_02_missing_value_imputation.ipynb
│   └── results/
│       └── imputation_comparison.csv
└── ...
```

## Task 1 — Initial Data Audit

### Objective
Perform a comprehensive initial audit of the dataset before building any machine learning model. This includes examining structure, identifying data quality issues, checking missing values, duplicates, inconsistencies, and text quality, and recommending suitable data types without cleaning or modeling.

### Key Findings
- The dataset has 72,134 rows and 4 columns.
- `Unnamed: 0` is a redundant row-index column.
- Missing values are concentrated in `title` and `text`.
- There are no fully duplicated rows, but many duplicate titles and duplicated article texts exist.
- The label column is clean and binary.
- The classes are nearly balanced.
- Some article texts are extremely short or empty and should be handled carefully.
- `title` and `text` should be treated as string data, while `label` should be cast appropriately for modeling.

### Notebook
- `notebook/task_01_data_audit.ipynb`

### Output Files
- `results/missing_value_analysis.csv`
- `results/audit_summary.csv`

## Task 2 — Missing-Value Handling

### Objective
This task focuses only on missing-value handling, using the findings from Task 1 and avoiding a repeat of the audit process.

### Final Strategy
- Keep `title` and `text` as text fields.
- Do not apply numerical imputation to text columns.
- Fill missing text values with empty strings to preserve row integrity.
- Remove rows with missing `label` values.

### Notebook
- `Task-02-Missing-Values/notebook/task_02_missing_value_imputation.ipynb`

### Output Files
- `Task-02-Missing-Values/data/data_cleaned_task2.csv`
- `Task-02-Missing-Values/results/imputation_comparison.csv`

## Setup
Install the dependencies for the entire project:

```bash
pip install -r requirements.txt
```

For Task 2 specifically, the same project dependency list is used, and the notebook can be run from its folder after installation.

## Tools and Technologies
- Python 3
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- scikit-learn

## How to Run the Notebooks
1. Download the raw dataset from the Kaggle link above.
2. Install dependencies with `pip install -r requirements.txt`.
3. Open and run `notebook/task_01_data_audit.ipynb` for the audit.
4. Open and run `Task-02-Missing-Values/notebook/task_02_missing_value_imputation.ipynb` for missing-value handling.

## Conclusion
The dataset is structurally good and the target variable is balanced, but it contains real quality issues such as missing text values, duplicate records, and a subset of very short or empty articles. The audit and missing-value workflow together prepare the data for more reliable downstream modeling.
