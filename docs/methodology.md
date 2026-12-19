# Project Methodology

## 1. Dataset Overview

This project uses the Home Credit Default Risk dataset to investigate borrower characteristics, historical credit behaviour, payment patterns and credit risk.

The dataset consists of eight CSV files:

- application_train
- application_test
- bureau
- bureau_balance
- previous_application
- POS_CASH_balance
- credit_card_balance
- installments_payments

## 2. Initial Data Profiling

Initial profiling examines:

- Dataset dimensions
- Column names and data types
- Missing values and missing-value percentages
- Unique identifiers
- Candidate primary keys
- Relationships between datasets

## 3. Identifier and Key Validation

The initial investigation identified the following candidate keys:

| Dataset | Candidate key |
|---|---|
| application_train | SK_ID_CURR |
| application_test | SK_ID_CURR |
| bureau | SK_ID_BUREAU |
| bureau_balance | SK_ID_BUREAU, MONTHS_BALANCE |
| previous_application | SK_ID_PREV |
| POS_CASH_balance | SK_ID_PREV, MONTHS_BALANCE |
| credit_card_balance | SK_ID_PREV, MONTHS_BALANCE |
| installments_payments | Surrogate record identifier required |

The proposed three-column combination in `installments_payments` is not unique. Repeated combinations represent multiple records associated with the same scheduled instalment and must not automatically be removed.

No completely identical rows were identified in the initial duplicate check.

## 4. Missing-Value Assessment

Missing values are being profiled before any imputation or deletion decisions.

In `installments_payments`, 2,905 records have missing values in both `AMT_PAYMENT` and `DAYS_ENTRY_PAYMENT`. These records will be retained for further investigation.

### Property-Variable Missingness Analysis

An investigation of the 15 most incomplete property-related variables in `application_train.csv` revealed substantial overlap in their missingness patterns.

- 83,095 applicants (approximately 27.0%) had none of the 15 variables missing.
- 201,794 applicants (approximately 65.6%) had all 15 variables missing.
- The missingness indicators exhibited strong positive correlations, suggesting that property-related information tends to be unavailable collectively rather than independently.

A comparison of applicant characteristics showed that applicants with all 15 variables missing had lower average income, credit amounts and annuity amounts, and were slightly younger on average.

The observed `TARGET` rate was 6.93% among applicants with all 15 variables available, compared with 8.70% among applicants with all 15 variables missing.

This indicates an association between property-information availability and the observed payment-difficulty rate. It does not establish causation, and the difference may partly reflect other applicant characteristics.

These findings will be considered during feature selection, missing-value treatment and model validation. No variables or observations were removed during this profiling exercise.

### Target Variable Distribution and Class Imbalance

The training dataset contains 307,511 applicants, of whom 282,686 (91.93%) belong to the non-payment-difficulty class (`TARGET = 0`) and 24,825 (8.07%) belong to the payment-difficulty class (`TARGET = 1`).

The resulting majority-to-minority class ratio is approximately 11.39:1, indicating substantial class imbalance.

This imbalance has important implications for predictive modelling. A classifier that predominantly predicts the majority class could achieve high overall accuracy while failing to identify applicants experiencing payment difficulties.

Consequently, model evaluation will not rely on accuracy alone. Recall, precision, F1-score, ROC-AUC, PR-AUC and probability calibration will also be considered. Class-imbalance treatments, if required, will be evaluated within the training process to prevent data leakage.

## 5. Data Integrity

Relationships between the datasets will be validated before database integration.

Historical records will be aggregated to appropriate borrower or previous-loan levels before joining them to the main applicant dataset. This prevents unintended row multiplication and double-counting.

## 6. Modelling and Risk Analysis

The planned analysis includes:

- Exploratory data analysis
- Feature engineering
- Logistic regression
- Random forest
- XGBoost
- Model validation and calibration
- Payment-difficulty probability estimation
- Risk segmentation
- Expected-loss scenario analysis
- Portfolio analysis and stress testing

## 7. Methodological Limitations

The `TARGET` variable represents payment difficulties as defined by the Home Credit dataset. It should not automatically be interpreted as a formally established Basel default event.

Any LGD, EAD and expected-loss calculations will use clearly documented assumptions or proxies where direct observations are unavailable.
