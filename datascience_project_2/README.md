# Credit Card Fraud Detection Project

## Project Overview
This project focuses on detecting fraudulent credit card transactions in a highly imbalanced dataset, where only about 0.17% of transactions are fraud.

The project involves data cleaning, exploratory data analysis, handling class imbalance with SMOTE, hyperparameter tuning, and model evaluation using Logistic Regression and Random Forest.

## Objectives
- Clean and prepare the dataset for analysis.
- Identify and handle duplicate records.
- Explore transaction amounts for fraud vs. legit transactions.
- Handle class imbalance using SMOTE inside a leakage-safe pipeline.
- Build and tune Logistic Regression and Random Forest models using GridSearchCV.
- Evaluate the models on a held-out test set using precision, recall, F1-score and the confusion matrix.
- Compare the models and select the best one for fraud detection.

## Technologies & Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn

## Key Features
- Data cleaning and duplicate removal
- Stratified train/test split
- SMOTE oversampling applied only to training folds (no data leakage)
- Pipeline-based modelling
- Hyperparameter tuning with GridSearchCV (3-fold CV, F1 scoring)
- Evaluation with fraud-focused metrics instead of accuracy

## Dataset
Credit Card Fraud Detection Dataset (Kaggle, ULB): https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

- 284,807 transactions and 31 columns (`Time`, `Amount`, and `V1`-`V28` anonymized PCA features)
- 283,726 transactions remain after removing 1,081 duplicates (473 fraud, 0.167%)
- Test set: 56,746 transactions, 95 of them fraud

The target variable is `Class`:
- `0` = Legit transaction
- `1` = Fraudulent transaction

The CSV is not included in this repository because of its size. Download it from Kaggle and place it next to the notebook as `creditcard.csv`.

## Results

**Cross-validation (training data)**

| Model | Best Parameter | CV F1 |
|---|---|---|
| Logistic Regression | `C = 0.01` | 0.104 |
| Random Forest | `max_depth = 15` | 0.812 |

**Held-out test set (fraud class)**

| Metric | Random Forest | Logistic Regression |
|---|---|---|
| Precision | 0.796 | 0.053 |
| Recall | 0.779 | 0.874 |
| F1-score | 0.787 | 0.101 |
| Frauds caught | 74 / 95 | 83 / 95 |
| False alarms | 19 | 1,470 |

Random Forest is the best model. It catches about 78% of fraud while wrongly flagging only 19 legit transactions. Logistic Regression catches slightly more fraud but produces about 1,450 more false alarms, which would block many genuine customers.

## Project Files
- `Credit_Card_Fraud_Detection.ipynb` – Jupyter Notebook containing the project workflow.

## How to Run
1. Clone or download this repository.
2. Download `creditcard.csv` from Kaggle and place it in the project folder.
3. Install the required Python libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
   ```
4. Open the notebook using Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Run the notebook cells sequentially. The Random Forest grid search can take 10-30 minutes depending on your machine.

## Author
**Rohail Ali**
