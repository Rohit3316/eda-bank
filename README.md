# 📊 Consumer Lending Risk Insights Through Data-Driven Analytics

## 📌 Project Overview

This project focuses on analyzing consumer loan applicants and their historical lending behavior to identify the key factors influencing loan default.

Using **Exploratory Data Analysis (EDA)** and **Statistical Hypothesis Testing**, the project uncovers borrower risk patterns and provides actionable insights to help financial institutions improve lending decisions, reduce default rates, and optimize loan approval strategies.

The analysis simulates the responsibilities of a **Credit Risk Analyst** working in a bank, NBFC, or fintech lending organization.

---

## 🎯 Business Objectives

- Identify key factors associated with loan default.
- Compare borrower characteristics between defaulters and non-defaulters.
- Analyze the impact of previous loan history on future default risk.
- Validate business observations using statistical hypothesis testing.
- Develop data-driven recommendations for credit risk management.

---

## 📂 Dataset Description

The project uses three datasets:

### 1. `credit_risk_applicants.csv`
Contains current loan applicant information:
- Demographics
- Income and employment details
- Loan amount and annuity
- Family information
- External credit bureau scores
- Housing characteristics
- Target variable (`TARGET`)

### 2. `credit_risk_previous_loans.csv`
Contains historical loan application information:
- Previous loan status
- Approved and rejected applications
- Credit amounts
- Installment details
- Loan purposes
- Previous decision history

### 3. `credit_risk_metadata.csv`
Contains variable descriptions, data dictionary, and business definitions.

---

## ⚙️ Project Workflow

### 1. Data Cleaning
- Missing value analysis
- Removal of columns with more than 70% missing values
- Employment anomaly correction (`DAYS_EMPLOYED = 365243`)
- Outlier detection and treatment using IQR
- Data quality verification

### 2. Feature Engineering

Created business-relevant features:

| Feature | Description |
|---|---|
| `AGE_YEARS` | Applicant's age in years |
| `EMPLOYMENT_YEARS` | Years of employment |
| `CREDIT_INCOME_RATIO` | Credit amount relative to income |
| `ANNUITY_INCOME_RATIO` | Loan annuity relative to income |
| `INCOME_PER_MEMBER` | Income per family member |
| `AVG_EXT_SCORE` | Average external credit score |
| `REJECTION_RATE` | Proportion of previously rejected loans |

