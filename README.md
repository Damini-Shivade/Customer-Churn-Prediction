# Customer Churn Prediction using Decision Tree

## Project Overview
This project predicts whether a telecom customer is likely to leave the company (churn) using a Decision Tree Classifier. It uses customer demographic details, subscribed services, contract information, and billing data to identify potential customer churn.

## Dataset
- **Dataset:** Telco Customer Churn
- **Source:** [IBM Telco Customer Churn Dataset – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Records:** 7,043 customers
- **Target Variable:** `Churn` (Yes/No)

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Google Colab

## Project Workflow
1. Loaded and explored the dataset.
2. Checked for missing values and duplicate records.
3. Converted `TotalCharges` into numeric format.
4. Handled missing values.
5. Applied binary encoding to binary categorical features.
6. Applied One-Hot Encoding to multi-category features.
7. Separated features and target variable.
8. Split the dataset into training and testing sets.
9. Trained a Decision Tree Classifier.
10. Evaluated model performance using accuracy, confusion matrix, precision, recall, and F1-score.

## Model Performance

**Decision Tree Classifier (Tuned)**

| Metric | Score |
|---|---:|
| Accuracy | 79.91% |
| Precision (Churn) | 63% |
| Recall (Churn) | 58% |
| F1-Score (Churn) | 0.61 |

## Key Learnings
- Data preprocessing and categorical encoding.
- Understanding Decision Tree Classification.
- Training and testing ML models.
- Evaluating classification performance.
- Understanding the importance of precision, recall, and F1-score.

## Future Improvements
- Hyperparameter tuning using GridSearchCV.
- Cross-validation.
- Comparing Decision Tree with Random Forest and other classification algorithms.
- Improving churn detection performance.

## Conclusion
This project demonstrates how a Decision Tree Classifier can be used to predict customer churn using telecom customer data. It also highlights the importance of preprocessing, model evaluation, and hyperparameter tuning in machine learning.
