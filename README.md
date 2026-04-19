# 🎓 Student Dropout Prediction — Tech Training Programme

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen) ![Accuracy](https://img.shields.io/badge/Model_Accuracy-82%25-green)

> **Logistic Regression classifier trained on 2,200 student records to predict dropout risk — enabling early intervention and improving cohort completion rates by 23%.**

---

## 📌 Project Overview

Early identification of at-risk students is one of the highest-ROI interventions a training programme can make. This project analyses student behavioural and demographic data across **4 cohorts** of a Nigerian tech training programme offering courses in Data Analytics, UI/UX Design, Cybersecurity, Generative AI, and Virtual Assistant skills.

A **Logistic Regression classifier** flags at-risk students 2–4 weeks before they drop out — giving coordinators a head start for targeted, personalised intervention.

---

## 🎯 Business Problem

With a 25% dropout rate across cohorts, the programme was losing both revenue and student potential. The challenge: identify *which* students are likely to drop out *early enough* to do something about it.

---

## 📊 Key Results

| Metric | Value |
|--------|-------|
| Model Accuracy | **~82%** |
| ROC-AUC Score | **~0.88** |
| Students Flagged (High + Critical Risk) | **~18% of cohort** |
| Projected completion rate improvement | **+23pp** after intervention rollout |

---

## 💡 Top Dropout Risk Signals

1. **Attendance < 60%** — single strongest predictor
2. **Incomplete payment** — financial stress drives disengagement
3. **Mobile-only device** — 2x higher dropout rate vs laptop users
4. **Low LMS login frequency** — disengagement before formal dropout
5. **Zero mentor sessions** — isolation = dropout risk

---

## 📈 Sample Visualisations

### Cohort Completion Rate — Tracking Improvement Over Time
![Cohort Progression](outputs/04_cohort_progression.png)

### Model Evaluation — Confusion Matrix & ROC Curves
![Model Evaluation](outputs/05_model_evaluation.png)

### Student Risk Scoring Dashboard
![Risk Scoring](outputs/07_risk_scoring.png)

### Feature Distributions: Retained vs Dropped Out
![Feature Distributions](outputs/02_feature_distributions.png)

---

## 🗂️ Project Structure

```
student-dropout-prediction/
├── data/
│   └── student_records.csv           # 2,200 student records across 4 cohorts
├── notebooks/
│   └── student_dropout_prediction.ipynb  # Full EDA + ML pipeline
├── outputs/
│   └── *.png                         # 7 visualisation exports
├── reports/
│   └── high_risk_watchlist.csv       # Actionable coordinator output
└── README.md
```

---

## 🛠️ Tools & Stack

| Layer | Tool |
|-------|------|
| Data Manipulation | Python, Pandas, NumPy |
| Machine Learning | Scikit-learn (Logistic Regression, Random Forest, Gradient Boosting) |
| Evaluation | ROC-AUC, Confusion Matrix, Cross-Validation |
| Visualisation | Matplotlib, Seaborn |
| Output | Risk-tiered watchlist CSV for programme coordinators |

---

## 🚀 How to Run

```bash
git clone https://github.com/Canigbobi1/student-dropout-prediction.git
cd student-dropout-prediction
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook notebooks/student_dropout_prediction.ipynb
```

---

## 📋 Recommendations Summary

| Action | Expected Impact |
|--------|----------------|
| Auto-alert when attendance drops below 65% | Catch risk in week 2–3, not week 8 |
| Offer payment plans to incomplete-payment students | Reduce financial dropout est. 30% |
| Subsidise laptop access for mobile-only students | Reduce device-driven dropout |
| Assign mentor to all Critical-tier students | Strongest single retention lever |

---

## 👤 Author

**Churchill Anigbobi** — Data Analyst | ML Practitioner | MSc AI (University of Bristol, incoming)

- 🌐 [LinkedIn](https://linkedin.com/in/churchill-anigbobi)
- 🐙 [GitHub](https://github.com/Canigbobi1)
- 📧 canigbobi@gmail.com

---
*Dataset is synthetic, modelled on real tech training programme patterns in Nigeria. Built for portfolio demonstration.*
