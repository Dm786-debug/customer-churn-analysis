# Customer Churn Analysis & Prediction

## Overview

This project focuses on analyzing customer churn behavior and building a machine learning model to predict whether a customer is likely to churn. The analysis helps businesses identify at-risk customers and take proactive retention measures.

## Dataset

The dataset contains customer demographic information, service usage details, billing information, contract details, and customer status.

Key features include:

* Gender
* Age
* Marital Status
* Tenure in Months
* Internet Service Type
* Contract Type
* Payment Method
* Monthly Charges
* Total Revenue
* Customer Status (Target Variable)

## Project Workflow

### 1. Data Collection

* Imported customer data from Excel files.

### 2. Data Cleaning & Preprocessing

* Removed irrelevant columns:

  * Customer_ID
  * Churn_Category
  * Churn_Reason
* Handled categorical variables using Label Encoding.

### 3. Exploratory Data Analysis (EDA)

* Analyzed customer demographics.
* Examined service usage patterns.
* Investigated churn trends and customer behavior.

### 4. Feature Engineering

* Converted categorical features into numerical format.
* Prepared data for machine learning models.

### 5. Model Building

Implemented a Random Forest Classifier to predict customer churn.

### 6. Model Evaluation

Evaluated model performance using:

* Accuracy Score
* Classification Report
* Confusion Matrix

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Business Insights

* Contract type plays a significant role in customer retention.
* Customers with shorter tenure are more likely to churn.
* Service preferences and billing methods influence churn behavior.
* Predictive analytics can help businesses reduce customer attrition.

## Future Improvements

* Hyperparameter tuning
* Feature selection optimization
* XGBoost and Gradient Boosting models
* Interactive dashboard using Power BI or Streamlit
* Deployment as a web application

## Project Structure

customer-churn-analysis/

├── ChurnAnalysis.ipynb

├── churn_view.xlsx

├── README.md

└── ChurnAnalysis_Enhanced.pbix

## Author

Dhruv

Aspiring Data Scientist | Python | Machine Learning | Data Analytics
