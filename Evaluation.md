## Evaluation of Model Performance Against Business Objectives

- **K-means Clustering**
  - The customer segmentation model’s performance aligns with our business objectives by identifying distinct customer groups based on purchasing behavior and engagement metrics, which allows for targeted marketing strategies. By associating each of the four k-means clusters with specific marketing channels (e.g., organic, CPC, referrals), the model supports more cost-effective and personalized marketing approaches. This segmentation strategy also helps improve customer satisfaction and retention by tailoring engagement efforts, hence driving higher revenue and meeting the objective of maximizing profitability.

## Limitations of Current Approach

- **Feature selection and scalability** - The model may not incorporate all relevant factors influencing customer behavior, such as social media activity or competitor pricing. This could result in less accurate segments. Additionally, k-means may struggle to scale with larger datasets or more complex, non-linear relationships in the data.

## Potential Improvements

- Incorporate additional data sources such as website behavior, engagement with specific marketing campaigns, and external factors like social media trends or economic indicators. This could provide a deeper insight and improve the dimensionality, richness, and accuracy of the segmentation.

- Advanced methods can be employed to supplement our analysis, such as hierarchical clustering, DBSCAN, or Gaussian Mixture Models (GMM) to handle non-linear relationships in the data. Neural networks can be used to support predictive modeling and adaptive control. Furthermore, natural language processing and time series analysis could improve the model’s ability to capture complex and dynamic patterns in data. Autoencoders can also be used to predict customer behaviour, sales, and customer churn. This is particularly useful for anomaly detection as their ability to learn data representations and reconstruct inputs can be tapped upon.

- Perform sentiment analysis on customers’ reviews using NLP tools (e.g. NLTK, spaCy) to preprocess text. Combining sentiment scores with customer segments can reveal which groups are most or least satisfied, hence help redirect retention efforts where needed.
