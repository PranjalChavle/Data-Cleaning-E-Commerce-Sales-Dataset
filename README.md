# Task 3: Data Cleaning – E-Commerce Sales Dataset

## Project Overview

This project was completed as part of the **Oasis Infobyte Internship – Task 3: Data Cleaning**.

The objective was to clean and preprocess a messy e-commerce sales dataset by identifying and handling missing values, duplicate records, inconsistent data formats, invalid entries and data type issues.

The project demonstrates practical data cleaning and data quality improvement using Python.

## Dataset Information

- **Dataset:** [Messy E-Commerce Sales Dataset](https://www.kaggle.com/datasets/amruthayenikonda/dirty-dataset-to-practice-data-cleaning)
- **Original Records:** 103
- **Total Columns:** 11
- **Final Cleaned Records:** 98

### Dataset Columns

1. ID
2. Customer_Name
3. Order_ID
4. Order_Date
5. Product
6. Category
7. Quantity
8. Price
9. Payment_Method
10. Status
11. Total

## Tools and Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Process

The following steps were performed during the project:

### 1. Data Loading and Initial Inspection
- Imported the dataset using Pandas.
- Examined dataset dimensions, column names and data types.
- Identified initial data quality issues.

### 2. Missing Value Treatment
- Investigated missing values across all columns.
- Filled missing category values using product-category mapping.
- Handled missing numerical values using median-based imputation.
- Calculated missing transaction totals using price and quantity where applicable.

### 3. Data Standardisation
- Standardised column names.
- Corrected inconsistent category labels.
- Cleaned invalid price entries.
- Converted numerical fields into appropriate data types.

### 4. Duplicate Removal
- Identified duplicate records.
- Removed duplicate rows to maintain dataset consistency.

### 5. Invalid Data Handling
- Investigated non-positive quantity and price values.
- Removed records containing invalid numerical values.
- Detected outliers using the Interquartile Range (IQR) method.
- Retained valid transactions where the values were internally consistent.

### 6. Date Cleaning and Validation
- Converted order dates into datetime format.
- Handled alternative date formats.
- Identified and removed records containing unrecoverable invalid dates.

### 7. Final Data Quality Validation
- Checked for remaining missing values.
- Verified duplicate records.
- Validated data types.
- Compared the original and cleaned datasets.

## Before and After Comparison

The following table highlights the improvements achieved through the data cleaning process.

| Data Quality Metric | Original Dataset | Cleaned Dataset |
|:---|---:|---:|
| Total Records | 103 | 98 |
| Total Columns | 11 | 11 |
| Missing Values | 32 | 0 |
| Duplicate Records | 1 | 0 |
| Invalid Dates | 1 | 0 |

## Final Results

The data cleaning process significantly improved the quality and consistency of the dataset.

- Reduced missing values from **32 to 0**.
- Removed **1 duplicate record**.
- Eliminated **1 unrecoverable invalid date record**.
- Standardised numerical and categorical values.
- Retained all **11 original columns**.
- Produced a final cleaned dataset containing **98 records**.

## Project Files

| File | Description |
|:---|:---|
| `Cleaning Data.ipynb` | Jupyter Notebook containing the complete data cleaning and validation process. |
| `cleaned_ecommerce_sales_data.csv` | Final cleaned dataset exported in CSV format. |

## Conclusion

This project provided practical experience in data cleaning, data quality assessment and preprocessing using Python.

It demonstrated how an inconsistent raw dataset can be transformed into a structured and reliable dataset through systematic cleaning, validation and preprocessing techniques.

---
**Pranjal Chavle**
**Internship:** Oasis Infobyte  
**Project:** Task 3 – Data Cleaning  
**Domain:** Data Analytics
