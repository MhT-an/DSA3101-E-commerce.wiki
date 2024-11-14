## Google Analytics Dataset

### Data Cleaning & SQL Queries

1. **Flattening Nested JSON**: The nested `hits.product` JSON arrays were flattened using BigQuery’s `UNNEST` function, allowing each product hit to be treated as a separate row for easier aggregation.
2. **De-duplication**: Product hits were de-duplicated by applying `DISTINCT` or using window functions like `ROW_NUMBER()` to ensure each product was only counted once per session.
3. **Aggregation**: Metrics such as total revenue, product views, and transactions were aggregated at the session or transaction level, avoiding double-counting.
4. **Filtering Irrelevant Data**: Non-revenue-generating product hits (e.g., product views with no associated revenue) were filtered out to ensure that only meaningful transaction data contributed to the final analysis.
5. **Product Category Cleaning**: Dilligently inspected the messy product categories to structure them into main, sub, and sub-sub categories.

### Feature Engineering

Aggregate sales and transactions for question specific purpose using advanced SQL queries.


## Online Retail Dataset

### Data Cleaning

1. **Addressing Canceled Orders**: The mismatched invoice numbers for canceled orders were identified, and logic was implemented to separate canceled orders from valid transactions.
2. **Filtering Zero-Value Orders**: Rows with an order value of 0 were either removed or corrected based on the business logic (e.g., canceling or refunding).
3. **Standardizing Product Descriptions**: A custom cleaning function was applied to remove unwanted characters, standardize product categories, and replace missing or inconsistent values.
4. **Error Handling**: Logic was applied to identify and correct obvious errors, such as erroneous timestamps, negative values, and outliers, using conditional checks and domain knowledge.


### Feature Engineering

### Final Dataset Structure