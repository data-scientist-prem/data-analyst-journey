# Monthly Budget Tracker (Excel)

An Excel budget tracker for a fictional person, Rohan, built from his September to November 2026 expense records. It uses formulas, pivot tables and charts to answer five budgeting questions.

## Scenario

Rohan (23, Delhi) takes home ₹30,000 a month. He plans to spend ₹25,000 across 10 categories and wants to save at least ₹5,000 a month. He typed 125 expenses by hand over three months. The goal of this project was to clean that data and build a workbook that shows where his money goes.

## Questions answered

1. Did Rohan stay within his total budget each month, and by how much?
2. Which categories go over budget repeatedly?
3. What share of his spending does each category take?
4. How much did he save each month, and was the ₹5,000 goal met?
5. How is his spending changing from month to month?

## Key results

| Month | Spending | Savings | Goal met |
|---|---|---|---|
| September | ₹25,909 | ₹4,091 | No |
| October | ₹30,689 | −₹689 | No |
| November | ₹23,889 | ₹6,111 | Yes |

- Total spending was ₹80,487 against a total budget of ₹75,000.
- Eating Out was over budget in all three months (+₹920, +₹1,460, +₹390). It is the only category that did this.
- October was the weakest month: six categories went over budget (₹6,350 in total), mainly Shopping, Eating Out and Family & Gifts. Rohan spent ₹689 more than his income.
- After three months Rohan has saved ₹9,513 against a cumulative goal of ₹15,000, a gap of ₹5,487. This equals the amount by which his spending exceeded his budget.

**Recommendation:** track cumulative savings against the cumulative goal every month, not only monthly savings. When the gap grows, review Eating Out first.

## Charts

![Share of total spending by category](images/category-share.png)

![Monthly budget vs actual spending](images/budget-vs-actual.png)

## How I built it

1. **Understand:** read the brief and the five questions.
2. **Data quality:** found and fixed five data problems (listed below).
3. **Inputs:** a monthly budget table and the savings goal as a named cell.
4. **Calculate:** budget vs actual for every category and month, and a monthly summary, using SUMIFS.
5. **Summarise:** pivot tables for spending by category and month, with each category's percentage share.
6. **Visualise:** two charts with titles, readable labels, and red/green for overspent/under budget.
7. **Conclude:** three findings and one recommendation.
8. **Verify:** a test expense changed the totals and was then removed, a misspelled category was rejected, category totals matched the grand total (₹80,487), and results matched the reference numbers in the brief.

## What is in the workbook

| Sheet | Purpose |
|---|---|
| READ ME | Guide to the workbook and how to update it |
| Raw_Transactions | Original records, kept unchanged |
| Cleaned_Transactions | Cleaned records (Excel table), Category limited to valid categories |
| Monthly_Budget | Budget for each category and the savings goal |
| Budget_vs_Actual | Budget, actual spending and difference for every category and month |
| Monthly_Summary | Income, spending, savings and goal check for each month |
| Spending_Pivot | Pivot tables and two charts: spending share by category, and budget vs actual by month |
| Insights | Findings, recommendation and data problems fixed |

## Data cleaning

1. Fixed extra spaces and inconsistent capitalization in Category.
2. Corrected misspelled categories ("Grocries", "Entertainmnt").
3. Filled two blank Payment Mode cells with "Unknown".
4. Converted one Amount value stored as text into a number.
5. Removed two duplicate rows, leaving 123 transactions.

## Excel features used

Excel Tables and structured references, SUMIFS, VLOOKUP, EOMONTH, IF, a named range for the savings goal, data validation (drop-down list from the budget sheet), conditional formatting (red for overspent, green for goal met), PivotTables and PivotCharts.

## What I learned

1. Check the data before analysing it. I found five problems, and I used COUNTIFS to identify the duplicate rows before deleting them, so I knew exactly what was removed.
2. Excel allows only one "Show Values As" setting per value field, so showing rupees and percentages together needed two pivot tables.
3. A chart should explain itself: a title that says what it shows, readable labels, a clear colour meaning, and a short note inside the chart.
4. Cross-check the numbers. The same total (₹80,487) had to match across the cleaned data, the pivot tables and the monthly summary.

## How to update

Add new expenses to Cleaned_Transactions. For a new category, add it to Monthly_Budget and add its rows for each month in Budget_vs_Actual. Then use Data > Refresh All.

## Files

`Prem Gupta - Budget Tracker.xlsx`

The Codebasics Data Analyst roadmap only asks for a monthly budget tracker with dummy numbers. The scenario (Rohan), the project brief and the practice dataset are fictional and were created with Claude (Anthropic) for this project.

Claude also reviewed my work against the data and kept the project log. The analysis, decisions and formulas are my own.
