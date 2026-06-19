# Customer Churn Analysis Using Python
![Dashboard](dashboard.png "Customer Churn Analysis Dashboard")
## Project Overview

Customer churn is one of the most important business metrics for subscription-based companies. This project analyzes customer behavior to identify the factors that contribute to churn and provides data-driven recommendations to improve customer retention.

Using Python, the dataset was cleaned, analyzed, and visualized to uncover patterns related to customer attrition.

---

## Objectives

* Analyze customer churn patterns.
* Identify factors influencing customer retention.
* Compare churn behavior across customer segments.
* Generate actionable business recommendations.

---

## Tools & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook

---

## Dataset Information

The dataset contains customer demographic information, account details, service subscriptions, billing information, and churn status.

### Key Features

* CustomerID
* Gender
* SeniorCitizen
* Tenure
* InternetService
* Contract
* PaymentMethod
* MonthlyCharges
* TotalCharges
* Churn

---

## Data Cleaning

The following data cleaning steps were performed:

* Checked dataset structure and data types.
* Verified duplicate records.
* Investigated missing values.
* Identified blank values in the TotalCharges column.
* Converted TotalCharges from object to numeric format.
* Replaced missing TotalCharges values for new customers with 0.

---

## Exploratory Data Analysis

The following analyses were conducted:

### Customer Churn Distribution

* Calculated overall churn rate.
* Identified class imbalance.

### Contract Type Analysis

* Compared churn rates across contract types.
* Evaluated customer retention based on contract duration.

### Internet Service Analysis

* Examined churn behavior among different internet service categories.

### Payment Method Analysis

* Compared churn rates across payment methods.

### Monthly Charges Analysis

* Investigated the relationship between monthly charges and churn.

### Tenure Analysis

* Analyzed customer retention based on tenure.

### Senior Citizen Analysis

* Compared churn behavior between senior and non-senior customers.

---


## Conclusion

This analysis identified several factors strongly associated with customer churn, including contract type, tenure, pricing, internet service, payment method, and customer demographics.

The findings can help businesses implement targeted retention strategies and improve long-term customer loyalty.
