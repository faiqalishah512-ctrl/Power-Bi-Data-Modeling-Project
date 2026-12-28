# Power BI Data Modeling Project: From 23 Messy Tables to a Clean Multi-Fact Model

An end-to-end data modeling project in Power BI. I took a raw dataset of 23 disconnected, inconsistent tables and rebuilt it into a clean, reporting-ready dimensional model with shared dimensions, a date table, core DAX measures and row-level security.

> Built while following the Power BI course by [Data With Baraa](https://www.youtube.com/playlist?list=PLNcg_FV9n7qZge4KDGqGtqgiuVuhVZWzu). I completed the modeling, cleaning and measure work in Power BI Desktop.

---

## Table of contents
- [Problem](#problem)
- [Before and after](#before-and-after)
- [What I built](#what-i-built)
- [Model overview](#model-overview)
- [Key techniques](#key-techniques)
- [Row-level security](#row-level-security)
- [Tools used](#tools-used)
- [What I learned](#what-i-learned)
- [Repository contents](#repository-contents)
- [How to open the project](#how-to-open-the-project)
- [About me](#about-me)

---

## Problem

The source data came as 23 separate tables: orders split across years, invoices, invoice lines, payments, shipments, customers, products, inventory, campaigns, sales targets and lookup tables. There was no clear structure, relationships were unclear or auto-detected, and the tables could not be used together for reliable reporting.

This is the kind of situation analysts often meet in real companies: many source tables, inconsistent formats, and no model to build reports on.

## Before and after

**Before: raw, tangled tables with unclear relationships**

![Raw model](images/01_raw_model_before.png)

**After: clean fact and dimension tables connected through shared dimensions**

![Clean model](images/02_clean_model_after.png)

## What I built

- **Dimension tables** for customer, product, geography, campaign, order flags and date
- **Multiple fact tables** for sales, inventory, campaign spend, promotion coverage, order fulfillment (order process) and sales targets
- **Shared (conformed) dimensions** so that one date table, one customer table and one product table serve several fact tables
- **A dedicated date table** with a Year → Quarter → Month hierarchy
- **A measures table** holding the core DAX measures
- **Row-level security** by region
- **Consistent naming conventions**, protected key totals, and removal of unnecessary columns

## Model overview

| Type | Table | Purpose |
|------|-------|---------|
| Fact | `fact_sales` | Sales transactions |
| Fact | `fact_inventory` | Inventory by product and month |
| Fact | `fact_campaign_spend` | Marketing spend by campaign and date |
| Fact | `fact_promotion_coverage` | Which products are covered by which campaigns |
| Fact | `fact_order_process` | Order fulfillment and process tracking |
| Fact | `fact_sales_targets` | Sales targets by period |
| Dimension | `dim_customer` | Customer attributes and region |
| Dimension | `dim_product` | Product attributes |
| Dimension | `dim_geo` | Geography |
| Dimension | `dim_campaign` | Campaign attributes |
| Dimension | `dim_order_flags` | Order status and flag attributes |
| Dimension | `dim_date` | Shared calendar table |
| Security | `security` | Maps users to regions for row-level security |
| Measures | `_measures` | Holds all DAX measures |

Examples of measures: `total_sales`, `total_orders`.

## Key techniques

**Power Query**
- Created fact and dimension tables from the raw source tables
- Cleaned and standardized data types, columns and values
- Removed columns not needed for analysis

**Data modeling**
- Designed fact tables at a clear grain and connected them to shared dimensions
- Defined relationships between facts and dimensions
- Built a proper date table and marked it as the model's date table

**DAX**
- Wrote core business measures in a separate measures table
- Kept calculations in measures instead of columns where possible

**Model quality**
- Applied consistent naming conventions across tables and columns
- Protected key totals and removed unnecessary columns to keep the model easy to use

## Row-level security

A `security` table maps users to regions and is related to the customer dimension. Roles filter the data so each user only sees the regions assigned to them.

## Tools used

- Power BI Desktop
- Power Query (M)
- DAX
- Excel (source data)

## What I learned

- A clean model makes DAX simpler and numbers easier to trust
- Why grain matters when designing fact tables
- How shared dimensions let several fact tables be analyzed together
- How to structure a model for security, usability and performance

## Repository contents

```
├── README.md
├── project_datamodel.pbix      # Power BI model and report
└── images/
    ├── 01_raw_model_before.png # Model view of the raw 23 tables
    └── 02_clean_model_after.png# Model view of the final model
```

## How to open the project

1. Download `project_datamodel.pbix` from this repository.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Open **Model view** to explore tables and relationships, and **Transform data** to see the Power Query steps.

## About me

**Faiq Ali** | Data Analyst (SQL, Power BI, Excel)
LinkedIn: [linkedin.com/in/faiq-ali-2b728a29b](https://www.linkedin.com/in/faiq-ali-2b728a29b/)

Feedback and questions are welcome.
