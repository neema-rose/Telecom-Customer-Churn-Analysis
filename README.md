# Telecom Customer Churn Analysis
### Week 6 – Data Analytics Internship Project

## 1. Project Overview

This project focuses on analyzing customer churn in the telecommunications industry using Python and Power BI.

The objective is to identify customer characteristics and service-related factors associated with customer churn, understand customer retention patterns, and provide actionable business recommendations.

The project covers the complete data analytics workflow, including dataset selection, data cleaning, exploratory data analysis (EDA), visualization, dashboard development, version control, and documentation.

## 2. Week 6 Assignment Tasks

### Task 1: Git and GitHub Basics

**Objective:** Understand the fundamentals of Git and GitHub and their role in version control.

**Activities Completed:**
- Installed Git on Windows.
- Configured Git username and email.
- Created a GitHub account and a new public repository.
- Learned the purpose of repositories, commits, branches, and remote connections.

### Task 2: Git Workflow and Version Control

**Objective:** Practice tracking project changes using Git.

**Activities Completed:**
- Initialized a local Git repository using `git init`.
- Created and configured a `.gitignore` file.
- Staged project files using `git add`.
- Created three meaningful commits.
- Connected the local repository to GitHub using `git remote add origin`.
- Uploaded the project using `git push`.

**Commit History:**
1. `Initial commit: Add telecom churn analysis project`
2. `Update notebook with project documentation`
3. `Add project summary and key findings`

### Task 3: Dataset Selection and Preparation

**Dataset:** IBM Telco Customer Churn Dataset

**Dataset Source:**
- [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- [IBM Public GitHub Repository](https://github.com/IBM/telco-customer-churn-on-icp4d)

**Dataset Description:**
- Total records: 7,043
- Total columns: 21
- Target variable: Churn
- Customer information, services, contract details, payment methods, and billing information.

The dataset was inspected and prepared before analysis.

**Data Preparation Activities:**
- Inspected dataset structure and data types.
- Checked missing values and duplicate records.
- Removed duplicate customer records.
- Converted `TotalCharges` into numeric format.
- Handled missing values.
- Standardized categorical values.
- Created a binary churn indicator for analysis.

### Task 4: Exploratory Data Analysis using Python

EDA was performed using Jupyter Notebook.

**Libraries Used:**
- Pandas
- NumPy
- Matplotlib
- Seaborn

The analysis explored:
- Churn by gender
- Overall customer churn distribution.
 <img src="screenshots/01_churn_distribution.png">

- Churn by contract type.
  <img src="screenshots/02_churn_by_contract.png" >
    
- Churn by internet service.
   <img src="screenshots/05_churn_by_internet_service.png">
   
- Churn by payment method.
   <img src="screenshots/06_churn_by_payment_method.png">
   
- Average monthly charges by churn status.
  <img src="screenshots/04_monthly_charges_distribution.png">
  
- Average customer tenure by churn status.
  <img src="screenshots/03_churn_by_tenure.png" >
  
- correlation heatmap.
  <img src="screenshots/07_correlation_heatmap.png" >


### Task 5: Data Visualization

Created visualizations to understand customer churn patterns and communicate analytical findings.

The visualizations cover:
- Customer churn distribution.
- Churn by contract type.
- Churn by internet service.
- Churn by payment method.
- Churn by gender.
- Monthly charges comparison.
- Customer tenure comparison.

### Task 6: Power BI Dashboard

Developed an interactive Power BI dashboard with two pages:

**Page 1 – Customer Churn Overview**
<img src="screenshots/PowerBI-Dashboard-Design.png" width="700">
- Total customers.
- Churn rate.
- Retained customers.
- Average tenure.
- Churn distribution.
- Churn by contract.
- Churn by tenure.
- Average monthly charges by churn status.

**Page 2 – Detailed Churn Analysis**
<img src="screenshots/PowerBI-Dashbaord-Design-2.png" width="700">
- Churn by internet service.
- Churn by payment method.
- Churn by gender.
- Average monthly charges comparison.
- Interactive slicers for customer analysis.

### Task 7: Business Insights and Recommendations

#### Key Business Insights

1. The overall customer churn rate is 26.54%.
2. Month-to-month contracts have the highest churn rate at 42.71%.
3. Fiber optic internet customers have a churn rate of 41.89%.
4. Electronic check users have the highest payment-method churn rate at 45.29%.
5. Two-year contract customers have the lowest churn rate at 2.83%.
6. Customers who churned have higher average monthly charges (74.44) than retained customers (61.27).
7. Churned customers have a shorter average tenure (17.98 months) compared with retained customers (37.57 months).
8. Churn rates are similar across male and female customers.

#### Business Recommendations

- Encourage customers to choose long-term contracts through loyalty benefits and suitable discounts.
- Investigate fiber optic service quality, pricing, and customer support.
- Encourage automatic payment methods.
- Introduce early customer retention programs.
- Review pricing and service packages to improve customer satisfaction.
- Collect customer feedback and address service-related concerns.

### Task 8: GitHub README and Presentation

**Activities Completed:**
- Prepared project documentation.
- Organized project files into folders.
- Created this README to document the assignment tasks and project workflow.
- Prepared a PowerPoint presentation summarizing the analysis, findings, and recommendations.

## 3. Overall Project Findings

The analysis indicates that contract type, internet service, payment method, monthly charges, and customer tenure are associated with differences in churn rates.

Customers on month-to-month contracts, fiber optic internet users, and electronic check users show relatively high churn rates in this dataset.

These findings can help a telecommunications business identify customer groups that may benefit from further investigation and targeted retention strategies.

## 4. Project Folder Structure

```text
Telecom-Customer-Churn-Analysis/
│
├── data/
│   ├── Telco-Customer-Churn.csv
│   └── Telco_Customer_Churn_Cleaned.csv
│
├── notebook/
│   └── Dashboard_Telecom_Customer_Churn_Analysis.ipynb
│
├── powerbi/
│   └── Telecom_Customer_Churn_Analysis.pbix
│
├── presentation/
│   └── Presentation_Telecom_Customer_Churn_Analysis.pptx
│
├── screenshots/
│   ├── 01_Churn_Distribution.png
│   ├── 02_Churn_by_Contract.png
│   ├── 03_Churn_by_Internet_Service.png
│   ├── 04_Churn_by_Payment_Method.png
│   ├── 05_Churn_by_Gender.png
│   ├── 06_Monthly_Charges_Comparison.png
│   └── 07_Tenure_Comparison.png
│   └── PowerBI-Dashboard-Design.png
│   └── PowerBI-Dashboard-Design-2.png
|
└── README.md
```



## 5. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Jupyter Notebook | Coding and documentation |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Power BI | Interactive dashboard |
| Git | Version control |
| GitHub | Project hosting and sharing |

## 6. Conclusion

This project provided practical experience in the end-to-end data analytics workflow.

It involved preparing a real-world-style sample dataset, performing exploratory data analysis, creating visualizations, developing an interactive Power BI dashboard, identifying business insights, and managing project files using Git and GitHub.

The project demonstrates the application of data analytics techniques to understand customer churn and support data-driven business decisions.

---
