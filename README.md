# Coffee Sales & Customer Insights Dashboard (Excel)

> An interactive Excel dashboard that converts raw coffee-order data into sales, profitability, customer, loyalty, product, geographic, data-quality, and forecasting insights.

<img width="1242" height="717" alt="image" src="https://github.com/user-attachments/assets/5f82036d-a3c3-4061-9a93-0c51371e37c1" />
<img width="837" height="830" alt="image" src="https://github.com/user-attachments/assets/e547c620-dae6-4764-a58a-0a988f21201e" />
<img width="1055" height="787" alt="image" src="https://github.com/user-attachments/assets/1d7d52d5-8fe1-4704-ad70-77de44dd96be" />


## Project overview

This project demonstrates an end-to-end **Excel-only business analysis workflow**. Starting with raw order, product, and customer data, I built a refreshable dashboard for decision-makers to monitor commercial performance, identify product and market opportunities, understand customer behaviour, and assess data quality.

The dashboard is designed for an executive audience: it combines KPI cards, PivotCharts, slicers, timeline filtering, calculated metrics, and customer segmentation in one cohesive reporting solution.

## Business questions answered

- How are sales, profit, order volume, and average order value changing over time?
- Which coffee types, roast types, and pack sizes generate the strongest revenue and estimated profit?
- Which countries drive revenue, and is the business overly dependent on one market?
- Does loyalty-card membership correspond with stronger repeat purchases or higher order value?
- Which customers are champions, loyal, potentially loyal, at risk, or lapsed?
- Are there customer-data gaps that could limit retention and marketing activity?
- What is the short-term sales outlook based on historical monthly performance?

## Dataset

The source workbook contains three related datasets:

| Table | Purpose | Approx. coverage |
|---|---|---|
| `Orders` | Transaction-level sales records | 1,000 order lines / 957 unique orders |
| `Customers` | Customer profile and loyalty information | 913 purchasing customers (Distinct) |
| `Products` | Coffee product, price, cost/profit, size and roast information | 48 products |

**Time period:** January 2019 to August 2022. The final month is treated as incomplete in trend and forecast analysis.

> **Privacy note:** Before publishing, customer names, email addresses, phone numbers, street addresses, and postcodes must be removed or anonymised. Only aggregated or anonymised customer-level outputs are included in the public version.

## Tools and skills demonstrated

- Microsoft Excel
- Excel Tables and structured references
- `XLOOKUP`, `SUMIFS`, `COUNTIFS`, `MAXIFS`, `MINIFS`, `IFS`, `EOMONTH`, and `FORECAST.ETS`
- PivotTables, PivotCharts, slicers, timelines, and `GETPIVOTDATA`
- KPI design and dashboard layout
- RFM customer segmentation
- Data-quality checks and privacy-aware reporting
- Business storytelling and recommendation development

## Data preparation and calculated fields

The raw data was structured as three Excel Tables: `Orders`, `Customers`, and `Products`.

Key calculated fields added to the **Orders** table:

- **Month Start** and **Year** for proper time-series analysis
- **Order Profit** = `Quantity × Product Profit`, retrieved using `XLOOKUP`
- **Profit Margin %** = `Order Profit / Sales`
- **Order Flag** to count unique order IDs correctly when one order contains multiple product lines
- **Product Match Status** to identify unmatched product IDs
- **Price per 100g** for pricing and pack-size analysis
- **Full Month Flag** to exclude incomplete months from performance trends and forecasting

The **Customers** table was enriched with:

- First and last order date
- Order frequency
- Total customer revenue (monetary value)
- Recency in days
- R, F, and M scores
- Actionable RFM segments: **Champions, Loyal Customers, Potential Loyalists, At Risk, New/Recent One-Time, and One-Time/Lapsed**

## Dashboard features

### Executive overview

- Total Sales
- Estimated Total Profit
- Total Unique Orders
- Average Order Value
- Profit Margin

### Sales and profitability

- Monthly Sales and Profit combo chart
- Sales and Profit by Coffee Type
- Sales and Profit by Pack Size
- Product pricing and contribution analysis

### Market and customer insights

- Revenue and orders by country
- Loyalty-card comparison: customer count, revenue, average order value, repeat rate
- RFM customer segment distribution and revenue contribution

### Operational insights

- Missing customer email and phone information
- Incomplete customer profiles
- Missing product mappings
- Duplicate customer-ID checks

### Forecasting

A three-month sales forecast is produced using Excel's `FORECAST.ETS` function with monthly seasonality. Forecasts use only complete historical months to avoid partial-month bias.

## Interactive dashboard design

The dashboard uses PivotTables connected through slicers and a date timeline. Filters include:

- Country
- Coffee Type
- Roast Type
- Pack Size
- Loyalty Card
- Order Date timeline

Order-based visuals are connected to the shared filters, enabling consistent drill-down across KPIs and charts. RFM segmentation remains intentionally independent because it is calculated from each customer's full purchase history.

The dashboard uses a consistent coffee-inspired visual theme:

- Espresso brown for headers
- Muted green for revenue and active filters
- Terracotta for profit
- Warm cream and light stone for neutral and unavailable slicer states

## Key insights from this dataset

- Total sales are approximately **€45.1K** across **957 unique orders**.
- Estimated profit is approximately **€4.5K**, assuming the product-level `Profit` field represents profit per unit.
- The United States accounts for roughly **79% of revenue**, indicating significant market-concentration risk.
- The 2.5-size pack is the largest sales contributor, generating about **52.7% of revenue**.
- Loyalty-card customers do not show a higher average order value or repeat rate in this dataset, suggesting that the programme should be reviewed rather than assumed to be effective.
- Customer-contact gaps limit the potential for targeted retention and personalised marketing campaigns.

## Business recommendations

1. Reduce reliance on the largest market by testing targeted growth campaigns in lower-share countries.
2. Promote high-sales, high-margin coffee and pack-size combinations; review low-margin products before discounting them further.
3. Redesign loyalty incentives around repeat purchase behaviour, such as post-purchase offers or second-order rewards.
4. Prioritise collecting missing customer contact details to improve CRM, retention, and campaign reach.
5. Use the forecast as a planning input for inventory and monthly sales targets, while monitoring actuals against forecasted ranges.


## Future enhancements

- Add a product-level margin matrix to identify items for promotion, bundling, or review.
- Add year-over-year and month-over-month KPI comparisons.
- Automate refresh through Power Query when new files are added.
- Add scenario planning for pricing, discounts, and inventory.

---

**Author:** Harsh Gandhi
**Project type:** Excel Business Analytics Dashboard  
**Focus areas:** Sales analysis · Profitability · Customer segmentation · Loyalty analysis · Forecasting · Data quality
