# MIS 311 - Supermarket Sales Analysis

## Project Overview

This project is completed for the MIS 311 - Introduction to Business Analytics individual assignment. The main purpose of this project is to apply basic business analytics skills through Exploratory Data Analysis (EDA) using a supermarket sales dataset.

The analysis focuses on understanding customer purchasing behavior, product category performance, and sales differences across cities. The dataset was cleaned, summarized, and visualized to generate meaningful business insights.

## Dataset Description

The selected dataset is the Supermarket Sales dataset. It includes transaction information from a supermarket, such as customer type, product name, product category, quantity sold, and total sales amount.

The dataset originally contained 253 rows and 8 columns. After removing duplicate records and rows with missing values, the final clean dataset contained 239 valid transaction records.

## Columns in the Dataset

| Column | Description |
|---|---|
| sale_id | Unique identifier for each sales transaction |
| branch | Supermarket branch where the sale occurred |
| city | City where the branch is located |
| customer_type | Type of customer: Member or Normal |
| product_name | Name of product sold |
| product_category | Category of product sold |
| quantity | Number of items sold |
| total_price | Total sales amount in USD |

## Tools Used

- Microsoft Excel
- PivotTable
- Charts
- Descriptive Statistics
- GitHub

## Data Cleaning Process

The data cleaning process included checking missing values and duplicate records.

First, missing values were identified in important columns such as customer_type, product_category, and quantity. These rows were removed because they could affect the accuracy of customer comparison, product category analysis, and sales analysis.

Second, duplicate records were checked using the sale_id field and the full row comparison. There were 3 duplicate records in the original dataset, and these duplicates were removed to avoid inaccurate total sales and transaction counts.

## Descriptive Statistics

After cleaning the dataset, descriptive statistics were used to summarize the main sales performance.

| Statistic | Value |
|---|---|
| Total Sales | $30,362.94 |
| Average Transaction Value | $127.04 |
| Median Transaction Value | $106.59 |
| Minimum Transaction Value | $2.18 |
| Maximum Transaction Value | $427.14 |
| Total Quantity Sold | 2,576 units |
| Average Quantity per Transaction | 10.78 units |

## Key Findings

### 1. Member customers contribute more revenue

Member customers generated $17,614.08, which accounts for 58.01% of total sales. In comparison, Normal customers generated $12,748.86, accounting for 41.99% of total sales.

Member customers also had a higher average transaction value of $138.69, while Normal customers had an average transaction value of $113.83. This shows that Member customers tend to spend more per transaction.

### 2. Fruits, Beverages, and Stationery are the strongest categories

The highest-performing product category was Fruits, with total sales of $7,450.12. This was followed by Beverages with $6,463.17 and Stationery with $6,255.25.

Together, these three categories contributed 66.42% of total sales. This suggests that the supermarket should focus on maintaining enough stock and promoting these high-performing categories.

### 3. Chicago has the highest sales performance

Among the three cities, Chicago generated the highest total sales with $10,813.94. New York followed closely with $10,613.69, while Los Angeles generated $8,935.31.

Chicago also had the highest average transaction value, which indicates stronger customer spending behavior in this location.

## Business Recommendations

Based on the analysis, the supermarket should continue developing its membership program because Member customers contribute more revenue and spend more per transaction. The supermarket can offer member-only discounts, loyalty points, and personalized promotions to encourage Normal customers to become members.

The supermarket should also focus on strong product categories such as Fruits, Beverages, and Stationery. These categories should receive better shelf space, stable inventory planning, and suitable promotional campaigns.

Finally, the supermarket can study the sales performance in Chicago and apply similar strategies to other cities such as New York and Los Angeles to improve overall sales performance.

## Conclusion

This project shows how Excel can be used to clean data, create descriptive statistics, build visualizations, and generate useful business insights. Through this analysis, it can be concluded that customer type, product category, and city location are important factors affecting supermarket sales performance.

The findings can help the supermarket improve customer relationship management, product promotion, and inventory planning.
