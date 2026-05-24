# Telecom Customer Churn Prediction & SCM-Based Retention Framework

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?style=flat&logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)
![Type](https://img.shields.io/badge/Type-Dissertation-purple?style=flat)

> **B.Sc. Dissertation** | MS Ramaiah University of Applied Sciences | Supervised by Mrs. Smriti Kumari

---

## Business Problem

A telecom operator faced silent attrition among its highest-value customers — subscribers responsible for a disproportionate share of monthly revenue. Standard churn alerts were too broad, flagging low-value subscribers alongside premium ones and wasting retention budget on customers not worth saving.

**The question:** Which high-value customers are about to leave — and what retention strategy should each one receive?

---

## Business Outcome

| Priority Tier | Condition | Retention Strategy |
|--------------|-----------|-------------------|
| **Immediate Action** | High Risk + High Value | High Discount + Call Support |
| **Targeted Action** | High Risk + Low Value | Moderate Offer |
| **No Action** | Low/Medium Risk | No Offer |

- Risk segmentation: **High Risk** (churn prob ≥ 0.7) · **Medium Risk** (0.3–0.7) · **Low Risk** (< 0.3)
- Value segmentation: **High Value** (total_rech_amt_7 > 478) · **Low Value** (≤ 478)
- Budget allocation: ₹500/customer (Immediate) · ₹200/customer (Targeted) · ₹0 (No Action)
- Total budget modelled: ₹50,000 — allocated to highest revenue-at-risk customers first

---

## Dataset

| Attribute | Detail |
|-----------|--------|
| Raw records | **99,999 subscribers** |
| Features | **226 columns** (usage, recharge, roaming, network — months 6–9) |
| High-Value Cohort | Top 30% by avg recharge (months 6–7) → **~30,000 subscribers** |
| Churn definition | Usage-based: zero calls AND zero internet in month 9 |
| Missing values | 74–75% null in data recharge columns → imputed with 0 (no recharge = no activity) |

---

## Model Benchmark

| Model | AUC | Notes |
|-------|-----|-------|
| **Random Forest** ✅ | **0.92 (92%)** | Best model — selected |
| Logistic Regression + PCA | 0.89 (89%) | Good interpretability |
| Decision Tree + PCA | 0.78 (78%) | Weakest performer |

**Why Random Forest?**
Highest AUC (0.92) + OOB score validation + handles high-dimensional data (226 features) without overfitting. Class weights `{0:0.1, 1:0.9}` applied to address churn class imbalance.

---

## Pipeline

```
Raw Data (99,999 subscribers × 226 features)
        │
        ▼
Step 1: Data Cleaning
  ├── Identify column types: ID, date, categorical, numerical
  ├── Impute recharge nulls → 0 (no recharge = no activity)
  ├── Impute categorical nulls → -1
  ├── Impute numerical nulls → median
  └── Drop columns with >70% missing values
        │
        ▼
Step 2: High-Value Customer Filter
  ├── gross_value = total_rech_data × av_rech_amt_data (months 6+7)
  ├── cust_amt = call recharge + data recharge amount
  ├── av_amt_data_6_7 = average of months 6 and 7
  └── Retain customers ≥ 70th percentile → ~30,000 HV subscribers
        │
        ▼
Step 3: Churn Label Derivation (Usage-Based)
  └── Churn = 1 if total_calls_mou_9 == 0 AND total_internet_mb_9 == 0
        │
        ▼
Step 4: Feature Engineering
  ├── arpu_diff = arpu_8 - mean(arpu_6, arpu_7)
  ├── loc_og_mou_diff, std_og_mou_diff, total_og_mou_diff
  ├── loc_ic_mou_diff, std_ic_mou_diff, total_ic_mou_diff
  ├── Drop all month-9 columns (prevent data leakage)
  └── Outlier treatment
        │
        ▼
Step 5a: Logistic Regression (Interpretability)
  ├── RFE (Recursive Feature Elimination)
  ├── VIF checks (multicollinearity)
  ├── Threshold optimisation (0.1 for max sensitivity)
  └── AUC: 0.86 (train) → 0.89 with PCA
        │
Step 5b: Random Forest (Performance)
  ├── n_estimators=100, max_features=√p
  ├── class_weight={0:0.1, 1:0.9}
  ├── oob_score=True
  └── AUC: 0.92 ✅ BEST
        │
        ▼
Step 6: SCM Retention Framework
  ├── churn_prob × revenue → revenue_at_risk score
  ├── Risk segment: High/Medium/Low (thresholds: 0.7 / 0.3)
  ├── Value segment: High/Low (threshold: total_rech_amt_7 > 478)
  └── Priority matrix → Retention strategy → Budget allocation
```

---

## Key Business Insights

- **Tenure matters:** Customers with < 4 years tenure churn more — target with new schemes
- **ARPU is the top feature:** Average Revenue Per User is the strongest churn predictor
- **Roaming calls signal churn:** Incoming/outgoing roaming calls in month 8 are strong indicators
- **Network quality drives churn:** Poor 2G/3G coverage areas show elevated churn rates
- **No new HV customers onboarded in 6 months** — acquisition gap identified as a strategic concern

---

## Tech Stack

| Category | Tools |
|----------|-------|
| Data | Pandas, NumPy |
| ML | Scikit-learn (RandomForest, LogisticRegression, DecisionTree, RFE, PCA, GridSearchCV) |
| Stats | Statsmodels (OLS, VIF) |
| Visualisation | Matplotlib, Seaborn |
| Environment | Jupyter Notebook, Python 3.x |

---

## Files

```
├── Telecom_Churn.ipynb                          ← main analysis notebook
├── telecom_churn_data.csv                       ← dataset (99,999 × 226)
├── Data_Dictionary-_Telecom_Churn_Case_Study.xlsx  ← feature definitions
└── README.md
```

---

## Author

**Sameera Ali** | [LinkedIn](https://www.linkedin.com/in/sameera-ali-0055252a2/) | [GitHub](https://github.com/alisameera)

*Dissertation supervised by Mrs. Smriti Kumari, MS Ramaiah University of Applied Sciences*
