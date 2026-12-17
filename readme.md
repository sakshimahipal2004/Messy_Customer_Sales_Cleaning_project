# Messy Customer Sales Data Cleaning

## About the Project
This project focuses on cleaning and preprocessing a messy customer sales dataset using Python. The objective is to identify data quality issues, handle inconsistencies, and transform raw data into a structured and analysis-ready format.

## Objectives
- Understand and inspect raw customer sales data.
- Identify missing and duplicate records.
- Detect inconsistent values and formatting issues.
- Correct inappropriate data types.
- Prepare a clean dataset for further analysis.

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Jupyter Notebook / PyCharm

## Data Cleaning Workflow

1. **Data Inspection:** Understand dataset structure, columns, and data types.
2. **Missing Value Detection:** Identify NULL and NaN values.
3. **Duplicate Detection:** Find repeated records.
4. **Data Type Validation:** Check and correct column data types.
5. **Inconsistency Handling:** Identify formatting issues and invalid values.
6. **Data Validation:** Verify the quality of the cleaned dataset.

## Key Pandas Functions Used

| Function | Purpose |
|---|---|
| `df.head()` | Preview the dataset |
| `df.info()` | Inspect dataset structure |
| `df.describe()` | Generate summary statistics |
| `df.dtypes` | Check column data types |
| `df.isnull().sum()` | Identify missing values |
| `df.duplicated().sum()` | Count duplicate records |
| `df.drop_duplicates()` | Remove duplicate records |
| `df.columns.str.strip()` | Remove extra spaces from column names |

## Project Structure

```text
Messy-Customer-Sales-Data-Cleaning/
│
├── data/
│   └── raw/
│
├── notebooks/
│   └── data_cleaning.ipynb
│
├── main.py
├── README.md
└── .gitignore
```

*Note: The structure can be updated as the project develops.*

## Learning Outcomes
- Understanding real-world data quality problems.
- Practising data inspection using Pandas.
- Learning practical data cleaning techniques.
- Developing a foundation for Exploratory Data Analysis (EDA).

## Future Scope
- Perform Exploratory Data Analysis (EDA).
- Visualize customer purchasing patterns.
- Analyse sales trends and customer behaviour.
- Generate meaningful business insights.

---

**Project Status:** In Progress

**Author:** Sakshi Mahipal