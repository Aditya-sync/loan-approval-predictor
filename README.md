# Loan Approval Predictor

Predicts whether a loan will be approved using a Logistic Regression pipeline. Includes data preprocessing, classification metrics, and model comparison.

## Dataset

- **Source:** [Loan Prediction Dataset – Kaggle](https://www.kaggle.com/datasets/altruistdelhite04/loan-prediction-problem-dataset)
- **Rows:** 614
- **Features used:** Gender, Married, Education, Income, Loan Amount, Credit History, Property Area

## What I did

- Handled missing values using mode and median
- Encoded categorical columns using LabelEncoder
- Built an sklearn Pipeline with StandardScaler + Logistic Regression
- Evaluated using Accuracy, Precision, Recall and F1 Score
- Compared with Decision Tree classifier

## Results

| Metric   | Logistic Regression | Decision Tree |
| -------- | ------------------- | ------------- |
| Accuracy | 0.8229              | 0.7708        |
| F1 Score | 0.8889              | 0.8429        |

> Fill in your actual numbers after running the notebook.

## How to run

```
pip install -r requirements.txt
```

Then open `loan_predictor.ipynb` and run all cells.

## Libraries used

- pandas
- scikit-learn
- matplotlib
- seaborn
