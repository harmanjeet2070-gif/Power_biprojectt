# 📊 Sales Performance Dashboard - Power BI

An end-to-end beginner Power BI project that analyses three years of retail sales (2023-2025) to uncover which products, regions and customer segments drive revenue and profit, and where discounts are hurting margins.

> **Note:** The dataset in this repo is **synthetic** (randomly generated for learning purposes) and mimics the structure of the popular Superstore dataset.

---

## 🎯 Business Problem
A retail company wants to know:
1. How are sales and profit trending year over year?
2. Which categories, sub-categories and regions perform best / worst?
3. Does heavy discounting reduce profit?
4. Who are the top customers?

## 🛠️ Tools & Skills Used
- **Power BI Desktop**
- **Power Query**: data cleaning and type conversion
- **DAX**: measures, time intelligence, calculated columns, date table
- **Data modelling**: date table with one-to-many relationship
- **Data visualisation**: KPI cards, line/bar/donut charts, treemap, scatter, matrix, maps, slicers, bookmarks

## 📁 Repository Structure
```
Sales-Dashboard-PowerBI/
├── README.md
├── Sales_Dashboard.pbix        <- your Power BI report file (add after building)
├── data/
│   └── Sales_Data.csv          <- dataset (1,983 orders)
├── dax/
│   └── measures.dax            <- all DAX measures and columns
├── docs/
│   ├── power_query_steps.md    <- data cleaning steps
│   └── report_layout.md        <- page-by-page visual guide
└── screenshots/                <- dashboard images (add after building)
```

## 🗂️ Dataset Description (`data/Sales_Data.csv`)
| Column | Description |
|---|---|
| Order ID | Unique order identifier |
| Order Date / Ship Date | Order and shipping dates |
| Customer ID / Customer Name | Customer details |
| Segment | Consumer, Corporate, Home Office |
| Region / State | Geography (4 regions, 12 states) |
| Category / Sub-Category | Product hierarchy (3 categories, 12 sub-categories) |
| Product Name | Product |
| Sales | Revenue in USD (after discount) |
| Quantity | Units sold |
| Discount | Discount applied (0-50%) |
| Profit | Profit in USD (can be negative) |

## 🚀 How to Build / Reproduce
1. Clone this repo and open **Power BI Desktop**.
2. Load `data/Sales_Data.csv` and follow `docs/power_query_steps.md`.
3. Create the Date table and all measures from `dax/measures.dax`.
4. Build the 3 report pages using `docs/report_layout.md`.
5. Save as `Sales_Dashboard.pbix` in the repo root and add screenshots.

## 📄 Report Pages
1. **Executive Overview**: KPIs, monthly trend vs last year, sales by category, map, segment split
2. **Product & Profitability**: treemap, profit by sub-category, discount vs margin scatter, matrix
3. **Customers & Regions**: top 10 customers, regional performance, order trends

## 🔑 Key Measures (DAX)
```DAX
Total Sales = SUM ( Sales_Data[Sales] )
Profit Margin % = DIVIDE ( [Total Profit], [Total Sales], 0 )
Sales YoY % = DIVIDE ( [Total Sales] - [Sales Last Year], [Sales Last Year] )
Sales Last Year = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
```

## 💡 Insights to Highlight
After building the report, fill in your own findings, for example:
- Which category has the highest sales vs. the highest margin?
- Which sub-categories are loss-making, and at what discount level?
- Does Q4 show a seasonal sales spike?
- Which region has the lowest profit margin?

## 📸 Screenshots
Add images to `/screenshots` and link them here:
```
![Overview](screenshots/page1_overview.png)
![Profitability](screenshots/page2_profitability.png)
![Customers](screenshots/page3_customers.png)
```

## 👤 Author
**Your Name** · [LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
