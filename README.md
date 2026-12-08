# Customer-Churn-Analysis
# Telco Customer Churn Analysis

## Project Overview
This project focuses on analyzing customer churn in a telecommunications company using Exploratory Data Analysis (EDA) and Machine Learning. The objective is to identify customer segments associated with higher churn and build a Random Forest classification model to predict customer churn.

## Objectives
- Analyze overall customer churn distribution.
- Identify customer segments with higher churn rates.
- Explore relationships between customer attributes and churn.
- Understand the key factors associated with customer churn.
- Build and evaluate a Random Forest classification model.

## Tools & Technologies
- **Python**
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Data preprocessing and machine learning
- **Jupyter Notebook** – Analysis environment

## Dataset
- **Dataset:** Telco-Customer-Churn(1).csv
- **Total Records:** 7,043 customers
- **Total Columns:** 21
- **Target Variable:** Churn

The dataset contains customer demographics, tenure, subscribed services, contract details, payment methods, monthly charges, and total charges.

## Data Cleaning & Preprocessing
- Inspected dataset structure, missing values, and descriptive statistics.
- Converted `TotalCharges` into numeric format.
- Handled 11 missing/invalid values in `TotalCharges` using median imputation (1,397.475).
- Applied Label Encoding to categorical columns.
- Removed `customerID` from model features.
- Separated independent variables and the target variable (`Churn`).
- Split the dataset into 80% training and 20% testing data.
- Applied StandardScaler to scale the features.

## Exploratory Data Analysis (EDA)

The analysis explored the following questions:

1. What is the overall customer churn rate?
2. How are tenure, monthly charges, and total charges distributed?
3. How does customer tenure relate to churn?
4. Do customers with higher monthly charges show higher churn?
5. Which contract type has the highest churn rate?
6. How does internet service type influence customer churn patterns?
7. Which payment method is associated with the highest churn?
8. How are TechSupport and OnlineSecurity services related to churn?
9. How do customer profile attributes, such as SeniorCitizen, Partner, and Dependents, relate to churn?
10. What patterns can be observed through the correlation matrix?

## Key Findings

- **Overall Churn:** 26.54% of customers churned, while 73.46% remained.
- **Contract Type:** Month-to-month customers recorded the highest churn rate (42.7%), compared with 2.8% for two-year contracts.
- **Internet Service:** Fiber optic customers had a churn rate of 41.9%, compared with 19.0% for DSL customers.
- **Payment Method:** Electronic check customers showed the highest churn rate at 45.3%.
- **Support Services:** Customers without TechSupport and OnlineSecurity showed churn rates of 41.6% and 41.8%, respectively.
- **Customer Profile:** Senior citizens, customers without partners or dependents, and customers using paperless billing showed higher churn rates than their comparison groups.
- **Important Model Features:** TotalCharges, MonthlyCharges, and tenure were the three most important features in the fitted Random Forest model.

## Machine Learning Model

**Algorithm:** Random Forest Classifier

**Model Configuration:**
- Train-Test Split: 80:20
- Random State: 0
- Feature Scaling: StandardScaler

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 78.42% |
| ROC-AUC | 0.8115 |
| Churn Precision | 0.61 |
| Churn Recall | 0.48 |
| Churn F1-Score | 0.54 |

The model performs better at identifying customers who stay than customers who churn. It correctly identifies 177 out of 368 actual churners in the test set.

## Conclusion

The analysis identifies several customer segments associated with higher churn, particularly month-to-month contract customers, electronic check users, fiber optic customers, and customers without selected support and security services.

The Random Forest model achieved 78.42% accuracy and a 0.8115 ROC-AUC score. However, its churn recall of 0.48 indicates that many actual churners remain undetected.

Overall, this project provides useful insights into customer churn patterns and establishes a baseline machine learning model. Improving churn detection should be the priority before using predictions for customer retention decisions.
