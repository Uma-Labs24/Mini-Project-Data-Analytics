# Mini Project Data Analytics — Power BI Dashboard

An interactive Power BI dashboard built for **Module 6 Mini Project** submission to analyze sales, profit, order volume, and quantity trends across regions and product categories.

## Project Overview

- **Tool:** Microsoft Power BI Desktop
- **Data Model:** `SalesTable` (transactional metrics and `Region`) related to `ProductsTable` (`Product Category`)
- **Submission Scope:** Module 6 Mini Project (GitHub Repository Submission)

## Key KPIs

- **Total Sales**
- **Total Profit**
- **Total Orders**
- **Total Quantity**

## Interactive Controls & Visuals

- **Slicers:** `Region`, `Product Category` (cross-filters all KPI cards and charts)
- **Clustered Bar Chart:** Total Sales by Product Category
- **Line Chart:** Total Sales by Order Date (supports hierarchy drill-up to Month)
- **Donut Chart:** Total Sales by Region

## Repository Contents

- `*.pbix` — Saved Power BI report file
- `data/` (or source workbook/CSV) — Source dataset (`SalesTable` and `ProductsTable`)
- `README.md` — Project documentation

## How to Open & Verify

1. Clone or download this repository.
2. Ensure the source dataset path matches (or update the data source if moved).
3. Open the `.pbix` file in **Power BI Desktop**.
4. Test the `Region` and `Product Category` slicers to confirm real-time cross-filtering across all cards and charts.

## Author

- **Name:** A. Uma
- **Program:** B.Tech Computer Science, Narayana Engineering College, Gudur
