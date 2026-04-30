# Customer Churn Analysis

<p align="center">
  <img src="assets/retention_dashboard_preview.png" alt="Customer churn dashboard preview" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL%20Server-ETL%20%26%20Views-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server badge">
  <img src="https://img.shields.io/badge/Python-Random%20Forest-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python badge">
  <img src="https://img.shields.io/badge/Power%20BI-Retention%20Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI badge">
  <img src="https://img.shields.io/badge/Use%20Case-Customer%20Retention-0EA5E9?style=for-the-badge" alt="Use case badge">
</p>

## Project Summary

This project turns raw telecom customer data into a full churn analytics system. It combines **SQL Server data preparation**, a **Python machine learning model**, and a **Power BI dashboard** so a retention team can quickly understand who is likely to churn, why they are at risk, and which customers should be contacted first.

The goal is not only to build a model. The goal is to make the output useful for decision-makers who need a clear dashboard, simple KPIs, and an actionable customer list.

---

## What This Project Answers

<p align="center">
  <img src="assets/dashboard_questions.png" alt="Dashboard questions answered" width="100%">
</p>

| Business Question | How the Project Answers It |
|---|---|
| Which customers are most likely to churn? | The model predicts churn for joined/new customers and exports the results for Power BI. |
| What factors are driving churn? | Feature importance highlights the strongest churn signals, including revenue, contract type, charges, tenure, and referrals. |
| Which segments should retention focus on first? | The dashboard prioritizes short-tenure, monthly-contract, high-charge customers. |
| How can leaders monitor churn over time? | Power BI visuals show churn rate, churn count, tenure bands, customer segments, and customer-level details. |

---

## Dashboard Preview

The interactive dashboard is included in the repository as **`Churn Analysis.pbix`**. The static visuals below are added to make the project easier to understand directly from GitHub.

<p align="center">
  <img src="assets/retention_dashboard_preview.png" alt="Power BI retention dashboard preview" width="100%">
</p>

**Dashboard focus areas**

- **Executive KPIs:** total customers, churned customers, churn rate, model accuracy, and predicted high-risk customers.
- **Churn segmentation:** status split, tenure behavior, contract type, monthly charge, and customer profile filters.
- **Model output:** customer-level churn predictions for follow-up prioritization.
- **Retention action map:** connects risk drivers to practical outreach actions.

---

## End-to-End Workflow

<p align="center">
  <img src="assets/pipeline_flow.png" alt="Customer churn analytics pipeline" width="100%">
</p>

### 1. SQL Server Data Preparation

The raw customer data is loaded into SQL Server and staged in `stg_Churn`. Before modeling, the data goes through a repeatable cleaning process:

- Explore customer status, contract distribution, revenue, gender, and state-level patterns.
- Audit null values across every column.
- Replace missing categorical values with business-safe defaults such as `None`, `No`, or `Others`.
- Create separate views for model training and scoring.

```sql
CREATE VIEW vw_ChurnData AS
SELECT *
FROM prod_Churn
WHERE Customer_Status IN ('Churned', 'Stayed');

CREATE VIEW vw_JoinData AS
SELECT *
FROM prod_Churn
WHERE Customer_Status = 'Joined';
```

This separation is important because joined customers do not have a final churn outcome yet. They should be scored, not used for training.

### 2. Python Modeling

The notebook trains a Random Forest classifier using customer profile, service, contract, and revenue fields.

Key modeling decisions:

- Dropped `Customer_ID` because it is an identifier, not a predictive feature.
- Dropped `Churn_Category` and `Churn_Reason` to avoid data leakage because those fields are only known after a customer has churned.
- Encoded categorical variables for model training.
- Filled numeric missing values with medians and categorical missing values with the most frequent category.
- Used an 80 / 20 train-test split with stratification to preserve churn class balance.

### 3. Power BI Reporting

The model output is exported for Power BI so business users can review churn risk without running SQL or Python. The dashboard is designed around one simple workflow:

> Monitor churn KPIs → identify churn drivers → filter high-risk segments → contact the right customers first.

---

## Model Performance

<p align="center">
  <img src="assets/model_performance_summary.png" alt="Model performance summary" width="100%">
</p>

| Metric | Result |
|---|---:|
| Accuracy | 85.36% |
| Churn Precision | 83% |
| Churn Recall | 62% |
| Churn F1-Score | 71% |
| Test Set Size | 1,202 customers |
| Training / Test Split | 80 / 20 |

**How to read this:** the model performs well overall and keeps false churn alerts relatively low. For a real retention program, the next improvement would be threshold tuning. If the business wants to catch more potential churners, recall can be increased by accepting more outreach volume.

---

## Feature Importance

<p align="center">
  <img src="assets/feature_importance_random_forest.png" alt="Random Forest feature importance" width="100%">
</p>

The strongest predictors are connected to customer value, contract behavior, charges, tenure, and referrals. This is useful because the drivers are not only technically predictive, but also understandable for a business team.

| Top Driver | Business Meaning |
|---|---|
| Total Revenue / Total Charges | Higher spending patterns can reveal billing sensitivity or customer value. |
| Contract | Month-to-month customers are usually easier to lose than annual-contract customers. |
| Monthly Charge | Higher recurring charges can increase churn risk. |
| Tenure in Months | Newer customers often need earlier retention attention. |
| Number of Referrals | Referral behavior can indicate customer satisfaction and loyalty. |

---

## Key Findings

| Finding | Insight |
|---|---|
| Historical churn rate | 1,732 of 6,007 labeled customers churned, or about 28.8%. |
| Model accuracy | The Random Forest model reached 85.36% accuracy on the test set. |
| Best use of the model | Prioritize outreach instead of treating every customer the same. |
| Strong churn signals | Revenue, contract type, total charges, monthly charge, tenure, and referrals. |
| Business action | Focus first on short-tenure, month-to-month customers with high monthly charges. |

---

## Retention Recommendations

| Priority | Segment | Suggested Action |
|---|---|---|
| High | Month-to-month customers with short tenure and high monthly charges | Offer targeted save incentives or proactive support. |
| Medium | Customers with high charges and low referral activity | Run a value check-in or plan-fit review. |
| Medium | Customers with low tenure but growing usage | Send onboarding support before dissatisfaction builds. |
| Low | Long-tenure annual-contract customers | Use loyalty nurture instead of heavy discounting. |

---

## Repository Structure

```text
Customer_Churn_Analysis/
├── assets/
│   ├── dashboard_questions.png
│   ├── feature_importance_random_forest.png
│   ├── model_performance_summary.png
│   ├── pipeline_flow.png
│   └── retention_dashboard_preview.png
├── Churn Analysis.pbix
├── Churn_Prediction.ipynb
├── etl_queries.sql
├── LICENSE
└── README.md
```

---

## How to Run This Project

### Requirements

- SQL Server Management Studio
- Python 3.8+
- Jupyter Notebook
- Power BI Desktop
- Python packages: `pandas`, `numpy`, `scikit-learn`, `joblib`, `openpyxl`, `matplotlib`

### Steps

```bash
pip install pandas numpy scikit-learn joblib openpyxl matplotlib
```

1. Load the raw Excel workbook into SQL Server.
2. Run `etl_queries.sql` to stage, clean, and create views.
3. Open `Churn_Prediction.ipynb`.
4. Train the Random Forest model on `vw_ChurnData`.
5. Save the trained model and encoders before scoring joined customers.

```python
import pickle

pickle.dump(model, open("model.pkl", "wb"))
pickle.dump(label_encoders, open("label_encoders.pkl", "wb"))
```

6. Score `vw_JoinData` and export predictions to CSV.
7. Open `Churn Analysis.pbix` in Power BI Desktop and connect the report to the prediction output.

---

## Tools Used

| Area | Tools |
|---|---|
| Data preparation | SQL Server, SQL views, null audits |
| Modeling | Python, pandas, scikit-learn, Random Forest |
| Evaluation | Accuracy, precision, recall, F1-score, confusion matrix |
| Reporting | Power BI dashboard |
| Business use case | Customer retention and churn prevention |

---

## Future Improvements

- Add probability-based churn risk bands such as High, Medium, and Low.
- Tune the classification threshold to improve churn recall.
- Add SHAP or permutation importance for more explainable model interpretation.
- Publish a Power BI screenshot or hosted dashboard preview.
- Automate the full SQL-to-Power BI refresh pipeline.

---

## Author

**Yash Saini**  
MS in Business Analytics, Baruch College  

[GitHub](https://github.com/yashxsainix) · [LinkedIn](https://linkedin.com/in/yash-saini-analyst)
