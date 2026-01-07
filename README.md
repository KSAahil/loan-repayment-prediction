# 💰 Loan Repayment Prediction (Decision Trees & Random Forest)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/ML-Random_Forest-orange)
![Status](https://img.shields.io/badge/Domain-FinTech-success)

## 📌 Project Overview
This project applies **Decision Trees** and **Random Forest Classifiers** to financial data from LendingClub.com. The goal is to predict whether a borrower will pay back their loan in full.

**The Business Value:**
For banks and lending institutions, accurately assessing credit risk is crucial. By identifying high-risk borrowers before issuing a loan, institutions can minimize default rates and adjust interest rates according to the risk profile.

## 📊 Dataset Features
The dataset (`loan_data.csv`) includes historical data on borrowers:
* **credit.policy:** 1 if the customer meets the credit underwriting criteria.
* **purpose:** The purpose of the loan (credit_card, debt_consolidation, etc.).
* **int.rate:** The interest rate of the loan.
* **installment:** The monthly installments owed.
* **fico:** The FICO credit score of the borrower.
* **not.fully.paid:** The target variable (1 if the borrower defaulted, 0 if paid back).

## 🛠️ Methodology
1.  **Exploratory Data Analysis (EDA):**
    * Visualized the relationship between **FICO scores** and credit policy.
    * Analyzed loan trends by "Purpose" using countplots.
2.  **Data Preprocessing:**
    * Converted categorical features (like `purpose`) into dummy variables using One-Hot Encoding.
3.  **Modeling:**
    * **Model 1:** Single Decision Tree.
    * **Model 2:** Random Forest (Ensemble of Decision Trees).
4.  **Comparison:**
    * The Random Forest model generally provided better predictive performance by reducing variance and overfitting, which is common in single decision trees.

## 🚀 How to Run Locally

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/KSAahil/loan-repayment-prediction.git](https://github.com/KSAahil/loan-repayment-prediction.git)
    cd loan-repayment-prediction
    ```

2.  **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Launch Jupyter Notebook**
    ```bash
    jupyter notebook notebooks/risk_model.ipynb
    ```

## 📂 Directory Structure
```text
├── data/               # Dataset (loan_data.csv)
├── notebooks/          # Analysis and Modeling Notebook
├── requirements.txt    # Dependencies
└── README.md           # Project documentation