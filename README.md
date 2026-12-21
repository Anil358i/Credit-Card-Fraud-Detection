# Credit Card Fraud Detection Using Machine Learning

**MSc Computer Science dissertation project**

A comparative machine-learning study investigating credit card fraud detection under severe class imbalance. The project evaluates three classifiers and four data-treatment strategies using transaction data, imbalance-aware metrics and SHAP explainability.

## Research summary

The study analysed **339,607 anonymised European card transactions**, of which **1,782 (approximately 0.525%)** were labelled fraudulent. The central challenge was to identify rare fraudulent transactions without relying on misleading overall accuracy.

Three classifiers were evaluated:

- Logistic Regression
- Random Forest
- XGBoost

Each classifier was tested under four data-treatment conditions:

- No resampling
- SMOTE
- ADASYN
- SMOTE-ENN

This produced 12 experimental configurations.

## Key findings

| Finding | Result reported in the dissertation |
|---|---:|
| Dataset size | 339,607 transactions |
| Fraudulent transactions | 1,782 (approximately 0.525%) |
| Best F1-score | 0.7558 — Random Forest, no resampling |
| Highest recall | 0.9101 — XGBoost, no resampling |
| Highest PR-AUC | 0.9100 — XGBoost, no resampling |

The results show that the strongest model depends on the evaluation objective: Random Forest produced the best F1-score, while XGBoost produced the highest recall and PR-AUC in the reported experiments.

SHAP analysis identified population size as the most influential feature in the study, with merchant identity, geographic distance and transaction hour also identified as influential.

## Methodology at a glance

1. Load and inspect the anonymised transaction dataset.
2. Preprocess transaction data and engineer time, age and geographic-distance features.
3. Encode categorical variables and standardise numerical features.
4. Split the data using stratified 80:20 train-test sampling.
5. Apply resampling strategies to the training data only.
6. Train and compare the three classifiers across all 12 configurations.
7. Evaluate using precision, recall, F1-score, PR-AUC, ROC-AUC and Matthews correlation coefficient (MCC).
8. Use confusion matrices, threshold analysis and SHAP to interpret model behaviour.

The train-test split was performed before resampling to avoid contaminating the held-out test data.

## Tools and libraries

- Python 3
- Google Colab
- Pandas and NumPy
- Scikit-learn
- imbalanced-learn
- XGBoost
- SHAP
- Matplotlib and Seaborn

See [`docs/technical-overview.md`](docs/technical-overview.md), [`docs/methodology.md`](docs/methodology.md) and [`docs/results.md`](docs/results.md) for more detail.

## Repository contents

```text
credit-card-fraud-detection/
├── README.md
├── requirements.txt
└── docs/
    ├── technical-overview.md
    ├── methodology.md
    └── results.md
```

## Project status and reproducibility

This repository currently documents the dissertation research and its reported methodology and findings. The original Google Colab notebook, executable source code, raw dataset and generated model artefacts have **not** been included in this package. Therefore, this repository is not yet a directly runnable implementation.

If the original notebook or code is added later, include setup instructions, the exact dataset source and version, execution steps, and any required configuration. Do not upload restricted or personally identifiable transaction data.

## Academic context

This work was completed as an MSc Computer Science dissertation. It is an academic experimental study, not a production fraud-detection service and not financial advice or a claim of deployment in a banking environment.

## Author

**Anil Adepu**  
MSc Computer Science — University of East London

---
