# E-Commerce Sales Analysis | Power BI

## Project Overview

This project focuses on analyzing an E-Commerce Sales Dataset using Microsoft Power BI. Building on the data transformation and data modeling completed in Assignment 1, this project explores DAX calculations, business metrics, and interactive data visualizations.

The objective is to transform sales data into meaningful information through analytical calculations and an interactive dashboard.

## Project Objectives

- Create calculated columns and measures using DAX.
- Analyze sales performance against assigned targets.
- Evaluate profitability across product categories and sub-categories.
- Identify monthly sales trends.
- Explore geographical sales distribution.
- Develop an interactive dashboard for business analysis.

## Dataset Description

The project uses three related tables:

### 1. List of Orders
Contains order-level information, including Order ID, Order Date, Customer Name, City, State, Category, Amount, and Profit.

### 2. Order Details
Contains product-level information, including Order ID, Category, Sub-Category, Quantity, Amount, and Profit.

### 3. Sales Target
Contains sales target information based on Category and Month of Order Date.

## Data Modeling

The existing data model and relationships developed in Assignment 1 were carried forward to support the DAX calculations and visualizations in this assignment.

## DAX Calculations

### Calculated Columns

Created the following calculated columns in the Order Details table:

| Column | Description |
|---|---|
| Category Type | Combines Category and Sub-Category. |
| Revenue per Order | Calculates revenue using Amount × Quantity. |
| Sales Category | Classifies records as Above Average or Below Average based on Amount. |

### Measures

| Measure | Description |
|---|---|
| Order Count | Calculates the total number of orders. |
| Average Profit in Delhi | Calculates the average profit for orders placed in Delhi. |
| YTD Sales | Calculates sales accumulated from the beginning of the year. |

## Data Visualization

The report includes nine visualizations:

| Analysis | Visualization |
|---|---|
| Sales Target Achievement by Category | Clustered Column Chart |
| Max Profit Margin by Sub-Category | Donut Chart |
| Monthly Sales Trend | Line Chart |
| Profit and Quantity by Sub-Category | Scatter Chart |
| Total Sales Amount and Target | Card and Multi-row Card |
| Sales Performance Matrix | Matrix |
| Geographic Sales Analysis | Map |
| Sales Distribution by Sub-Category | Treemap |
| Order Count Analysis by State | Funnel Chart |

## Dashboard

The Power BI dashboard brings together the key metrics and visualizations to provide an overview of sales performance, profitability, targets, and geographical distribution.

![Power BI Dashboard](images/dashboard.png)

## Key Areas of Analysis

- Sales performance compared with assigned targets.
- Profit margin analysis across sub-categories.
- Monthly sales trends and patterns.
- Relationship between profit and quantity sold.
- Sales performance across categories and months.
- Geographical sales distribution by city.
- Order count distribution across states.

## Skills Demonstrated

- Microsoft Power BI
- DAX Calculated Columns
- DAX Measures
- Data Modeling
- Time Intelligence
- Data Visualization
- Business Analysis
- Dashboard Development

## Conclusion

This project provided practical experience in applying DAX calculations and developing interactive visualizations using Power BI. It demonstrates the use of data modeling, analytical measures, and dashboard design to explore business performance and generate meaningful insights from sales data.

## Tools Used

**Microsoft Power BI | Power Query | DAX**
