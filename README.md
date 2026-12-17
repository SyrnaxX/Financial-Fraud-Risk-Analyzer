# Financial Fraud Risk Analyzer 💳🕵️

> 🚧 Work in Progress — Phase 0: Project Foundation

## Problem Statement
Banks and fintech companies process massive transaction volumes, making
manual fraud review slow and unscalable. This system will use machine
learning to estimate each transaction's fraud risk as a probability-based
risk score, explain predictions using SHAP, and provide a dashboard with
prediction logging and model monitoring — so analysts review the riskiest
transactions first.

## Planned Features (not implemented yet)
- ML models: Logistic Regression → Random Forest → XGBoost/LightGBM
- Risk scoring + SHAP explanations
- FastAPI backend + Streamlit dashboard
- PostgreSQL logging + drift monitoring
- Docker + deployment

## Dataset
IEEE-CIS Fraud Detection (Vesta), via Kaggle:
https://www.kaggle.com/competitions/ieee-fraud-detection/data
~590k transactions, ~3.5% fraud. License: competition rules. Educational use.

## Limitations
Learning prototype on a static dataset. Not a production banking system.

## Author
Dheeraj — BSc Computer Science, University of Delhi