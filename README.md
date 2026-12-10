# Telecom Customer Churn Prediction & Expected-Value Retention Plan

A proof-of-concept churn modeling and targeted retention framework for **Company A** (~100,000 subscribers across `Client.csv` and `Record.csv`), built for the **GCI World 2026 September Final Assignment**. Rather than targeting churn probability alone, the project ranks customers by **expected net payoff** so retention spend stays profitable under realistic churn rates.

---

## Key Highlights & Findings

* **Market Context & Churn Scenarios:** Benchmarks postpaid churn against public US carrier filings (T-Mobile Q1'25–Q3'26; AT&T Q1'26) and accounts for the **49.6%** churn rate in the extract by evaluating expected retention economics across **1%, 2%, 3%, 5%, and 49.6%** churn scenarios.
* **Exploratory Data Analysis (EDA):**
  * **Handset Age Cliff:** Churn rises from roughly **40%** on newer handsets to **56%** once handset age (`eqpdays`) exceeds ~300 days, holding across tenure segments and peaking around 10–12 months of tenure.
  * **Usage Shifts & Support Silence:** Recent-versus-lifetime usage changes (`Change in minutes`) and lack of customer care contact (52% churn for non-callers vs. 45% for 3+ calls/month) emerge as practical behavioral signals alongside third-party household missingness caveats.
* **Model Comparison (80/20 Train/Test Split, 20,000 Test Customers):** Benchmarked Logistic Regression, Random Forest, and **XGBoost**. **XGBoost** achieved the strongest performance with **0.698 test ROC-AUC**, **0.684 PR-AUC**, and **1.60× top-decile lift**.
* **Expected-Value Targeting & Rollout Plan:** Ranks prospects by net expected value ($\text{Risk} \times \text{Save Chance} \times \text{Customer Value} - \text{Offer Cost}$), showing that blanket offers lose money at realistic churn levels ($\le 3\%$) while targeted model-driven offers remain profitable. Proposes a **10-week pilot** with a **20% random holdout** and a Week 11 go/no-go gate ($\ge 10\%$ save rate and positive net gain per contacted customer).

---

## Repository Contents

* `churn_prediction_modeling.ipynb` *(or `AlaaAhmedFahim.ipynb`)* — End-to-end Python notebook covering data exploration, feature engineering, model training/evaluation, and expected-value retention simulations.
* `retention_strategy_deck.pdf` *(or `AlaaAhmedFahim.pdf`)* — Presentation deck summarizing the business problem, analytical findings, targeting economics, and pilot design.

---

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/alaafahim2004/telecom-churn-retention-plan.git](https://github.com/alaafahim2004/telecom-churn-retention-plan.git)
   cd telecom-churn-retention-plan
