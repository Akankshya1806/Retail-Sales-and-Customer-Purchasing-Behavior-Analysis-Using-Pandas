# Retail Sales and Customer Purchasing Behavior Analysis Using Pandas

## Project Overview

This project focuses on analyzing retail sales and customer purchasing behavior using Python and Pandas. The objective is to explore sales performance, customer segments, product categories, regional demand, and profitability.

The project involves data cleaning, data transformation, exploratory data analysis (EDA), and data visualization to generate meaningful business insights.

## Business Problem

Retail businesses need to understand customer purchasing patterns and product performance to improve sales and profitability.

This project aims to answer the following questions:

- Which product categories generate the highest sales?
- Which customer segments contribute the most profit?
- Which regions generate higher sales?
- How are discounts related to profitability?
- What is the distribution of sales transactions?
- How does purchasing behavior vary across customer segments?

## Project Objectives

- Clean and prepare retail sales data using Pandas.
- Analyze customer purchasing behavior.
- Evaluate product category and regional performance.
- Understand the relationship between discounts and profit.
- Identify important sales and profitability patterns.
- Generate actionable business insights.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Information

**Dataset:** Sample Superstore Dataset

**Total Records:** 9,994  
**Total Columns:** 22

### Important Columns

| Column | Description |
|---|---|
| Order ID | Unique order identifier |
| Order Date | Date of customer order |
| Ship Date | Product shipping date |
| Ship Mode | Shipping method |
| Customer ID | Unique customer identifier |
| Customer Name | Customer name |
| Segment | Customer segment |
| Region | Sales region |
| Category | Product category |
| Sub-Category | Product sub-category |
| Sales | Revenue generated |
| Quantity | Number of products sold |
| Discount | Discount offered |
| Profit | Profit generated |

## Project Workflow

### 1. Data Loading & Exploration

- Imported the dataset using Pandas.
- Examined the first few records.
- Checked dataset dimensions and column names.
- Reviewed data types and statistical summaries.
- Identified missing values and duplicate records.
- Examined unique values in categorical columns.

### 2. Data Cleaning

- Standardized column names.
- Removed unnecessary spaces from text values.
- Identified and removed duplicate records.
- Converted order date and ship date into datetime format.
- Validated numerical columns such as sales, quantity, discount, and profit.
- Checked missing and inconsistent values.

### 3. Data Transformation

Created additional columns to support deeper analysis:

- First Name and Last Name
- Sales Category (Low, Medium, High)
- Profit Status (Loss, Break-even, Profit)
- Quantity Category (Single Item, Small Order, Bulk Order)
- Discount Category (No Discount, Low Discount, Medium Discount, High Discount)
- Order Month
- Year-Month
- Shipping Days
- Customer Purchase Count

Also performed sorting, renaming, mapping, and conditional transformations.

### 4. Exploratory Data Analysis (EDA)

Performed analysis to understand:

- Total Sales
- Total Profit
- Total Quantity Sold
- Average Sales
- Product Category Performance
- Customer Segment Performance
- Regional Sales Performance
- Discount and Profit Relationship

### 5. Data Visualization

Created visualizations using Matplotlib and Seaborn:

1. Number of Transactions by Product Category
2. Transactions by Customer Segment
3. Distribution of Sales
4. Total Sales by Product Category
5. Total Profit by Customer Segment
6. Total Sales by Region and Category
7. Discount vs Profit Analysis
8. Correlation Heatmap

## Key Business Insights

- Office Supplies has the highest number of transactions among product categories.
- Consumer customers contribute the highest number of transactions.
- Most sales transactions are of lower value, while high-value transactions occur less frequently.
- Technology generates the highest total sales among product categories.
- The Consumer segment contributes the highest profit.
- Regional sales performance varies across product categories.
- Higher discounts may negatively affect profitability.

## Business Recommendations

- Focus on high-performing product categories to improve revenue.
- Develop strategies to maintain customer engagement in the Consumer segment.
- Review discount strategies to avoid unnecessary profit reductions.
- Evaluate regional demand to identify growth opportunities.
- Monitor product profitability instead of focusing only on sales revenue.

## Project Files

| File | Description |
|---|---|
| Sample_Superstore.ipynb | Jupyter Notebook containing the complete analysis |
| Sample-Superstore.csv | Original retail sales dataset |

## Conclusion

This project demonstrates the use of Python and Pandas for retail data analysis. Through data cleaning, transformation, exploratory analysis, and visualization, meaningful insights were generated about customer purchasing behavior, product performance, regional sales, and profitability.

The analysis supports better business decisions by identifying sales trends and opportunities to improve retail performance.

**Akankshya Acharya**

Aspiring Data Analyst | Python | Pandas | NumPy | SQL | Power BI | Excel
