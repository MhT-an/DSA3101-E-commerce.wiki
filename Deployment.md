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

#### Landing Page
![Screenshot 2024-11-14 at 11 32 10 PM](https://github.com/user-attachments/assets/5ba83f2b-e203-46f9-9165-2492c6eb0efd)
