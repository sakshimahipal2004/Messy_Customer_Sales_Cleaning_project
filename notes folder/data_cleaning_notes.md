# Introduction to Data Cleaning in Python

## 1. Data Collection

In a company, data can come from multiple sources:

- **Web Scraping:** Extracting data from websites.
- **APIs:** Fetching data from external applications or services.
- **Databases:** Retrieving stored data from SQL or NoSQL databases.
- **CSV/Excel Files:** Importing data from existing files.
- **Other Sources:** Forms, surveys, applications, etc.

## 2. Data Storage

Data collected from different sources is stored in a central storage system, such as:
- Data Warehouses
- Data Lakes
- Databases
- Cloud Storage

This data is then processed for further analysis.

## 3. Common Data Quality Problems

Raw data may contain several issues:

1. **Duplicate Data:** The same record appears multiple times.
2. **Missing Data:** Some values are absent or NULL.
3. **Incorrect Data Types:** Numbers stored as strings, incorrect date formats, etc.
4. **Inconsistent Data:** Different formats for the same information (e.g., Delhi, DELHI, delhi).
5. **Outliers:** Unusually high or low values compared to the rest of the dataset.
6. **Invalid Data:** Values that violate expected rules (e.g., negative age).
7. **Formatting Issues:** Extra spaces, spelling mistakes, inconsistent capitalization.
8. **Inaccurate Data:** Information that is incorrect or outdated.

## 4. What is Data Cleaning?

Data Cleaning is the process of identifying and correcting or handling errors, inconsistencies, missing values and duplicate records in a dataset.

## 5. Why is Data Cleaning Important?

- Improves data quality and reliability.
- Prevents misleading analysis.
- Helps produce accurate visualizations.
- Improves the quality of machine learning models.
- Makes data suitable for further processing.

## 6. Common Python Libraries for Data Cleaning

| Library | Purpose |
|---|---|
| NumPy | Numerical operations |
| Pandas | Data manipulation and cleaning |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

**Remember:** Garbage In, Garbage Out (GIGO) — Poor-quality input data can lead to poor-quality results.

# Data Cleaning Process in Python

## 1. Step-by-Step Data Cleaning Process

### Step 1: Understand the Dataset
- Identify the number of rows and columns.
- Check column names and their meanings.
- Understand what each row represents.

### Step 2: Identify Data Types
Check the type of data present in each column:

- **Numerical Data:** Integers and floating-point values (e.g., Age, Salary).
- **Categorical Data:** Categories or labels (e.g., Gender, City).
- **Text/String Data:** Names, descriptions, addresses, etc.
- **Date/Time Data:** Dates and timestamps.

### Step 3: Check Missing Values
- Identify NULL, NaN or NA values.
- Find which columns contain missing values.
- Calculate the number or percentage of missing values.

### Step 4: Check Duplicate Records
- Identify repeated rows or records.
- Remove duplicates when they are unnecessary.

### Step 5: Check Inconsistencies and Invalid Values
- Check inconsistent formats and spellings.
- Identify incorrect data types.
- Detect invalid values and unusual observations (outliers).

### Step 6: Clean and Validate the Data
- Handle missing values.
- Correct data types and formatting.
- Remove unnecessary duplicates.
- Verify that the cleaned dataset meets expected quality requirements.

---

## 2. Techniques Used for Data Inspection

### A. Summary Statistics

Summary statistics provide a quick overview of numerical data.

**Pandas Function:**
```python
df.describe()
```

It provides:
- Count: Number of non-missing values.
- Mean: Average value.
- Std: Standard deviation.
- Min: Minimum value.
- 25%: First quartile.
- 50%: Median.
- 75%: Third quartile.
- Max: Maximum value.

For categorical columns:
```python
df.describe(include='object')
```

### B. Dataset Information

**Pandas Function:**
```python
df.info()
```

It displays:
- Number of rows and columns.
- Column names.
- Non-null values in each column.
- Data types of columns.
- Memory usage.

### C. Check Data Types

```python
df.dtypes
```

Displays the data type of every column.

### D. Check Missing Values

```python
df.isnull().sum()
```

Returns the number of missing values in each column.

### E. Check Duplicate Values

```python
df.duplicated().sum()
```

Returns the total number of duplicatse rows.

---

## 3. Important Difference

| Function | Purpose |
|---|---|
| `df.info()` | Structure and data types |
| `df.describe()` | Summary statistics |
| `df.dtypes` | Data types of columns |
| `df.isnull().sum()` | Missing value count |
| `df.duplicated().sum()` | Duplicate row count |

**Remember:** Data inspection comes before data cleaning. First understand the problems in the dataset, then decide how to handle them.