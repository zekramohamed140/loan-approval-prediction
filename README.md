# Loan Approval Prediction

Binary classification model that predicts whether a loan application will be rejected or approved.

## Dataset
[Loan-Approval-Prediction-Dataset](https://www.kaggle.com/datasets/architsharma01/loan-approval-prediction-dataset) (Kaggle), 4,269 applications. Download `loan_approval_dataset.csv` and place it next to the notebook.

## Approach
- Cleaning, missing-value handling and categorical encoding
- Logistic Regression vs. Decision Tree
- Imbalance handling: class weights and SMOTE
- Evaluation with precision, recall and F1-score (positive class: Rejected)

## Results (test set)
| Model | Strategy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | Baseline | 0.916 | 0.876 | 0.896 |
| Logistic Regression | Class weights | 0.906 | 0.926 | 0.916 |
| Logistic Regression | SMOTE | 0.908 | 0.913 | 0.910 |
| Decision Tree | Baseline | 0.990 | 0.935 | 0.962 |
| Decision Tree | Class weights | 0.952 | 0.991 | 0.971 |
| Decision Tree | SMOTE | 0.944 | 0.991 | 0.967 |

Selected model (by cross-validation F1): **Decision Tree with SMOTE**.
The most important feature is `cibil_score`.

## Tools
Python, Pandas, Scikit-learn, imbalanced-learn, Matplotlib

## Run
    pip install pandas scikit-learn imbalanced-learn matplotlib jupyter
