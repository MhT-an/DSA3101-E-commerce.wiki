## **Instructions to Run Docker Container**

Our project involves two distinct containerizations: an interactive dashboard to present key findings, and a container that runs all the notebooks used in our analysis.

To build the dashboard app, 
1. Build the image by running `docker build -t dashboard-app:1.0 .` in the root directory.
2. Build the container by running `docker run -p 127.0.0.1:8050:8050 dashboard-app:1.0` in the root directory.
3. Navigate to http://127.0.0.1:8050. You have loaded the dashboard!

To run the notebooks container,
1. Navigate to the Notebooks directory by running `cd Notebooks` in the command line.
2. Build the image by running `docker build -t notebook-service .` in the Notebooks directory.
3. Build the container by running `docker run --rm -v "$(pwd)/notebooks:/app" notebook-service`.
4. Sit back, relax, and wait for the notebooks to run with their respective outputs printed!
  - **Note:** The container may take a long time to run (up to 30 minutes) due to the volume of data processing & querying performed.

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
![image](https://github.com/user-attachments/assets/dc6238d6-538b-4810-a6d9-41c2fbe970d2)
In this tab, you can navigate your cursor to the category and stage of interest to see the proportion of customers that remain in the funnel at this stage. For this example, we illustrate that 57.4% of customers who clicked through the product lists for apparel end up checking out their items. This number is also 68.7% the amount of those who view the product details.

### Tab 2: Conversion Rate by Channel
![image](https://github.com/user-attachments/assets/3b9064c5-52e8-4598-a2f4-367478748476)
In this tab, we plot out the total amount of conversions that each marketing channel successfully makes, and for each channel drill it down further to show the proportion for each channel by category. 

We can also have a detailed look at the actual proportion each product category occupies in each channel. For example, clicking the "CPC" region in the inner circle yields the following plot:

![image](https://github.com/user-attachments/assets/8d86fa72-361a-4c00-8930-df707ff28c49)

### Tab 3: Optimising Inventory Levels
Here, you are required to select a `StockCode` from the dropdown menu
![Screenshot 2024-11-14 at 11 44 21 PM](https://github.com/user-attachments/assets/cdf7409d-caf5-4765-8a35-f81b5b4f0a8f)

If I chose `StockCode` 84879, it will look like this:
![Screenshot 2024-11-14 at 11 45 32 PM](https://github.com/user-attachments/assets/4a9a4dd7-ae38-485b-afec-717b3e57348d)

You can hover on the forecasted plot(orange line) and it will show you the 5 key components:
1. Date
2. Forecasted Sales
3. EOQ
4. Safety Stock
5. ROP

### Tab 4: Demand & Competition
Similarly, there is also a dropdown menu here where you can `Select a Product Category`. Should no category be chosen, the plots will show for **ALL** products.
![Screenshot 2024-11-14 at 11 54 22 PM](https://github.com/user-attachments/assets/8323891e-81ee-419a-9849-493a3f4449eb)

Otherwise you can choose to filter using the dropdown function. Lets take **Hot Water Bottles** as an example:
![Screenshot 2024-11-14 at 11 55 21 PM](https://github.com/user-attachments/assets/fffb1c69-7ed4-4d30-8e7e-42e2d10b0185)

For the first plot, hovering on the scatterplot will display the key features of a particular product in the **Hot Water Bottles** category. For the remaining 3 plots in the same tab, they are pretty intuitive.

### Tab 5: Peak Order Placement Periods
![Screenshot 2024-11-15 at 12 07 05 AM](https://github.com/user-attachments/assets/6b19cf04-b912-4b2a-a86a-830815943f44)

Likewise for Tab 5, plots here are intuitive and easy to comprehend.

**Feel free to play around ! ☺**


