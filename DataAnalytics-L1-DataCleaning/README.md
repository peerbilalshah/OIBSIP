# Data Cleaning and Preprocessing

**Oasis Infobyte Data Analytics Internship | Level 1 – Task 3**

## Project Overview
This project demonstrates data cleaning and preprocessing techniques using Python. A deliberately messy synthetic retail customer dataset was cleaned and transformed into an analysis-ready dataset.

## Objectives
- Identify missing values and duplicate records.
- Handle missing data using median imputation.
- Standardise inconsistent categorical values.
- Detect and handle invalid age values.
- Detect and cap outliers using the IQR method.
- Standardise date formats.
- Correct data types.
- Export the cleaned dataset to CSV.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Summary

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Rows | 15 | 14 |
| Total Columns | 6 | 6 |
| Missing Values | 3 | 0 |
| Duplicate Rows | 1 | 0 |
| Data Type Accuracy | 1/6 | 6/6 |

## Cleaning Techniques Applied
1. Removed one duplicate record.
2. Filled missing Age and Purchase Amount values using their respective medians.
3. Standardised Gender values into Male and Female.
4. Replaced invalid ages using the median of valid ages.
5. Applied the IQR method to detect and cap purchase amount outliers.
6. Converted mixed purchase date formats into a consistent datetime format.
7. Corrected column data types.

## Project Files
- `Data_Cleaning_Project.ipynb` – Complete Python data cleaning process.
- `Cleaned_Retail_Customer_Data.csv` – Final cleaned dataset.

## Final Outcome
The original 15-row dataset was transformed into a clean dataset containing 14 records and 6 columns, with no missing values or duplicate records.

## Dataset Note
This is a synthetic dataset created for demonstrating data cleaning techniques. It does not contain real customer information.

## Internship Details
- Organisation: Oasis Infobyte
- Track: Data Analytics
- Level: Level 1
- Task: Task 3 – Cleaning Data

**Created by: Peer Bilal Shah**
