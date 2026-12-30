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
## 📸 Project Screenshots

The following screenshots demonstrate the complete data cleaning workflow, from identifying data quality issues to producing the final cleaned dataset.

### 1. Initial Dataset and Data Quality
![Initial Messy Dataset](screenshots/01_Initial_Messy_Dataset.png)

![Initial Data Quality Report](screenshots/02_Initial_Data_Quality_Report.png)

![Problem Identification Report](screenshots/03_Problem_Identification_Report.png)

### 2. Data Cleaning Process
![Duplicate Removal](screenshots/04_Duplicate_Removal.png)

![Missing Values Handling](screenshots/05_Missing_Values_Handling.png)

![Gender Standardisation](screenshots/06_Gender_Standardisation.png)

![Invalid Age Correction](screenshots/07_Invalid_Age_Correction.png)

### 3. Outlier Detection and Date Standardisation
![Outlier Detection](screenshots/08A_Outlier_Detection.png)

![Outlier Treatment](screenshots/08B_Outlier_Treatment.png)

![Date Standardisation](screenshots/09_Date_Standardisation.png)

### 4. Final Results
![Data Type Correction](screenshots/10_Data_Type_Correction.png)

![Before and After Quality Report](screenshots/11_Before_After_Quality_Report.png)

![Final Cleaned Dataset](screenshots/12_Final_Cleaned_Dataset.png)
