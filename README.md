# MIS 311 - Supermarket Sales Analysis

## Project Overview
This project analyzes supermarket sales data to understand customer purchasing behavior and product performance. The analysis focuses on data cleaning, descriptive statistics, visualization, and business insights.
**Part 1: Supermarket Sales Analysis and Insight Generation**
1. Data Overview
Supermarket Sales is the chosen data set for this assignment. The data set includes information about transactions made at a supermarket that includes the sale ID, branch, city, customer type, product name, product category, number of units sold, and total sales amount. This data set was included as part of the MIS 311 assignment and can be used for Exploratory Data Analysis since we can compare different spending behavior among customers, performance of various product categories, and sales performance by location.
Initially, there were 253 rows and 8 columns in the data set. However, after deleting the duplicated entries and the rows with missing data in key fields, there remained 239 rows of valid transaction data.
Column	Description
sale_id	Unique identifier for each sales transaction
branch	Supermarket branch where the sale occurred
city	City where the branch is located
customer_type	Type of customer: Member or Normal
product_name	Name of product sold
product_category	Category of product sold
quantity	Number of items sold
total_price	Total sales amount in USD

2. Data Cleaning
Cleaning of the data involved checking for missing data and duplicate records. Missing data existed in the customer type, product category, and quantity fields. Since these variables are crucial for customer comparison, product category analysis, and sales analysis, respectively, it was necessary to eliminate them to avoid misleading analyses.
Checking for duplicate records was done through comparing the entire row and sale_id field. There were 3 duplicate entries in the dataset. The number of records in the clean dataset reduced from 253 to 239.
Column	Missing Values
sale_id	0
branch	0
city	0
customer_type	3
product_name	0
product_category	6
quantity	3
total_price	0

Cleaning Step	Result
Original rows	253
Duplicate rows removed	3
Rows after duplicate removal	250
Rows removed due to missing values	11
Final clean rows	239
3. Descriptive Statistics
Statistic	Value
Total sales	$30,362.94
Average transaction value	$127.04
Median transaction value	$106.59
Minimum transaction value	$2.18
Maximum transaction value	$427.14
Total quantity sold	2,576 units
Average quantity per transaction	10.78 units

Customer Type	Transactions	Total Sales	Quantity Sold	Average Transaction	Sales Share
Member	127	$17,614.08	1429	$138.69	58.01%
Normal	112	$12,748.86	1147	$113.83	41.99%

 
Figure 1. Average transaction value by customer type.
 
Figure 2. Total sales by customer type.
Product Category	Transactions	Total Sales	Quantity Sold	Average Transaction	Sales Share
Fruits	56	$7,450.12	632	$133.04	24.54%
Beverages	47	$6,463.17	507	$137.51	21.29%
Stationery	44	$6,255.25	553	$142.16	20.60%
Household	53	$5,684.81	461	$107.26	18.72%
Personal Care	39	$4,509.59	423	$115.63	14.85%

 
Figure 3. Total sales by product category.
City	Transactions	Total Sales	Quantity Sold	Average Transaction	Sales Share
Chicago	72	$10,813.94	830	$150.19	35.62%
New York	90	$10,613.69	902	$117.93	34.96%
Los Angeles	77	$8,935.31	844	$116.04	29.43%

 
Figure 4. Total sales by city.
4. Key Insights
Insight 1: Member customers contribute stronger revenue and higher spending per transaction
From the analysis, it can be seen that Member customers have spent $17,614.08, contributing to 58.01% of the total income, whereas Normal customers have spent $12,748.86, which makes up 41.99% of the total income. Moreover, the Member customers have an average spend per transaction of $138.69, which is higher than the spend of Normal customers, which is $113.83.
Insight 2: Fruits, Beverages, and Stationery are the strongest product categories
The top performing products were categorized under the Fruits category, which generated a total income of $7,450.12, followed by Beverages, $6,463.17, and Stationery, $6,255.25. The three categories account for 66.42% of the total income generated. It implies that the supermarket should ensure that there is enough supply of these products to drive the sales performance of the supermarket.
5. Business Recommendations
First, the supermarket should continue building its membership program since Member category customers spend more money per transaction and produce a larger percentage of total sales. Promotion activities that include discounts for members only, point systems, and customized products can be used to increase loyalty, thus helping normal category customers become members.
Second, the supermarket should concentrate on categories that have performed well. For example, categories that produce the most sales revenues include Fruits, Beverages, and Stationery. Such categories need more shelf space, inventory planning, and promotions.
Finally, city-level performance should be considered. For example, the city of Chicago has had the highest sales and highest average spending per transaction. Therefore, the supermarket can adopt similar strategies elsewhere like New York and Los Angeles cities.
6. GitHub Portfolio Plan
For Part 2 of the assignment, this project should be uploaded to the MIS 311 repository on GitHub. The repository should include the dataset, analysis file, charts, and a README file explaining the project overview, tools used, data cleaning steps, key findings, and conclusion.
Required GitHub Item	Status / Action
GitHub profile	Add a professional profile picture and short bio
Follow organizations	Follow BBS-Business-Analytics and BusinessAnalytics-Concentration
Star repositories	Star at least two repositories related to analytics or business
Fork repositories	Fork at least two repositories related to analytics or business
Create repositories	Create MIS 311, MIS 301, and MIS 315
MIS 311 repository	Upload this Supermarket Sales Analysis project with README file
7. Conclusion
In conclusion, the Supermarket Sales dataset offers several important insights on customer behavior and the effectiveness of certain products. As a result, it becomes apparent that members of the store offer higher contributions in terms of overall earnings and average transaction size. Moreover, it becomes evident that Fruits, Beverages, and Stationery products are particularly successful in generating sales.
References
MIS 311. (n.d.). Individual assignment: Personal portfolio site. Eastern International University.
MIS 311. (n.d.). Data column descriptions. Eastern International University.
