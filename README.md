# Bike-Sales-Financial-Overview---Excel-

An interactive Excel dashboard analyzing bike sales performance across multiple countries, product categories, and time periods (2011–2016).

---

## Project Overview

This project transforms raw bike sales transaction data into a fully interactive financial dashboard built entirely in Microsoft Excel. The dashboard enables dynamic filtering by country and quarter, providing instant insights into profitability, revenue trends, and operating margins.

---

## eatures

- **Interactive Slicers** — Filter all visuals simultaneously by Country and Quarter
- **KPI Cards** — At-a-glance view of Total Revenue, Total Profits, Average Order Value, and Profit Margin
- **Product Category Table** — 2015 vs 2016 profit comparison with variance and trend arrows
- **Country Performance Table** — Profit breakdown by country with year-over-year variance
- **Combo Chart** — Quarterly profit (bar) overlaid with operating margin % (line) across 2011–2016

---

## File Structure

```
bike_sales_overview.xlsx
│
├── Raw Data              # Original transaction-level sales data
├── Cleaned Data          # Processed and standardized dataset
├── Pivot Table           # PivotTables powering all dashboard visuals
└── Bike_Sales_Dashboard  # Final interactive dashboard
```

---

## Dashboard Components

### KPI Summary
| Metric | Value |
|--------|-------|
| Total Revenue | $85,271,008 |
| Total Profits | $32,221,100 |
| Profit Margin | 38% |
| Average Order Value | $754 |

### Product Category Performance (2015 vs 2016)
| Category | 2015 | 2016 | Variance |
|----------|------|------|----------|
| Accessories | $1,927,540 | $2,434,093 | +$506,553 |
| Bikes | $4,938,927 | $3,865,145 | -$1,073,782 |
| Clothing | $662,096 | $736,710 | +$74,614 |
| **Grand Total** | **$7,528,563** | **$7,035,948** | **-$492,615** |

### Country Performance (2015 vs 2016)
| Country | 2015 | 2016 | Variance |
|---------|------|------|----------|
| United States | $2,514,611 | $2,402,220 | -$112,391 |
| United Kingdom | $1,017,427 | $1,112,162 | +$94,735 |
| Germany | $716,502 | $861,358 | +$144,856 |
| France | $649,297 | $637,205 | -$12,092 |
| Canada | $828,380 | $811,169 | -$17,211 |
| Australia | $1,802,346 | $1,211,834 | -$590,512 |

### Countries Covered
- United States
- United Kingdom
- Germany
- France
- Canada
- Australia

---

## Built With

- **Microsoft Excel** (Mac)
- PivotTables & PivotCharts
- Slicers for interactive filtering
- Combo Chart (Clustered Column + Line)
- Conditional formatting for variance indicators

---

## How to Use

1. **Download** `bike_sales_overview.xlsx`
2. **Open** in Microsoft Excel (2016 or later recommended)
3. Navigate to the **Bike_Sales_Dashboard** tab
4. Use the **Country slicer** to filter by one or more countries
5. Use the **Quarter slicer** to filter by Qtr1, Qtr2, Qtr3, or Qtr4
6. All KPI cards, tables, and the chart update automatically

> **Note:** Slicers work best in Excel for Mac or Windows. Some features may not be available in Excel Online or Google Sheets.

---

## Data Dictionary

| Column | Description |
|--------|-------------|
| Year | Transaction year (2011–2016) |
| Month | Transaction month |
| Quarter | Derived quarter (Qtr1–Qtr4) |
| Country | Customer country |
| Product_Category | Accessories, Bikes, or Clothing |
| Revenue | Total sales revenue |
| Cost | Total cost of goods sold |
| Profit | Revenue minus Cost |
| Margin | Profit divided by Revenue |

---

## Key Insights

- **2016 Q2** was the highest profit quarter at **$3.77M** with a **39% margin**
- **2014 Q2** was close behind at **$3.1M** with a **41% margin**
- **Bike sales declined** from 2015 to 2016 by over **$1M** — the largest category drop
- **Australia** saw the steepest country decline between 2015 and 2016 (**-$590,512**)
- **Germany** and **United Kingdom** were the only countries to grow profit in 2016
- **Q3 anomalies** in 2014 and 2016 show unusually high margins (**51%**) on very low volume — worth investigating
- Margins were flat at **32%** throughout 2011–2012, then jumped to **41%+** from 2013 onwards

---

## Mandy Langlois

Built as a data analytics portfolio project demonstrating Excel dashboard design, PivotTable modeling, and financial data visualization.



