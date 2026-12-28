# Excel Sales Analysis: Global Electronics Retailer

An interactive Excel dashboard that shows a store owner what sells, when, where and to whom, and what to do next. It covers 26,326 orders and $55.8M of revenue at a fictional retailer, from January 2016 to 20 February 2021.

**Built with:** Power Query, Power Pivot (data model and DAX), PivotTables, PivotCharts and slicers.

**Main finding:** revenue grew every year to $18.3M in 2019, then fell 49% to $9.3M in 2020.

![Overview page of the dashboard](images/dashboard-overview.png)

## The business questions

1. How did revenue and profit change each year, and which quarters and months drove the change?
2. In which months do customers place the most orders, and is the pattern the same every year?
3. Which product categories sell the most and the least by quantity?
4. Which customer countries and cities bring in the most revenue?
5. Which stores earn the most and the least per square meter?
6. Who are the buying customers by gender, age group and location?

The `Questions` sheet has a written answer for each one.

## Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Revenue halved in 2020 | $18.3M in 2019 to $9.3M in 2020. The fall began in Q2 and was largest in Q4 (-$4.6M against Q4 2019) |
| 2 | Nine of the 66 physical stores have no sales in the data | They opened between 2005 and 2012 and hold 14% of the physical floor area |
| 3 | The United States is the largest market | 54% of revenue and 48% of buying customers |
| 4 | December is the peak month for orders | Highest every year from 2016 to 2019. In 2020 the peak was February |
| 5 | Store revenue per square meter differs mainly by country | US (17 stores) $783 and Canada (3) $750, against Germany (5) $373, the Netherlands (4) $325 and Australia (4) $316, for the whole period |

Two more answers from the workbook: Computers sold the most units (44,151) and TV and Video the fewest (11,236). Customers are split almost evenly by gender and age group, so country is the useful way to plan marketing.

## Recommendations

1. **Check the nine stores with no sales first.** If they are closed, remove them from reports. If records are missing, fix the data. If they are open, find out why they record no sales.
2. **Put December offers and stock in the United States first.** The United States brings in 54% of revenue, and December was its busiest month every year from 2016 to 2019 (676 orders in 2019). December 2020 had only 188 US orders, so start with a small test and track it against both years.

The data does not show why revenue fell in 2020. Finding that cause comes before setting new targets.

![Store Performance page of the dashboard](images/dashboard-stores.png)

## How I built it

1. **Clean (Power Query):** loaded five CSV files (Sales, Customers, Products, Stores, Exchange_Rates) and compared the row counts with the source. Zip Code was read as a number and gave errors in 27.7% of rows, so I set it to text. City names in ALL CAPS were changed to title case.
2. **Model (Power Pivot):** a star schema with Sales in the middle, connected to Customers, Products, Stores and a Calendar table. Prices and costs are already in USD, so exchange rates were not needed.
3. **Measures (DAX):** revenue, profit, margin, orders, buying customers, revenue in the previous year, and revenue and profit per square meter.
4. **Analyse:** one sheet per question (`Q1` to `Q6`), each with a pivot table and a chart.
5. **Dashboard:** two pages with navigation buttons. Three slicers (year, customer country, category) update the Overview page and its text lines. The Year slicer leaves the monthly orders chart unchanged, because that chart compares years.
6. **Check:** Claude compared the headline numbers with the raw CSV files. I matched combined filters against those numbers, ran Refresh All, and made sure a filter with no sales shows a clear message instead of an error.

**Comparing stores fairly:** larger stores tend to lead on total revenue, so stores are ranked by revenue per square meter. The ranking uses 48 stores that opened before 2016 and were still selling in 2020 or later. It leaves out the nine stores with no sales and nine with a short selling period (four opened in 2018 or 2019, five stopped selling before 2020).

## Limits of the data

- No orders are recorded from 20 March to 22 April in any year. March and April look low mainly for this reason, so I do not treat them as months of low demand.
- Revenue and profit use list prices and unit costs. There are no discounts in the data, so actual figures may be lower.
- There is no data on marketing spend, offers or stock.
- 2021 covers only 1 January to 20 February.

![Insights sheet with findings, recommendations and limits](images/insights.png)

## Files

- `Prem Gupta - Excel Sales Analysis.xlsx`: open the `Dashboard` sheet first, then `Stores` and `Insights`. It needs desktop Excel for the slicers and the data model.
- The CSV files are not included. To use Data > Refresh All, download them from the link below and change the file path in each Power Query source step.

**Data:** [Global Electronics Retailer](https://mavenanalytics.io/data-playground/global-electronics-retailer) from the Maven Analytics Data Playground (public domain, fictional company).

## How I used Claude

I wrote the business questions, cleaned the data, built the data model, pivots, charts, slicers and navigation, and chose the findings and recommendations. Claude (Anthropic) worked as a mentor and reviewer: it gave hints and examples for some formulas, designed and set up the dashboard layout and theme, compared my numbers with the raw data, found the March to April gap during the review, and edited the English.

## Skills used

Data cleaning, data modeling, DAX, dashboard building, conditional formatting, INDEX and MATCH, IFERROR and TEXT.
