## **Instructions to Run Docker Container**

Our project involves the containerization of an interactive dashboard to present key findings.

To build the dashboard app, 
1. Build the image by running `docker build -t dashboard-app:1.0` in the root directory.
2. Build the container by running `docker run -p 127.0.0.1:8050:8050 dashboard-app:1.0` in the root directory.
3. Navigate to http://127.0.0.1:8050. You have loaded the dashboard!

## **Monitoring and Maintenance**

This application should be able to be easily maintained, as data is retrieved in a rather unsophisticated fashion. 
The dashboard is simple enough for there to be possible new functionality added to it in the future.

## **Navigating the Dashboard**

### Landing Page
![Screenshot 2024-11-14 at 11 35 35 PM](https://github.com/user-attachments/assets/906c609d-774b-4ba8-b878-b621107f7c9b)

In the landing page, you will be able to see 5 tabs on the left. By default you will be in Tab 1 which is the Conversion Funnel plot. Here, you can either
 - 1. Explore this plot
 - 2. Click another tab of interest to view the plot

### Tab 1: Conversion Funnel
[abner you wanna show how your plot works? or laze]

### Tab 2: Conversion Rate by Channel
[guide]

### Tab 3: Optimising Inventory Levels
![Screenshot 2024-11-14 at 11 44 21 PM](https://github.com/user-attachments/assets/cdf7409d-caf5-4765-8a35-f81b5b4f0a8f)

Here, you are required to select a StockCode from the dropdown menu.

If I chose StockCode 84879, it will look like this
![Screenshot 2024-11-14 at 11 45 32 PM](https://github.com/user-attachments/assets/4a9a4dd7-ae38-485b-afec-717b3e57348d)

You can hover on the forecasted plot(orange line) and it will show you the 5 key components:
1. Date
2. Forecasted Sales
3. EOQ
4. Safety Stock
5. ROP

### Tab 4: Demand & Competition


### Tab 5: Peak Order Placement Periods



