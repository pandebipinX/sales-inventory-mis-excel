# Sales & Inventory MIS Reporting in Excel

A weekly report, a monthly report and an executive dashboard, built in Excel (browser version) from 10,000 sales rows and 5,000 inventory records covering January 2023 to December 2025.

![Dashboard](screenshots/dashboard.png)

## Business problem

Sales and inventory data sits in separate sheets, so management has no routine view of weekly and monthly performance, growth, product and region mix, or stock risk. This project turns the raw files into repeatable MIS reports and one dashboard.

**Objectives**
- Weekly report: how did the selected week perform, and what sold
- Monthly report: how did the month compare with last month and last year
- Dashboard: overall sales, mix by category, region and channel, and inventory health
- Document every data-quality problem found and how it was handled

## Scope

The dataset comes from "The BI Man" practice project, whose requirements document describes a larger Power BI S&OP solution. This project covers the parts the data supports: **sales analytics, inventory tracking and executive reporting**.

Not covered, because the data is not in the file: budget, forecast, production, shipment and returns. There is also no cost column, so there is no gross profit or margin.

## Data

| Sheet | Rows | Content |
|---|---|---|
| FactSales | 10,000 | Sales transactions, Jan 2023 to Dec 2025 |
| FactInventory | 5,000 | Opening, received and closing stock |
| DimProduct | 50 | 4 categories, 4 brands |
| DimCustomer | 200 | 4 regions, 2 channels (Retail, Wholesale) |
| DimStore | 30 | Stores in 6 cities |
| DimDate | - | Calendar table |

Amounts have no stated currency.

## Approach

1. **Profile and clean.** Checked types, keys, nulls, duplicates and totals. Logged every issue (see [docs/data_issues_log.md](docs/data_issues_log.md)).
2. **Flatten the star schema.** Excel formulas and pivots need every field in one table, so Category, Brand, Region, Channel and City were brought into the fact tables with INDEX/MATCH.
3. **Add helper columns.** GrossSales, DiscountAmt, WeekStart (Monday), MonthStart, Year, MonthNum, Orders, Closing_Valid and LowStock.
4. **Build PivotTables.** Week-on-week and year-on-year growth use Show Values As > % Difference From.
5. **Build the reports.** KPI cards read the pivot totals with GETPIVOTDATA. Charts are PivotCharts.
6. **Reconcile.** Pivot totals were tied back to the source (total sales 62,604,329.89, 10,000 orders) and spot-checked by ID against the raw file.

## Reports

| Report | Contents |
|---|---|
| Weekly report | KPI cards (sales, orders, quantity, average order value, discount %), weekly trend with WoW %, daily sales for the selected week, top 5 products, sales by region |
| Monthly report | KPI cards, 36-month trend, sales by month and year, year-over-year growth table, category by region heat map, top 5 products |
| Dashboard | KPI cards, monthly trend, sales by category, region and channel, sales by year with YoY %, inventory health (average closing stock, low-stock records and share) |

![Weekly report](screenshots/weekly_report.png)
![Monthly report](screenshots/monthly_report.png)

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Growth has stalled | Sales grew +5.6% in 2024 (20.07M to 21.19M) but only +0.8% in 2025 (21.35M) |
| 2 | 2025 weakness sits in Household and Wholesale | Household -4.7% (7.83M to 7.46M), Wholesale -1.7%; Personal Care +8.9% and South +5.7% grew |
| 3 | Sales are well spread | Top 5 products are 17.0% of sales; top 10 of 200 customers are 7.0% |
| 4 | Discounting is flat and not tiered by channel | 9.9% of gross sales on average; Retail 9.87%, Wholesale 9.95% |
| 5 | Stock risk is material | 642 of 4,997 valid records (12.8%) are below 100 units; 345 (6.9%) are at zero |

Details and recommendations: [docs/insights.md](docs/insights.md).

## Assumptions and limitations

- Low stock is defined as closing stock below 100 units. This is an assumption, not a company rule.
- Opening stock plus received stock does not equal closing stock on 4,991 of 5,000 rows, so inventory is used as a stock snapshot, not a movement ledger.
- Missing ReceivedQty (6) and ClosingStock (3) values were left blank, not imputed.
- Store State and Zone look unreliable (for example Chennai appears under Telangana), so geography uses customer Region and store City.
- The first week (starting 26-Dec-2022) and last week (starting 29-Dec-2025) are partial weeks.
- No cost data: no profit or margin analysis.

## Skills demonstrated

Data cleaning and validation, INDEX/MATCH lookups, helper columns, PivotTables and PivotCharts, Show Values As (WoW, YoY), GETPIVOTDATA KPI cards, conditional formatting, report reconciliation, business insight writing.

## Repository structure

```
README.md
TBM_Sales_Inventory_Dashboard.xlsx   workbook with all sheets and pivots
docs/insights.md                     findings and recommendations
docs/data_issues_log.md              data-quality log
screenshots/                         report and dashboard images
```

Open the workbook and use Data > Refresh All to refresh every pivot.

## Author

Bipin Pandey - [LinkedIn](https://www.linkedin.com/in/bipin-pandey-860289287)
