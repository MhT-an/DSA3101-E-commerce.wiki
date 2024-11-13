## Instructions to Run Docker Container

Our project involves the containerization of an interactive dashboard to present key findings.

To build the dashboard app, 
1. Build the image by running `docker build -t dashboard-app:1.0` in the root directory.
2. Build the container by running `docker run -p 127.0.0.1:8050:8050 dashboard-app:1.0` in the root directory.
3. Navigate to http://127.0.0.1:8050

## Monitoring and Maintenance