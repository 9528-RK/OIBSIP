# Titanic Dataset – Data Cleaning and Preprocessing

## Oasis Infobyte Data Analytics Internship
**Track:** Data Analytics  
**Level:** Level 1  
**Task:** Task 3 – Cleaning Data

## Project Overview
This project demonstrates data cleaning and preprocessing using Python and Pandas. The Titanic dataset was inspected and transformed into a clean, analysis-ready dataset.

## Dataset Information
- Dataset: Titanic Training Dataset
- Source: Kaggle Titanic Competition
- Original Records: 891
- Original Columns: 12

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning Steps

1. **Data Quality Assessment**
   - Checked missing values, duplicate records, data types and unique values.
2. **Missing Value Treatment**
   - Age: Median imputation.
   - Embarked: Mode imputation.
   - Cabin: Created `CabinKnown` indicator and dropped the original Cabin column.
3. **Duplicate Removal**
   - Checked for duplicate records. No duplicates were found.
4. **Data Standardisation**
   - Standardised Sex and Embarked values.
   - Converted PassengerId and Ticket to string data types.
5. **Outlier Detection**
   - Used the Interquartile Range (IQR) method.
   - Identified outliers in Age, Fare, SibSp and Parch.
   - Retained outliers because they may represent valid passenger observations.
6. **Data Type Correction**
   - Verified appropriate numeric and categorical data types.
7. **Data Export**
   - Exported the cleaned dataset as CSV.

## Before vs After Cleaning

| Metric | Before | After |
|---|---:|---:|
| Total Rows | 891 | 891 |
| Total Columns | 12 | 12 |
| Missing Values | 866 | 0 |
| Duplicate Rows | 0 | 0 |
| Age Missing Values | 177 | 0 |
| Cabin Missing Values | 687 | Column Removed |
| Embarked Missing Values | 2 | 0 |

## Project Structure

```text
DataAnalytics-L1-CleaningData/
├── dataset/
│   └── titanic_dirty.csv
├── output/
│   └── titanic_cleaned.csv
├── screenshots/
├── Data_Cleaning.ipynb
└── README.md
```

## How to Run

1. Clone the repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open `Data_Cleaning.ipynb` in Jupyter Notebook or VS Code.
4. Run the notebook cells sequentially.

## Final Outcome

The original Titanic dataset was successfully cleaned and transformed into an analysis-ready dataset containing 891 records, 12 columns and zero missing values.

**Output File:** `output/titanic_cleaned.csv`
