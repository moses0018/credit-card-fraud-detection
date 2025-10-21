# Credit Card Fraud Detection Project

This project uses machine learning to detect fraudulent credit card transactions. It uses a highly imbalanced dataset from Kaggle and builds two models, a `RandomForestClassifier` and an `XGBClassifier`, to predict fraud.

## Project Purpose
The goal is to build a model that maximizes **fraud detection (Recall)** while minimizing **false positives (Precision)**.

## Workflow
1.  **Data Loading:** Loads the Kaggle credit card fraud dataset.
2.  **Data Preparation:** Uses `StandardScaler` to normalize the `Time` and `Amount` fields.
3.  **Handling Imbalance:** Uses **SMOTE** (Synthetic Minority Over-sampling TEchnique) on the training data to create a balanced dataset for the model to learn from.
4.  **Model Training:**
    * **Model 1:** `RandomForestClassifier` (Baseline)
    * **Model 2:** `XGBClassifier` (Improved Model)
5.  **Evaluation:** Compares the models using `Classification Report`, `Confusion Matrix`, and `AUC Score`.

## How to Run This Project
1.  Clone the repository.
2.  Install the required libraries:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Get the Data:** This project uses the "Credit Card Fraud Detection" dataset from Kaggle. Since the data file is too large for GitHub, you must download it yourself from here:
    [https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
4.  Place the `creditcard.csv` file in the root of the project folder.
5.  Run the Jupyter Notebook or Python script.

## Results
The `XGBClassifier` performed best, with a higher recall and precision in identifying fraudulent transactions.

