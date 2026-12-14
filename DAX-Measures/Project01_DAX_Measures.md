# Project 01 – DAX Measures

**Company:** Buckeye Performance Materials  
**Project:** Executive FP&A Dashboard  
**Tool:** Microsoft Power BI  
**Purpose:** Document the primary DAX measures used for financial reporting, profitability analysis, budget variance, and forecasting.

---

## 1. Revenue Measures

### Total Revenue
Calculates actual product revenue using account 4000.

```dax
Total Revenue =
CALCULATE(
    SUM(Fact_Actuals[Amount]),
    Dim_Account[AccountID] = "4000"
)
```

### Total Budget
Calculates budgeted product revenue using account 4000.

```dax
Total Budget =
CALCULATE(
    SUM(Fact_Budget[Amount]),
    Dim_Account[AccountID] = "4000"
)
```

### Revenue Variance

```dax
Revenue Variance =
[Total Revenue] - [Total Budget]
```

### Revenue Attainment %

```dax
Revenue Attainment % =
DIVIDE(
    [Total Revenue],
    [Total Budget],
    0
)
```

---

## 2. Profitability Measures

### Total COGS

```dax
Total COGS =
CALCULATE(
    SUM(Fact_Actuals[Amount]),
    Dim_Account[AccountType] = "COGS"
)
```

### Gross Profit

```dax
Gross Profit =
[Total Revenue] + [Total COGS]
```

### Gross Margin %

```dax
Gross Margin % =
DIVIDE(
    [Gross Profit],
    [Total Revenue],
    0
)
```

### Operating Income

```dax
Operating Income =
[Gross Profit] + [Total Operating Expenses]
```

### EBITDA

```dax
EBITDA =
[Operating Income] - [Total D&A]
```

### EBITDA Margin %

```dax
EBITDA Margin % =
DIVIDE(
    [EBITDA],
    [Total Revenue],
    0
)
```

---

## 3. Operating Expense Measures

### Total Operating Expenses

```dax
Total Operating Expenses =
CALCULATE(
    SUM(Fact_Actuals[Amount]),
    Dim_Account[AccountType] = "Operating Expense"
)
```

### Operating Expenses % of Revenue

```dax
Operating Expenses % of Revenue =
DIVIDE(
    ABS([Total Operating Expenses]),
    [Total Revenue],
    0
)
```

---

## 4. Forecasting Measures

### Forecast Revenue

Calculates forecast revenue using account 4000 and the Forecast scenario.

```dax
Forecast Revenue =
CALCULATE(
    SUM(Fact_Forecast[Amount]),
    Dim_Account[AccountID] = "4000",
    Dim_Scenario[ScenarioName] = "Forecast"
)
```

### Remaining 2026 Forecast Revenue

Calculates forecast revenue for November and December 2026.

```dax
Remaining 2026 Forecast Revenue =
CALCULATE(
    [Forecast Revenue],
    Dim_Date[FiscalYear] = 2026,
    Dim_Date[MonthNumber] >= 11
)
```

---

## 5. Monthly Reporting Measures

### Monthly Actual Revenue

```dax
Monthly Actual Revenue =
[Total Revenue]
```

### Monthly Budget Revenue

```dax
Monthly Budget Revenue =
[Total Budget]
```

### Monthly Revenue Variance

```dax
Monthly Revenue Variance =
[Monthly Actual Revenue] - [Monthly Budget Revenue]
```

### Monthly Revenue Variance %

```dax
Monthly Revenue Variance % =
DIVIDE(
    [Monthly Revenue Variance],
    [Monthly Budget Revenue],
    0
)
```

---

## 6. Data Model and Reporting Notes

- Actual, budget, and forecast financial data are maintained in separate fact tables.
- Dimension tables provide filtering by date, account, product, customer, plant, department, and scenario.
- Financial measures respond to report filters and slicers.
- Revenue is identified using account 4000.
- COGS and operating expenses are stored as negative financial amounts. Gross profit and operating income therefore use addition.
- EBITDA adds back depreciation and amortization, which is stored as a negative amount.
- 2026 actual reporting currently runs through October 2026. November and December are forecast periods.
- Forecast scenario comparisons include downside, base forecast, and upside assumptions.

---

**Project 01:** Buckeye Performance Materials – Executive FP&A Dashboard  
**Documentation status:** Initial DAX measure reference.
