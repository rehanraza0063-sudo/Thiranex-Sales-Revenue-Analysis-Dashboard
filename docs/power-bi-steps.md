## Building the same in Power BI Desktop
1. Home > Get data > Excel workbook > `data/sales_data.xlsx` > tick **Sales** > Load.
2. Modeling > New table:

       Calendar = ADDCOLUMNS(CALENDARAUTO(), "Year", YEAR([Date]), "Month", FORMAT([Date], "MMM"), "MonthNo", MONTH([Date]))

   Mark it as a date table. Sort Month by MonthNo. Relate Calendar[Date] to Sales[Order Date].
3. Create each measure (Modeling > New measure):

       Total Revenue = SUM(Sales[Revenue])
       Total Orders = DISTINCTCOUNT(Sales[Order ID])
       Units Sold = SUM(Sales[Quantity])
       Avg Order Value = DIVIDE([Total Revenue], [Total Orders])
       Profit Margin = DIVIDE(SUM(Sales[Profit]), [Total Revenue])
       Revenue PY = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Calendar'[Date]))
       YoY Growth = DIVIDE([Total Revenue] - [Revenue PY], [Revenue PY])
       Product Rank = RANKX(ALL(Sales[Product]), [Total Revenue])

4. Visuals:
   - Cards: Total Revenue, Total Orders, Units Sold, Avg Order Value, Profit Margin
   - Line chart: Calendar[Month] on X; Total Revenue and Revenue PY on Y
   - Bar chart: Product by Total Revenue, filter Top N = 5
   - Bar chart: Customer by Total Revenue, filter Top N = 5
   - Bar charts: Region and Category by Total Revenue
   - Slicers: Calendar[Year], Calendar[Month], Region, Category, Channel
5. Select Year 2026 in the slicer. Total Revenue should be 23,348,544 and YoY Growth about 20.5%
   (Power BI compares against the same dates in 2025).
6. Save as `.pbix`.
