## Modeling Techniques Considered

- **K-Means Clustering**
- **Prophet Model**

## Model Selection Criteria

- **K-Means clustering**
  - **Criteria (customer segmentation)**: After performing PCA and leveraging its results together with k-means clustering to develop a customer segmentation model, the goal was to have more than 80% of the variance explained, which was accomplished when we reduced to 3 dimensions. This was done after standardising the data before using z_score scaling method.
  - **Criteria (product categorization)**: K-Means clustering was selected to categorize products based on their descriptions. The goal was to group similar products together, allowing for better analysis of demand, price elasticity, and competition. The optimal number of clusters was determined using the Elbow Method, ensuring effective categorization without overfitting.

- **Prophet Model**
  - Prophet was chosen for its high accuracy in time series forecasting, especially with seasonal data
  - Handles missing data effectively
  - Provides an intuitive API and requires less preprocessing

## Description of the Chosen Models

- **K-Means Clustering**
  - An unsupervised machine learning algorithm used to group similar items into clusters based on feature similarity.
  - Subgroup A, Question 1: It was coupled with principal component analysis to segment customers based on their purchasing behaviour, hence allowing us to attribute traits to each group and recommend targetted strategies accordingly. (Ervin)
  - Subgroup B, Question 2: It was applied to categorize products into distinct groups based on their descriptions, enabling a deeper understanding of product similarities and facilitating demand analysis by category. (Arushi)

- **Prophet Model**
  - A forecasting tool developed by Facebook, designed for time series data. Able to capture seasonality and holiday effects.
  - Applied in Subgroup B, Question 1 (Raihan)

## Model Performance Metrics and Interpretation

- **K-means Clustering**
  - **Silhouette Score** was used to assess how well-separated the clusters are - a higher score indicates better-defined clusters.
  - A high silhouette score indicates that the product clusters are well-defined and the grouping is meaningful. It ensures that products within the same cluster share similar characteristics.

- **Prophet Model**
  - Effectively used to visualize how Prophet interprets seasonality.
  - We overlaid the seasonal pattern from Prophet with observed data to see if it aligns with actual seasonal peaks and troughs.
  - Should the overlay display similar patterns, it would mean that the model is able to give an accurate forecast of future sales.