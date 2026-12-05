# Budget-dashboard-PowerBi
Power BI + DAX budget tracker. Two-page report covering income vs. expenses, savings rate, opening-to-closing balance waterfall, unpaid bill alerts and MoM trends. Star-schema model with a custom date table.
# Personal Budget Dashboard (Power BI)

Income, expense, bills and savings tracker built in Power BI Desktop.

## Pages
**YEAR** – Annual view with quarter slicer
- KPI cards: Total Income, Expenses, Bills, Savings, Closing Balance, Savings Rate %
- Highlights: Highest Income Month, Highest Spend Month, Best Savings Month, Avg Monthly Spend
- Monthly income vs expenses vs savings column chart, annual spend trend
- Income by category (donut + table), expenses by category
- Month-wise summary: Net Flow, Savings Rate %, Closing Balance

**MONTHLY** – Drill into one month
- Opening → Closing balance waterfall
- Month-over-month change for Income, Expenses, Bills, Savings
- Bill tracker with due day, paid/unpaid status and unpaid alert
- Calendar view of daily spend, expense trend line

## Data model
Tables: `Income`, `Expenditure`, `Calendar` (date table), `WF` (waterfall helper)
Built with DAX measures for time comparisons and savings rate.

## Screenshots
![Year view](year.png)
![Monthly view](monthly.png)

## How to open
Download `BUDGET.pbix` and open it in Power BI Desktop (free).

## Tools
Power BI Desktop · DAX · Power Query
