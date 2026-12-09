# Grocery Sales Dashboard

**Student:** Geetika | **Tool Used:** Microsoft Excel / Pivot Table

## 1. Project Overview

The Grocery Sales Dashboard provides a comprehensive analysis of grocery business performance by tracking sales, profit, product categories, discounts, and geographic trends. The dashboard helps business owners and management understand sales patterns, identify profitable products, evaluate discount strategies, and discover high-performing regions to support data-driven business decisions.

### Business Objectives

- Understand overall sales and profit performance.
- Identify top-performing product categories and sub-categories.
- Analyze monthly and yearly sales trends.
- Evaluate the relationship between discounts and profitability.
- Identify high-performing states and cities.
- Discover locations with high sales but comparatively low profit.

## 2. Dataset

The project uses a grocery sales dataset containing transactional information about products, sales, profits, discounts, and customer locations.

### Dataset Information

| Attribute | Details |
|---|---|
| Total Rows | 1,048,576 |
| Total Columns | 10 |
| Date Range | 2015–2018 |
| Data Source | `Data/Supermart Grocery Sales - Retail Analytics Dataset.csv` |

### Key Data Fields

- Order ID
- Order Date
- Product Name
- Category
- Sub-Category
- Sales
- Quantity
- Discount
- Profit
- State
- City
- Region

### Dashboard Analysis Sections

1. Overall Sales Performance
2. Product and Category Performance
3. Profit and Discount Analysis
4. Geographic Performance

## 3. Data Preparation

The following data cleaning and transformation activities were performed before creating the dashboard:

- Checked and handled missing or blank values.
- Identified and removed duplicate records where appropriate.
- Verified correct data types for dates, sales, profit, and discount fields.
- Standardized category, sub-category, state, and city names.
- Created Month-Year fields for monthly sales trend analysis.
- Created calculated measures for total sales, total profit, and profit margin.
- Checked negative profit values to identify loss-making transactions.

## 4. KPI Definitions

The following KPIs are used to measure grocery business performance:

| KPI | Definition |
|---|---|
| **Total Sales** | SUM(Sales) |
| **Total Profit** | SUM(Profit) |
| **Total Orders** | Distinct count of Order ID |
| **Total Quantity Sold** | SUM(Quantity) |
| **Average Order Value (AOV)** | Total Sales / Total Orders |
| **Profit Margin %** | (Total Profit / Total Sales) × 100 |
| **Average Discount %** | AVERAGE(Discount) |

*Note: KPIs are calculated using Excel Pivot Tables and calculated fields where applicable.*

## 5. Dashboard Preview

![Grocery Sales Dashboard](/2.Supermarket%20Grocery%20Dashboard/Screenshots/Supermarket_Grocery_Dashboard.png)


## 6. How to Use the Dashboard

The dashboard provides interactive filters and visualizations to explore grocery business performance.

### Available Filters and Slicers

- Date / Month / Year
- Product Category
- Sub-Category
- Region
- State
- City

### Dashboard Interactions

- Select a category to analyze its sales and profit contribution.
- Apply date filters to compare sales across different periods.
- Select a region, state, or city to understand geographic performance.
- Compare sales and profit charts to identify loss-making products or locations.
- Use discount analysis to understand its impact on profitability.

## 7. Tools and Technologies

- Microsoft Excel
- Excel Pivot Tables
- Data Cleaning and Transformation
- Data Visualization
- KPI Analysis
- Business Intelligence
- Sales and Profitability Analysis

---

**Project Title:** Grocery Sales Dashboard  
**Created By:** Geetika  
**Purpose:** Business Performance Analysis and Data-Driven Decision Making
