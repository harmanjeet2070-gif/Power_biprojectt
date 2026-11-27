# Report Layout Guide

Canvas: 16:9 (1280 x 720). Theme: View > Themes (e.g. "Executive"). Palette: navy #1F3A5F, teal #2A9D8F, orange #F4A261, red #E76F51 for losses.

## Page 1 - Executive Overview
| Position | Visual | Fields |
|---|---|---|
| Top row | 5 KPI Cards | Total Sales, Total Profit, Profit Margin %, Total Orders, Average Order Value |
| Top row (under cards) | Subtitle text | Sales YoY % (card) |
| Top-left slicers | Slicers | Year, Region, Segment |
| Middle-left | Line chart | X: Date[Year-Month], Y: Total Sales, Sales Last Year |
| Middle-right | Clustered bar | Axis: Category, Values: Total Sales, Total Profit |
| Bottom-left | Filled map / map | Location: State, Size: Total Sales |
| Bottom-right | Donut chart | Legend: Segment, Values: Total Sales |

## Page 2 - Product & Profitability
| Visual | Fields |
|---|---|
| Treemap | Group: Sub-Category, Values: Total Sales |
| Bar chart (sorted) | Axis: Sub-Category, Values: Total Profit (conditional format: red if negative) |
| Scatter chart | X: Average Discount %, Y: Profit Margin %, Details: Sub-Category, Size: Total Sales |
| Column chart | Axis: Discount Band, Values: Total Profit |
| Matrix | Rows: Category > Sub-Category, Values: Total Sales, Total Profit, Profit Margin % |
| Slicers | Year, Category |

## Page 3 - Customers & Regions
| Visual | Fields |
|---|---|
| Table (Top 10 customers) | Customer Name, Total Sales, Total Profit - Top N filter on Total Sales |
| Column chart | Axis: Region, Values: Total Sales, Profit Margin % |
| Card | Total Customers, Loss-Making Orders % |
| Line chart | Axis: Date[Month], Legend: Year, Values: Total Orders |

## Finishing Touches
- Add navigation buttons (Insert > Buttons > Navigator > Page navigator).
- Add Bookmarks + "Reset filters" button.
- Add tooltips and a title on every visual.
- Align everything using Format > Align / Distribute.
- File > Save as `Sales_Dashboard.pbix`, then take screenshots into `/screenshots`.
