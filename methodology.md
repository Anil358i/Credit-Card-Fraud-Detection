# Research Methodology

## Research design

The dissertation describes a quantitative, controlled comparative experiment using secondary transaction data. Three classifiers were compared under four data-treatment conditions while keeping the main data split and preprocessing workflow consistent.

## Dataset preparation

The study used 339,607 anonymised European card transactions, including 1,782 fraud cases. The target label was binary: legitimate transaction or fraudulent transaction.

## Feature preparation

The reported preparation pipeline included:

1. Deriving hour, day-of-week and month from transaction timestamps.
2. Deriving cardholder age from date-of-birth information.
3. Computing geographic distance between cardholder and merchant coordinates.
4. Label-encoding selected categorical attributes.
5. Standardising the model features with `StandardScaler`.

The dissertation reports a final feature matrix of 14 variables.

## Train-test split and leakage control

A stratified 80:20 train-test split was used with random seed 42. The reported split contained 271,685 training transactions and 67,922 test transactions.

Resampling was applied to the training partition only. The held-out test set retained the original class distribution. This design helps avoid information leakage from synthetic or resampled observations into model evaluation.

## Experimental matrix

| Classifier | No resampling | SMOTE | ADASYN | SMOTE-ENN |
|---|---:|---:|---:|---:|
| Logistic Regression | ✓ | ✓ | ✓ | ✓ |
| Random Forest | ✓ | ✓ | ✓ | ✓ |
| XGBoost | ✓ | ✓ | ✓ | ✓ |

Total: 12 experimental configurations.

## Evaluation approach

The dissertation reports precision, recall, F1-score, PR-AUC, ROC-AUC and MCC. F1-score was used as the primary ranking measure, with PR-AUC as a secondary ranking measure when results were close.

Confusion matrices were used to inspect true positives, false positives, true negatives and false negatives. Threshold analysis was also carried out for XGBoost to examine the precision-recall trade-off across classification thresholds.

## Explainability

SHAP was applied to interpret model behaviour and identify influential features. The dissertation reports global feature-importance analysis and local explanations.

## Reproducibility notes

The dissertation reports a global random seed of 42 and Google Colab as the execution environment. To reproduce the work, the original notebook, exact dataset version, package versions, model parameters and all preprocessing steps should be preserved and added to this repository. Those executable artefacts are not included in the current documentation package.
