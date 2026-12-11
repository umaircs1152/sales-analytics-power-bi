# Sales Analytics Power BI Dashboard

A 4-page Power BI sales analytics dashboard: Sales Overview, Sales Performance, Customer Insights, and Product Insights — built on a custom 2023–2024 sales dataset (198,250 order lines) with a monthly target file.

## Headline results (Year = 2024)

- **Total Sales $12,600,000** (2023: $10,975,000) — **YoY +14.8%**
- **Total Orders 104,450** — YoY +11.3%; **Unique Customers 68,901** — YoY +10.2%
- **Avg. Order Value $120.63** — YoY +3.1%
- **Total Profit $4,064,958, Gross Margin 32.3%** — profit YoY +15.4%, margin +0.2 pp
- **Sales Target $11,000,000 — achieved 114.5%**, beating target every month of 2024
- **Customers:** Orders per Customer 1.52, Customer Lifetime Value $183, Repeat Customer Rate 40.1%
- **Products:** 3,842 products; Top product Laptop $1,869,862; Top customer Acme Corp $254,497
- **Categories:** Technology 41.4%, Furniture 33.5%, Office Supplies 19.0%, Other 6.0%
- **Channels:** Online 56.6%, Retail 27.3%, Wholesale 16.1%
- **Regions:** North 34.5%, West 25.7%, East 23.8%, South 16.1%

All figures above were verified from the dataset files. YoY is correctly blank for 2023 — the dataset only covers 2023–2024, so there is no 2022 to compare with. The monthly repeat rate is only about 5.8% in Dec 2024 versus 40.1% annual, which is correct: few customers order twice in one month.

## Pages

### 1. Sales Overview — Overall business performance at a glance

![Sales Overview](sales-overview.png)

### 2. Sales Performance — Deep dive into sales trends and growth

![Sales Performance](sales-performance.png)

### 3. Customer Insights — Understand your customers and their buying behavior

![Customer Insights](customer-insights.png)

### 4. Product Insights — Analyze product performance, categories, and profitability

![Product Insights](product-insights.jpg)

> **Screenshots:** the four screenshots currently in this repo were taken with the slicers in the wrong state — they show about 18 months of data ($17M sales, 140K orders, 76K customers, $21M target) instead of Year = 2024. Re-export them with **Year = 2024 only** (Month = All) before treating them as the portfolio images. The $21M target is the combined 2023 + 2024 target ($20,570,000), which is what the target measure shows when the Year slicer does not filter it.

## What's in this repo

- `ESG_Analytics.pbix` — the Power BI report file as supplied (contains the 4 Sales pages; the filename is from the original file and does not match its contents)
- `sales-overview.png`
- `sales-performance.png`
- `customer-insights.png`
- `product-insights.jpg`
- `README.md` — this documentation

## How to use

1. Download `ESG_Analytics.pbix`
2. Open it in Power BI Desktop
3. Use the Month, Year (2023 / 2024), Region, Segment, and Category slicers to explore — set Year to 2024 for the headline figures above

## Tools

Power BI, DAX
