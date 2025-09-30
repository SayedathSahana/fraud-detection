Fraud Detection using Machine Learning
---------------------------------------

Project Overview:

Financial fraud costs the world billions every year. Traditional rule-based systems often fail when fraudsters invent new patterns.
This project builds a machine learning model to classify financial transactions as fraudulent or genuine.

I also deployed a Streamlit app where users can enter transaction details and instantly check if the transaction might be fraudulent.


Dataset:

- Source: AIML dataset (6.3M financial transactions).

- Transaction types: CASH-IN, CASH-OUT, DEBIT, PAYMENT, TRANSFER.

- Target: isFraud (1 = fraud, 0 = not fraud).

- Challenge: Only 0.13% of transactions are fraud → strong class imbalance.


Data Analysis & Insights:

- Fraud occurs mostly in TRANSFER and CASH-OUT transactions.

- Fraud amounts are usually larger than normal ones.

- Balance inconsistencies (e.g., sender’s balance becoming negative) are strong indicators of fraud.

- Fraud cases appear consistently over time (not random).


Model Building:

1. Preprocessing:

- Scaled numeric features (amount, balances).

- OneHotEncoded categorical feature (type).

2. Algorithm: Logistic Regression (with class_weight="balanced").

3. Split: 70% training / 30% testing.


Results:

1. Accuracy: 94%

2. Recall (Fraud Detection): 94%

3. Precision (Fraud Detection): 2% → many false positives.


Note: Model is good at catching frauds (high recall) but not precise (too many false alarms).
This is expected due to class imbalance.


Deployment (Streamlit App):

Input: transaction details (type, amount, balances).

Output:

- Green → Safe transaction.

- Red → Possible fraud.


Challenges & Future Work:

1. Challenges:

- Class imbalance (fraud <1%).

- Logistic regression → low precision.

2. Future Improvements:

- Try advanced models (Random Forest, XGBoost, Neural Nets).

- Apply resampling (SMOTE, undersampling).

- Add explainability (SHAP/LIME).

- Deploy at scale for real-time fraud detection.


Reflection:

Through this project, I learned:

- Handling imbalanced datasets.

- Building ML pipelines with preprocessing.

- Deploying ML models using Streamlit.


This is a complete end-to-end ML project, from data analysis → model building → deployment.
