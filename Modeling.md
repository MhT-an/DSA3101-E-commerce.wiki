## Modeling Techniques Considered

- **K-Means Clustering**
- **Prophet Model**

## Model Selection Criteria

- **K-Means clustering**:
  - **Criteria**: K-Means clustering was selected to categorize products based on their descriptions. The goal was to group similar products together, allowing for better analysis of demand, price elasticity, and competition. The optimal number of clusters was determined using the Elbow Method, ensuring effective categorization without overfitting.

- **Prophet Model**:
  - **Accuracy**: Prophet was chosen for its high accuracy in time series forecasting, especially with seasonal data.
  - **Handling of missing data**: Handles gaps in data effectively, making it robust for our dataset.
  - **Ease of use**: Provides an intuitive API and requires less preprocessing.

## Description of the Chosen Models

- **K-Means clustering**:
  - An unsupervised machine learning algorithm used to group similar items into clusters based on feature similarity.
  - Subgroup A, Question 1: It was coupled with principal component analysis to segment customers based on their purchasing behaviour, hence allowing us to attribute traits to each group and recommend targetted strategies accordingly. (Ervin)
  - Subgroup B, Question 2: It was applied to categorize products into distinct groups based on their descriptions, enabling a deeper understanding of product similarities and facilitating demand analysis by category. (Arushi)

- **Prophet Model**:
  - A forecasting tool developed by Facebook, designed for time series data. Able to capture seasonality and holiday effects.
  - Applied in Subgroup B, Question 1 (Raihan)

## Model Performance Metrics and Interpretation

- **K-means Clustering**:
  - **Silhouette Score**: This metric was used to assess how well-separated the clusters are. A higher score indicates better-defined clusters.
  - **Interpretation**: A high silhouette score indicates that the product clusters are well-defined and the grouping is meaningful. It ensures that products within the same cluster share similar characteristics.

- **Prophet Model**:
  - **Plotting of Seasonal Component**: To visualize how Prophet interprets the seasonality.
  - **Compare with Observed Seasonality**: Overlay the seasonal pattern from Prophet with observed data to see if it aligns with actual seasonal peaks and troughs.
  - **Interpretation**: Prophet model performs best with time series that have strong seasonal effects and several seasons of historical data. Since the dataset lacked several seasons, some bias correction was applied to resolve misleading trends. The end result saw seasonality captured and aligned nicely with observed pattern.