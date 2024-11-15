## Data Sources and Collection Methods

In this project, two primary data sources were used: Kaggle and Google BigQuery. These sources provide rich datasets that are useful for various data science tasks, such as exploratory data analysis, machine learning, and visualization.

### **1. Kaggle Data Source (Online Retail (UCI) Dataset)**
Kaggle is an online platform that hosts a wide variety of datasets across numerous domains like healthcare, economics, sports, and more. It provides datasets either through public uploads or by hosting competitions where data scientists can solve problems and submit solutions. Kaggle datasets are often used in machine learning competitions, research, and tutorials.

**Collection Method:**

Direct download - Kaggle allows users to browse and download datasets via the website. After logging in, datasets can be downloaded directly as ZIP files.

### **2. Google BigQuery Data Source (Google Analytics Dataset)**
Google BigQuery is a fully-managed, serverless cloud data warehouse designed to handle large-scale data analysis. It allows users to run SQL-like queries over vast amounts of data, often from publicly available sources. BigQuery supports real-time querying, aggregations, and joins on datasets of varying sizes, making it suitable for in-depth data analytics and business intelligence.

**Collection Method:**

SQL queries - Data from BigQuery is accessed through SQL queries, which can be executed either through the web interface, Python (via the google-cloud-bigquery package), or other supported platforms. Google provides public datasets that users can query directly using SQL.
Google Analytics Data: For example, datasets from Google Analytics (such as user sessions, pageviews, and transaction data) can be accessed to analyze web traffic patterns and user behavior.


***

By combining Kaggle’s e-commerce transaction data with Google BigQuery’s Google Analytics data, it is possible to perform in-depth analysis and create predictive models that link website traffic patterns to transaction behaviors. For instance, traffic data from BigQuery can help identify which pages or products attract the most visits, and Kaggle’s transaction data can reveal how these visits correlate with sales.

## Data Quality Assessment

When analyzing datasets from any source, ensuring data quality is critical for obtaining accurate insights and making reliable decisions. For this project, two datasets were utilized: **Kaggle datasets** and **Google BigQuery datasets**. Each dataset presented unique challenges in terms of data quality, which were assessed and handled accordingly.

### Online Retail dataset:
The **Online Retail dataset** generally exhibits good quality, but it contains a few inconsistencies and issues that require attention:
1. **Canceled Orders**: rows with different invoice numbers than the original order, making it harder to correlate related transactions
2. **Zero Order Values**: rows that have invoices with an order value of 0, which may indicate incomplete or erroneous records
3. **Inconsistent Product Description**: some entries missing or having non-standardized values
4. **Logic Errors**: incorrect timestamps or outliers, which need careful inspection to ensure the data's integrity

### Google Analytics dataset:
The **Google Analytics dataset**, especially the product-level data, poses significant challenges due to its nested structure:
1. **Nested JSON Columns**: the `hits.product` table contains nested JSON arrays, where each session may have multiple product interactions, leading to data redundancy and difficulty in aggregating metrics
2. **Multiple Product Hits**: a single visit can generate multiple rows for each product, potentially overcounting product views, transactions, or revenue
3. **Inconsistent Product and Revenue Mapping**: some product hits are not associated with revenue or transaction data, resulting in incomplete records
4. **Product Duplication**: the same product might appear multiple times within the same session, inflating the product count and transaction metrics


## Data Dictionary

### Online Retail Dataset

| Column                                 | Description                                                                                           |
|----------------------------------------|-------------------------------------------------------------------------------------------------------|
| `InvoiceNo`                        | 6-digit integer number uniquely assigned to each transaction. If this code starts with letter 'c', it indicates a cancellation .                                               |
| `StockCode`                              | 5-digit integer number uniquely assigned to each distinct product.                                                   |
| `Description`                          | Name of the product.                          |
| `Quantity`                        | Quantity of product per transaction.                                                |
| `InvoiceDate`                              | Day and time of transaction.                                                   |
| `UnitPrice`                          | Product per unit price.                          |
| `CustomerID`                        | 5-digit integer number uniquely assigned to each customer.                                                |
| `Country`                              | Country where customer resides.                                                  |


### Google Analytics Dataset

| Column                                 | Description                                                                                           |
|----------------------------------------|-------------------------------------------------------------------------------------------------------|
| `fullVisitorId`                        | Unique identifier for each user (visitor) on the site.                                                |
| `visitId`                              | Unique identifier for each visit/session by a user.                                                   |
| `visitNumber`                          | Number of times the user has visited the site (incremental with each visit).                          |
| `date`                                 | Date of the transaction or session.                                                                   |
| `visitStartTime`                       | The visit timestamp (expressed as POSIX time).|
| `device.deviceCategory`                | Device type which the user accessed the site.                                                        |
| `trafficSource.medium`                 | The medium of the traffic source. Could be "organic", "cpc", "cpm", "referral", "affiliate".                                     |
| `trafficSource.source`                 | The source of the traffic source. Could be the name of the search engine, the referring hostname, or a value of the utm_source URL parameter.                                       |
| `trafficSource.campaign`                 | Campaign value associated with the session.                                 |
| `geoNetwork.continent`                 | Continent from which the user accessed the site.                                                      |
| `geoNetwork.subContinent`              | Subcontinent from which the user accessed the site.                                                   |
| `geoNetwork.country`                   | Country from which the user accessed the site.                                                        |
| `geoNetwork.city`                      | City from which the user accessed the site.                                                        |
| `geoNetwork.region`                    | Region from which the user accessed the site.                                                         |
| `hits.eCommerceAction.action_type`     | Type of eCommerce action taken. <br> 1: product list views; 2: product detail views; 3: add to cart; 4: remove from cart 5: checkouts; 6: completed purchases.      |
| `hits.transaction.transactionId`      | Identifier for transaction      |
| `hits.transaction.transactionRevenue`  | Revenue for the particular transaction      |
| `product.v2ProductCategory`            | Category of the product purchased or viewed.                                                          |
| `product.productRevenue`               | Revenue generated by each product, scaled down by dividing by 1,000,000 in the query.                 |
| `totals.timeOnSite`                    | Total time the user spent on the site during the session.                                             |
| `totals.pageviews`                     | Total number of pages viewed by the user in the session.                                              |
| `totals.hits`                          | Total number of interactions (hits) by the user in the session.                                       |
| `totals.sessionQualityDim`             | Quality score of the session, as determined by Google Analytics.                                      |
| `totals.totalTransactionRevenue`       | Total transaction revenue for the session, divided by 1,000,000 in the query.                         |
| `totals.transactions`                  | Number of transactions in the session.                                                                |
| `totals.bounces`                  | Number of bounces in the session.                                                             |



## Initial Data Exploration Findings

### Online Retail Dataset

## **1. Quantity of Products Sold by Country**

![totalquantity](https://github.com/user-attachments/assets/a258e32b-2433-4ee9-a178-4a703d0b9374)

- The higher sales volume in the UK may reflect a **larger market size or higher demand** for the products being sold, which could also indicate that the UK market has stronger purchasing power for the products offered in the dataset.
- The high quantity of sales in the UK could also be attributed to a **more efficient supply chain**, enabling faster and more cost-effective deliveries which could encourage higher purchase volumes.

## **2. Peak Order Placement in Q4**

<img src="https://github.com/user-attachments/assets/fa50f4be-b02a-46b3-a82c-12b247629d6e" width="800"/>

- The period with the highest sales volume is in Q4, particularly in November and December. This could be largely driven by key sales events like Singles' Day (11.11), Black Friday and the holiday season. 

### Google Analytics Dataset

## **1. Revenue and Traffic Overview**
- **Total Revenue**: $1.74 million
- **Total Visitors**: 359,000
- **Conversion Rate**: 2.8%

## **2. Customer Demographics and Geography**
- The United States accounts for **94% of total sales**, with **California, New York, and Illinois** contributing to over **40% of the revenue** for the top performing products.
- Zooming into the revenue-generating products in the US, the top 3 categories—**Apparel, Office, and Accessories**—collectively generate over **60% of the revenue**.

<img src="https://github.com/user-attachments/assets/a9934941-729f-461b-926a-8b8dfc70424d" width="800" />