# Fraud Detection Model

## Overview
This project implements a **machine learning-based fraud detection system** using transaction data. The model identifies potentially fraudulent financial transactions by analyzing key transaction features and patterns.

A **Logistic Regression model** was trained using a preprocessing pipeline to handle categorical and numerical features, and the final model is saved as `fraud_detection_pipeline.pkl`.

## Dataset
- **File:** `fraud.csv`
- **Key Features Used for Prediction:**
  - `type` – Transaction type (e.g., TRANSFER, CASH_OUT, PAYMENT, DEBIT)
  - `amount` – Transaction amount
  - `oldbalanceOrg` – Initial balance of the origin account
  - `newbalanceOrig` – New balance of the origin account after the transaction
  - `oldbalanceDest` – Initial balance of the destination account
  - `newbalanceDest` – New balance of the destination account after the transaction
- **Target Variable:** `isFraud` (1 = Fraudulent, 0 = Legitimate)

## Feature Engineering
- Added:
  - `balanceDiffOrig = oldbalanceOrg - newbalanceOrig`
  - `balanceDiffDest = newbalanceDest - oldbalanceDest`
- Dropped columns:
  - `step`
  - `nameOrig`
  - `nameDest`
  - `isFlaggedFraud`

## Model
- **Algorithm:** Logistic Regression  
- **Preprocessing:**
  - `OneHotEncoder` for `type` (categorical)
  - `StandardScaler` for numerical features
- **Pipeline:** Implemented using `sklearn.pipeline.Pipeline`
- **Saved Model:** `fraud_detection_pipeline.pkl`

## Installation

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Ensure the model file (`fraud_detection_pipeline.pkl`) and dataset (`fraud.csv`) are in the project directory.

## Usage

### 1. Running the Streamlit Application
Run the fraud detection app to test single or batch predictions:
```bash
streamlit run fraud_detection1.py
```
- **Single Prediction Mode:** Enter transaction details manually.
- **Batch Prediction Mode:** Upload a CSV file with transaction data.

### 2. Prediction Output
- The app will display:
  - Fraud/Not Fraud classification
  - (If the model exposes it) prediction probability
  - Summary for batch uploads (fraud vs non-fraud)

## Project Structure
```
fraud-detection/
│
├── fraud.csv                      # Dataset
├── fraud_detection_pipeline.pkl   # Trained ML model
├── fraud_detection1.py            # Streamlit application
├── Fraud_detection_model.ipynb    # Jupyter notebook (training & analysis)
└── README.md                      # Project documentation
```

## Future Enhancements
- Add support for additional ML models (Random Forest, XGBoost)
- Deploy as a cloud-based API (FastAPI/Cloud Run)
- Improve UI with more visual analytics for batch results

## License
This project is released for educational purposes.
