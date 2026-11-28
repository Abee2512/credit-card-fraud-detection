# Credit Card Fraud Detection: Logistic Regression vs Random Forest

Detecting fraud in 284,807 card transactions (only 492 are fraud, 0.17%), and choosing alert thresholds by business cost instead of accuracy.

## Why accuracy is the wrong measure
A model that always predicts "not fraud" scores 99.83% accuracy and catches nothing. So I used precision, recall and net saving instead.

## Approach
- Data split into train, validation and test sets (stratified, so each keeps the same fraud rate)
- Two models: logistic regression (scaled features) and a random forest
- Each model's threshold chosen on the validation set by net saving: fraud amount caught minus a review cost of ₹58 per alert (3.5 minutes of analyst time at ₹1,000 an hour)
- Final scores measured once on the untouched test set

## Results (test set, 98 fraud cases)

| Model | Threshold | Fraud caught | False alarms | Precision | Recall | Net saving |
|---|---|---|---|---|---|---|
| Logistic regression | 0.05 | 80 | 42 | 0.66 | 0.82 | ₹9.2 lakh |
| Random forest | 0.5 | 77 | 4 | 0.95 | 0.79 | ₹8.9 lakh |

Net saving is similar. The forest raises far fewer false alarms, so fewer genuine customers are disturbed and fewer cases need review. Logistic regression catches slightly more fraud.

## Limitations
- The test set has only 98 fraud cases, so differences of a few cases are within noise
- Features V1-V28 are anonymised, so the models can't be explained in business terms
- The ₹58 review cost and the ₹106 per euro rate are my assumptions; amounts in the dataset are in euros
- The data covers about two days of transactions from European cardholders

## Data and how to run
Dataset: [Credit Card Fraud Detection on Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud). It isn't included here because of its size. Download `creditcard.csv`, put it in your Google Drive, update the path in the first cell, and run the notebook top to bottom in Google Colab.

Notebook: `credit_card_fraud_detection_baseline.ipynb`
