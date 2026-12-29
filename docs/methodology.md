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


## 2. Data Cleaning

### 2.1 Objective

The objective of this stage was to investigate and address data-quality issues in the Home Credit application datasets before conducting exploratory data analysis and feature engineering.

The original training and testing datasets were preserved. Working copies were created so that cleaning operations could be performed without modifying the source files.

### 2.2 Special-Value Treatment

An investigation of `DAYS_EMPLOYED` identified the value `365243`, which represents a placeholder rather than a meaningful employment duration.

The following treatment was applied:

- Created a binary indicator, `DAYS_EMPLOYED_ANOMALY`, to identify observations containing the placeholder.
- Replaced `365243` with a missing value (`NaN`) in `DAYS_EMPLOYED`.
- Applied the same transformation to both training and testing datasets.

The indicator preserves information about the original placeholder while preventing it from being interpreted as a genuine employment duration.

### 2.3 Missing-Value Assessment

Missing values were examined across numerical and categorical variables in both datasets.

The analysis included:

- Missing-value counts and percentages.
- Comparison of missingness between training and testing datasets.
- Identification of variables with high proportions of missing observations.
- Investigation of missingness patterns across related property variables.

Property-related variables, including `COMMONAREA`, `NONLIVINGAPARTMENTS`, `LIVINGAPARTMENTS`, `FLOORSMIN` and `YEARS_BUILD`, exhibited substantial missingness.

These variables were retained at this stage. Missing observations were not automatically removed or imputed, as missingness may contain useful information about applicant characteristics.

Imputation decisions will be evaluated during subsequent modelling and preprocessing stages.

### 2.4 Duplicate and Identifier Checks

The datasets were examined for duplicate observations and inconsistencies involving borrower identifiers.

The following checks were performed:

- Duplicate full-row observations.
- Duplicate `SK_ID_CURR` values within each dataset.
- Overlap of borrower identifiers between training and testing datasets.
- Consistency of feature columns across the two datasets.

No duplicate rows or duplicate borrower identifiers were identified. No borrower identifiers overlapped between the training and testing datasets.

The training dataset contains the additional `TARGET` variable, which is absent from the testing dataset. After excluding `TARGET`, the feature columns were identical.

### 2.5 Numerical Variable Assessment

Numerical variables were profiled to identify unusual distributions, extreme observations and potential data-quality issues.

Particular attention was given to financial variables such as:

- `AMT_INCOME_TOTAL`
- `AMT_CREDIT`
- `AMT_ANNUITY`
- `AMT_GOODS_PRICE`

Distributional characteristics, skewness, missing values and potential outliers were investigated.

Extreme observations were retained because their validity could not be established as erroneous from the initial profiling alone. No arbitrary capping or deletion of observations was performed.

### 2.6 Categorical Variable Assessment

Categorical variables were examined for missing values, unusual category labels and potentially rare categories.

The following standardisation decisions were implemented:

- `CODE_GENDER`: The category `XNA` was replaced with a missing value because it represented an unspecified gender code and occurred in only a very small number of observations.
- `ORGANIZATION_TYPE`: The category `XNA` was retained as an explicit category because it occurred frequently.
- `NAME_FAMILY_STATUS`: The category `Unknown` was retained as an explicit category.

No observations were removed as a consequence of these treatments.

### 2.7 Final Data Validation

The cleaned datasets were subjected to structural and numerical integrity checks.

The final validation confirmed:

- Training dataset dimensions: 307,511 observations and 123 columns.
- Testing dataset dimensions: 48,744 observations and 122 columns.
- Identical feature columns across training and testing datasets, excluding `TARGET`.
- No duplicate rows.
- No duplicate borrower identifiers.
- No overlap between training and testing borrower identifiers.
- No remaining `365243` placeholder values in `DAYS_EMPLOYED`.
- No missing values in `DAYS_EMPLOYED_ANOMALY`.
- No infinite numerical values.

The saved datasets were subsequently reloaded and compared with the working DataFrames. Their dimensions and column structures matched exactly, confirming successful persistence.

### 2.8 Saving and Further Preprocessing

The resulting datasets were saved as:

- `application_train_cleaned.csv`
- `application_test_cleaned.csv`

The datasets retain missing observations and extreme numerical values where no evidence justified their removal or replacement.

Model-specific preprocessing, including imputation, categorical encoding, scaling and feature selection, will be conducted in subsequent stages. Transformations that require estimating parameters from data will be fitted using training data only and applied to validation or test data without refitting.

### 2.9 Limitations

The cleaning stage does not establish that every unusual observation is erroneous or that every missing value can be reliably reconstructed.

The treatment of missing values, extreme observations and potentially informative categories will be evaluated further through exploratory analysis and model validation.

The `TARGET` variable indicates payment difficulties in the dataset and should not automatically be interpreted as a formal Basel regulatory default classification.
