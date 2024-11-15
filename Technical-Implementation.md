## Repository Structure
```plaintext
|   .gitattributes 
|   .gitignore
|   docker-compose.yml
|   Dockerfile
|   output.txt
|   README.md
|   requirements.txt
|   
+---data_scripts
|       app_data.py
|       cat_cleaning.py
|       cust_behaviour_loader.py
|       data_utils.py
|       Dockerfile
|       kaggle_data.py
|       subgrp_a_q3b_data.py
|       subgrp_a_q3_data.py
|       uci_data.py
|       
+---Notebooks
|   |   Dockerfile
|   |   requirements.txt
|   |   
|   +---Data_Cleaning
|   |       Customer Behavior cleaning.ipynb
|   |       UCI cleaning.ipynb
|   |    
|   +---Customer_Behavior_and_Sales_Analysis
|   |   +---A.Customer_Purchase_Trend
|   |   |       Customer Segmentation.ipynb
|   |   |       Purchase Behavior Analysis (final).ipynb
|   |   |       Purchase Behavior Analysis (OR).ipynb
|   |   |   
|   |   +---B.Churn_Rate_and_Retention_Strategies
|   |   |       Customer Churn and Retention.ipynb
|   |   |           
|   |   \---C.Marketing_Effectiveness
|   |           Campaign Impact Analysis.ipynb
|   |           ROI of Marketing Channels.ipynb
|   |              
|   \---Inventory_Management_And_Pricing_Optimization
|       +---A.Optimizing_Inventory_Levels
|       |       demandforecastmodel.ipynb
|       |       InventoryOptimisationAlgo.ipynb
|       |       
|       +---B.Pricing_Strategies
|       |       part2_final_v2.ipynb
|       |       
|       \---C.Improving_Efficiency_Of_Supply_Chain
|               q3_part1&2.ipynb
|               
\---src
        app.py
        data_utils.py
```

Each main folder contains files or subfolders dedicated to specific tasks. Below is an outline:

**data_scripts:** Contains data preparation and loading scripts.

**Data_Cleaning:** For preparing datasets.

**Notebooks:** Organized into different analysis modules.

**Customer_Behavior_and_Sales_Analysis:** Customer analysis and marketing effectiveness.

**Inventory_Management_And_Pricing_Optimization:** Inventory and pricing strategies.

**src:** Core application files.

## Dependency Management
