# Retail Sales Performance Dashboard (Power BI)

An interactive executive dashboard built in **Power BI Desktop** to track Q1 2026 revenue, profitability, and regional/category performance.

![Dashboard Preview](PowerBI_Dashboard_Preview.png)

## Project Files
- `Retail_Sales_Dashboard.pbix` — Complete Power BI report including Power Query data transformations, DAX measures, and interactive visuals.
- `PowerBI_Dashboard_Preview.png` — Snapshot of the final executive dashboard layout.

## Key Metrics & DAX Measures
- **Total Sales:** `SUM(Table1[Sales])` — **334K**
- **Total Profit:** `SUM(Table1[Profit])` — **54K**
- **Profit Margin %:** `DIVIDE([Total Profit], [Total Sales], 0)` — **16.07%**

## Key Business Insights
- **Top Category:** **Technology** (238K) drives the majority of total revenue, significantly outperforming Furniture (89K) and Office Supplies (7K).
- **Regional Performance:** **West** (108K) and **North** (99K) lead total sales and profit, while **South** (64K) and **East** (63K) show growth potential.
- **Monthly Trend:** Sales moved from **137K (Jan)** to **91K (Feb)** and rebounded to **107K (Mar)**.

## Tools & Concepts Used
- **Tool:** Microsoft Power BI Desktop
- **Concepts:** Power Query Editor (ETL & Data Types), DAX Measures (`SUM`, `DIVIDE`), KPI Cards, Tile Slicers, and Executive Dashboard Design.
