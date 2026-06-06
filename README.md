Customer Churn Prediction

Project Overview
This project predicts whether a telecommunications customer is likely to churn (leave the service) based on customer demographics, contract information, billing details, and service usage.
The goal is to help the company identify at-risk customers and improve customer retention strategies.

Dataset
Dataset: Telco Customer Churn Dataset
Features include:
Customer demographics
Contract type
Internet service type
Payment method
Monthly charges
Total charges
Tenure

Target variable:
Churn
0 = Stay
1 = Leave

Project Workflow
1. Data Cleaning
Removed CustomerID
Converted TotalCharges to numeric
Handled missing values using median imputation

2. Exploratory Data Analysis (EDA)
Investigated churn patterns across:
Contract type
Internet service
Payment method
Tenure
Monthly charges
Key findings:
Month-to-month customers churn the most
Fiber optic users have higher churn rates
Electronic check users are more likely to churn
Customers with shorter tenure churn more frequently

3. Feature Engineering
One-hot encoding using pd.get_dummies()
Train-test split (80/20)
Standardization using StandardScaler

4. Model Building
Model used:
LogisticRegression()
LogisticRegression(class_weight='balanced')

5. Model Evaluation
Accuracy
Precision
Recall 
Confusion Matrix
F1

Results for Standard Version
| Metric            | Value |
| ----------------- | ----- |
| Accuracy          | 80.4% |
| Precision (Churn) | 0.65  |
| Recall (Churn)    | 0.57  |
| F1-score (Churn)  | 0.61  |

Confusion Matrix: [[916, 117],
 [159, 215]]

 Balanced Logistic Regression Version
 | Metric            | Value |
| ----------------- | ----- |
| Accuracy          | 73.0% |
| Precision (Churn) | 0.49  |
| Recall (Churn)    | 0.80  |
| F1-score (Churn)  | 0.61  |

[[724, 309],
 [ 76, 298]]

 Feature Importance
Top factors associated with customer churn:
Fiber optic internet service
High total charges
Electronic check payment method
Streaming TV subscription
Streaming Movies subscription
Top factors associated with customer retention:
Long customer tenure
Two-year contracts
One-year contracts
Online security service
Technical support service

**Business Recommendations**

Based on EDA and model coefficient:

### High-Risk Customers

- Month-to-month contracts
- Fiber optic users
- Electronic check payment users
- Customers with short tenure
- Customers with high total charges

### Retention Strategies

1. Encourage migration from month-to-month to annual contracts.
2. Offer loyalty rewards during the first year of service.
3. Investigate why fiber optic customers churn at higher rates.
4. Promote automatic payment methods.
5. Target high-risk customers with personalized retention campaigns.

Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook

Project Structure
customer-churn-prediction/
│
├── data/
│   └── Telco-Customer-Churn.csv
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── README.md
│
└── requirements.txt

Future Improvements
Random Forest Classifier
XGBoost Classifier
Hyperparameter tuning
Streamlit web application
Customer churn prediction dashboard

** ** Author
** Klay Nguyen
** Aspiring AI Engineer | Machine Learning & Data Science Projects
