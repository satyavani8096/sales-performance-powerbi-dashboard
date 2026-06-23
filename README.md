# Sales Performance Dashboard — Power BI

## Overview
An interactive Power BI dashboard analysing sales data across regions, product categories, and time periods to support business decision-making.

## Features
- Revenue, MoM Growth, YTD Sales KPI cards
- Top-10 products by revenue (RANKX)
- Regional performance breakdown with drill-through
- Self-service slicers by category, region, and date

## DAX Measures Used
- Total Revenue = SUM(Sales[Revenue])
- MoM Growth % = DIVIDE([This Month Sales] - [Last Month Sales], [Last Month Sales])
- YTD Sales = TOTALYTD(SUM(Sales[Revenue]), Dates[Date])
- Top 10 Products = RANKX(ALL(Products[ProductName]), [Total Revenue])

## Data Model
Star schema with 4 tables:
- Sales (Fact)
- Products (Dimension)
- Customers (Dimension)
- Date (Dimension)

## Tools Used
Power BI Desktop · DAX · Excel/CSV · Data Modeling

## Dataset
Sample sales dataset sourced from Kaggle — [Superstore Sales Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

