<div align="center">

<img src="assets/hero_banner.svg" alt="Customer Churn Prediction Hero Banner" width="100%" />

# Customer Churn Prediction

### An end-to-end analytics case study that turns raw telecom customer data into a retention decision system

<p>
  <a href="./Churn_Prediction.ipynb"><img src="https://img.shields.io/badge/Python-Modeling_%26_Prediction-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python Badge" /></a>
  <a href="./etl_queries.sql"><img src="https://img.shields.io/badge/SQL-ETL_%26_Data_Preparation-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Badge" /></a>
  <a href="./Churn%20Analysis.pbix"><img src="https://img.shields.io/badge/Power_BI-Business_Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=111827" alt="Power BI Badge" /></a>
  <img src="https://img.shields.io/badge/ML_Model-Random_Forest-10B981?style=for-the-badge" alt="Random Forest Badge" />
</p>

<p>
  <img src="https://img.shields.io/badge/Accuracy-84%25-111827?style=flat-square" alt="Accuracy" />
  <img src="https://img.shields.io/badge/Train%2FTest-80%2F20-111827?style=flat-square" alt="Train Test Split" />
  <img src="https://img.shields.io/badge/Focus-Customer%20Retention-111827?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/Outcome-Actionable%20Power%20BI%20Dashboard-111827?style=flat-square" alt="Outcome" />
</p>

</div>

---

## Why this project stands out

Most churn projects stop at a notebook and a model score. This one goes further.

It shows the full analytics lifecycle from **SQL-based staging and validation**, to **machine learning in Python**, to a **Power BI dashboard that a retention team can actually use without touching code**. The goal is not just to predict churn. The goal is to make that prediction usable in a business setting.

This is the kind of project that demonstrates:
- **Data engineering discipline** before modeling
- **Leakage-aware machine learning decisions**
- **Business storytelling and executive-friendly dashboard design**
- **The ability to convert analysis into operational action**

---

## 30-second recruiter snapshot

<img src="assets/recruiter_snapshot.svg" alt="Recruiter Snapshot" width="100%" />

<table>
<tr>
<td width="33%" valign="top">

### Business problem
Which customers are most likely to leave, what signals explain that risk, and how can a retention team prioritize intervention?

</td>
<td width="33%" valign="top">

### Technical solution
- SQL Server for data preparation  
- Python for feature engineering and modeling  
- Random Forest classifier for prediction  
- Power BI for business-facing decision support

</td>
<td width="33%" valign="top">

### Business payoff
- Faster identification of at-risk customers  
- Better targeting of retention campaigns  
- A reusable dashboard for non-technical stakeholders

</td>
</tr>
</table>

---

## Table of contents

- [Project at a glance](#project-at-a-glance)
- [Dashboard gallery](#dashboard-gallery)
- [Business questions answered](#business-questions-answered)
- [How the pipeline works](#how-the-pipeline-works)
- [Modeling approach](#modeling-approach)
- [Key findings](#key-findings)
- [Retention action playbook](#retention-action-playbook)
- [Tech stack](#tech-stack)
- [How to run](#how-to-run)
- [Repository structure](#repository-structure)
- [What I would improve next](#what-i-would-improve-next)

---

## Project at a glance

<table>
<tr>
<td width="55%" valign="top">

### What this project does
This project builds a complete churn analytics workflow using a telecom customer dataset. It begins by cleaning and staging data in SQL Server, then trains a machine learning model in Python to classify churn risk, and finally presents those results in a Power BI dashboard designed for business users.

### What makes it valuable
Instead of treating churn prediction as a standalone machine learning exercise, this project frames it as a **decision-making system**. That means every step is built with downstream business use in mind.

### Core outcome
A retention team can use the dashboard to:
- identify the most vulnerable customer segments
- understand the drivers of churn
- prioritize outreach based on predicted risk and business context

</td>
<td width="45%" valign="top">

<img src="assets/pipeline_flow.png" alt="Pipeline Flow" width="100%" />

</td>
</tr>
</table>

---

## Dashboard gallery

<div align="center">
  <img src="assets/retention_dashboard_preview.png" alt="Retention Dashboard Preview" width="100%" />
  <p><em>Power BI dashboard preview showing churn KPIs, segment analysis, and customer-level retention targeting.</em></p>
</div>

<table>
<tr>
<td width="50%" align="center" valign="top">
  <img src="assets/model_performance_summary.png" alt="Model Performance Summary" width="100%" />
  <br />
  <sub><b>Model performance summary</b><br />A visual summary of classification performance and predictive quality.</sub>
</td>
<td width="50%" align="center" valign="top">
  <img src="assets/notebook_output_cell4_1.png" alt="Feature Importance Plot" width="100%" />
  <br />
  <sub><b>Feature importance plot</b><br />Shows which customer attributes most strongly influence churn prediction.</sub>
</td>
</tr>
</table>

---

## Business questions answered

<div align="center">
  <img src="assets/dashboard_questions.png" alt="Business Questions" width="100%" />
</div>

This project is designed around business questions, not just model output:

1. **Which customers are most likely to churn?**  
   The model predicts churn probability so the business can rank customer risk.

2. **What patterns define high-risk customers?**  
   Contract type, tenure, monthly charge, and total charges are among the strongest signals.

3. **Which customer groups should the retention team contact first?**  
   High-risk, month-to-month, early-tenure customers become the top priority segment.

4. **How can the output be used without coding?**  
   The Power BI dashboard packages the results in an interactive format for business users.

---

## How the pipeline works

### End-to-end architecture

```mermaid
flowchart LR
    A[Raw Telecom Customer Data] --> B[SQL Server Staging]
    B --> C[Null Audit and Cleaning]
    C --> D[Production Table: prod_Churn]
    D --> E[Training View: vw_ChurnData]
    D --> F[Scoring View: vw_JoinData]
    E --> G[Python Feature Engineering]
    G --> H[Random Forest Model]
    H --> I[Predictions + Probabilities]
    I --> J[CSV Export]
    J --> K[Power BI Retention Dashboard]
```

### Stage 1: SQL data preparation
The raw data is staged in SQL Server and cleaned before modeling. This part of the workflow ensures the machine learning model does not inherit avoidable data quality issues.

**What happens in SQL:**
- initial data exploration and distribution checks
- null auditing across all important fields
- context-aware imputation for service-related categorical columns
- writing a production-ready cleaned table
- creating separate views for training and scoring

<details>
<summary><b>Example SQL logic used in the pipeline</b></summary>

```sql
ISNULL(Value_Deal, 'None')      AS Value_Deal,
ISNULL(Multiple_Lines, 'No')    AS Multiple_Lines,
ISNULL(Internet_Type, 'None')   AS Internet_Type,
ISNULL(Churn_Category, 'Others') AS Churn_Category,
ISNULL(Churn_Reason, 'Others')   AS Churn_Reason
```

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

</details>

### Stage 2: Python model development
After data preparation, the cleaned dataset is loaded into Python for feature engineering and model training.

**Key modeling decisions:**
- `Customer_Status` is binary encoded as the target
- `Customer_ID` is removed because it is not predictive
- `Churn_Category` and `Churn_Reason` are removed to avoid **data leakage**
- categorical variables are encoded using `LabelEncoder`
- numeric nulls are filled with medians, categorical nulls with most frequent values
- a Random Forest classifier is trained with an 80/20 train-test split using stratification

<details>
<summary><b>Why leakage prevention matters here</b></summary>

`Churn_Category` and `Churn_Reason` are outcomes known after churn occurs. Including them in training would artificially inflate model performance because the model would be learning from information it would never have at prediction time.

Avoiding leakage makes the project stronger and more realistic.

</details>

### Stage 3: Power BI decision layer
The final output is not just a prediction file. It is an interactive Power BI dashboard that helps a retention team translate the predictions into action.

**Dashboard use cases:**
- compare churn rate by contract type
- monitor high-risk customer segments
- identify the tenure windows where churn is highest
- filter customer lists for targeted intervention
- review KPIs without using SQL or Python

---

## Modeling approach

<table>
<tr>
<td width="50%" valign="top">

### Model used
**Random Forest Classifier**

Why it was a good fit:
- handles non-linear relationships well
- performs strongly on mixed feature types
- captures interaction effects between customer attributes
- provides feature importance for interpretability

### Evaluation setup
- Train-test split: **80 / 20**
- Stratification: **Yes**
- Reproducibility: `random_state=42`

</td>
<td width="50%" valign="top">

### Model result
| Metric | Value |
|---|---:|
| Accuracy | **84%** |
| Model type | Random Forest |
| Objective | Binary churn classification |
| Delivery output | CSV for Power BI + dashboard insights |

### Top predictive drivers
1. Contract type  
2. Tenure in months  
3. Monthly charge  
4. Total charges  
5. Number of referrals  
6. Internet type

</td>
</tr>
</table>

---

## Key findings

| Insight | What it means for the business |
|---|---|
| **Month-to-month customers are the highest-risk group** | These customers should be the top target for proactive retention efforts. |
| **Customers with low tenure churn more often** | The first few months are a critical intervention window. |
| **Higher monthly charges are associated with more churn risk** | Pricing sensitivity may be a major driver for cancellation. |
| **Longer-term customers are more stable** | Retention programs should focus on protecting newer customers before they mature. |
| **Contract type and tenure dominate the model** | These variables are both analytically powerful and easy for a business team to act on. |

### Executive takeaway
If I were presenting this to a business leader, the headline would be:

> **Retention resources should be concentrated on newer, month-to-month customers with higher monthly charges, because that segment carries the strongest churn signal in the data.**

---

## Retention action playbook

<img src="assets/retention_playbook.svg" alt="Retention Action Playbook" width="100%" />

### Example business actions informed by this analysis
- offer plan optimization or discounts to at-risk month-to-month customers
- trigger early-life-cycle onboarding or loyalty campaigns for low-tenure customers
- monitor customers with high monthly charges for pricing-related churn risk
- give retention teams a filtered customer list ranked by predicted churn

This is where the project becomes more than analytics. It becomes **operationally useful**.

---

## Tech stack

| Layer | Tools used | Purpose |
|---|---|---|
| Data preparation | SQL Server, SSMS | staging, cleaning, null handling, view creation |
| Data science | Python, pandas, scikit-learn, joblib | feature engineering, training, prediction, serialization |
| Visualization | Power BI | interactive dashboard and stakeholder communication |
| Workflow output | CSV exports | bridge from Python model to BI dashboard |

---

## How to run

### Requirements
- SQL Server Management Studio (SSMS)
- Python 3.8+
- Jupyter Notebook
- Power BI Desktop

### Install Python dependencies

```bash
pip install pandas numpy scikit-learn joblib openpyxl
```

### Run the project

```bash
# 1. Load the raw telecom churn Excel file into SQL Server
# 2. Run the SQL pipeline
# 3. Train the model and generate predictions
jupyter notebook Churn_Prediction.ipynb

# 4. Open the Power BI dashboard locally
#    File: Churn Analysis.pbix
```

### Workflow order
1. Load the raw data into SQL Server
2. Run `etl_queries.sql`
3. Execute `Churn_Prediction.ipynb`
4. Export predictions for Power BI
5. Open `Churn Analysis.pbix`
6. Explore the dashboard and segment high-risk customers

---

## Repository structure

```text
Customer_Churn_Analysis/
├── assets/
│   ├── hero_banner.svg
│   ├── recruiter_snapshot.svg
│   ├── retention_playbook.svg
│   ├── retention_dashboard_preview.png
│   ├── model_performance_summary.png
│   ├── notebook_output_cell4_1.png
│   ├── pipeline_flow.png
│   └── dashboard_questions.png
├── Churn_Prediction.ipynb     # feature engineering, model training, and prediction export
├── etl_queries.sql            # SQL staging, cleaning, and view creation
├── Churn Analysis.pbix        # Power BI dashboard
├── README.md
└── LICENSE
```

> **Note:** The raw dataset is not included in this repository. This project uses a standard telecom churn dataset and focuses on the workflow, modeling logic, and dashboard delivery.

---

## What I would improve next

If this project were extended further, the next upgrades I would add are:

- probability-based risk tiers such as low, medium, and high churn risk
- precision, recall, ROC-AUC, and lift chart reporting for deeper model evaluation
- SHAP or permutation importance for stronger model explainability
- an automated scoring pipeline that refreshes Power BI-ready output on schedule
- retention campaign tracking to measure whether outreach actually reduces churn

---

## About the author

**Yash Saini**  
MS in Business Analytics, Baruch College  
[GitHub](https://github.com/yashxsainix) • [LinkedIn](https://www.linkedin.com/in/yash-saini-analyst)

If you are a recruiter, hiring manager, or analytics leader, this project is meant to show how I approach real business problems end to end: from messy data to usable insight.

---

<div align="center">

### If you found this project useful, consider starring the repository.

</div>
