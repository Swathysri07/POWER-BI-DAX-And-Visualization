# E-Commerce Sales Analysis | Power BI Assignment 2

## 1. Project Overview

This project focuses on analyzing an E-Commerce Sales Dataset using Microsoft Power BI. It is a continuation of Assignment 1, where data transformation, data cleaning, and data modeling were performed.

In this assignment, the existing data model is used to perform DAX calculations and develop interactive visualizations. The analysis focuses on sales performance, profitability, sales targets, monthly trends, product-level performance, and geographical distribution.

The final outcome is an interactive Power BI dashboard that presents key business metrics and helps explore different aspects of e-commerce sales performance.

## 2. Project Objectives

- Create calculated columns using DAX.
- Develop DAX measures for important business metrics.
- Calculate sales performance and profitability indicators.
- Compare actual sales with assigned targets.
- Analyze monthly sales trends.
- Examine profit and quantity relationships across sub-categories.
- Explore geographical sales distribution.
- Build an interactive dashboard using appropriate visualizations.

## 3. Dataset Description

The project uses three related datasets.

### 3.1 List of Orders

Contains order-level and customer location information.

| Column | Description |
|---|---|
| Order ID | Unique identifier for an order |
| Order Date | Date on which the order was placed |
| Customer Name | Name of the customer |
| City | Customer's city |
| State | Customer's state |
| Category | Product category |
| Amount | Sales amount |
| Profit | Profit earned from the order |

### 3.2 Order Details

Contains product-level information associated with each order.

| Column | Description |
|---|---|
| Order ID | Identifier linking order details to an order |
| Category | Product category |
| Sub-Category | Product sub-category |
| Quantity | Number of units sold |
| Amount | Amount recorded for the order detail |
| Profit | Profit recorded for the order detail |

### 3.3 Sales Target

Contains monthly sales targets assigned to product categories.

| Column | Description |
|---|---|
| Category | Product category |
| Month of Order Date | Month for which the target is assigned |
| Target | Assigned sales target |

## 4. Data Modeling

The data model and relationships established in Assignment 1 were carried forward.

The following tables were used:

- List of Orders
- Order Details
- Sales Target

The existing relationships support the analysis across order information, product details, and sales targets.

## 5. DAX Calculations

DAX (Data Analysis Expressions) was used to create calculated columns and measures for generating additional business metrics.

### 5.1 Calculated Columns

The following calculated columns were created in the **Order Details** table.

#### 1. Category Type

**Purpose:** Combines the Category and Sub-Category columns into a single column for more detailed product classification.

**DAX Formula:**

```dax
Category Type =
'Order Details'[Category] & " - " &
'Order Details'[Sub-Category]
```

**Explanation:**
- Combines two text columns using the `&` operator.
- Separates the category and sub-category using a hyphen.
- Creates a combined field for product-level analysis.

#### 2. Revenue per Order

**Purpose:** Calculates revenue using the Amount and Quantity columns.

**DAX Formula:**

```dax
Revenue per Order =
'Order Details'[Amount] *
'Order Details'[Quantity]
```

**Explanation:**
- Multiplies the Amount by Quantity.
- Creates a calculated value for each row.
- Helps analyze revenue at the order-detail level.

#### 3. Sales Category

**Purpose:** Classifies sales records into Above Average and Below Average categories based on the Amount column.

**DAX Formula:**

```dax
Sales Category =
Sales Category =
IF(
    'Order Details'[Amount] >
    AVERAGE('Order Details'[Amount]),
    "Above Average",
    "Below Average"
)
```

**Explanation:**
- This formula uses the IF() function to compare each row's Amount with the average Amount in the Order Details table.
- If the Amount is greater than the average, it returns Above Average.
- Otherwise, it returns Below Average.

### 5.2 DAX Measures

The following measures were created to calculate important business metrics.

#### 1. Order Count

**Purpose:** Calculates the total number of unique orders in the Order Details table.

**DAX Formula:**

```dax
Order Count =
COUNTA('Order Details'[Order ID])
```

**Explanation:**
- The COUNTA() function counts all non-blank values in the Order ID column, including both text and numeric values.

#### 2. Average Profit in Delhi

**Purpose:** Calculates the average profit for orders placed in Delhi.

**DAX Formula:**

```dax
Average Profit in Delhi =
CALCULATE(
    AVERAGE('List of Orders'[Profit]),
    'List of Orders'[City] = "Delhi"
)
```

**Explanation:**
-The AVERAGE() function calculates the average Profit. 
-The CALCULATE() function modifies the filter context so that the calculation considers records associated with Delhi.

#### 3. Year-to-Date (YTD) Sales

**Purpose:** Calculates cumulative sales from the beginning of the year up to the current date in the report context.

**DAX Formula:**

```dax
Year-to-Date (YTD) Sales =
CALCULATE(
    SUM('Order Details'[Amount]),
    DATESYTD('List of Orders'[Order Date])
)
```

**Explanation:**
- SUM() calculates the total Amount.
- DATESYTD() returns the dates from the beginning of the year up to the current date in the filter context.
- CALCULATE() evaluates the total sales using that date range.

*Note: For reliable YTD calculations, the Order Date column should have a valid date data type. A dedicated continuous Date table is recommended for more robust time-intelligence reporting.*

## 6. Data Visualization

Nine visualizations were developed to analyze different aspects of the e-commerce business.

### 6.1 Sales Target Achievement by Category

**Visual Type:** Clustered Column Chart

**Objective:** Compare actual sales with assigned sales targets across product categories.

**Fields Used:**
- X-Axis: Category
- Y-Axis / Values: Actual Sales Amount and Sales Target

**Analysis:**
- Compares sales performance across categories.
- Shows the difference between actual sales and assigned targets.
- Helps identify categories performing above or below their targets.

### 6.2 Max Profit Margin by Sub-Category

**Visual Type:** Donut Chart

**Objective:** Analyze the maximum profit margin across product sub-categories.

**Fields Used:**
- Legend: Sub-Category
- Values: Maximum Profit Margin

**Analysis:**
- Displays profit margin distribution across sub-categories.
- Helps compare profitability at the product sub-category level.
- Provides a visual comparison of maximum profit margins.

### 6.3 Monthly Sales Trend

**Visual Type:** Line Chart

**Objective:** Examine how sales change over different months.

**Fields Used:**
- X-Axis: Order Date / Month
- Y-Axis: Total Sales Amount

**Analysis:**
- Displays monthly sales movement over time.
- Helps identify changes in sales performance.
- Supports trend analysis across the reporting period.

### 6.4 Comparison of Profit and Quantity by Sub-Category

**Visual Type:** Scatter Chart

**Objective:** Analyze the relationship between profit and quantity sold across different sub-categories.

**Fields Used:**
- X-Axis: Quantity
- Y-Axis: Profit
- Details: Sub-Category

**Analysis:**
- Compares profit and quantity across sub-categories.
- Helps identify differences in profitability and sales volume.
- Makes it easier to observe the relationship between the two measures.

### 6.5 Comparison of Total Sales Amount and Target

**Visual Types:** Card and Multi-row Card

**Objective:** Present overall sales and target figures in a simple, easy-to-read format.

**Fields Used:**
- Card 1: Total Sales Amount
- Card 2: Total Sales Target
- Multi-row Card: Minimum Target for each segment/category

**Analysis:**
- Displays total sales and target values.
- Provides a quick comparison of overall sales performance.
- Shows minimum target values across the relevant segments.

### 6.6 Sales Performance Matrix

**Visual Type:** Matrix

**Objective:** Compare actual sales with assigned targets across categories and months.

**Fields Used:**
- Rows: Category
- Columns: Month
- Values: Actual Sales Amount and Sales Target

**Analysis:**
- Provides a detailed category-wise and month-wise comparison.
- Helps identify differences between actual sales and targets.
- Supports more detailed performance analysis.

### 6.7 Geographic Sales Analysis

**Visual Type:** Map

**Objective:** Visualize sales distribution across different cities.

**Fields Used:**
- Location: City
- Size / Values: Total Sales Amount

**Analysis:**
- Displays sales distribution geographically.
- Helps compare sales performance across cities.
- Provides a location-based view of business performance.

### 6.8 Sales Distribution by Sub-Category

**Visual Type:** Treemap

**Objective:** Represent the contribution of different sub-categories to total sales.

**Fields Used:**
- Group: Category
- Details: Sub-Category
- Values: Total Sales Amount

**Analysis:**
- Displays the relative sales contribution of sub-categories.
- Helps compare sales distribution across products.
- Provides a compact view of category-level sales composition.

### 6.9 Order Count Analysis by State

**Visual Type:** Funnel Chart

**Objective:** Visualize the distribution of order counts across different states.

**Fields Used:**
- Category: State
- Values: Order Count

**Analysis:**
- Compares order counts across states.
- Helps understand geographical differences in order volume.
- Provides a state-wise view of order distribution.

## 7. Dashboard

The final Power BI dashboard combines the nine visualizations into a consolidated report.

The dashboard provides an overview of:

- Sales performance against targets.
- Profitability across sub-categories.
- Monthly sales trends.
- Profit and quantity comparisons.
- Overall sales and target metrics.
- Category-wise and month-wise performance.
- City-wise sales distribution.
- Sub-category sales contribution.
- State-wise order count.

![Power BI Assignment 2 Dashboard](dashboard.png)

## 8. Key Insights Explored

The dashboard supports the following areas of business analysis:

1. Comparison of actual sales and assigned targets across categories.
2. Evaluation of profit margins across product sub-categories.
3. Identification of monthly sales trends and variations.
4. Analysis of the relationship between profit and quantity sold.
5. Comparison of overall sales amount and sales targets.
6. Review of sales performance across categories and months.
7. Exploration of geographical sales distribution across cities.
8. Comparison of sales contribution across sub-categories.
9. Analysis of order distribution across states.

*Specific findings such as highest-performing categories, peak sales months, and leading cities should be added after checking the final dashboard results.*

## 9. Skills Demonstrated

- **Power BI:** Report development and dashboard design.
- **DAX:** Calculated columns, measures, and aggregations.
- **Data Modeling:** Working with related tables and relationships.
- **Time Intelligence:** Year-to-Date sales calculations.
- **Data Visualization:** Selecting suitable charts for different analytical requirements.
- **Business Analysis:** Comparing sales, targets, profitability, and order performance.
- **Analytical Thinking:** Interpreting data through visual reports.

## 10. Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)

## 11. Project Files

```text
Power-BI-Ecommerce-Sales-Analysis/
│
├── PowerBI_Assignment2.pbix
├── README.md
│
└── images/
    └── dashboard.png
```

| File | Description |
|---|---|
| PowerBI_DAX & VISUALIZATION.pbix | Power BI report containing dashboards,calculated columns, measures, and visualizations. |
| Documentation_Dax and Visualization | Project documentation. |
| images/dashboard.png | Screenshot of the completed dashboard. |
| Instruction file_Power BI 2| File containing Project details |
| RAW Dataset| Folder containing raw datasets|

## 12. Conclusion

This assignment provided practical experience in using DAX for business calculations and developing interactive visualizations in Power BI.

By combining calculated columns, measures, and multiple visualization techniques, the project demonstrates how raw sales information can be transformed into a structured analytical report.

The completed dashboard brings together different business perspectives, including sales performance, profitability, target achievement, time-based trends, and geographical analysis.

Overall, this project strengthened practical understanding of DAX, data visualization, and business intelligence reporting using Microsoft Power BI.
