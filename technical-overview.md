# Technical Overview

## 1. Project objective

Investigate selected machine-learning classification techniques for credit card fraud detection in a severely imbalanced transaction dataset, and examine how explainability can help interpret model behaviour.

## 2. Dataset

The dissertation reports a publicly available Kaggle dataset of anonymised European card transactions:

- Total records: 339,607
- Fraud records: 1,782
- Fraud prevalence: approximately 0.525%
- Class ratio: approximately 190 legitimate transactions for each fraudulent transaction
- Source attributes described in the dissertation include transaction timestamp and amount, merchant information, cardholder and merchant geographic coordinates, cardholder date of birth, occupation and fraud label.

The raw data is not included in this repository. Obtain the dataset from its original authorised source and review its licence and terms before use.

## 3. Experimental models

The study compared:

- **Logistic Regression:** linear baseline classifier.
- **Random Forest:** tree-ensemble classifier.
- **XGBoost:** gradient-boosted tree classifier.

Each model was assessed under four data-treatment conditions, resulting in 12 model configurations.

## 4. Imbalance strategies

- **No Resampling:** models were trained without external resampling.
- **SMOTE:** synthetic minority oversampling technique.
- **ADASYN:** adaptive synthetic sampling.
- **SMOTE-ENN:** SMOTE oversampling combined with Edited Nearest Neighbours cleaning.

The dissertation states that resampling was applied only to the training partition. The original class distribution was retained in the test partition.

## 5. Preprocessing and feature engineering

The reported workflow included:

- Deriving transaction hour, day of week and month from timestamps.
- Deriving cardholder age from date-of-birth information.
- Calculating geographic distance between cardholder and merchant coordinates.
- Encoding categorical variables such as merchant name, merchant category, city, state and occupation.
- Applying `StandardScaler` to the model feature matrix.
- Performing stratified 80:20 train-test splitting before resampling, using random seed 42.

The dissertation describes a final feature matrix containing 14 features.

## 6. Evaluation

The study reports the following evaluation measures:

- Precision
- Recall
- F1-score
- Precision-Recall Area Under the Curve (PR-AUC)
- ROC-AUC
- Matthews Correlation Coefficient (MCC)

It also reports confusion-matrix analysis, threshold analysis for XGBoost and precision-recall / ROC curve comparisons.

Accuracy was not treated as the main selection metric because the severe class imbalance can make a classifier appear highly accurate while missing fraudulent transactions.

## 7. Explainability

SHAP was used to examine global feature importance and explain model predictions. The dissertation identifies population size as the most influential feature, followed by factors including merchant identity, geographic distance and transaction hour.

## 8. Software environment

The dissertation reports Python 3 in Google Colab and the following libraries:

- `pandas`
- `numpy`
- `scikit-learn`
- `imbalanced-learn`
- `xgboost`
- `shap`
- `matplotlib`
- `seaborn`

Exact package versions and full environment lockfiles were not specified in this repository package.

## 9. Limitations of this repository

This repository is a documentation record of the dissertation. It does not currently contain:

- The original Google Colab notebook or Python source files.
- The raw transaction dataset.
- Trained model files.
- A production API, user interface or deployment configuration.

Do not describe this repository as a runnable application until the actual notebook/source code and reproducibility instructions have been added.
