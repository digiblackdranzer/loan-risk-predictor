# 🏦 Loan Risk Prediction (AMRP Dataset)

This project focuses on predicting loan default risk using machine learning techniques. It analyzes borrower data, performs preprocessing, and builds predictive models to classify whether a loan is likely to default.

The implementation is provided as a Jupyter Notebook:
`AMRP Loan Dataset Result.ipynb`

---

## 📌 Project Overview

Loan default prediction is a critical problem in the financial domain. Accurately identifying high-risk borrowers helps financial institutions:

- Reduce financial losses
- Improve lending decisions
- Optimize risk management strategies

This project builds a complete ML pipeline from raw data to model evaluation.

---

## 📊 Dataset

- Dataset: **AMRP Loan Dataset**
- Type: Tabular financial data
- Target Variable: Loan status (Default / Non-default)

Typical features include:
- Applicant income
- Loan amount
- Credit history
- Employment details
- Demographic attributes

---

## ⚙️ Workflow

The notebook follows a structured ML pipeline:

### 1. Data Loading
- Import dataset
- Inspect structure and data types

### 2. Data Preprocessing
- Handle missing values
- Encode categorical variables
- Feature scaling (if applicable)

### 3. Exploratory Data Analysis (EDA)
- Distribution analysis
- Correlation checks
- Feature importance insights

### 4. Model Building
- Train machine learning model(s)
- Common choices:
  - Decision Tree
  - Logistic Regression
  - Random Forest (if used)

### 5. Model Evaluation
- Accuracy score
- Confusion matrix
- Classification report
- Precision / Recall / F1-score

---

## 🧠 Model

The project primarily uses a **classification approach** to predict loan default risk.

> Example: Decision Tree classifier (widely used for interpretability in credit risk problems)

---

## 📈 Results

- Model performance evaluated using standard metrics
- Insights derived on key factors affecting loan default
- Comparison of predictions vs actual outcomes

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/digiblackdranzer/loan-risk-predictor.git
cd loan-risk-predictor
