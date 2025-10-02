
# Customer Churn Analysis & Prediction

## 📌 Project Overview

This project analyzes a telecommunications company’s customer dataset to **understand churn patterns** and build a foundation for predictive modeling. The work includes **data preparation, exploratory data analysis (EDA), segmentation, and insights extraction** to identify key drivers of churn.

---

## 🎯 Objectives

* Prepare and clean raw customer data for analysis.
* Explore demographic, behavioral, and financial factors affecting churn.
* Segment customers by tenure, contract type, and charges.
* Identify high-risk and high-value customer groups for retention strategies.
* Build a foundation for churn prediction modeling.

---

## 🛠️ Dataset

* **Source**: Telco Customer Churn dataset
* **Size**: 7,043 records × 21 features (after processing → 30 features)
* **Target Variable**: `Churn` (Yes/No)

Key features include:

* **Demographics**: Gender, Senior Citizen, Partner, Dependents
* **Services**: Phone service, Internet service, Streaming services, Tech support
* **Account**: Contract type, Payment method, Paperless billing
* **Financials**: Monthly charges, Total charges, Tenure

---

## 📊 Tasks & Findings

### 🔹 Task 1: Data Preparation

* Cleaned `TotalCharges` (numeric conversion, handled 11 missing values).
* Dropped non-predictive `customerID`.
* Encoded categorical variables (binary → numeric, multi-class → one-hot).
* Final dataset: **5634 training samples × 30 features**, **1409 testing samples × 30 features**.

---

### 🔹 Task 2: Exploratory Data Analysis (EDA)

* **Churn rate**: 26.54% (≈ 1 in 4 customers leave).
* **Demographics**:

  * No strong effect from gender.
  * Customers without partners/dependents churn more (~33%).
* **Tenure**:

  * <12 months tenure → 48% churn.
  * > 60 months tenure → only 6.7% churn.
* **Contract type**:

  * Month-to-month → **42.7% churn**.
  * Two-year → **2.8% churn** (most stable).
* **Payment method**:

  * Electronic check users → **45.3% churn** (highest).
  * Auto-pay users → ~15–17% churn (lowest).

---

### 🔹 Task 3: Customer Segmentation

* **By Tenure**:

  * Short tenure + high charges = highest churn group.
* **By Monthly Charges**:

  * High spenders (> $70) churn more (35.5%).
* **By Contract × Tenure**:

  * Month-to-month + short tenure = critical churn segment.
* **High-Value Risk Group**:

  * Long-tenure, high-paying customers on month-to-month still show **37% churn**.

---

## 🔑 Key Insights

* **Contract type & tenure** are the strongest churn predictors.
* **Electronic check users churn disproportionately**, suggesting friction in payment experience.
* **High-paying short-term customers** are the riskiest but most valuable — best candidates for retention efforts.

---

## 🚀 Next Steps

* **Task 4: Predictive Modeling** — Implement machine learning models (Logistic Regression, Random Forest, XGBoost) to predict churn.
* Feature importance analysis to guide **targeted retention strategies**.
* Build dashboards/visualizations for business stakeholders.

---

## 🛠️ Tech Stack

* **Languages**: Python
* **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
* **Environment**: Jupyter Notebook / VS Code

---


## 📢 Business Implications

* Promote **long-term contracts** to reduce churn.
* Incentivize **auto-pay methods** over electronic checks.
* Create tailored retention campaigns for **high-value short-term customers**.

---

✨ *This project demonstrates how data-driven insights can help reduce customer churn, optimize retention efforts, and improve long-term profitability.*

---

