## Data Sources and Collection Methods

In this project, two primary data sources were used: Kaggle and Google BigQuery. These sources provide rich datasets that are useful for various data science tasks, such as exploratory data analysis, machine learning, and visualization.

### **1. Kaggle Data Source (Online Retail Dataset)**
Kaggle is an online platform that hosts a wide variety of datasets across numerous domains like healthcare, economics, sports, and more. It provides datasets either through public uploads or by hosting competitions where data scientists can solve problems and submit solutions. Kaggle datasets are often used in machine learning competitions, research, and tutorials.

**Collection Method:**

Direct Download: Kaggle allows users to browse and download datasets via the website. After logging in, datasets can be downloaded directly as ZIP files.

### **2. Google BigQuery Data Source (Google Analytics Dataset)**
Google BigQuery is a fully-managed, serverless cloud data warehouse designed to handle large-scale data analysis. It allows users to run SQL-like queries over vast amounts of data, often from publicly available sources. BigQuery supports real-time querying, aggregations, and joins on datasets of varying sizes, making it suitable for in-depth data analytics and business intelligence.

**Collection Method:**

SQL Queries: Data from BigQuery is accessed through SQL queries, which can be executed either through the web interface, Python (via the google-cloud-bigquery package), or other supported platforms. Google provides public datasets that users can query directly using SQL.
Google Analytics Data: For example, datasets from Google Analytics (such as user sessions, pageviews, and transaction data) can be accessed to analyze web traffic patterns and user behavior.


***

By combining Kaggle’s e-commerce transaction data with Google BigQuery’s Google Analytics data, it is possible to perform in-depth analysis and create predictive models that link website traffic patterns to transaction behaviors. For instance, traffic data from BigQuery can help identify which pages or products attract the most visits, and Kaggle’s transaction data can reveal how these visits correlate with sales.

## Data Quality Assessment

### Data Quality Assessment

When analyzing datasets from any source, ensuring data quality is critical for obtaining accurate insights and making reliable decisions. For this project, two datasets were utilized: **Kaggle datasets** and **Google BigQuery datasets**. Each dataset presented unique challenges in terms of data quality, which were assessed and handled accordingly.

#### 1. **Kaggle Dataset Quality Assessment**

The Kaggle dataset used in this analysis, while mostly clean, had several quality issues that needed to be addressed to ensure accurate analysis. Some of the key areas of concern include:

**a. Canceled Orders and Invoice Numbers**:
- **Problem**: Canceled orders had different invoice numbers from the original ordering invoices. This created confusion when linking canceled orders to their original purchase records.
- **Solution**: Additional steps were taken to manually inspect and reconcile canceled orders by cross-referencing invoice numbers and handling these discrepancies during data preprocessing.

**b. Orders with Zero Value**:
- **Problem**: Some invoices contained an order value of 0, which could distort any analysis on sales revenue or transaction volume.
- **Solution**: These records were flagged for further inspection to determine whether they represented errors (e.g., failed transactions) or legitimate entries (e.g., canceled orders). In some cases, rows with zero revenue were removed, while others were labeled for separate handling.

**c. Inconsistent Product Descriptions**:
- **Problem**: The product descriptions were ununified, with inconsistencies in naming conventions, spelling errors, and variations in format.
- **Solution**: A cleaning process was implemented to standardize product descriptions, including removing special characters, correcting common spelling errors, and unifying naming conventions. A dictionary of exact replacements was created for known product categories and misclassifications.

**d. Logic Errors in the Data**:
- **Problem**: Several logic errors were identified during initial inspection. For example, there were instances where the product price did not align with the transaction data, or products appeared in categories that didn’t match their descriptions.
- **Solution**: A careful, manual inspection was conducted to identify and correct these errors. In some cases, rows were removed or corrected based on specific rules, while others were left for further review.

**e. Missing Values**:
- **Problem**: There were instances of missing values across various columns, including customer information, product categories, and transaction details.
- **Solution**: For numeric values, missing entries were either filled with default values (e.g., 0 or the column mean) or dropped, depending on their impact on the analysis. Categorical fields were filled with placeholders like 'Unknown' or 'Other' to maintain data integrity.

**f. Duplicate Entries**:
- **Problem**: The dataset contained some duplicate entries, where transactions were repeated under different rows due to data collection issues.
- **Solution**: Duplicates were identified and removed by comparing key fields (e.g., invoice numbers, transaction IDs) to ensure that only one record per transaction existed in the dataset.

**g. Outliers and Anomalies**:
- **Problem**: There were several outliers in product prices, quantities, and order values that did not seem realistic.
- **Solution**: These outliers were flagged and reviewed individually to determine if they were genuine data points or the result of errors (e.g., a data entry mistake). Depending on the outcome, the outliers were either adjusted or excluded from the analysis.

**h. Data Format and Consistency**:
- **Problem**: There were some inconsistencies in the data format, such as dates being recorded in different formats (e.g., MM/DD/YYYY vs. YYYY-MM-DD) or numeric columns with inconsistent decimal separators.
- **Solution**: Data normalization techniques were applied to standardize formats across the dataset, ensuring consistency for analysis.

---

#### 2. **Google BigQuery Dataset Quality Assessment**

Google BigQuery datasets, especially those from public data sources such as Google Analytics, often come with high-quality, structured data. However, there are still potential challenges and areas to assess for quality.

**a. Missing or Incomplete Data**:
- **Problem**: Some records might have missing values for important fields such as session duration, transaction revenue, or transaction IDs. This can impact the completeness of analysis and aggregation.
- **Solution**: BigQuery has built-in functions to handle missing data (e.g., `IFNULL()` or `COALESCE()`). In cases where missing data was found to be frequent or problematic, the rows were either removed or imputed with default values such as 0 or average values.

**b. Data Consistency Across Tables**:
- **Problem**: In the case of linking different BigQuery tables (such as session data and product data), ensuring that IDs match correctly across multiple tables was critical. Mismatches could result in incomplete joins or inaccurate metrics.
- **Solution**: Data validation steps were implemented to ensure that session and transaction IDs were consistent across tables. We used SQL joins and filter conditions to ensure accurate linking between datasets.

**c. Data Granularity**:
- **Problem**: Some Google Analytics data was aggregated at different granularities, such as daily, weekly, or session-based, making it challenging to compare across different data sources.
- **Solution**: Granularity issues were handled by transforming and aggregating data into the appropriate levels (e.g., summing up daily revenue into monthly totals) before analysis.

**d. Large Dataset Performance Issues**:
- **Problem**: Working with large datasets in BigQuery can result in slow query performance, especially when dealing with very large tables (e.g., millions of rows).
- **Solution**: Query optimization techniques, such as using partitioning, filtering early in the query, and limiting data extraction, were employed to speed up the data retrieval process.

**e. Data Duplication**:
- **Problem**: Duplicate records, especially in high-volume sessions or transaction data, could lead to overestimating certain metrics (e.g., total transaction revenue or user count).
- **Solution**: Deduplication steps were performed during the data extraction process using SQL `DISTINCT` clauses or by eliminating duplicate entries based on unique identifiers like `transaction_id` or `session_id`.

---

#### 3. **Overall Data Quality Strategy**

To ensure the integrity of the analysis and subsequent results, the following general strategies were applied across both datasets:

- **Data Profiling**: Regular data profiling was conducted to identify issues such as missing values, duplicates, or incorrect data types.
- **Data Validation**: Data validation steps were implemented to check the accuracy and consistency of key fields (e.g., revenue, transaction ID).
- **Error Handling**: Logic errors, discrepancies, and outliers were identified and handled through manual inspection, data cleaning techniques, and custom rules.
- **Data Normalization**: Standardization of formats, such as date formats and currency symbols, ensured consistency across both datasets.
- **Missing Data Imputation**: Missing values were imputed with appropriate values, such as 0 for revenue or session time, or using the mean/median where applicable.
  
By following these steps, the data was cleaned and transformed into a reliable format suitable for analysis, ensuring the quality and accuracy of the final results. This comprehensive data quality assessment ensures that the data used for analysis is clean, consistent, and reliable, allowing for accurate and actionable insights.

## Data Dictionary

## Initial Data Exploration Findings