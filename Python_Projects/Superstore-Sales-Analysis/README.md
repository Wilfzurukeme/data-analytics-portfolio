# Superstore Sales Analysis Using Python

## Project Overview

This project involves an exploratory data analysis (EDA) of the Superstore Sales dataset using Python. The objective is to examine sales and profitability performance, identify patterns in the data, explore relationships between business variables, and derive insights that can support better business decision-making.

The analysis focuses on understanding sales trends over time, evaluating profitability across different business dimensions, and investigating the relationship between discounts and profit.

## Objectives

The key objectives of this project are to:

- Clean and prepare the dataset for analysis.
- Handle missing values and ensure appropriate data types.
- Convert order dates into datetime format and extract Year-Month for time-based analysis.
- Analyse sales and profit across product categories, geographical regions, and customer segments.
- Examine monthly sales performance and trends.
- Investigate the relationship between discounts and profitability.
- Develop visualisations to communicate findings.
- Document business observations and recommendations based on the analysis.

## Tools and Technologies

The project was carried out using the following tools and libraries:

- **Python:** Main programming language.
- **Pandas:** Data cleaning, manipulation, grouping, and aggregation.
- **NumPy:** Numerical operations and data processing.
- **Matplotlib:** Data visualisation.
- **Jupyter Notebook:** Interactive environment for conducting and documenting the analysis.

## Dataset Description

The dataset contains 9,994 sales records and 21 columns covering different aspects of the business, including:

- Order and shipping information.
- Customer details and customer segments.
- Geographical information, including city, state, and region.
- Product categories and sub-categories.
- Sales, quantity, discount, and profit.

The dataset provides an opportunity to explore sales performance and profitability from product, customer, geographical, and time-based perspectives.

## Data Cleaning and Preparation

The following preparation activities were performed:

- Inspected the dataset structure and checked for missing values.
- Identified 11 missing values in the Postal Code column.
- Retained the missing postal codes rather than introducing potentially inaccurate values.
- Converted Order Date and Ship Date into datetime formats.
- Extracted a Year-Month column from Order Date for monthly sales analysis.
- Reviewed column data types to ensure they were appropriate for analysis.
- Checked for duplicate records and found no exact duplicate rows.
- Examined categorical values for potential inconsistencies.

Negative profit values were retained because they represent business losses rather than automatically indicating incorrect data.

## Exploratory Data Analysis

### 1. Sales and Profit Analysis

Sales and profit were aggregated across combinations of:

- Product Category
- Region
- Customer Segment

This provided a way to examine how sales and profitability varied across different business dimensions.

### 2. Monthly Sales Analysis

Monthly sales were calculated by grouping total sales using the Year-Month column.

A line chart was created to visualise monthly sales performance and identify changes and patterns over time.

Key observations:

- Highest monthly sales occurred in November 2018, at approximately 118,447.83.
- Lowest monthly sales occurred in February 2015, at approximately 4,519.89.
- Average monthly sales across the 48 months were approximately 47,858.35.

### 3. Discount and Profit Analysis

A scatter plot was created to investigate the relationship between discount levels and profit.

The analysis also examined average profit across different discount levels.

Key observations:

- Average profit was positive at discount levels between 0% and 20%.
- Average profit was negative at discount levels from 30% to 80%.
- The 50% discount level recorded the lowest average profit, at approximately -310.70.

These findings suggest an association between higher discount levels and lower profitability in the dataset. However, the relationship does not establish that discounts alone caused the losses.

## Visualisations

The project includes:

- Monthly Sales Trend (Line Chart)
- Discount vs Profit (Scatter Plot)

These visualisations help communicate sales performance over time and explore how discount levels relate to profitability.

## Business Observations

The analysis highlights several areas that may require management attention:

1. **Sales Performance:** Monthly sales fluctuate over time, suggesting the importance of monitoring sales trends and identifying periods of stronger or weaker performance.

2. **Profitability:** Negative profit records account for approximately 18.72% of all sales records, indicating that some transactions generate losses.

3. **Discount Strategy:** Higher discount levels are associated with negative average profit in this dataset. Discount policies should therefore be evaluated alongside their effects on profitability.

4. **Product and Regional Performance:** Aggregating sales and profit by category, region, and customer segment provides a foundation for identifying stronger and weaker business areas.

## Conclusion

This project demonstrates the use of Python for practical data analytics, from data cleaning and preparation to exploratory analysis, aggregation, visualisation, and business interpretation.

The findings highlight the importance of monitoring monthly sales performance, understanding profitability across business dimensions, and evaluating discount strategies.

The project also strengthened my practical understanding of Pandas, data manipulation, statistical exploration, and data visualisation using Python.

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Programming Language:** Python  
**Environment:** Jupyter Notebook  
**Libraries:** Pandas, NumPy, Matplotlib
