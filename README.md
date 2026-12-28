# Excel Data Analytics Portfolio

Welcome to my Excel Data Analytics Portfolio!

This repository showcases two independent, hands-on data analysis projects completed using Microsoft Excel.

The projects demonstrate my ability to investigate data quality issues, clean and transform datasets, calculate financial KPIs, build PivotTables and interactive dashboards, interpret business performance, and document analytical decisions.

**Core Skills:** Microsoft Excel | Data Cleaning | Data Validation | Excel Formulas | PivotTables | PivotCharts | Slicers | Financial Analysis | Data Quality Auditing | Business Reporting

---

# Project 1 — Retail Sales & Profitability Analysis

## 1. Project Overview

**Business Scenario:** A fictional UK omnichannel retailer wants to understand its sales performance, product profitability, category trends and overall business performance.

**Analysis Period:** January–September 2026

**Dataset:** Synthetic retail transaction data.

### Business Objectives

- Analyse overall sales and profitability.
- Identify high-performing products and categories.
- Understand monthly sales trends.
- Investigate missing, inconsistent and suspicious data.
- Build an interactive Excel dashboard.
- Produce transparent and reproducible financial reporting.

## 2. Data Cleaning & Quality Audit

The original dataset contained **483 records**.

I preserved the original records in `RAW_ORDERS` and investigated data quality issues using `DATA_AUDIT`.

### Issues Identified

| Issue | Findings | Action |
|---|---|---|
| Potential duplicates | 3 pairs of identical transaction records | Retained one occurrence per pair provisionally |
| Inconsistent formatting | 4 categorical capitalization issues | Standardized category labels |
| Invalid categorical codes | 3 transactions containing code 0 | Replaced invalid codes with Unknown |
| Invalid numerical values | 5 transactions | Flagged for investigation |

### Duplicate Investigation

Three pairs of potentially duplicate transactions were identified:

- ORD-0030
- ORD-0103
- ORD-0228

One occurrence from each pair was provisionally retained in `CLEANED_WORK`, while the original records were preserved for investigation.

The remaining occurrences are classified as `Review Required` because source confirmation is unavailable.

This approach distinguishes a provisional cleaning decision from a confirmed duplicate.

## 3. Provisional Financial Reporting

The Validation Review workbook currently uses a conservative reporting scenario that excludes all working records with nonblank Review Status values.

| Metric | Result |
|---|---:|
| Original Source Records | 483 |
| Cleaned Working Records | 480 |
| Records Included in Reporting | 469 |
| Records Requiring Review | 11 |
| Net Sales | £87,315.80 |
| Gross Profit | £38,828.80 |
| Gross Profit Margin | 44.47% |

### Reporting Limitations

These figures are provisional and should not be interpreted as independently verified final company financial results.

The 11 excluded records consist of:

- 3 retained potential duplicate transactions
- 3 transactions with unknown categorical values
- 5 transactions with numerical anomalies

An unknown category does not automatically make a transaction financially invalid. Some excluded records may represent legitimate sales.

A recommended future improvement is to maintain separate fields for data quality status and financial reporting eligibility so that transactions can remain flagged without automatically being excluded from every financial measure.

## 4. Excel Analysis & Dashboard

The workbook includes:

- KPI calculations for Net Sales, Gross Profit and Gross Profit Margin.
- Product-level sales analysis.
- Gross Profit analysis by category.
- Monthly Net Sales trend analysis.
- Interactive PivotCharts and slicers.
- A Cleaning Log documenting unresolved issues and processing decisions.

### Key Findings

**Category Profitability**

Office generated the highest Gross Profit in the provisional reporting subset.

| Category | Gross Profit |
|---|---:|
| Office | £13,529.95 |
| Electronics | £10,910.20 |
| Home | £7,601.30 |
| Fitness | £6,787.35 |

**Monthly Sales Performance**

April recorded the highest monthly Net Sales at **£11,764.45** in the provisional reporting subset.

## 5. Project Files

**Latest reviewed version:**

[Retail Sales Analyst — Validation Review Workbook](Retail_Sales_Analyst_Validation_Review.xlsx)

**Previous portfolio version:**

[Retail Sales Analyst — Original Portfolio Workbook](Retail_Sales_Analyst_Portfolio_Final.xlsx)

The Validation Review workbook contains the revised review classifications, reconciled provisional reporting totals and updated cleaning documentation.

---

# Project 2 — E-commerce Sales & Data Quality Analysis

## 1. Project Overview

**Business Scenario:** An e-commerce business wants to assess the quality of its transactional data, evaluate sales and profitability, and understand customer and product performance.

**Dataset:** An independent synthetic e-commerce dataset containing order, customer, product and return information.

### Business Objectives

- Evaluate the reliability of e-commerce transaction data.
- Identify missing, invalid and inconsistent values.
- Investigate potential duplicate records.
- Examine relationships between customer, product and order data.
- Calculate reliable sales and profitability metrics.
- Analyse customer and regional performance.
- Produce a documented Excel portfolio project.

## 2. Dataset Structure

The project uses four main source tables.

| Table | Description |
|---|---|
| ORDERS | Customer orders and transaction details |
| CUSTOMERS | Customer information and attributes |
| PRODUCTS | Product information and reference data |
| RETURNS | Product return information |

These tables support investigations involving transaction validity, customer performance, product profitability and returns.

## 3. Data Quality Investigation

I assessed the dataset for issues that could affect reporting accuracy.

### Areas Investigated

- Missing values in important transaction fields.
- Zero or invalid quantities.
- Discounts exceeding expected limits.
- Potential duplicate order records.
- Inconsistent capitalization and formatting.
- Customer and product reference mismatches.
- Return-related transaction information.

Rather than automatically deleting every suspicious record, I distinguished between records suitable for reporting and records requiring further investigation.

### Data Quality Summary

| Metric | Result |
|---|---:|
| Total Order Rows | 263 |
| Records Included in Validated Reporting Subset | 256 |
| Records Requiring Review | 7 |

The review classifications are used to distinguish unresolved records from those included in the validated reporting subset.

## 4. Financial Analysis

The project calculated essential retail and e-commerce KPIs using Excel.

### Financial Metrics

| Metric | Result |
|---|---:|
| Overall Net Sales Before Review Exclusions | £19,974.55 |
| Validated Reporting Net Sales | £19,852.05 |
| Validated Reporting Gross Profit | £12,156.05 |
| Gross Profit Margin | 61.23% |
| Net Sales Excluded Pending Review | £122.50 |

### Financial Calculations

**Gross Sales**

Gross Sales = Quantity × Unit Price

**Discount Amount**

Discount Amount = Gross Sales × Discount Percentage

**Net Sales**

Net Sales = Gross Sales − Discount Amount

**Cost of Goods Sold**

COGS = Quantity × Unit Cost

**Gross Profit**

Gross Profit = Net Sales − COGS

**Gross Profit Margin**

Gross Profit Margin = (Gross Profit ÷ Net Sales) × 100

Gross Profit is not the same as Net Profit because operating expenses and other business costs are not included in this calculation.

## 5. Customer & Product Analysis

I used Excel analysis techniques to investigate:

- Customer-level sales and profitability.
- Customer segment performance.
- Product contribution to sales and profit.
- Regional performance.
- Differences between total sales and total Gross Profit.
- The impact of records excluded pending review.

This helped strengthen my understanding of how data quality decisions can affect reported business performance.

## 6. PivotTable Reconciliation & Validation

One important learning outcome was identifying a discrepancy between PivotTable results and the underlying source calculations.

I investigated PivotTable data sources and refreshed outdated results to ensure customer profitability calculations were consistent.

The corrected customer Gross Profit total was:

**£12,156.05**

This demonstrated the importance of validating PivotTable sources rather than assuming every displayed result is correct.

## 7. Excel Skills Demonstrated

- Data quality auditing.
- Data cleaning and standardization.
- Excel formulas and logical checks.
- Duplicate investigation.
- Missing value handling.
- Lookup and reference validation.
- PivotTable creation and troubleshooting.
- Financial KPI calculations.
- Customer and product performance analysis.
- Documentation of unresolved data issues.
- Reconciliation between calculations and reports.

## 8. Key Learning Outcomes

This project strengthened my understanding of several practical analytical principles:

**Data quality affects financial reporting.** Incorrect quantities, discount values and transaction data can distort revenue and profit calculations.

**Flagged does not always mean invalid.** Suspicious records require investigation before final decisions are made.

**Different problems need different treatments.** A missing category may not affect overall revenue, whereas an invalid cost can directly affect Gross Profit.

**Reporting must be reproducible.** Analysts should be able to explain how reported totals were calculated and which records were included.

**PivotTables require validation.** An outdated PivotTable or incorrect source range can create inconsistent results even when the underlying formulas are correct.

## 9. Project File

[Download E-commerce Excel Project 2 Workbook](Ecommerce_Excel_Project_02_Portfolio_Final.xlsx)

---

# Data Quality & Reporting Principles

Across both projects, I followed these principles:

1. Preserve original source records wherever possible.
2. Identify and investigate suspicious or inconsistent data.
3. Avoid inventing missing business information.
4. Document cleaning decisions and assumptions.
5. Distinguish technical processing from source validation.
6. Separate data quality concerns from financial reporting eligibility.
7. Reconcile business KPIs with the underlying reporting population.
8. Clearly communicate unresolved issues and reporting limitations.

---

# Additional Portfolio Projects

### Oracle SQL — E-commerce Analytics

[View SQL Portfolio](https://github.com/AnsuSiju/Ecommerce-SQL-Portfolio)

Focus areas include SQL joins, aggregations, data quality checks, sales profitability, customer analysis and RFM segmentation.

### Power BI — Data Analytics

[View Power BI Portfolio](https://github.com/AnsuSiju/PowerBI-Data-Analytics-Portfolio)

Focus areas include Power Query transformations, data modelling, DAX calculations, interactive dashboards and financial KPI validation.

---

# About This Portfolio

These projects represent my practical learning and independent problem-solving in data analytics.

My objective is to develop the technical and business reasoning skills required for an entry-level Data Analyst role.

All datasets are synthetic or intended for practice and learning. The figures do not represent actual company financial results.
