ws# Data Cleaning and Preprocessing Task

## Objective
Clean and prepare the raw Netflix Movies and TV Shows dataset using Python (Pandas).

## Steps Performed
1. **Loaded the raw dataset**
2. **Identified and handled missing values**
3. **Removed duplicate rows**
4. **Standardized text values (e.g., gender, country names, etc.)**
5. **Converted date formats to a consistent type (dd-mm-yyyy)**
6. **Renamed column headers to be clean and uniform (lowercase, no spaces)**
7. **Checked and fixed data types (e.g., age as int, date as datetime)**

## Deliverables
- `cleaned_netflix_data.csv`: Cleaned dataset
- `data_cleaning.ipynb`: Python notebook with cleaning steps
- This README.md summary

## Interview Questions & Answers
1. **What are missing values and how do you handle them?**
   - Missing values are empty or null entries in a dataset. They can be handled by removing rows/columns with missing data (`dropna`) or filling them with default values (`fillna`).
2. **How do you treat duplicate records?**
   - Use `drop_duplicates()` in Pandas to remove duplicate rows.
3. **Difference between dropna() and fillna() in Pandas?**
   - `dropna()` removes missing values, while `fillna()` replaces them with specified values.
4. **What is outlier treatment and why is it important?**
   - Outlier treatment involves identifying and handling extreme values to improve data quality and model performance.
5. **Explain the process of standardizing data.**
   - Standardizing data means making formats consistent (e.g., text case, date formats, units).
6. **How do you handle inconsistent data formats (e.g., date/time)?**
   - Convert all entries to a standard format using Pandas' `to_datetime` or string methods.
7. **What are common data cleaning challenges?**
   - Missing values, duplicates, inconsistent formats, incorrect data types, outliers.
8. **How can you check data quality?**
   - By inspecting for missing values, duplicates, outliers, and verifying data types and formats.

## How to Run
1. Open `data_cleaning.ipynb` in Jupyter or VS Code.
2. Run all cells to clean the dataset.
3. The cleaned dataset will be saved as `cleaned_netflix_data.csv`.

---

Feel free to reach out for any questions or clarifications!
