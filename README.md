# buckeye-performance-materials-fpa
Power BI FP&amp;A dashboard portfolio project for a fictional $250M batch chemical manufacturer.

# Buckeye Performance Materials | Executive FP&A Dashboard

**Project 01 of 05 | Financial Planning & Analysis Portfolio**

An end-to-end Financial Planning & Analysis dashboard built using Microsoft Excel, Power Query, Power BI, and DAX for a fictional $250 million batch chemical manufacturer.

---

## Project Overview

Buckeye Performance Materials is a fictional chemical manufacturing company operating three manufacturing facilities and managing six product lines.

This project demonstrates how financial data can be transformed into an interactive executive reporting solution to support financial planning, performance monitoring, profitability analysis, and management decision-making.

## Dashboard Preview

![Executive Summary](Screenshots/01_Executive_Summary.png)

*Executive Summary — FY2026 actual results through October 2026.*

## Dashboard Pages

The Power BI report contains six interactive pages:

| Report Page | Description |
|---|---|
| Executive Summary | Financial KPIs, revenue performance, and budget variance |
| Revenue Analysis | Revenue trends, product mix, and plant comparisons |
| Profitability Analysis | Gross profit, gross margin, and EBITDA |
| Expense Analysis | Operating expense performance and trends |
| Plant Performance | Financial performance by manufacturing facility |
| Forecast & Variance | Actuals, budget, forecast trends, and variance analysis |

## Tools & Technologies

- **Microsoft Excel** — Financial datasets and planning assumptions
- **Power Query** — Data transformation and preparation
- **Microsoft Power BI** — Data modeling and interactive dashboards
- **DAX** — Financial measures, profitability, and variance calculations
- **GitHub** — Project documentation and version control

## Data Model

The project uses a dimensional data model with three primary fact tables:

- Fact_Actuals
- Fact_Budget
- Fact_Forecast

Supporting dimension tables include Date, Account, Product, Customer, Manufacturing Plant, Department, and Scenario.

Additional supporting tables provide pricing, standard costs, production standards, and planning assumptions.

## Key Financial Metrics

- Total Revenue
- Total Budget
- Revenue Variance
- Revenue Attainment %
- Gross Profit
- Gross Margin %
- Operating Income
- EBITDA
- EBITDA Margin %
- Net Income
- Revenue Growth %

## Repository Structure

- `Data/` — Source dataset documentation
- `Excel-Workbooks/` — Financial source workbook
- `Power-BI/` — Power BI dashboard file
- `DAX-Measures/` — DAX measure documentation
- `Documentation/` — Project overview and supporting documentation
- `Screenshots/` — Dashboard report page screenshots

## Project Files

- [Project Overview](Documentation/Project01_Overview.md)
- [DAX Measures Documentation](DAX-Measures/Project01_DAX_Measures.md)
- [Excel Source Workbook](Excel-Workbooks/Buckeye_Performance_Materials_Financial_Data_REPAIRED.xlsx)
- [Power BI Dashboard](Power-BI/BPM_Project01_Executive_FPA_Dashboard_FINAL.pbix)

## Reporting Period & Assumptions

The financial model includes historical and planning data spanning 2025–2027.

FY2026 executive reporting reflects actual results through October 2026, with November and December represented by forecast and budget information where applicable.

All company information and financial datasets are fictional and were developed for portfolio and demonstration purposes.

---

**Project 01: Buckeye Performance Materials — Executive FP&A Dashboard**
