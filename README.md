# Pizza Sales Dashboard

A two-page Power BI dashboard analyzing a year of pizza sales data (48,620 orders), backed by SQL queries used to validate and explore the underlying dataset.

![Pizza Sales Home Page](https://raw.githubusercontent.com/moyebisi/pizza-sales-dashboard/main/Pizza_dashboard_Home_page.png)

## Overview

Full-year (Jan–Dec 2015) sales analysis covering revenue, order volume, category/size performance, and daily/monthly trends for a pizza restaurant.

## Key Findings

- **$817.86K** total revenue across **21,350 orders** (49,574 pizzas sold, avg 2.32 pizzas per order)
- **Classic** category and **Large** size drive the most sales
- Orders peak **Thursday through Saturday**, with **Friday** the single busiest day
- **February, September, October, and December** are the slowest months
- **The Thai Chicken Pizza** and **The Classic Deluxe Pizza** are top performers by revenue and quantity
- **The Brie Carre Pizza** is the clear worst performer across revenue, quantity, and orders

![Best/Worst Sellers Page](https://raw.githubusercontent.com/moyebisi/pizza-sales-dashboard/main/Pizza_dashboard_Best_Worst_Sales_Page.png)

## Tools & Skills

- **SQL** — KPI queries, aggregation, ranking (TOP N), date-based grouping, percentage-of-total calculations
- **Power BI** — dashboard design, KPI cards, trend charts, category breakdowns
- **Excel** — source data structure and validation

## SQL Queries

See [`pizza_sales_queries.sql`](pizza_sales_queries.sql) for the full set of queries used, including:
- Core KPIs (total revenue, average order value, total pizzas sold, total orders, average pizzas per order)
- Daily and monthly order trends
- Sales percentage by category and size
- Top 5 / bottom 5 pizzas by revenue, quantity, and total orders

## Data

48,620-row order-level dataset covering pizza name, category, size, price, quantity, and order date/time across a full calendar year.

## Author

Michael Oyebisi — [Portfolio](https://moyebisi.github.io) | [LinkedIn](https://linkedin.com/in/michael-oyebisi)
