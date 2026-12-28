# Script Fit | Financial Forecasting & Business Intelligence

**Healthcare finance analytics • Revenue cycle performance • Budget variance • What-if modeling**

Developed by **Sabrina Harris**, drawing on my experience as Chief Operating Officer of a durable medical equipment (DME) company. This case study demonstrates how financial modeling and business intelligence can support operational sustainability, revenue recovery, cost control and strategic planning.

> **Data disclosure:** All 2025 figures are synthetic, fictional training data. They do not represent actual Script Fit financial results, patient records or verified payer reimbursement rates.

## Project at a glance

| Revenue cycle | Budget & expenses | Forecast |
| --- | --- | --- |
| 503 patients; 1,006 claim lines | $260,210 annual budget | 543 projected patients |
| $239,247 expected allowed revenue | $263,668 actual modeled expenses | 528 annual break-even target |
| $181,689 collected; 75.94% collection rate | $3,458 over budget (1.33%) | 44 patients/month at full modeled reimbursement |
| $57,558 outstanding; 90 denied claim lines | Patient supplies: largest cost overrun | $4,874 projected annual net after financing |

## Business objectives

- Monitor expected revenue, cash collections, claim denials and payer performance.
- Evaluate the operating budget, financing costs and expense variances.
- Determine the patient volume required to cover fixed costs, supplies and financing.
- Test profitability sensitivity to patient volume and collection rates.
- Translate quantitative findings into executive-level recommendations.

## 1. Executive Financial Overview

![Executive financial overview](screenshots/01-executive-financial-overview.webp)

**Business question:** Where are the largest opportunities for revenue recovery?

- $57,557.97 in modeled outstanding reimbursement merits follow-up and prioritization.
- Medicare Advantage has the lowest observed collection rate (73.79%), compared with Indiana Medicaid (76.78%).
- 90 denied claim lines account for 8.95% of claim volume. Review denial reasons and payer-specific trends before choosing interventions.
- Monthly filtering and payer analysis support targeted revenue cycle investigation.

## 2. Budget & Expense Analysis

![Budget and expense analysis](screenshots/02-budget-expense-analysis.webp)

**Business question:** What is driving the budget overrun?

- Modeled spending exceeded budget by $3,457.60, or 1.33%.
- Patient supplies contributed approximately $2,414, or 69.8% of the net budget overrun.
- Financing expenditure totaled $30,000 (11.38% of total spending); separate loan payments from operating expense when assessing operating performance.
- Investigate unit supply costs and purchasing variances, while monitoring payroll and fixed expenses.

## 3. Break-Even & Profitability Forecasting

![Break-even and profitability forecasting](screenshots/03-break-even-profitability-forecasting.webp)

**Business question:** How much patient volume and cash realization are required for sustainable operations?

- Baseline forecast: 543 projected patients versus a 528-patient annual target (15 above target).
- Illustrative allowed revenue per patient: $502.18; supplies: $190; full-reimbursement contribution: $312.18.
- Monthly fixed operating costs of $11,220 plus loan payments of $2,500 imply a rounded-up 44-patient monthly break-even target at 100% realization.
- Monthly projected net after financing turns positive in June; October is the highest projected month, at about $5,011.
- Baseline annual projected net after financing: $4,873.74, assuming full realization of modeled allowed revenue.

### Interactive what-if simulator

Users can change monthly patient volume and collection rate. The simulator recalculates collections, costs, net after financing and the break-even patient requirement.

| Example assumption or result | Value |
| --- | ---: |
| Monthly patients | 50 |
| Collection rate | 90% |
| Modeled monthly collections | $22,598.10 |
| Modeled monthly costs | $23,220.00 |
| Monthly net after financing | ($621.90) |
| Break-even patient volume | 53 |

The scenario illustrates why expected allowed revenue and collected cash must not be treated as interchangeable.

## Technical implementation

- **Excel:** synthetic patient visits, two claim lines per patient, monthly expenses, forecast and assumptions.
- **Power BI Desktop:** report design, data preparation, relationships, calendar-based monthly filtering.
- **DAX:** aggregation, distinct counts, rates, budget variance, contribution and what-if measures.
- **Deneb / Vega-Lite:** custom payer comparison, variance bars, KPI insights, benchmark and diverging profitability charts.
- **Model:** patient-to-claim one-to-many relationship; monthly calendar connects the forecast, expenses and patients; disconnected scenario parameter tables drive the what-if measures.

## Files and reproducibility

| File | Purpose |
| --- | --- |
| [Power BI report (.pbix)](SabrinaHarris_ScriftBI.pbix) | All three interactive report pages in one file |
| [Synthetic source workbook](data/Script_Fit_Power_BI_Practice_Dataset.xlsx) | Input data and training assumptions |
| [DAX measure reference](documentation/DAX-Measures.md) | Reproducible equivalent formulas and definitions |
| [Deneb specifications](documentation/deneb/) | Six Vega-Lite specifications exported from the saved report |
| [Dashboard screenshots](screenshots/) | Static previews (no Power BI installation required) |

To explore interactively, download the PBIX and open it in Power BI Desktop. GitHub previews the screenshots, not the interactive Power BI report. To refresh, download the workbook, update the Excel source path in Power Query (if needed), and refresh. The report includes custom Deneb visuals.

## Limitations

This is a training portfolio, not a real-world financial audit. The model is monthly and single-year; extending it to multiple years requires a unique year-month key. Scenario results use average modeled monthly fixed expenses and supply costs; they do not forecast timing of cash receipts, taxes, payer policy changes or other unmodeled costs.

## Author

**Sabrina Harris**  
Healthcare Operations & Data Analytics Professional  
[GitHub profile](https://github.com/sabrina112396)
