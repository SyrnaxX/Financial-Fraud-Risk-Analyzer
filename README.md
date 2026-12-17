<div align="center">

# 💳🕵️ Financial Fraud Risk Analyzer

**Explainable ML risk scoring for transactions — analysts review the riskiest first.**

<img src="assets/header.svg" alt="Under construction: building phase_0 --foundation. Progress 1 of 12 phases." width="100%"/>

![Status](https://img.shields.io/badge/status-under%20construction-FFC400?style=for-the-badge&labelColor=111)
![Phase](https://img.shields.io/badge/phase-0%20done%20%7C%201%20next-orange?style=for-the-badge&labelColor=111)
![Python](https://img.shields.io/badge/python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

<img src="assets/hazard.svg" width="100%" height="14" alt=""/>

## 🏗️ Build Roadmap

<div align="center"><img src="assets/roadmap.svg" alt="12-phase build roadmap: Phase 0 done, Phase 1 next, Phases 2 to 11 pending" width="100%"/></div>

<img src="assets/hazard.svg" width="100%" height="14" alt=""/>

## ✅ Construction Checklist

- [x] 📁 Repository created
- [x] 📝 Problem statement defined
- [ ] 📥 Dataset downloaded
- [ ] 🤖 Models (LogReg → Random Forest → XGBoost / LightGBM)
- [ ] 📊 Risk scoring + SHAP explanations
- [ ] ⚡ FastAPI backend
- [ ] 🖥️ Streamlit dashboard
- [ ] 🗄️ PostgreSQL logging + drift monitoring
- [ ] 🐳 Docker + deployment

> ⚠️ Nothing above the first two items is implemented yet. This README describes the plan, not the current state.

<img src="assets/hazard.svg" width="100%" height="14" alt=""/>

## 🎯 Problem Statement

Banks and fintech companies process massive transaction volumes, making manual fraud review slow and unscalable. Analysts waste time on legitimate transactions while real fraud slips through the queue.

This project estimates each transaction's fraud risk as a probability-based risk score, explains predictions using SHAP, and serves it through a dashboard with prediction logging and model monitoring — so analysts review the riskiest transactions first.

<div align="center"><img src="assets/problem-flow.svg" alt="Animated illustration of the problem and the planned solution" width="100%"/></div>

<img src="assets/hazard.svg" width="100%" height="14" alt=""/>

## 🧱 How It Will Work

```mermaid
flowchart LR
    A[Transaction] --> B[Feature Engineering]
    B --> C[ML Model]
    C --> D[Risk Score]
    D --> E[SHAP Explanation]
    E --> F[Analyst Dashboard]
    D --> G[(PostgreSQL Logs)]
```

<img src="assets/hazard.svg" width="100%" height="14" alt=""/>

## 🧰 Planned Tech Stack

| Layer | Tools |
|---|---|
| 🧪 Modeling | scikit-learn, XGBoost, LightGBM |
| 🔍 Explainability | SHAP |
| ⚡ Backend | FastAPI |
| 🖥️ Frontend | Streamlit |
| 🗄️ Storage | PostgreSQL |
| 📉 Monitoring | Drift checks |
| 🐳 Deployment | Docker |

<img src="assets/hazard.svg" width="100%" height="14" alt=""/>

## 📦 Dataset

**IEEE-CIS Fraud Detection** (Vesta) via [Kaggle](https://www.kaggle.com/competitions/ieee-fraud-detection/data)

- ~590k transactions, ~3.5% fraud (heavily imbalanced)
- License: competition rules — educational use only

<img src="assets/hazard.svg" width="100%" height="14" alt=""/>

## ⚠️ Limitations

- Learning prototype on a static dataset
- **Not** a production banking system
- No real-time transaction blocking
- Anonymized features limit interpretability

<img src="assets/hazard.svg" width="100%" height="14" alt=""/>

## 👨‍💻 Author

**Dheeraj** — BSc Computer Science, University of Delhi · GitHub: [@SyrnaxX](https://github.com/SyrnaxX)

<div align="center">

⭐ Star the repo to follow the build — new bricks are laid regularly. 🧱

</div>
