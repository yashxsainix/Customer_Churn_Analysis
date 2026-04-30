<div align="center">

<img src="assets/hero_banner.svg" alt="Customer Churn Prediction Hero Banner" width="100%" />

# Customer Churn Prediction Intelligence System

### A FAANG-style product analytics case study that turns telecom churn data into an operational retention workflow

<p>
  <a href="./Churn_Prediction.ipynb"><img src="https://img.shields.io/badge/Python-ML%20Scoring%20Layer-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /></a>
  <a href="./etl_queries.sql"><img src="https://img.shields.io/badge/SQL-Data%20Quality%20%26%20ETL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL" /></a>
  <a href="./Churn%20Analysis.pbix"><img src="https://img.shields.io/badge/Power%20BI-Decision%20Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=111827" alt="Power BI" /></a>
  <img src="https://img.shields.io/badge/Random%20Forest-84%25%20Accuracy-10B981?style=for-the-badge" alt="Random Forest Accuracy" />
</p>

<p>
  <img src="https://img.shields.io/badge/Case%20Study-Product%20Analytics-111827?style=flat-square" alt="Product Analytics" />
  <img src="https://img.shields.io/badge/Workflow-SQL%20%E2%86%92%20Python%20%E2%86%92%20Power%20BI-111827?style=flat-square" alt="Workflow" />
  <img src="https://img.shields.io/badge/Goal-Retention%20Prioritization-111827?style=flat-square" alt="Retention Prioritization" />
  <img src="https://img.shields.io/badge/Output-Executive%20Ready%20Dashboard-111827?style=flat-square" alt="Executive Ready" />
</p>

</div>

---

<div align="center">
  <img src="assets/product_case_study_strip.svg" alt="Product case study strip" width="100%" />
</div>

---

## The product brief

> **Build a retention intelligence system that helps a business team identify which customers are likely to churn, understand why they are at risk, and prioritize outreach through a dashboard instead of a notebook.**

This project is framed as a real product analytics case study, not just a machine learning assignment. The user is a retention or customer success team. The product is a workflow that converts raw customer records into ranked, explainable churn-risk segments.

### Success criteria

| Product question | Success measure |
|---|---|
| Can we predict churn from customer behavior and account attributes? | Train a leakage-aware model with reliable test performance |
| Can business users understand the output? | Build a dashboard with clear KPIs, segment views, and customer-level filters |
| Can the team act on the insight? | Translate model output into a retention prioritization playbook |
| Can the workflow be repeated? | Separate SQL cleaning, Python scoring, and Power BI reporting layers |

---

## Executive snapshot

<img src="assets/recruiter_snapshot.svg" alt="Recruiter Snapshot" width="100%" />

<table>
<tr>
<td width="25%" valign="top">

### User
Retention team, marketing analytics team, customer success team

</td>
<td width="25%" valign="top">

### Problem
Churn is expensive, but teams need to know who to contact first and why.

</td>
<td width="25%" valign="top">

### Solution
SQL-cleaned data, Python ML scoring, and a Power BI dashboard for action.

</td>
<td width="25%" valign="top">

### Outcome
84% model accuracy and a dashboard that converts churn predictions into a retention queue.

</td>
</tr>
</table>

---

## Animated project demo

<div align="center">
  <img src="assets/risk_command_center.gif" alt="Animated churn risk command center" width="100%" />
</div>

The project is designed like a **command center for retention decisions**. The model identifies risk, the dashboard segments customers, and the business user gets a clear queue for action.

<div align="center">
  <img src="assets/retention_intelligence_loop.gif" alt="Animated retention intelligence loop" width="100%" />
</div>

---

## Table of contents

- [The business problem](#the-business-problem)
- [The solution design](#the-solution-design)
- [Architecture](#architecture)
- [Dashboard experience](#dashboard-experience)
- [Modeling layer](#modeling-layer)
- [Key product decisions](#key-product-decisions)
- [Findings](#findings)
- [Retention action playbook](#retention-action-playbook)
- [Tech stack](#tech-stack)
- [How to run](#how-to-run)
- [Repository structure](#repository-structure)
- [Production roadmap](#production-roadmap)

---

## The business problem

Customer churn is not only a prediction problem. It is a prioritization problem.

A company may know that churn is happening, but the harder operational questions are:

- Which customers should the retention team contact first?
- Which customer attributes explain the highest risk?
- Which segments are worth designing campaigns around?
- How can leaders track churn risk without opening Python or SQL?

This project answers those questions by building a pipeline that connects **data quality**, **machine learning**, and **business-facing reporting**.

---

## The solution design

<table>
<tr>
<td width="50%" valign="top">

### What I built
A three-layer churn intelligence workflow:

1. **Data foundation**  
   SQL pipeline for staging, cleaning, null treatment, and view creation.

2. **Prediction layer**  
   Python model that predicts churn using leakage-aware feature engineering.

3. **Decision layer**  
   Power BI dashboard that turns predictions into business-ready retention segments.

</td>
<td width="50%" valign="top">

### Why it matters
The project shows more than model training. It shows the complete thinking behind a usable analytics product:

- reliable source data
- defensible modeling choices
- understandable metrics
- actionable segmentation
- executive-ready storytelling

</td>
</tr>
</table>

---

## Architecture

### System flow

```mermaid
flowchart LR
    A[Raw Telecom Customer Data] --> B[SQL Server Staging]
    B --> C[Data Quality Checks]
    C --> D[prod_Churn Clean Table]
    D --> E[vw_ChurnData Training View]
    D --> F[vw_JoinData Scoring View]
    E --> G[Python Feature Engineering]
    G --> H[Random Forest Classifier]
    H --> I[Predicted Churn + Risk Signals]
    I --> J[Power BI Dataset]
    J --> K[Retention Dashboard]
    K --> L[Prioritized Outreach]
```

### Visual pipeline

<img src="assets/pipeline_flow.png" alt="Pipeline Flow" width="100%" />

---

## Dashboard experience

<div align="center">
  <img src="assets/retention_dashboard_preview.png" alt="Retention Dashboard Preview" width="100%" />
  <p><em>The dashboard is designed around the question: who should the business contact first?</em></p>
</div>

### Dashboard design goals

| Design goal | Dashboard answer |
|---|---|
| Make churn visible fast | KPI cards for total customers, churn count, and churn rate |
| Explain where risk is concentrated | Segment views by contract type, tenure, monthly charge, and service type |
| Support operational action | Customer-level table for filtering and outreach prioritization |
| Avoid analyst dependency | Business users can explore the output without running SQL or Python |

---

## Modeling layer

<table>
<tr>
<td width="52%" valign="top">

### Model summary

| Item | Detail |
|---|---|
| Model | Random Forest Classifier |
| Task | Binary churn classification |
| Target | `Customer_Status` mapped to churned vs stayed |
| Split | 80 / 20 train-test split |
| Reproducibility | `random_state=42` |
| Result | **84% accuracy** |

### Why Random Forest
Random Forest works well here because churn is rarely driven by one variable. It can capture interaction effects across contract type, tenure, pricing, referrals, and service attributes.

</td>
<td width="48%" valign="top">

<img src="assets/model_performance_summary.png" alt="Model Performance Summary" width="100%" />

</td>
</tr>
</table>

### Feature importance

<img src="assets/notebook_output_cell4_1.png" alt="Feature Importance" width="100%" />

The model confirms a business-intuitive pattern: customers with weaker commitment signals, especially month-to-month contracts and shorter tenure, are more likely to churn.

---

## Key product decisions

### 1. I separated training customers from scoring customers
Training data uses customers who already have a known outcome: `Stayed` or `Churned`. Newly joined customers are separated into a scoring view so they can be predicted without contaminating the model.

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

### 2. I removed leakage-prone columns
`Churn_Category` and `Churn_Reason` are removed before training because they describe why churn happened after the event. Keeping them would make the model look stronger than it really is.

### 3. I treated missing service values as business signals
For columns like `Internet_Type`, a missing value can mean the customer does not have that service. Encoding this as `None` preserves the business meaning better than dropping the row.

```sql
ISNULL(Internet_Type, 'None') AS Internet_Type,
ISNULL(Value_Deal, 'None') AS Value_Deal,
ISNULL(Multiple_Lines, 'No') AS Multiple_Lines
```

### 4. I designed the final output for a non-technical user
The dashboard is the delivery layer. The notebook is not the product. The product is the decision workflow.

---

## Business questions answered

<img src="assets/dashboard_questions.png" alt="Business Questions Answered" width="100%" />

| Question | Project answer |
|---|---|
| Which customers are most likely to churn? | The model predicts churn status and supports risk-based prioritization. |
| Which segments carry the most risk? | Month-to-month customers and low-tenure customers show the strongest churn signal. |
| What should the business do with the result? | Use the dashboard to filter, rank, and target retention outreach. |
| How does this become repeatable? | SQL, Python, and Power BI are separated into reusable workflow layers. |

---

## Findings

| Finding | Product interpretation |
|---|---|
| **Model accuracy reached 84%** | The model has enough signal to support a retention prioritization workflow. |
| **Contract type is a top churn driver** | Month-to-month customers should be treated as a high-priority retention segment. |
| **Tenure is highly important** | Early customer lifecycle is a critical window for intervention. |
| **Monthly charges influence risk** | Pricing sensitivity may be contributing to churn behavior. |
| **Referrals matter** | Customers with stronger network or loyalty signals are less likely to leave. |

### One-line executive takeaway

> **The highest-impact retention opportunity is to identify newer month-to-month customers with elevated charges and intervene before they become churned customers.**

---

## Retention action playbook

<img src="assets/retention_playbook.svg" alt="Retention Action Playbook" width="100%" />

| Step | Business action |
|---|---|
| Identify | Score customers and flag the highest-risk group |
| Segment | Filter by contract, tenure, charge level, and service type |
| Prioritize | Focus outreach on customers with the clearest churn signals |
| Intervene | Offer plan adjustments, loyalty incentives, or proactive service support |
| Monitor | Track churn KPIs and retention outcomes through the dashboard |

---

## Tech stack

| Layer | Tools | What it demonstrates |
|---|---|---|
| Data preparation | SQL Server, SSMS | ETL logic, null handling, view design, data quality checks |
| Analytics engineering | SQL views | clean separation between training and scoring datasets |
| Machine learning | Python, pandas, scikit-learn | feature engineering, classification, prediction export |
| Model persistence | joblib / pickle | reusable model and encoder artifacts |
| Reporting | Power BI | executive dashboarding and decision support |

---

## How to run

### Requirements

- SQL Server Management Studio
- Python 3.8+
- Jupyter Notebook
- Power BI Desktop

### Install dependencies

```bash
pip install pandas numpy scikit-learn joblib openpyxl
```

### Execution order

```bash
# 1. Load the raw telecom churn file into SQL Server
# 2. Run SQL transformations
#    File: etl_queries.sql

# 3. Train the model and generate predictions
jupyter notebook Churn_Prediction.ipynb

# 4. Open the Power BI dashboard
#    File: Churn Analysis.pbix
```

---

## Repository structure

```text
Customer_Churn_Analysis/
├── assets/
│   ├── hero_banner.svg
│   ├── product_case_study_strip.svg
│   ├── risk_command_center.gif
│   ├── retention_intelligence_loop.gif
│   ├── recruiter_snapshot.svg
│   ├── retention_playbook.svg
│   ├── retention_dashboard_preview.png
│   ├── model_performance_summary.png
│   ├── notebook_output_cell4_1.png
│   ├── pipeline_flow.png
│   └── dashboard_questions.png
├── Churn_Prediction.ipynb
├── etl_queries.sql
├── Churn Analysis.pbix
├── README.md
└── LICENSE
```

---

## Production roadmap

If this were moving from portfolio project to production analytics product, the next build would include:

- churn probability score instead of only predicted class
- low, medium, and high risk tiers
- ROC-AUC, recall, precision, lift chart, and confusion matrix monitoring
- SHAP-based explanations for customer-level churn drivers
- scheduled scoring pipeline
- automated dashboard refresh
- campaign outcome tracking to measure whether retention outreach actually reduces churn

---

## Why this project matters

This project shows the kind of analytics work businesses actually need: not only building a model, but also making the output trustworthy, explainable, and usable.

It demonstrates that I can move across the full analytics chain:

```mermaid
flowchart LR
    A[Messy data] --> B[Clean SQL layer]
    B --> C[Predictive model]
    C --> D[Business dashboard]
    D --> E[Decision-making workflow]
```

---

## Author

**Yash Saini**  
MS in Business Analytics, Baruch College  
[GitHub](https://github.com/yashxsainix) • [LinkedIn](https://www.linkedin.com/in/yash-saini-analyst)

<div align="center">

### Built as a product-style analytics case study: data foundation, predictive layer, and decision layer.

</div>
