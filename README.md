<div align="center">

<img src="assets/banner.svg" alt="Financial Fraud Risk Analyzer — under construction" width="100%"/>

![Status](https://img.shields.io/badge/status-under%20construction-FFC400?style=for-the-badge&logo=hammer&logoColor=black)
![Phase](https://img.shields.io/badge/phase-0%20foundation-orange?style=for-the-badge)
![Python](https://img.shields.io/badge/python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ML](https://img.shields.io/badge/ML-XGBoost%20%7C%20LightGBM-success?style=for-the-badge)
![SHAP](https://img.shields.io/badge/explainability-SHAP-8A2BE2?style=for-the-badge)

**🚧 Hard hats on — this project is being built in public, brick by brick. 🚧**

</div>

---

## 🎯 Problem Statement

Banks and fintech companies process **massive transaction volumes**, so manual fraud review is **slow and doesn't scale**. Analysts waste time on legitimate transactions while real fraud slips through the queue.

**This project** estimates each transaction's fraud risk as a **probability-based risk score**, explains *why* using **SHAP**, and serves it through a **dashboard with prediction logging and model monitoring** — so analysts review the **riskiest transactions first**.

<div align="center">
<img src="assets/problem-flow.svg" alt="Animated problem and solution flow" width="100%"/>
</div>

---

## 🧱 How It Will Work

```mermaid
flowchart LR
    A[💳 Transaction] --> B[🧹 Feature Engineering]
    B --> C[🤖 ML Model]
    C --> D[📊 Risk Score 0–1]
    D --> E[🔍 SHAP Explanation]
    E --> F[🖥️ Analyst Dashboard]
    D --> G[(🗄️ PostgreSQL Logs)]
    G --> H[📉 Drift Monitoring]
    style C fill:#FFC400,stroke:#111,color:#111
    style D fill:#f85149,stroke:#111,color:#fff
```

---

## 🏗️ Build Roadmap

<div align="center">
<img src="assets/roadmap.svg" alt="Animated build roadmap" width="100%"/>
</div>

### 🚧 Construction Checklist

- [x] 📁 Repository created
- [x] 📝 Problem statement defined
- [ ] 📥 Dataset downloaded & explored (EDA)
- [ ] 🤖 Models: Logistic Regression → Random Forest → XGBoost / LightGBM
- [ ] 📊 Risk scoring + SHAP explanations
- [ ] ⚡ FastAPI backend + Streamlit dashboard
- [ ] 🗄️ PostgreSQL prediction logging + drift monitoring
- [ ] 🐳 Docker + deployment

> ⚠️ **Nothing above the first two items is implemented yet.** This README describes the plan, not the current state.

---

## 🧰 Planned Tech Stack

| Layer | Tools |
|---|---|
| 🧪 Modeling | scikit-learn, XGBoost, LightGBM |
| 🔍 Explainability | SHAP |
| ⚡ Backend | FastAPI |
| 🖥️ Frontend | Streamlit |
| 🗄️ Storage | PostgreSQL |
| 📉 Monitoring | Data / prediction drift checks |
| 🐳 Deployment | Docker |

---

## 📦 Dataset

**IEEE-CIS Fraud Detection** (Vesta) via [Kaggle](https://www.kaggle.com/competitions/ieee-fraud-detection/data)

- ~590k transactions, ~3.5% fraud (heavily imbalanced)
- License: competition rules · Educational use only

---

## ⚠️ Limitations

This is a **learning prototype** trained on a static dataset. It is **not** a production banking system.

---

## 👨‍💻 Author

**Dheeraj** — BSc Computer Science, University of Delhi
[GitHub: @SyrnaxX](https://github.com/SyrnaxX)

<div align="center">

⭐ Star the repo to follow the build — new bricks are laid regularly.

<sub>🚧 Pardon our dust. Construction in progress. 🚧</sub>

</div>
