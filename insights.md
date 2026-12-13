# Insights and recommendations

Based on 10,000 sales rows (total 62,604,329.89) and 4,997 valid inventory records, Jan 2023 to Dec 2025.

## 1. Growth has stalled

| Year | Sales | Growth |
|---|---|---|
| 2023 | 20.07M | - |
| 2024 | 21.19M | +5.6% |
| 2025 | 21.35M | +0.8% |

October 2025 sales were 1,622,205, down 6.4% on September and 7.5% on October 2024. Sales peaked at 2.13M in April 2025 and bottomed at 1.45M in February 2023.

**Recommendation:** treat flat growth as the main business issue. Track MoM and YoY monthly in the report and set a growth target by category.

## 2. The 2025 slowdown is concentrated in Household and Wholesale

| Segment | 2024 | 2025 | Change |
|---|---|---|---|
| Household | 7.83M | 7.46M | -4.7% |
| Wholesale | 11.96M | 11.76M | -1.7% |
| West | 5.81M | 5.63M | -3.1% |
| Personal Care | 4.16M | 4.53M | +8.9% |
| South | 4.40M | 4.65M | +5.7% |
| Retail | 9.23M | 9.59M | +3.9% |

Household is still the largest category (35.8% of all sales) and Wholesale is 55.3%, so a decline there outweighs growth elsewhere.

**Recommendation:** review Household pricing and promotions and the largest Wholesale accounts first. Put sales effort behind Personal Care and the South region, which are growing.

## 3. Sales are not dependent on a few products or customers

The top 5 products are 17.0% of sales and the top 10 of 200 customers are 7.0%.

**Recommendation:** concentration risk is low. Growth has to come from many accounts and products, so use the customer and product rankings to target the mid-tier accounts.

## 4. Discounts are flat and not tiered by channel

The discount rate is about 10% of gross sales every year (10.02%, 9.94%, 9.80%). Retail gets 9.87% and Wholesale 9.95%, although a Wholesale order is slightly larger (average 6,352 against 6,150).

**Recommendation:** test volume-linked discount tiers for Wholesale. Cost data is needed to judge profitability, and it is not in this dataset.

## 5. Stock risk is material and the inventory data needs fixing

- 642 of 4,997 valid records (12.8%) are below 100 units.
- 345 records (6.9%) show zero closing stock.
- Snacks has the highest low-stock share (13.8%) against about 12.5% for other categories. Delhi has the highest share by city (14.1%).
- Opening plus received stock does not equal closing stock on 4,991 of 5,000 rows.

**Recommendation:** set reorder points, starting with Snacks and Delhi, and fix the stock movement records before using inventory for planning.

## Next steps

- Add cost data to measure margin by category and channel.
- Add budget and forecast data to measure plan achievement and forecast accuracy.
- Rebuild the dashboard in Power BI with a date table and DAX time intelligence.
