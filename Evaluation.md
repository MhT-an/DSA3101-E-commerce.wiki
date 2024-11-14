## Evaluation of Model Performance Against Business Objectives

- **K-means Clustering**
  - The customer segmentation model’s performance aligns with our business objectives by identifying distinct customer groups based on purchasing behavior and engagement metrics, which allows for targeted marketing strategies. By associating each of the four k-means clusters with specific marketing channels (e.g., organic, CPC, referrals), the model supports more cost-effective and personalized marketing approaches. This segmentation strategy also helps improve customer satisfaction and retention by tailoring engagement efforts, hence driving higher revenue and meeting the objective of maximizing profitability.

## Limitations of Current Approach

- **Feature selection and scalability** - The model may not incorporate all relevant factors influencing customer behavior, such as social media activity or competitor pricing. This could result in less accurate segments. Additionally, k-means may struggle to scale with larger datasets or more complex, non-linear relationships in the data.

- **Lack of Granular Customer Data** - Customer segmentation did not account for more detailed customer demographics (e.g., age, gender, income level) or psychographics (e.g., lifestyle, preferences) due to data limitation.

- **Insufficient Insights into Purchase Drivers** - The current dataset doesn’t include customer feedback or qualitative data, which could provide valuable context on why customers make purchases in certain categories or during specific times.

- **Limited Predictive Power** - The segmentation approach is based on past purchase trends, which may not be fully predictive of future behavior, especially as consumer preferences and market dynamics shift.




## Potential ImprovementsHere are some limitations of the current customer segmentation approach based on monthly sales trends and top categories in the Americas:

### Limitations of Current Approach to Customer Segmentation

1. **Lack of Granular Customer Data**:
   - **Single-Dimension Analysis**: The segmentation primarily uses purchase data by main category and month, without accounting for more detailed customer demographics (e.g., age, gender, income level) or psychographics (e.g., lifestyle, preferences).
   - **Behavioral Insights Missing**: Without data on browsing behavior, cart abandonment, and purchase frequency, it’s challenging to fully understand customer motivations and needs.

2. **Limited Geographic Scope**:
   - **Focus on Americas Only**: This segmentation is limited to the Americas, which may not accurately reflect global purchasing behavior. Regional preferences could vary, affecting the relevance of findings for international expansion or marketing.
   
3. **Over-Reliance on Seasonality**:
   - **Seasonal Bias**: By emphasizing monthly trends, the approach may overestimate the influence of seasonal promotions and holidays, potentially overlooking non-seasonal purchasing patterns.
   - **Misses Long-Term Purchase Cycles**: Focusing on monthly data can mask insights into long-term customer loyalty or repeat purchase behaviors.

4. **Static Category-Based Segmentation**:
   - **Limited Dynamic Segmentation**: The approach segments customers by broad product categories, which may be too static and miss out on cross-category purchasing trends. For example, a customer buying Electronics might also show interest in Accessories.
   - **Doesn’t Reflect Changing Preferences**: Customer preferences may evolve over time, which this category-based segmentation might not capture, leading to outdated marketing strategies.


6. **Insufficient Insights into Purchase Drivers**:
   - **Lacks Qualitative Data**: The current approach doesn’t include customer feedback or qualitative data, which could provide valuable context on why customers make purchases in certain categories or during specific times.
   - **Misses Promotion Sensitivity**: Without detailed data on discounting and promotions, the segmentation doesn’t clarify the extent to which discounts drive purchasing decisions versus intrinsic product demand.

7. **Limited Predictive Power**:
   - **Reactive rather than Predictive**: The segmentation approach is based on past purchase trends, which may not be fully predictive of future behavior, especially as consumer preferences and market dynamics shift.
   - **Misses Early Trend Detection**: Without predictive modeling, this approach may struggle to detect emerging trends, such as shifts toward sustainable products or new tech categories.

8. **Assumes Homogeneity Within Segments**:
   - **Broad Categories May Mask Diversity**: Grouping customers into large, general categories (e.g., Electronics or Apparel) assumes homogeneity, which may mask diverse preferences within each segment. This could lead to missed opportunities for niche targeting.
   - **Ignores Micro-Segments**: Potentially valuable micro-segments, such as tech enthusiasts within Electronics or fashion-forward consumers within Apparel, are not identified.




## Potential Improvements

- Incorporate additional data sources such as website behavior, engagement with specific marketing campaigns, and external factors like social media trends or economic indicators. This could provide a deeper insight and improve the dimensionality, richness, and accuracy of the segmentation.

- Advanced methods can be employed to supplement our analysis, such as hierarchical clustering, DBSCAN, or Gaussian Mixture Models (GMM) to handle non-linear relationships in the data. Neural networks can be used to support predictive modeling and adaptive control. Furthermore, natural language processing and time series analysis could improve the model’s ability to capture complex and dynamic patterns in data. Autoencoders can also be used to predict customer behaviour, sales, and customer churn. This is particularly useful for anomaly detection as their ability to learn data representations and reconstruct inputs can be tapped upon.

- Perform sentiment analysis on customers’ reviews using NLP tools (e.g. NLTK, spaCy) to preprocess text. Combining sentiment scores with customer segments can reveal which groups are most or least satisfied, hence help redirect retention efforts where needed.
