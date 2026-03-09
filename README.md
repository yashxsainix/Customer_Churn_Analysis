# Customer Churn Prediction

An end-to-end churn analytics pipeline covering SQL-based data preparation in SSMS, a Random Forest classification model in Python, and a Power BI dashboard built so a retention team can act on the findings without pulling an analyst each time.

---

## The Problem

Customer churn is expensive. Acquiring a new customer costs more than retaining an existing one, which means knowing who is about to leave — and why — has direct business value. This project treats churn prediction as both a modeling problem and a communication problem. The model needs to be accurate. The output needs to be usable by people who do not run Python.

---

## Pipeline Overview

```
Raw Data (Excel)
      |
      v
SQL Server (SSMS): Stage, Clean, Validate, Create Views
      |
      v
Python: Feature Engineering, Model Training, Predictions
      |
      v
CSV Export (predictions + probabilities)
      |
      v
Power BI: Retention Dashboard
```

---

## Part 1 — SQL Data Preparation

The raw data is loaded into SQL Server and staged in `stg_Churn`. Before any analysis or modeling, the data goes through a structured SQL preparation process.

**Step 1 — Exploration**

Distribution checks on the key variables before touching anything:

```sql
-- Contract type distribution
SELECT Contract,
       Count(Contract) AS TotalCount,
       Count(Contract) * 1.0 / (SELECT Count(*) FROM stg_Churn) AS Percentage
FROM stg_Churn
GROUP BY Contract

-- Customer status and revenue by status
SELECT Customer_Status,
       Count(Customer_Status) AS TotalCount,
       Sum(Total_Revenue) AS TotalRev,
       Sum(Total_Revenue) / (SELECT sum(Total_Revenue) FROM stg_Churn) * 100 AS RevPercentage
FROM stg_Churn
GROUP BY Customer_Status
```

**Step 2 — Null audit**

A single query checks every column for nulls simultaneously. This matters because nulls in categorical fields like `Internet_Type` or `Value_Deal` need to be handled as a meaningful category (None/No), not imputed or dropped.

**Step 3 — Clean production table**

Nulls are filled with context-aware defaults before writing to `prod_Churn`:

```sql
ISNULL(Value_Deal, 'None') AS Value_Deal,
ISNULL(Multiple_Lines, 'No') AS Multiple_Lines,
ISNULL(Internet_Type, 'None') AS Internet_Type,
ISNULL(Churn_Category, 'Others') AS Churn_Category,
ISNULL(Churn_Reason, 'Others') AS Churn_Reason
```

The logic here is deliberate. A customer with no `Internet_Type` is not a missing value — they genuinely have no internet service. Encoding that as 'None' rather than imputing a value preserves the real signal.

**Step 4 — Views for modeling and Power BI**

```sql
-- Training data: only customers who Stayed or Churned
CREATE VIEW vw_ChurnData AS
SELECT * FROM prod_Churn
WHERE Customer_Status IN ('Churned', 'Stayed')

-- Scoring data: new customers to predict
CREATE VIEW vw_JoinData AS
SELECT * FROM prod_Churn
WHERE Customer_Status = 'Joined'
```

Separating these two views is important. Mixing current customers (who have not yet churned or stayed) into the training data would contaminate the model.

---

## Part 2 — Python Model

**Feature engineering**

`Customer_ID`, `Churn_Category`, and `Churn_Reason` are dropped before training. `Churn_Category` and `Churn_Reason` are dropped specifically because they are only available after a customer has already churned — using them would be a data leakage problem. The model needs to predict churn from signals available before the churn event.

`Customer_Status` is binary encoded: Stayed = 0, Churned = 1.

Categorical columns are label-encoded. Numeric nulls are filled with column medians. Categorical nulls are filled with the most frequent value.

**Model**

```python
RandomForestClassifier(
    n_estimators=100,
    random_state=42,
    stratify=y  # on train/test split
)
```

Stratified split ensures the class imbalance between churned and stayed customers is proportional in both training and test sets. Without stratification, a model trained on imbalanced data can hit high overall accuracy by predicting the majority class almost exclusively.

**Results**

| Metric | Score |
|---|---|
| Accuracy | 84% |
| Training / test split | 80 / 20 |
| Random state | 42 (reproducible) |

**Feature importance (top predictors)**

The Random Forest surfaces which features drive the predictions. The top predictors align with what the SQL EDA found:

- Contract type (month-to-month vs annual)
- Tenure in months
- Monthly charge
- Total charges
- Number of referrals
- Internet type

Contract type and tenure dominate. The model is essentially learning that long-term customers on annual contracts almost never churn, while new customers on monthly contracts with high monthly charges are the highest risk group.

**Prediction pipeline**

The trained model is saved as `model.pkl`. Label encoders are saved separately as `label_encoders.pkl`. New customer data from `vw_JoinData` is loaded, encoded using the same label encoders from training, and passed through the model to generate `Predicted_Churn` labels. The output is exported to `Customer_Churn_Predictions_powerbi.csv` for Power BI consumption.

---

## Part 3 — Power BI Dashboard

The dashboard is built around one question: which customers should the retention team contact first?

**Key visuals:**

- Overall churn rate by contract type — the month-to-month vs annual split is the most actionable insight in the entire project
- Churn rate by tenure band — shows clearly where the highest-risk window is in the customer lifecycle
- Churn rate by monthly charge — identifies the billing thresholds where churn spikes
- Customer-level table — filterable by churn prediction, contract type, and tenure, sortable by monthly charge
- KPIs: total customers, churn count, churn rate, average tenure of churned customers

**Design principle:** every visual connects to an action. Churn rate by contract type tells the retention team to prioritize month-to-month customers. Churn by tenure tells them when to intervene. Churn by monthly charge tells them which customers are most sensitive to pricing. The customer table gives them the actual list.

---

## Key Findings

| Finding | Detail |
|---|---|
| Model accuracy | 84% on held-out test data |
| Highest churn group | Month-to-month contract customers |
| Churn rate difference | Month-to-month customers churn at over 3x the rate of annual contract customers |
| Tenure effect | Customers past 12 months are significantly less likely to churn regardless of monthly charge |
| Top predictors | Contract type, tenure, monthly charge, total charges, number of referrals |
| Safest segment | Long-term customers on annual contracts with multiple referrals |

---

## How to Run

**Requirements:**
- SQL Server Management Studio (SSMS)
- Python 3.8+ with pandas, numpy, scikit-learn, joblib, openpyxl
- Power BI Desktop

**Steps:**

```bash
# Install Python dependencies
pip install pandas numpy scikit-learn joblib openpyxl

# 1. Load the raw Excel file into SQL Server
# 2. Run etl_queries.sql in SSMS (stages, cleans, creates views)
# 3. Run the Jupyter notebook for model training and prediction
jupyter notebook Churn_Prediction.ipynb
# 4. Open the .pbix file in Power BI Desktop
# 5. Connect to the CSV exports and model predictions
```

---

## Repository Structure

```
Customer_Churn_Analysis/
├── Churn_Prediction.ipynb     Feature engineering, model training, predictions
├── etl_queries.sql            SQL staging, cleaning, null handling, view creation
├── Churn Analysis.pbix        Power BI dashboard
└── README.md
```

Note: The raw Excel file is not included due to file size. The dataset used is a standard telecom churn dataset available publicly.

---

## Author

**Yash Saini**
MS in Business Analytics, Baruch College
[github.com/yashxsainix](https://github.com/yashxsainix) · [linkedin.com/in/yash-saini-analyst](https://linkedin.com/in/yash-saini-analyst)
