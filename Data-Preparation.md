## Google Analytics Dataset

### Data Cleaning & SQL Queries

1. **Flattening nested JSON**: The nested `hits.product` JSON arrays were flattened using BigQuery’s `UNNEST` function, allowing each product hit to be treated as a separate row for easier aggregation.
2. **De-duplication**: Product hits were de-duplicated by applying `DISTINCT` or using window functions like `ROW_NUMBER()` to ensure each product was only counted once per session.
3. **Aggregation**: Metrics such as total revenue, product views, and transactions were aggregated at the session or transaction level, avoiding double-counting.
4. **Filtering irrelevant data**: Non-revenue-generating product hits (e.g., product views with no associated revenue) were filtered out to ensure that only meaningful transaction data contributed to the final analysis.
5. **Product category cleaning**: Dilligently inspected the messy product categories to structure them into main, sub, and sub-sub categories.

### Feature Engineering

Aggregate sales and transactions for question specific purpose using advanced SQL queries.


## Online Retail Dataset

### Data Cleaning

1. **Addressing canceled orders**: The mismatched invoice numbers for canceled orders were identified, and logic was implemented to separate canceled orders from valid transactions.
2. **Filtering zero-value orders**: Rows with an order value of 0 were either removed or corrected based on the business logic (e.g., canceling or refunding).
3. **Standardizing product descriptions**: A custom cleaning function was applied to remove unwanted characters, standardize product categories, and replace missing or inconsistent values.
4. **Error handling**: Logic was applied to identify and correct obvious errors, such as erroneous timestamps, negative values, and outliers, using conditional checks and domain knowledge.


### Feature Engineering
Online Retail Dataset Feature Engineering
1. Category: We used K-Means Clustering to group products into predefined categories based on their descriptions. The descriptions were vectorized using TF-IDF (Term Frequency-Inverse Document Frequency), which transformed the text data into numerical features representing the importance of each word across the product descriptions. The optimal number of clusters was determined using the Elbow Method by observing the "elbow" point on the WCSS (Within-Cluster Sum of Squares) plot. The products were grouped into 8 categories like "Storage & Lunch Boxes," "Kitchen Items," "Funny Metal Signs," etc.

2. Price Elasticity: Price Elasticity of Demand (PED) was calculated by measuring the percentage change in quantity sold relative to the percentage change in price. The dataset was grouped by Description and UnitPrice, and the total Quantity sold at each unique price point was aggregated. The mean price elasticity for each product description was computed, removing extreme values that might have been influenced by low sales at certain price points.

3. Competition: The competition score was calculated by evaluating the competitive environment for each product. Factors like market share, the number of competing products, and product visibility were used to determine the level of competition. This score was categorized into three levels: Low, Medium, and High, reflecting the intensity of competition faced by each product.

4. Demand and Demand Category: To calculate the demand for each product, we first computed the total quantity sold and the average unit price for each product description. The demand score was then adjusted using price elasticity to account for how sensitive demand is to price changes. A final demand score was created by combining the price-weighted demand and adjusted demand.

5. Demand Category:
The products were categorised into demand levels (Low, Medium, High) based on their demand score. The 33rd and 66th percentiles of the demand scores were used as thresholds to define the categories.

### Final Dataset Structure
Initial Dataset:

![Screenshot 2024-11-14 at 5 12 29 PM](https://github.com/user-attachments/assets/e66a3ad5-f53c-406b-b627-dc199aa5dec5)

Final Dataset:
![Screenshot 2024-11-14 at 5 12 51 PM](https://github.com/user-attachments/assets/288db783-f59f-4ba5-98c6-969c8fd9d5c0)
