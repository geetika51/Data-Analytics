#  ShopSmart | E-Commerce Customer Purchase Prediction

### Machine Learning Project – Logistic Regression

**Domain:** E-Commerce Analytics  
**Problem Type:** Binary Classification  
**Algorithm:** Logistic Regression  
**Dataset Size:** 10,000 Customer Records  
**Tools:** Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

---

##  Project Overview

ShopSmart is an E-Commerce Customer Purchase Prediction project developed using Machine Learning.

The project predicts whether a customer is likely to make a purchase based on demographic information, browsing behaviour, shopping activity, and payment preferences.

Using Logistic Regression, customers are classified into two categories:

- **1 – Purchase:** Customer makes a purchase.
- **0 – No Purchase:** Customer does not make a purchase.

The project also includes a Machine Learning Performance Dashboard to analyze customer behaviour and evaluate model performance.

##  Business Problem

E-Commerce businesses collect large amounts of customer browsing and transaction data. Identifying customers who are likely to purchase can help businesses improve marketing strategies and conversion rates.

ShopSmart uses customer behaviour data to predict purchasing decisions and generate meaningful business insights.

##  Dataset Description

The project uses a synthetic dataset containing **10,000 customer records**.

| Feature | Description |
|---|---|
| Customer_ID | Unique customer identifier |
| Age | Customer age |
| Gender | Customer gender |
| Device_Type | Device used for browsing |
| Traffic_Source | Source of website traffic |
| Membership_Type | Customer membership category |
| Session_Duration_Min | Time spent on website |
| Pages_Viewed | Number of pages visited |
| Products_Viewed | Number of products viewed |
| Cart_Value_INR | Shopping cart value |
| Previous_Orders | Previous order count |
| Payment_Preference | Preferred payment method |
| Purchase | Target variable (0 or 1) |

**Target Variable:** `Purchase`

- 0 = No Purchase
- 1 = Purchase

*Note: The dataset is synthetic and intended for educational and demonstration purposes.*

##  Key Project Results

### Model Performance

The Logistic Regression model achieved the following results on the testing dataset:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | **69.20%** |
| Precision | **70.63%** |
| Recall | **89.81%** |
| F1-Score | **79.00%** |
| ROC-AUC | **70.70%** |

### Dataset Distribution

| Dataset Information | Count |
|---|---:|
| Total Customers | 10,000 |
| Training Records (80%) | 8,000 |
| Testing Records (20%) | 2,000 |
| Actual Purchases (1) | 6,480 |
| Actual No Purchases (0) | 3,520 |

### Confusion Matrix Results

| Actual / Predicted | No Purchase (0) | Purchase (1) |
|---|---:|---:|
| No Purchase (0) | 220 | 484 |
| Purchase (1) | 132 | 1,164 |

**Interpretation:**

- 220 customers were correctly classified as No Purchase.
- 1,164 customers were correctly classified as Purchase.
- 484 customers were incorrectly predicted as Purchase.
- 132 customers who purchased were incorrectly predicted as No Purchase.

The model correctly classified **1,384 out of 2,000 testing records**.

##  Machine Learning Dashboard

The ShopSmart dashboard provides a visual overview of dataset distribution and model performance.

### Dashboard Preview

![ShopSmart Customer Purchase Prediction Dashboard](/5.%20Ecommerce%20Purchase%20Prediction(Logistic%20Regression)/Screenshots/ecommerce_purchase_dashboard.png)

### Dashboard Components

| Visualization | Result / Purpose |
|---|---|
| Total Customers | 10,000 |
| Model Accuracy | 69.20% |
| Precision | 70.63% |
| Recall | 89.81% |
| Actual Purchase Distribution | 6,480 purchases and 3,520 no purchases |
| Training vs Testing | 8,000 training and 2,000 testing records |
| Confusion Matrix | Displays correct and incorrect predictions |
| Model Evaluation Metrics | Accuracy, Precision, Recall, F1 and ROC-AUC |
| ROC Curve | AUC = 0.707 |
| Purchase Probability Distribution | Displays predicted purchase probabilities |

### Dashboard Report

The dashboard is also available in PDF format:

`ShopSmart_ML_Dashboard.pdf`

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Logistic Regression
- Jupyter Notebook / Google Colab

##  Project Workflow

### 1. Data Collection
Load the customer dataset using Pandas.

### 2. Exploratory Data Analysis
Analyze customer demographics, purchase distribution, numerical features, and categorical variables.

### 3. Data Preprocessing
- Handle missing values using SimpleImputer.
- Encode categorical variables using OneHotEncoder.
- Scale numerical variables using StandardScaler.
- Separate input features and target variable.

### 4. Train-Test Split
Split the dataset into:
- 80% Training Data
- 20% Testing Data

### 5. Model Building
Train a Logistic Regression classification model.

### 6. Model Evaluation
Evaluate the model using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix



##  Business Applications

- Customer purchase prediction.
- Targeted marketing campaigns.
- Customer engagement strategies.
- E-Commerce conversion analysis.
- Customer behaviour analytics.
- Data-driven business decisions.

##  Future Enhancements

- Implement Random Forest and Decision Tree classifiers.
- Compare multiple classification algorithms.
- Perform feature importance analysis.
- Develop a real-time purchase prediction application.
- Build an interactive dashboard using Streamlit or Power BI.
- Integrate live E-Commerce customer data.

##  Conclusion

The ShopSmart project demonstrates how Logistic Regression can be applied to predict E-Commerce customer purchase behaviour.

The model achieved **69.20% accuracy, 70.63% precision, and 89.81% recall** on the test dataset.

The dashboard provides useful insights into customer purchasing patterns and classification performance. The results also indicate opportunities to improve the model's ability to distinguish between purchase and no-purchase customers.

---

**Project:** ShopSmart – E-Commerce Customer Purchase Prediction  
**Algorithm:** Logistic Regression  
**Domain:** Machine Learning & E-Commerce Analytics  
**Purpose:** Educational and Analytical Demonstration
