# Customer Sales Data Cleaning

## Project Overview
This project focuses on identifying and correcting data quality issues in a deliberately messy customer sales dataset using Python.

The objective is to demonstrate data cleaning techniques such as missing value handling, duplicate removal, data standardisation, outlier detection and data type correction.

## Dataset Description
The dataset contains 10,200 rows and 12 columns with customer and sales-related information, including:

- Customer ID
- Name
- Gender
- Age
- City
- Signup Date
- Last Purchase Date
- Purchase Amount
- Feedback Score
- Email
- Phone Number
- Country

## Technologies Used
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Project Workflow

1. **Data Loading and Understanding:** Loaded the dataset and examined its structure, dimensions, columns and data types.
2. **Initial Data Quality Analysis:** Identified missing values, duplicate records and invalid numerical values.
3. **Missing Value Handling:** Applied median imputation for numerical columns and mode imputation for categorical columns.
4. **Data Standardisation:** Standardised categorical values for consistency.
5. **Duplicate Removal:** Identified and removed duplicate records while investigating repeated customer IDs separately.
6. **Outlier Detection:** Used the Interquartile Range (IQR) method to identify potential outliers.
7. **Outlier Treatment:** Removed four records containing an invalid purchase amount of ₹9,999,999.
8. **Data Type Correction:** Converted identifier columns to string and date columns to datetime format.
9. **Final Validation:** Checked missing values, duplicates, numerical ranges and data types.
10. **Export:** Saved the cleaned dataset as a CSV file.

## Key Results

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Number of Rows | 10,200 | 10,018 |
| Number of Columns | 12 | 12 |
| Total Missing Values | 7,804 | 2,008 |
| Duplicate Rows | 15 | 0 |
| Data Type Accuracy | 33.33% | 100% |

The remaining missing values belong to Customer_ID and Last_Purchase_Date, which were intentionally retained because their original values could not be reliably reconstructed.

## Output
The cleaned dataset was exported as:

`cleaned_customer_sales_data.csv`

## Project Files
- `Task_2_Data_Cleaning.ipynb` – Jupyter Notebook containing the complete data cleaning process.
- `README.md` – Project documentation.
- `dataset/` – Original and cleaned dataset files.

## Conclusion
This project demonstrates the importance of data cleaning before performing data analysis. By handling missing values, removing duplicate records, correcting invalid values and standardising data types, the dataset was made more consistent and suitable for further analysis.