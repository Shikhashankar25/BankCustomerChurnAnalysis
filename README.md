# 🏦 Banking Customer Churn Analysis

## 1. Introduction

Banking Customer Churn Analysis is a data analysis project focused on understanding customer behaviour and identifying the factors that influence customers to leave a bank. The project uses banking customer data containing demographic, financial, and account-related information. Python libraries are used for data cleaning, preprocessing, analysis, and visualization to identify churn patterns and improve customer retention.

## 2. Project Objectives

- To analyze banking customer demographics and financial information.
- To identify active and inactive customers.
- To understand the factors influencing customer churn.
- To identify patterns in customer account balances and credit scores.
- To perform data cleaning and preprocessing.
- To visualize customer behaviour and churn patterns.
- To provide recommendations for improving customer retention.

## 3. Dataset Description

The dataset contains banking customer information, including demographic details, financial information, account activity, and customer churn status.

It also includes additional columns for practicing data cleaning, data transformation, and ETL operations.

### Dataset Columns

| Column Name | Description |
|---|---|
| customer_id | Unique customer identifier. |
| credit_score | Customer credit score. |
| country | Customer country (France, Spain, Germany). |
| gender | Customer gender (Male/Female). |
| age | Customer age. |
| tenure | Number of years associated with the bank. |
| balance | Customer account balance. |
| products_number | Number of banking products held. |
| credit_card | Credit card ownership (1 = Yes, 0 = No). |
| active_member | Active membership status (1 = Yes, 0 = No). |
| estimated_salary | Estimated annual salary. |
| churn | Customer churn status (1 = Left, 0 = Stayed). |
| nome | Customer full name in Portuguese. |
| email | Customer email address. |
| numero_conta | Brazilian-style bank account number. |
| data_nascimento | Customer date of birth. |
| cidade | Customer city based on country. |
| limite_credito | Customer credit limit. |

## 4. Tools and Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 5. Data Cleaning and Preprocessing

The dataset contains intentionally introduced errors and inconsistencies to practice data cleaning.

The following steps are performed:

- Identifying and handling missing values.
- Removing or correcting invalid credit scores.
- Handling invalid age values.
- Identifying negative balances and extreme outliers.
- Correcting inconsistent text formats.
- Cleaning invalid email addresses.
- Standardizing date formats.
- Checking duplicate records.
- Validating data types and column values.

## 7. Key Insights

The analysis aims to identify:

- Countries with higher customer churn.
- Customer age groups with higher churn rates.
- Differences in churn between active and inactive members.
- The relationship between account balance and customer churn.
- The impact of credit scores and banking products on churn.

## 8. Recommendations

Based on the analysis, the bank can:

- Improve customer engagement and satisfaction.
- Introduce loyalty programs for existing customers.
- Identify high-risk customers and provide personalized services.
- Improve customer retention strategies.
- Focus on customer groups with higher churn rates.

## 9. Conclusion

This project provides insights into banking customer behaviour and the factors influencing customer churn. Through data cleaning, preprocessing, and exploratory data analysis, meaningful patterns can be identified. The findings can help banks make better decisions, improve customer relationships, reduce customer churn, and enhance overall business performance.

## 10. Project Structure

```text
Banking-Customer-Churn-Analysis/
│
├── banking_churn_analysis.ipynb
├── bank_churn_dirty.csv
├── imagebank.png
├── CleanedBankChrnedData.csv
└── README.md
```

## 11. Author

**Shikha Shankar**

**Domain:** Banking and Financial Analytics

**Project:** Bank Customer Churn Analysis
