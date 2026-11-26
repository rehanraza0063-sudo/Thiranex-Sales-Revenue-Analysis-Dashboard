# Sales & Revenue Analysis Dashboard

Thiranex internship task: an interactive dashboard to analyze sales and revenue data.

![Dashboard](images/dashboard.png)

## Features
- Import data from CSV, Excel (first sheet) or a SQLite database file
- KPIs: total revenue, orders, units sold, average order value, profit margin, with previous-year comparison
- Monthly revenue trend, top 5 products and customers, revenue by region and category
- Slicers for month range, region, category, channel, product and customer; click a bar to filter
- Business insights and a monthly summary table that follow the filters

## Run
Download the repository and open `index.html` in Chrome or Edge. No installation is needed.
Excel and SQLite import need an internet connection to load their reader libraries.

Imported files need an `Order Date` (or `Date`) column, and either `Revenue` / `Sales` or both `Quantity` and `Unit Price`.

## Data
The data in `data/` is **synthetic**, generated for practice (2,272 orders, January 2025 to October 2026).

## Sample findings (January to October 2026)
- Revenue of ₹2.33 crore, up 20.5% on the same months of 2025
- Laptops contribute 36.9% of revenue
- West is the strongest region and East the weakest

## Tech
HTML, CSS, JavaScript, SVG charts, SheetJS (Excel), sql.js (SQLite)

## Power BI version
Steps and DAX measures to rebuild this in Power BI Desktop: [docs/power-bi-steps.md](docs/power-bi-steps.md)
