# SaaS Customer, Subscription & Revenue Performance Analysis

An end-to-end data analytics project using Excel, Python, DuckDB SQL, and Power BI.

**Author:** Vishvi | Data Analyst Intern | Content Creator | Google Data Analytics Certified

---

## 1. Project Overview

This project analyses customer, subscription, invoicing, and revenue performance for a fictional SaaS business using a SaaS subscription dataset.

The objective is to understand the company's customer base, subscription plan distribution, recurring revenue recorded through invoices, payment collection performance, and revenue contribution across different customer segments.

I wanted to investigate how a SaaS business can use its customer and financial data to understand business performance, identify revenue contributors, and monitor billing activities.

This is an independent portfolio case study based on a supplied SaaS dataset. I approached it through a hypothetical business scenario to understand how a Data Analyst can use Excel, Python, SQL, and Power BI to answer business questions and support business decisions.

## 2. Business Problem

A SaaS company wants to understand how its customer subscriptions and financial performance are developing.

The management team needs to know how many customers and subscriptions the business has, which subscription plans contribute the most revenue, which customer segments generate the highest revenue, and how effectively the business collects its invoiced payments.

The analysis focuses on identifying revenue patterns, understanding customer distribution, examining invoice payment status, and finding opportunities to improve financial monitoring and subscription performance.

### Business Questions Answered

1. How many unique accounts, subscriptions, and invoices does the business have?
2. How does invoiced recurring revenue and collected revenue change over time?
3. Which subscription plans contribute the highest collected revenue?
4. Which customer segments contribute the highest revenue?
5. How much revenue has been collected compared with the amount invoiced?
6. How many invoices are paid, open, or void, and how much money remains outstanding?
7. How are customers distributed across subscription plans and regions?

Churn, customer retention, cohort performance, and acquisition-channel questions require additional validated subscription or account-level information and are not claimed as completed findings in this invoice-based analysis.

## 3. Dataset

**Dataset:** SaaS Subscriptions, Customers, Invoices and Payments Dataset

**Source:** Analytics Engineering SaaS Subscriptions Dataset

**Dataset link:** https://www.analyticsengineering.com/datasets/saas-subscriptions

**Primary analysis table:** Analysis-ready invoice dataset

**Analysis period:** 4 January 2023 – 28 December 2025

The analysis-ready dataset contains 85,448 invoice records and 12 columns covering invoice information, customer accounts, subscription plans, customer segments, regions, seats, recurring revenue, and payment amounts.

### Dataset Overview

| Dataset Attribute | Value |
|---|---:|
| Total Invoice Records | 85,448 |
| Unique Accounts | 5,000 |
| Unique Subscriptions | 5,000 |
| Subscription Plans | 4 |
| Invoice Status Categories | 3 |
| Analysis Start Date | 2023-01-04 |
| Analysis End Date | 2025-12-28 |

### Main Dataset Columns

| Column | Description |
|---|---|
| invoice_id | Unique invoice identifier |
| invoice_date | Date the invoice was issued |
| invoice_status | Invoice payment status |
| account_id | Unique customer account identifier |
| region | Customer geographical region |
| segment | Customer business segment |
| subscription_id | Unique subscription identifier |
| plan_name | Subscription plan |
| seats | Number of seats associated with the subscription |
| mrr | Monthly recurring revenue recorded on the invoice |
| amount_due | Amount invoiced |
| amount_paid | Amount collected |

The dataset includes customer and subscription identifiers, allowing invoice-level revenue to be analysed across plans, segments, and accounts.

### Data Quality

I inspected the dataset using Python before starting the analysis.

The analysis-ready table contained:
- 85,448 records.
- 12 columns.
- No duplicate invoice IDs.
- No missing values in the final region categories.
- Four financial and numeric fields that required appropriate data-type handling.

The region value `NA` was preserved as a category rather than treated as a missing value. Its exact geographical interpretation should be confirmed against the dataset documentation before presenting it as North America.

The financial fields were initially stored as text with dollar signs. I cleaned and converted them into numeric fields in DuckDB before performing financial calculations.

### Dataset Attribution

The dataset was used independently for learning and portfolio development purposes. The original dataset documentation and license should be consulted for attribution and redistribution requirements.

## 4. Analytical Approach

I used Excel, Python, DuckDB SQL, and Power BI to explore the dataset and prepare the business analysis.

### Excel

- Inspected the analysis-ready dataset.
- Reviewed column names and data structure.
- Checked the financial and categorical fields.
- Used the workbook as the starting point for data validation.

### Python

I used Python and Pandas in Jupyter Notebook to:
- Load the Excel dataset.
- Inspect the dataset structure and data types.
- Check duplicate invoice IDs.
- Investigate missing values and region categories.
- Convert invoice dates into usable date formats.
- Create monthly reporting fields.
- Analyse monthly invoice and collection performance.
- Compare revenue across subscription plans and customer segments.

### Python Concepts Used

- Pandas DataFrames
- Data loading using `read_excel()`
- Dataset inspection using `shape` and `info()`
- Duplicate detection
- Missing-value analysis
- Data type conversion
- Date extraction
- `groupby()` and aggregation
- Revenue calculations
- Sorting and summarisation

### DuckDB SQL

I used DuckDB to perform structured analysis on the invoice dataset.

### SQL Concepts Used

- SELECT and FROM
- COUNT and DISTINCT
- SUM and aggregation
- GROUP BY and ORDER BY
- DATE_TRUNC
- CAST and TRY_CAST
- REPLACE and REGEXP_REPLACE
- Conditional filtering
- Revenue aggregation
- Customer and subscription analysis
- Invoice status analysis
- Financial data type conversion

### Power BI Dashboard

The dashboard is designed around three analytical pages:

**Executive Overview:** Presents the main business KPIs, overall customer and subscription counts, collected revenue, and monthly performance.

**Revenue & Billing Analysis:** Explores revenue by subscription plan and customer segment, monthly collections, invoice status, and outstanding amounts.

**Customer & Subscription Analysis:** Examines account distribution, subscription plans, customer segments, geographical regions, and seats.

The dashboard is intended to make the analytical findings easier to understand for business stakeholders.

## 5. Key Performance Indicators

The following KPIs establish the overall performance of the fictional SaaS business.

### Dashboard KPIs

| KPI | Result |
|---|---:|
| Total Accounts | 5,000 |
| Total Subscriptions | 5,000 |
| Total Invoices | 85,448 |
| Total Collected Revenue | $27,639,401 |
| Paid Invoices | 80,101 |
| Open Invoices | 5,311 |
| Void Invoices | 36 |
| Outstanding Open Invoice Amount | $1,857,721 |

### Invoice Status Summary

| Invoice Status | Invoice Count | Amount Due | Amount Paid |
|---|---:|---:|---:|
| Paid | 80,101 | $27,639,401 | $27,639,401 |
| Open | 5,311 | $1,857,721 | $0 |
| Void | 36 | $9,652 | $0 |

### Additional Analytical Metrics

| Metric | Result |
|---|---:|
| Total Subscription Plans | 4 |
| Starter Accounts | 2,433 |
| Growth Accounts | 1,609 |
| Scale Accounts | 675 |
| Enterprise Accounts | 283 |
| Mid-market Accounts | 1,173 |
| Enterprise Segment Accounts | 305 |
| SMB Accounts | 3,522 |

**Metric definition:** Collected revenue is calculated using the sum of `amount_paid`. Invoice-level MRR is calculated from the MRR values recorded on invoice rows. It should not automatically be interpreted as the company's month-end MRR.

## 6. Key Findings and Analysis

### 6.1 Overall Business Performance

The dataset recorded 85,448 invoices across 5,000 unique customer accounts and 5,000 unique subscriptions.

The business operates across four subscription plans: Starter, Growth, Scale, and Enterprise.

| Metric | Result |
|---|---:|
| Total Invoices | 85,448 |
| Unique Accounts | 5,000 |
| Unique Subscriptions | 5,000 |
| Subscription Plans | 4 |
| Collected Revenue | $27,639,401 |

**Key Insight:**

The dataset represents a business with 5,000 customer accounts and an equal number of subscriptions.

The collected revenue of $27.64 million provides a starting point for understanding the financial contribution of different plans and customer segments.

### 6.2 Subscription Plan Performance

I compared the subscription plans based on unique customer accounts and total collected revenue.

| Subscription Plan | Accounts | Collected Revenue |
|---|---:|---:|
| Enterprise | 283 | $11,226,713 |
| Scale | 675 | $9,105,658 |
| Growth | 1,609 | $5,342,148 |
| Starter | 2,433 | $1,964,882 |

**Key Insight:**

Enterprise generated the highest collected revenue at $11,226,713, despite having only 283 accounts.

Starter had the largest customer base with 2,433 accounts but generated $1,964,882 in collected revenue.

This shows that a larger customer count does not necessarily translate into higher revenue.

The company should evaluate subscription plans based on both customer volume and revenue contribution.

### 6.3 Customer Segment Performance

I analysed collected revenue across three customer segments.

| Customer Segment | Accounts | Collected Revenue |
|---|---:|---:|
| Mid-market | 1,173 | $11,646,177 |
| Enterprise | 305 | $9,328,018 |
| SMB | 3,522 | $6,665,206 |

**Key Insight:**

Mid-market generated the highest collected revenue at $11,646,177.

The Enterprise segment generated $9,328,018 from 305 accounts, while SMB contributed $6,665,206 from 3,522 accounts.

This indicates that customer segment size and revenue contribution are different measures of business performance.

The company should evaluate customer segments using both account volume and financial contribution.

### 6.4 Invoice Payment Performance

The invoice status analysis showed the following distribution:

| Invoice Status | Invoice Count | Amount Due | Amount Paid |
|---|---:|---:|---:|
| Paid | 80,101 | $27,639,401 | $27,639,401 |
| Open | 5,311 | $1,857,721 | $0 |
| Void | 36 | $9,652 | $0 |

**Key Insight:**

The dataset contains 80,101 paid invoices and 5,311 open invoices.

Open invoices represent $1,857,721 in outstanding amounts.

The finance team should monitor these invoices and investigate whether payment delays or collection issues are affecting cash flow.

Void invoices should be excluded from normal payment collection calculations.

### 6.5 Monthly Revenue and Collection Trends

I grouped invoice records by month to examine the changes in invoice-level MRR, invoiced amounts, collected revenue, and invoice volume.

The monthly analysis showed that the summed invoice-level MRR increased substantially during the early reporting period.

For example, the monthly sum of invoice-level MRR increased from $30,716 in January 2023 to $490,743 in October 2023.

The collection rate was calculated using:

Collection Rate = (Total Amount Paid / Total Amount Due) × 100

January 2023 recorded a collection rate of 99.84%, while October 2023 recorded 97.80%.

**Key Insight:**

The comparison shows a 2.04 percentage-point decline in the collection rate between January and October 2023.

This is a comparison between two months, not proof of a continuous downward trend across the entire reporting period.

The business should monitor monthly collections and outstanding invoices to identify possible changes in payment behaviour.

**Important metric limitation:**

The sum of MRR values across invoice rows is an invoice-level aggregation. It is not automatically equivalent to month-end MRR or active subscription MRR. A validated subscription-level snapshot is required for official MRR reporting.

### 6.6 Geographical and Customer Distribution

The region field contained four distinct categories:

| Region | Invoice Records |
|---|---:|
| EMEA | 21,890 |
| NA | 21,618 |
| LATAM | 21,234 |
| APAC | 20,706 |

**Key Insight:**

The invoice records are distributed across four geographical categories, with EMEA recording the highest number of invoice records.

These are invoice counts, not unique customer counts. They should not be interpreted as regional customer distribution without a distinct-account calculation.

The meaning of the `NA` category should be verified against the original dataset documentation before assigning a geographical label.

## 7. Business Recommendations

Based on the descriptive findings, I would suggest the business investigate the following opportunities.

### 7.1 Review Subscription Plan Performance

Enterprise generated the highest collected revenue despite having fewer accounts than the other plans.

The business should evaluate plan pricing, customer value, seat utilisation, and subscription demand.

**Metrics to monitor:** Collected revenue by plan, account count, seats, and invoice-level MRR.

### 7.2 Investigate Mid-market Revenue Contribution

Mid-market generated the highest collected revenue among the three customer segments.

The business should investigate which customer characteristics, subscription plans, and seat configurations contribute to this performance.

**Metrics to monitor:** Revenue by segment, account count, plan distribution, and seats.

### 7.3 Improve Outstanding Invoice Monitoring

Open invoices account for $1,857,721 in outstanding amounts.

The finance team should establish a regular process for monitoring open invoices and investigating payment delays.

**Metrics to monitor:** Open invoice count, outstanding amount, payment collection rate, and invoice ageing.

### 7.4 Monitor Monthly Collection Performance

The comparison between January and October 2023 showed a 2.04 percentage-point decline in collection rate.

The company should monitor the complete monthly collection trend to determine whether the change is temporary or part of a longer-term pattern.

**Metrics to monitor:** Monthly amount due, monthly amount paid, and collection rate.

### 7.5 Evaluate Customer Distribution Across Plans

Starter has the largest account base, while Enterprise contributes the highest collected revenue.

The business should evaluate plan distribution and understand whether different customer groups have different revenue contributions.

**Metrics to monitor:** Accounts by plan, collected revenue by plan, seats, and segment distribution.

### 7.6 Extend Subscription Retention Analysis

The invoice table provides billing activity but does not independently establish the exact date on which a subscription becomes active or churned.

The subscription lifecycle data should be incorporated to calculate customer churn, retention, cohort performance, and subscription duration.

**Metrics to monitor:** Monthly churn rate, customer retention, cohort retention, and subscription lifetime.

## 8. Dataset Attribution

**Dataset:** SaaS Subscriptions, Customers, Invoices and Payments Dataset

**Source:** Analytics Engineering

**Dataset link:** https://www.analyticsengineering.com/datasets/saas-subscriptions

This project was completed independently for learning and portfolio development purposes.

The original dataset documentation and license should be followed when redistributing source data.

## 9. My Thought Process

With my growing experience in Data Analytics, I realised that problem-solving and understanding business requirements are some of the most important skills a Data Analyst needs.

I wanted to work on a project that would help me understand how SaaS businesses use customer, subscription, and financial data to make decisions. That is why I selected SaaS Customer, Subscription & Revenue Performance Analysis.

Instead of starting directly with charts or queries, I approached the project from a business problem first. I considered what a SaaS company's management, finance team, and customer success team would want to understand about its customers, subscriptions, revenue, and payment performance.

I started by inspecting the dataset in Excel and Python. I checked the structure, data types, duplicate records, missing values, and financial fields.

One challenge I encountered was that the financial columns were stored as text with dollar signs. This prevented DuckDB from performing numerical calculations. I investigated the issue and corrected the data types using SQL.

After preparing the data, I used Python and DuckDB to analyse invoice performance, customer accounts, subscription plans, revenue contribution, and payment status.

One of the most interesting findings was that Enterprise generated the highest collected revenue despite having the smallest number of accounts among the four subscription plans.

Another interesting finding was that Mid-market generated the highest collected revenue among the three customer segments.

These findings helped me understand why customer volume and revenue contribution should be analysed separately.

I also examined open invoices and found $1,857,721 in outstanding amounts. This helped me connect financial calculations with a practical business concern: monitoring payment collection.

Moving forward, I used the analytical results to plan a Power BI dashboard that presents the main business metrics and findings in a more understandable format.

This project helped me practise Excel, Python, SQL, data validation, financial analysis, and business thinking.

I also learned that a good analysis is not just about finding the highest number or calculating a percentage. It is about understanding what the numbers mean, what they do not tell us, and what the business can investigate next.

I have included the important findings, analytical approach, and metric limitations so that anyone exploring this project can understand not only the results but also the thinking behind them.

If you would like to discuss this project or connect with me as I continue learning and growing in Data Analytics, feel free to connect!

## 10. Connect:

LinkedIn: www.linkedin.com/in/vishvi-vishvi-518046360

YouTube: https://youtube.com/@herbetterlife0807?si=b05mOzxeXaHSH0hF
