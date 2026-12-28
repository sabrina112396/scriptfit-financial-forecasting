# DAX measure reference

The following formulas reproduce the calculations represented in the report using the supplied synthetic workbook and the visible model field names. They are documented equivalents, not a verbatim export of the PBIX's internal DAX expressions; the PBIX remains the authoritative interactive report.

## Revenue cycle

```dax
Total Patients = DISTINCTCOUNT(Patients[Patient ID])
Total Claims = COUNTROWS(Claims)
Total Expected Revenue = SUM(Claims[Expected Allowed ($)])
Total Collected = SUM(Claims[Payments Received ($)])
Total Outstanding Balance = SUM(Claims[Open Balance ($)])
Collection Rate = DIVIDE([Total Collected], [Total Expected Revenue])
Denied Claims = CALCULATE([Total Claims], Claims[Claim Status] = "Denied")
Denial Rate = DIVIDE([Denied Claims], [Total Claims])
```

Claim counts are claim-line counts. Rates are ratios of totals, not averages of payer-level percentages.

## Expense performance

```dax
Total Budget = SUM(Expenses[Budget ($)])
Total Actual Expenses = SUM(Expenses[Actual ($)])
Budget Variance = [Total Actual Expenses] - [Total Budget]
Budget Variance Percentage = DIVIDE([Budget Variance], [Total Budget])
Budget Utilization = DIVIDE([Total Actual Expenses], [Total Budget])
Budget Variance Color =
SWITCH(TRUE(), [Budget Variance] > 0, "#B83232", [Budget Variance] < 0, "#176B65", "#94A3B8")
```

Positive variance means overspending; negative means underspending. Expense totals include financing.

## Forecast

```dax
Total Projected Patients = SUM('Monthly Forecast'[Projected Patients])
Break-Even Patient Target = SUM('Monthly Forecast'[Break-even Patients])
Monthly Break-Even Target = AVERAGE('Monthly Forecast'[Break-even Patients])
Projected Patient Surplus = [Total Projected Patients] - [Break-Even Patient Target]
Total Projected Revenue = SUM('Monthly Forecast'[Gross Allowed Revenue ($)])
Total Projected Net After Loan = SUM('Monthly Forecast'[Projected Net After Loan ($)])
Projected Revenue per Patient = DIVIDE([Total Projected Revenue], [Total Projected Patients])
Projected Supply Cost per Patient =
DIVIDE(SUM('Monthly Forecast'[Supplies Cost ($)]), [Total Projected Patients])
Contribution per Patient = [Projected Revenue per Patient] - [Projected Supply Cost per Patient]
Projected Net Margin After Loan = DIVIDE([Total Projected Net After Loan], [Total Projected Revenue])
```

The supplied forecast models 100% realization of expected allowed revenue. Net after financing includes the loan payment and is not an accounting definition of operating profit.

## What-if analysis

Two disconnected numeric-range parameter tables control monthly volume and collection percentage. The collection slider is entered as a whole percent (90 represents 90%). These equivalent measures use mean monthly fixed/loan costs under the current calendar filter.

```dax
Scenario Patients Value =
SELECTEDVALUE('Scenario Patients'[Scenario Patients], 50)

Scenario Collection Value =
SELECTEDVALUE('Scenario Collection'[Scenario Collection], 90)

Scenario Monthly Collections =
[Scenario Patients Value] * [Projected Revenue per Patient] *
DIVIDE([Scenario Collection Value], 100)

Scenario Monthly Costs =
[Scenario Patients Value] * [Projected Supply Cost per Patient] +
AVERAGE('Monthly Forecast'[Fixed Operating Expense ($)]) +
AVERAGE('Monthly Forecast'[Loan Payment ($)])

Scenario Monthly Net = [Scenario Monthly Collections] - [Scenario Monthly Costs]

Scenario Break-Even Patients =
VAR Contribution =
    [Projected Revenue per Patient] * DIVIDE([Scenario Collection Value], 100)
    - [Projected Supply Cost per Patient]
VAR FixedAndFinancing =
    AVERAGE('Monthly Forecast'[Fixed Operating Expense ($)]) +
    AVERAGE('Monthly Forecast'[Loan Payment ($)])
RETURN
    IF(Contribution > 0, ROUNDUP(DIVIDE(FixedAndFinancing, Contribution), 0), BLANK())
```

When per-patient contribution is zero or negative, no finite positive break-even volume exists under this cost model.

## Full-year validation

Expected allowed revenue $239,247.45; collected $181,689.48; outstanding $57,557.97; collection rate 75.94%; claim lines 1,006; denied 90; denial rate 8.95%; budget $260,210; expenses $263,667.60; variance $3,457.60; projected patients 543; annual forecast target 528; annual projected net after financing $4,873.74.

All data and reimbursement assumptions are fictional training inputs.
