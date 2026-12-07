# Credit Scoring Model – CodeAlpha Internship

## Project Overview
This project uses Machine Learning classification algorithms to predict the creditworthiness of individuals based on financial information.

## Dataset
- Dataset: German Credit Risk Dataset
- Total Records: 1000
- Features: 20
- Target Variable: credit_risk
- Class 0: Bad Credit Risk (300 records)
- Class 1: Good Credit Risk (700 records)

## Algorithms Used
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Data Preprocessing
- Checked missing values and duplicate records.
- Performed categorical feature encoding.
- Split the dataset into training and testing sets.
- Applied feature scaling

## Model Evaluation
The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC Score

## Results

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 72% | 0.757 |
| Decision Tree | 68.5% | 0.637 |
| Random Forest | 73% | 0.737 |

## Conclusion
Random Forest achieved the highest accuracy, while Logistic Regression achieved the highest ROC-AUC score. Logistic Regression also showed better recall for identifying bad credit-risk cases.
