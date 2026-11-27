# Power Query Steps (Data Cleaning)

1. **Home > Get Data > Text/CSV** → select `data/Sales_Data.csv` → **Transform Data**.
2. Rename the query to `Sales_Data`.
3. Set data types:
   | Column | Type |
   |---|---|
   | Order Date, Ship Date | Date |
   | Sales, Profit | Fixed decimal number |
   | Discount | Percentage |
   | Quantity | Whole number |
   | All others | Text |
4. **Remove duplicates** on `Order ID`.
5. **Remove blank rows** (Home > Remove Rows > Remove Blank Rows).
6. **Add Column > Custom Column** `Shipping Days` = `Duration.Days([Ship Date] - [Order Date])`.
7. **Close & Apply**.
8. In Model view, create a relationship: `Date[Date]` (1) → `Sales_Data[Order Date]` (*).
