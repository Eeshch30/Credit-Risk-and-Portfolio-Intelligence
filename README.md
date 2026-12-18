# Credit Risk & Portfolio Intelligence

### Credit Risk Modelling | Statistical Analysis | Portfolio Analytics | Machine Learning

## Project Overview

This project develops an end-to-end credit risk analytics framework using the **Home Credit Default Risk** dataset.

The objective is to investigate borrower characteristics, historical credit behaviour and repayment patterns to identify factors associated with payment difficulties and develop predictive models for borrower risk assessment.

The project combines data engineering, relational database management, statistical analysis, machine learning, credit risk measurement and interactive business intelligence.

The analytical workflow uses **Python, Oracle SQL, SAS and Power BI**, integrating borrower-level modelling with portfolio-level risk analysis and scenario-based stress testing.

## Business Problem

Financial institutions face the challenge of assessing the creditworthiness of borrowers while managing the possibility of repayment difficulties and potential credit losses.

Inadequate risk assessment can lead to poor lending decisions, higher default exposure and inefficient allocation of credit.

This project aims to address these challenges by:

- Identifying borrower characteristics associated with payment difficulties.
- Analysing historical borrowing and repayment behaviour.
- Developing predictive credit risk models.
- Estimating borrower-level probability of payment difficulties.
- Segmenting borrowers according to predicted risk.
- Evaluating model performance, reliability and interpretability.
- Analysing portfolio risk under alternative economic and credit-risk scenarios.

## Dataset

**Source:** [Home Credit Default Risk – Kaggle](https://www.kaggle.com/competitions/home-credit-default-risk/data)

The project uses eight interconnected datasets:

| Dataset | Description |
|---|---|
| application_train | Applicant information and target variable |
| application_test | Applicant information without target labels |
| bureau | Previous credit records from external credit bureaus |
| bureau_balance | Monthly history of previous bureau credits |
| previous_application | Historical loan applications |
| POS_CASH_balance | Historical POS and cash-loan balances |
| credit_card_balance | Historical credit-card balances |
| installments_payments | Historical installment repayment information |

The datasets are connected through borrower and previous-loan identifiers, enabling relational analysis and borrower-level feature engineering.

**Target variable:** `TARGET`

The target indicates whether an applicant experienced payment difficulties. It is used as a proxy outcome for predictive modelling and should not be interpreted as a formally established Basel regulatory default classification.

Raw datasets will be kept separate from processed data.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Data processing, statistical analysis and machine learning |
| Pandas & NumPy | Data manipulation and numerical computation |
| Matplotlib & Seaborn | Exploratory data visualization |
| Scikit-learn | Predictive modelling and model evaluation |
| XGBoost | Gradient boosting classification |
| SHAP | Model explainability |
| Oracle SQL | Relational database management, data validation and analytical queries |
| SAS | Independent statistical modelling and performance analysis |
| Power BI | Interactive dashboards and portfolio reporting |

## Project Methodology

### 1. Data Engineering and Database Management

- Dataset inspection and data quality assessment.
- Missing-value and duplicate analysis.
- Relational database design.
- Oracle SQL data loading and validation.
- Primary key, foreign key and composite key identification.
- Relational joins and borrower-level aggregations.
- SQL-based analytical feature generation.

### 2. Exploratory Data Analysis

- Univariate and bivariate analysis.
- Borrower demographic and financial characteristics.
- Income, loan amount and annuity distributions.
- Historical credit and repayment behaviour.
- Correlation and relationship analysis.
- Comparison of borrowers with and without recorded payment difficulties.

### 3. Feature Engineering

- Historical credit exposure variables.
- Previous application characteristics.
- Repayment behaviour indicators.
- Delinquency-related variables.
- Borrower financial and demographic characteristics.
- Weight of Evidence (WoE) and Information Value (IV).
- Missing-value indicators and appropriate variable transformations.

### 4. Credit Risk Modelling

The project will compare multiple supervised classification algorithms:

- Logistic Regression.
- Random Forest.
- XGBoost.

The modelling process will include:

- Training and testing datasets.
- Feature selection and preprocessing.
- Maximum Likelihood Estimation in Logistic Regression.
- Hyperparameter tuning.
- Cross-validation.
- Class imbalance handling.
- Model comparison and selection.

### 5. Model Validation and Explainability

Model performance will be evaluated using:

- Confusion Matrix.
- Accuracy, Precision and Recall.
- F1-score.
- ROC Curve and ROC-AUC.
- Gini Coefficient.
- Kolmogorov-Smirnov (KS) Statistic.
- Precision-Recall Curve.
- Log Loss and Brier Score.
- Probability calibration.
- SHAP-based model interpretation.

The analysis will consider both predictive discrimination and probability reliability rather than relying exclusively on accuracy.

### 6. Credit Risk Measurement

The project will investigate borrower-level and portfolio-level risk measurements:

- Probability of Default (PD) / payment-difficulty probability proxy.
- Loss Given Default (LGD).
- Exposure at Default (EAD).
- Expected Loss (EL).
- Debt burden indicators.
- Borrower risk segmentation.
- Internal risk grading.
- Portfolio exposure and risk concentration.

Where LGD and EAD cannot be directly observed, explicitly documented assumptions or proxies will be used. Resulting expected-loss calculations will be presented as scenario-based estimates rather than regulatory capital calculations.

### 7. Portfolio Analytics and Stress Testing

- Portfolio-level risk distribution.
- Borrower risk segmentation.
- Exposure concentration.
- Expected-loss sensitivity analysis.
- Baseline, moderate-stress and severe-stress scenarios.
- Changes in portfolio risk under alternative assumptions.
- Risk-based lending strategy simulations.

### 8. SAS Statistical Analysis

Selected analyses will be independently implemented in SAS to examine:

- Logistic Regression.
- Parameter estimation.
- Odds ratios.
- Classification performance.
- ROC curves and AUC.

Python and SAS results will be compared where equivalent modelling specifications can be established.

### 9. Power BI Dashboard

The final dashboard will present the project's analytical findings through interactive visualizations.

Planned dashboard sections:

1. Executive Overview.
2. Borrower Risk Analysis.
3. Model Performance.
4. Portfolio Intelligence.
5. Stress Testing and Scenario Analysis.

## Repository Structure

```text
Credit-Risk-and-Portfolio-Intelligence/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
│
├── sql/
│
├── notebooks/
│
├── src/
│
├── sas/
│
├── dashboard/
│
├── reports/
│
├── docs/
│
├── models/
│
└── tests/
```

## Key Financial and Statistical Concepts

The project incorporates concepts from:

- Credit scoring and borrower risk assessment.
- Logistic Regression and Maximum Likelihood Estimation.
- Probability estimation and model calibration.
- Weight of Evidence and Information Value.
- Discrimination and classification performance.
- Probability of Default, Loss Given Default and Exposure at Default.
- Expected Credit Loss.
- Portfolio risk and exposure concentration.
- Credit risk sensitivity and stress testing.

## Limitations and Assumptions

- The Home Credit target represents payment difficulties, not necessarily a formally defined regulatory default.
- Model-derived probabilities are predictive estimates and are not Basel-compliant regulatory PD estimates.
- LGD and EAD may require assumptions or proxy measures because complete recovery and exposure information is not directly available.
- Internal borrower risk grades will not be presented as external credit-rating-agency ratings.
- Stress-testing results will depend on documented scenario assumptions.
- Model performance may be affected by class imbalance, data limitations and potential selection bias.
- Feature engineering and validation will account for the risk of data leakage.

## Project Status

**Currently in development.**

The project is being developed progressively, beginning with dataset profiling, relational database design and data quality assessment.

Completed analyses, model results, dashboard screenshots and quantitative findings will be documented here as the project progresses.

## Author

Eeshani Chakraborty

M.Sc. Data Science

Interested in Credit Risk Analytics, Financial Data Science, Predictive Modelling, Portfolio Analytics and Quantitative Risk Assessment.
