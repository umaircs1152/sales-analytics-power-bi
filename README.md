# ESG Analytics — Power BI Sales Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge)
![Pages](https://img.shields.io/badge/Pages-4-blue?style=for-the-badge)

A four-page Power BI sales analytics dashboard for **ESG Analytics** — overall performance at a glance, target vs actual, customer behaviour, and product profitability, all in one report.

> Note: "ESG Analytics" is the branding used inside this dashboard. The report itself is a sales analytics dashboard — it does not contain Environmental, Social or Governance (ESG) sustainability metrics.

## 📊 Dashboard Preview

The screenshots below show the live dashboard. Open `ESG_Analytics.pbix` in Power BI Desktop to see the live values and interact with the filters.

### Page 1 — Sales Overview

![Sales Overview](sales-overview.png)

### Page 2 — Sales Performance

![Sales Performance](sales-performance.png)

### Page 3 — Customer Insights

![Customer Insights](customer-insights.png)

### Page 4 — Product Insights

![Product Insights](product-insights.jpg)

## 📌 Overview

- **Pages:** 4 (1920 × 1080, Fit to Page)
  1. Sales Overview
  2. Sales Performance
  3. Customer Insights
  4. Product Insights
- **Navigation:** page navigator on every page
- **Filters:** Month, Year, and Region slicers (plus page-specific slicers)

This dashboard is built for a sales manager / analyst who wants a quick answer to: *How are we selling, are we hitting target, who are our customers, and which products make money?*

## 📈 Page 1 — Sales Overview

Overall business performance at a glance.

**KPIs:**
- Total Sales
- Total Orders
- Unique Customers
- Avg. Order Value
- MoM Sales %, MoM Orders %, MoM Customers %, MoM AOV %
- Channel share: Online %, Retail %, Wholesale %

**Visuals:**
- Sales Trend — area chart
- Sales by Region — donut chart
- Sales by Category — bar chart
- Sales by Channel — Online / Retail / Wholesale

**Filters:** Month, Year, Region

## 📈 Page 2 — Sales Performance

Target vs actual, and growth.

**KPIs:**
- Total Sales
- Sales Target
- Target Achievement %
- YoY Growth %
- MoM Sales %

**Visuals:**
- Monthly sales vs target — clustered column chart
- Target achievement — gauge
- Performance by dimension — bar chart and pivot table

## 📈 Page 3 — Customer Insights

Who the customers are, and how valuable they are.

**KPIs:**
- Unique Customers
- Orders per Customer
- Customer Lifetime Value (CLV)
- Repeat Customer Rate
- MoM Customers %, MoM Orders per Customer %, MoM CLV %, MoM Repeat Rate (pp)

**Visuals:**
- Customer distribution / behaviour — column, donut, and bar charts

## 📈 Page 4 — Product Insights

Which products sell, and which make profit.

**KPIs:**
- Total Sales
- Total Products
- Total Profit
- Gross Margin %
- MoM Sales %, MoM Profit %, MoM Margin (pp)

**Visuals:**
- Sales & profit trend — line + clustered column combo chart
- Product breakdown — bar chart, donut chart, and pivot table

## 🗂️ Data Model

- **Tables:** `Sales_Orders`, `Sales_Targets`, `Calendar`
- **Measures tables:** `Measure`, `MoM measure` — DAX measures including:
  - `Total Sales`, `Total Orders`, `Avg. Order Value`, `Unique Customers`
  - `Sales Target`, `Target Achievement %`, `YoY Growth %`
  - `Orders per Customer`, `Customer Lifetime Value`, `Repeat Customer Rate`
  - `Total Products`, `Total Profit`, `Gross Margin %`
  - Month-over-month measures for Sales, Orders, Customers, AOV, CLV, Repeat Rate, Profit and Margin
- **Channels:** Online, Retail, Wholesale

> Exact table and column names are inside the .pbix data model. Open it in Power BI Desktop > Model view to see the full model.

## 🛠️ Tools Used

- Power BI Desktop
- DAX (measures, including MoM and YoY)
- Power Query (data preparation, as built into the .pbix)

## 📁 Files

```
ESG-Analytics-Power-BI-Dashboard/
├── ESG_Analytics.pbix               # Power BI report — open in Power BI Desktop
├── README.md                        # This documentation
└── screenshots/
    ├── sales-overview.png         # Page 1 — Sales Overview
    ├── sales-performance.png      # Page 2 — Sales Performance
    ├── customer-insights.png       # Page 3 — Customer Insights
    └── product-insights.jpeg        # Page 4 — Product Insights
```

## 🚀 How to Use

1. Download / clone this repository.
2. Open `ESG_Analytics.pbix` in **Power BI Desktop**.
3. Start on Sales Overview, then use the page navigator to move to Sales Performance, Customer Insights, and Product Insights.
4. Use the Month, Year, and Region slicers to filter the report.
5. Hover over any chart for exact values.
6. To refresh with new data, refresh the `Sales_Orders` and `Sales_Targets` sources in Power Query and refresh the report.

## 💡 Possible Next Steps

- Add a one-page executive summary with the headline KPIs from all four pages

## 👤 Author

**Umair Younus** — Computer Science Graduate | Data Analyst

- GitHub: [@Umair1152](https://github.com/Umair1152)
- Skills: Python, SQL, Excel, Pandas, NumPy, Matplotlib, Power BI
