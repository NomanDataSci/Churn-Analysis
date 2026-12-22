# Customer Churn Analysis | Python & Power BI

## Project Overview

Customer churn is an important problem for businesses because losing customers can affect revenue and business growth.

In this project, I worked on a customer churn dataset to understand customer behavior and identify patterns related to customer retention and churn.

I used Python for data cleaning and feature engineering, and Power BI to create an interactive dashboard for business analysis.

## Project Objectives

- Understand customer churn patterns.
- Analyze customer contracts and subscription types.
- Compare different payment methods.
- Analyze customer behavior based on internet services and gender.
- Explore revenue and customer retention.
- Present important business metrics through a Power BI dashboard.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook
- Microsoft Excel
- Power BI

## Dataset Information

The original dataset contains 542 customer records and 18 columns.

Some important columns include:

- Customer ID
- Gender
- Age
- State
- City
- Tenure Months
- Subscription Type
- Monthly Charges
- Total Charges
- Contract Type
- Payment Method
- Internet Service
- Tech Support
- Churn

## Data Cleaning & Preparation

I performed the following steps using Python:

1. Checked dataset information and data types.
2. Identified missing values.
3. Checked and removed duplicate records.
4. Replaced invalid values with missing values.
5. Removed extra spaces from text columns.
6. Standardized categorical values.
7. Handled missing values.
8. Checked invalid age and negative charge values.
9. Converted the interaction date into datetime format.

## Feature Engineering

I created additional features to make the analysis more useful:

- **Churn_flag:** Converted churn status into numerical values.
- **Customer_value:** Calculated using monthly charges and tenure.
- **Monthly_revenue:** Used monthly charges as a revenue-related feature.
- **Tenure_group:** Divided customers into different tenure groups.
- **Senior_flag:** Classified customers based on age.

## Power BI Dashboard

The dashboard provides an overview of customer churn and business performance.

It includes:

- Total Customers
- Churn Customers
- Retained Customers
- Churn Rate
- Total Revenue
- Average Monthly Charges
- Average Tenure

It also includes visual analysis of:

- Customer churn by contract type
- Churn by subscription type
- Churn by payment method
- Churn by internet service
- Revenue by state
- Churn by gender

## Key Dashboard Observations

Based on the current dashboard:

- The displayed customer churn rate is 23.58%.
- 104 customers are shown as churned.
- 337 customers are shown as retained.
- Month-to-month contracts have the highest customer count among the displayed contract categories.
- The dashboard shows total revenue of 21.94M.

These observations can help a business understand customer retention and identify areas that need further investigation.


## Learning Outcome

Through this project, I practiced working with real-world-style customer data, handling data quality issues, creating new analytical features, and presenting business insights through Power BI.

This project helped me improve my practical understanding of Python, data analysis, and business intelligence.

## Author

**Noman Ijaz**

Aspiring Data Analyst | Python | Power BI | SQL

---

*This project was created as part of my practical learning in Data Analytics and Business Intelligence.*
