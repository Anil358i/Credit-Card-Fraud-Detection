# Experimental Results

## Dataset profile

The dataset contained 339,607 transactions, including 1,782 fraudulent transactions (approximately 0.525%). This severe class imbalance means that overall accuracy alone would not provide a useful picture of fraud-detection performance.

## Headline results

| Model configuration | Reported result | Metric |
|---|---:|---|
| Random Forest — No Resampling | 0.7558 | Best F1-score |
| XGBoost — No Resampling | 0.9101 | Best recall |
| XGBoost — No Resampling | 0.9100 | Best PR-AUC |
| Logistic Regression | 0.1182 | Best F1-score reported for Logistic Regression |
| Logistic Regression | 0.1474 | Best PR-AUC reported for Logistic Regression |

These values are transcribed from the dissertation abstract and experimental-results discussion.

## Interpretation

- Random Forest without external resampling achieved the strongest balance between precision and recall as measured by F1-score.
- XGBoost without external resampling identified the largest proportion of fraud cases according to recall and achieved the highest reported PR-AUC.
- Logistic Regression performed substantially worse than the ensemble approaches in the reported experiments.
- The results do not support the assumption that applying an external resampling method will always improve model performance. The best reported F1-score, recall and PR-AUC were achieved by models under the no-resampling condition.

## Explainability findings

The dissertation's SHAP analysis identified population size as the most influential feature. Merchant identity, geographic distance and transaction hour were also highlighted as influential.

## Important interpretation note

The best model depends on the operational objective. Higher recall can identify more fraud cases but may also generate more false alerts. F1-score balances precision and recall, while PR-AUC evaluates precision-recall performance across thresholds. Model selection in a real financial institution would also require cost-sensitive evaluation, calibration, validation on newer data, monitoring and governance.

## Scope

These are results from the dissertation's reported experiments. They should not be interpreted as proof of real-world deployment, guaranteed fraud prevention or performance on other datasets.
