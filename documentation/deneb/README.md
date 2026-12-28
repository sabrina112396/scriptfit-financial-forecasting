# Deneb custom visuals

These six Vega-Lite specifications were extracted from the uploaded PBIX report definition. They use Deneb's named `dataset` input and depend on the report's measure names and filter context. They can be inspected here or pasted into Deneb with the matching fields. The saved custom configurations are empty (defaults).

| Specification | Deneb data fields |
| --- | --- |
| [Collection rate by payer](collection-rate-by-payer.json) | Payer, Collection Rate |
| [Executive insights](executive-insights.json) | Payer, Total Expected Revenue, Total Outstanding Balance, Collection Rate, Total Claims, Denied Claims |
| [Budget insights](budget-insights.json) | Category, Cost Type, Budget Variance, Total Actual Expenses |
| [Budget variance by category](budget-variance-by-category.json) | Category, Budget Variance |
| [Patients vs break-even](patients-vs-break-even.json) | Month, Month Number, Total Projected Patients, Monthly Break-Even Target |
| [Monthly net after financing](monthly-net-after-financing.json) | Month, Month Number, Total Projected Net After Loan |
