# Personal Budget Dashboard (Power BI)

Income, expense, bills and savings tracker built in Power BI Desktop.

![Year Dashboard](https://github.com/Shrayashree-Mitra/Budget-dashboard-PowerBi/blob/main/year_dashboard.png?raw=true)

## About the Data

Source: an Excel input template (Budget_Input_Template_2Sheets.xlsx) with sample data for Jan–Dec 2026.

| Sheet | Rows | Columns | What it holds |
|---|---|---|---|
| Income | 49 | Date, Category, Amount | Money in: Opening Balance, Job, Side Hustle, Bonus, Other Income |
| Expenditure | 131 | Date, Type, Category, Amount, Due Day, Status | Money out, split by Type: Bill, Expense, Savings |

- Opening balance of ₹8,000 is entered once, in January.
- Due Day and Status (Paid / Unpaid) apply to bills only.
- Amounts are always positive. Type decides whether it's a bill, expense or savings.
- A Calendar date table and a WF helper table (for the waterfall chart) are built inside Power BI.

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

## Year at a Glance (2026)

| Metric | Value |
|---|---|
| Total Income | ₹1,00,750 |
| Total Bills | ₹24,325 |
| Total Expenses | ₹9,485 |
| Total Savings | ₹7,400 |
| Net Flow | ₹59,540 |
| Closing Balance | ₹67,540 (+744% vs ₹8,000 opening) |
| Savings Rate | 7% |
| Avg Monthly Spend (Bills + Expenses) | ₹2,818 |

## Key Insights

1. **Only 7% of income is actively saved, but 59% is left over.** ₹59,540 of net flow sits idle in the balance while just ₹7,400 went to the Emergency Fund. Moving even half of the monthly surplus into savings or investments would push the savings rate past 30%.
2. **Rent is the single biggest cost.** At ₹20,400 for the year, rent makes up 84% of all bills and 60% of total spending (bills + expenses). Every other category is small next to it.
3. **Income depends heavily on the bonus.** Job salary is fixed (₹5,000/month, 59.6%), but the bonus adds 26.7% and swings from ₹1,850 to ₹4,850. Side hustle adds a steady 11.9%.
4. **December is the outlier month.** It has the highest income (₹11,000), the highest spend (₹3,450, about 22% above the monthly average) and the highest savings (₹1,000). Day-to-day expenses in December (₹1,400) are nearly double the yearly average of ₹790, led by Grocery and Shopping.
5. **Shopping and Grocery lead discretionary spending.** Shopping (₹2,600) and Grocery (₹2,300) make up 52% of expenses, followed by Education (₹1,500).
6. **Electricity is the only bill that moves.** Every other bill is fixed, but Electric ranges from ₹135 to ₹240, peaking in April and October.
7. **Unpaid bills cluster at the start and end of the year.** Electric and Health Insurance were left unpaid in both January and December. All other months are fully paid.
8. **Spending is stable through the year.** Monthly spend stays between ₹2,555 and ₹3,070 for 11 of 12 months, so the budget is predictable outside December.

## Data Model

Tables: Income, Expenditure, Calendar (date table), WF (waterfall helper)

Built with DAX measures for time comparisons and savings rate.


## Tools

Power BI Desktop · DAX · Power Query · Excel
