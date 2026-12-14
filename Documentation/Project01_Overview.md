# Project 01 – Executive FP&A Dashboard

## Buckeye Performance Materials

### Project Overview

This project demonstrates the development of an end-to-end Financial Planning & Analysis (FP&A) dashboard for Buckeye Performance Materials, a fictional batch chemical manufacturing company.

The company operates three manufacturing facilities, generates approximately $250 million in annual revenue, and manages six product lines.

The objective was to build an interactive financial reporting solution that provides management with visibility into revenue, profitability, operating expenses, manufacturing performance, and financial forecasts.

## Business Objectives

- Monitor actual financial performance against budget.
- Analyze revenue by product line and manufacturing facility.
- Evaluate gross profit, gross margin, operating income, and EBITDA.
- Identify monthly revenue variances and performance trends.
- Compare manufacturing plant performance.
- Evaluate forecast scenarios and future revenue expectations.
- Improve financial reporting and management decision-making.

## Tools & Technologies

- **Microsoft Excel:** Financial datasets, assumptions, and source data.
- **Power Query:** Data transformation, cleaning, and preparation.
- **Microsoft Power BI:** Data modeling, visualization, and interactive reporting.
- **DAX:** Financial measures, profitability calculations, variance analysis, and forecasting metrics.
- **GitHub:** Project version control and portfolio documentation.

## Data Model & Architecture

The project uses a dimensional data model with three primary fact tables:

- Fact_Actuals
- Fact_Budget
- Fact_Forecast

Supporting dimension tables provide reporting detail across:

- Date
- Account
- Product
- Customer
- Manufacturing Plant
- Department
- Scenario

Additional supporting tables contain pricing, standard cost, production standards, and planning assumptions.

## Dashboard Report Pages

The Power BI report contains six interactive pages:

1. **Executive Summary** – High-level financial KPIs, revenue performance, and budget variance.
2. **Revenue Analysis** – Revenue trends, product mix, product line performance, and manufacturing plant comparisons.
3. **Profitability Analysis** – Gross profit, gross margin, EBITDA, and profitability trends.
4. **Expense Analysis** – Operating expense performance and expense trends.
5. **Plant Performance** – Revenue, gross profit, gross margin, and monthly performance by manufacturing facility.
6. **Forecast & Variance** – Actual versus budget, monthly revenue variance, forecast trends, and downside/base/upside scenarios.

## Key Financial Metrics

The dashboard incorporates financial measures including:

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
- Forecast Scenario Analysis

## Reporting Period & Assumptions

The financial model includes historical and planning data spanning 2025–2027.

The FY2026 executive reporting view reflects actual results through October 2026, with November and December represented by forecast and budget information where applicable.

All company information and financial datasets are fictional and were developed for portfolio and demonstration purposes.

## Skills Demonstrated

- Financial planning and analysis
- Financial statement reporting
- Budget versus actual analysis
- Forecasting and scenario planning
- Profitability analysis
- Manufacturing financial analytics
- Data modeling and dimensional architecture
- Power Query transformations
- DAX measure development
- Executive dashboard design

## Project Deliverables

- Power BI dashboard (`.pbix`)
- Excel financial source workbook
- DAX measure documentation
- Six dashboard screenshots
- Project documentation

---

**Project 01: Buckeye Performance Materials – Executive FP&A Dashboard**
