# Customer Churn Analysis | Power BI

## Project Overview

This project analyzes customer churn patterns using the Databel telecommunications dataset.

The objective was to identify customer segments with higher churn risk, understand the main drivers behind customer attrition, and provide actionable insights to support retention strategies.

The solution was developed in Power BI using Power Query for data preparation and DAX for KPI development and analytical calculations.

---

## Dashboard Navigation

The report follows a progressive analytical flow:

1. Active Customers Overview
2. Churned Customers Overview
3. Churned Customers Details (Drill-through)

Users can navigate between overview pages using custom navigation buttons and access state-level analysis through drill-through functionality directly from the churn map.

---

## Dashboard Preview

### Active Customers Overview

![Active Customers Overview](images/active-customers-overview.png)

This page analyzes the retained customer base and highlights:

- Total Active Customers
- Average Age
- Average Customer Tenure
- Typical Contract Type
- Customer Distribution by Age
- Contract Type Distribution
- Payment Method Analysis
- Gender Distribution

---

### Churned Customers Overview

![Churned Customers Overview](images/churned-customers-overview.png)

This page focuses on churned customers and includes:

- Total Churned Customers
- Overall Churn Rate
- Main Churn Category
- Main Churn State
- Churn Rate by State
- Churn Distribution by Category
- Churn Rate by Customer Tenure

---

### Churned Customers Details (Drill-through)

![Churned Customers Details](images/churned-customers-details.png)

This page provides detailed state-level analysis through drill-through functionality.

Users can right-click a state from the churn map and investigate:

- State-specific churn KPIs
- Churn Reasons
- Contract Type Distribution
- Data Consumption Patterns
- Unlimited Data Plan Analysis

---

## Data Preparation & Validation

Data preparation was performed in Power Query with a strong focus on data quality and validation.

### Data Cleaning

- Data type validation
- Missing value assessment
- Duplicate review
- Category consistency checks
- Validation of churn-related fields

### Feature Engineering

Several analytical dimensions were created:

- Age Groups
- Customer Tenure Groups
- Data Consumption Groups
- Churn Segmentation Categories

### Data Validation

To ensure metric accuracy:

- Customer counts were reconciled with source data
- Churn calculations were validated independently
- Percentage-based KPIs were cross-checked
- Power Query transformations were verified throughout development

---

## Key Insights

### Customer Tenure

Customers with shorter tenure present substantially higher churn rates.

The highest churn rate was observed among customers with less than six months of tenure, while customers with five years of tenure showed the lowest churn levels.

### Contract Type

Month-to-Month contracts are associated with significantly higher churn rates compared to One-Year and Two-Year contracts.

### Churn Drivers

Competitor-related reasons represent the largest share of churned customers, indicating strong competitive pressure in the market.

### Geographic Analysis

Customer churn varies considerably by state, highlighting opportunities for targeted retention initiatives.

---

## Technologies Used

- Power BI
- Power Query
- DAX
- Visual Studio Code
- GitHub

---

## Repository Contents

```text
customer-churn-analysis/
│
├── Customer_Churn_Analysis.pbix
├── README.md
│
├── images/
│   ├── active-customers-overview.png
│   ├── churned-customers-overview.png
│   └── churned-customers-details.png
```

## Download Dashboard

The Power BI report file is available in this repository:

- Customer_Churn_Analysis.pbix