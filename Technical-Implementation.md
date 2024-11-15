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
|               Inventory_Efficiency_Optimisation.ipynb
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

Used python libraries can be found in `requirements.txt`

```plaintext
# Core Libraries
certifi==2024.8.30               # MPL-2.0
dash==2.18.2                     # MIT
google-cloud-bigquery==3.26.0    # Apache-2.0
google-cloud-bigquery-storage==2.27.0 # Apache-2.0
jupyter==1.1.1                   # BSD-2-Clause AND BSD-3-Clause
kaggle                           # No version specified

# Data Analysis and Visualization
matplotlib==3.9.2                # PSF-2.0
matplotlib-inline==0.1.7         # BSD-2-Clause AND BSD-3-Clause
nbconvert==7.16.4                # BSD-2-Clause AND BSD-3-Clause
numpy==2.1.3                     # BSD-2-Clause AND BSD-3-Clause
pandas==2.2.3                    # BSD-2-Clause AND BSD-3-Clause
plotly==5.24.1                   # MIT
prophet==1.1.6                   # MIT
pyarrow==18.0.0                  # Apache-2.0
python-dotenv==1.0.1             # BSD-2-Clause AND BSD-3-Clause
requests==2.32.3                 # Apache-2.0
scikit-learn==1.5.2              # BSD-2-Clause AND BSD-3-Clause
scipy==1.14.1                    # BSD-2-Clause AND BSD-3-Clause
seaborn==0.13.2                  # BSD-2-Clause AND BSD-3-Clause
ucimlrepo                        # No version specified
```
