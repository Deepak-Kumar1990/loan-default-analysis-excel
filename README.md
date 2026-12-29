# Loan Default Analysis (Excel)

An interactive Excel dashboard that analyses 32,574 loan records to find what drives loan defaults.

![Dashboard](dashboard.png)

## Key metrics

| Metric | Value |
|---|---|
| Total customers | 32,574 |
| Total loan value | £312.3M |
| Defaulted loan value | £73.3M (23.5%) |
| Defaulted loans | 6,833 |
| Default rate | 21.0% |

## Key insights

- **Loan grade:** Grades B, C and D account for 73.9% of all defaults. Grade E has the highest default rate (72.5%) but only 3.2% of defaults.
- **Income:** Low-income borrowers have the highest default rate in every age group.
- **Home ownership:** Renters account for about 74% of all defaults.
- **Interest rate:** High-rate loans default at 66.3%, against 21.0% overall, led by Debt Consolidation and Medical loans.
- **Credit history:** The share of borrowers with a previous default rises from 2.2% in low-rate loans to 47.9% in high-rate loans.

## What I did

- Cleaned the raw data and built an Excel table
- Created age, income and interest rate groups with formulas
- Summarised the data with PivotTables
- Built charts, KPI cards and a slicer for the dashboard

## Files

- `Loan_Data_Analysis.xlsx`: raw data, clean data, pivot analysis, dashboard and insights

Open the file in desktop Excel so that the slicer and charts work properly.
