
Blinkit Delhi NCR - Delivery and Sales Analysis

Project Overview
Analyzed 20,000 Blinkit orders across 6 Dark Stores in Delhi NCR using Python (Pandas, Matplotlib) to identify delivery delays and sales patterns.

Problem Statement
1. Why is delivery time higher in some stores compared to others?
2. Which category generates the highest revenue during night hours?
3. Which category has the highest Average Order Value?

Dataset Details
File Name: blinkit_delhi_orders.csv
Total Orders: 20,000 Orders
Stores Covered: 6 Dark Stores (Rohini, Saket, Gurugram, Noida, Lajpat Nagar, Dwarka)
Columns: Order ID, Store, Category, Order Value, Delivery Time, Order Hour, Date

Note: This is a synthetic dataset created for learning and analysis purposes.

Tools Used
Python, Pandas, Matplotlib, Google Colab, GitHub

Key Insights

1. Delivery Bottleneck - Rohini Sector 7
Rohini store has an average delivery time of 17.5 min, while the company average is only 12 min. This is due to high order volume and fewer delivery partners in that area.

2. Night Sales Leader - Atta, Rice and Dal
Between 11 PM to 2 AM, Atta, Rice and Dal is the top selling category. This category generated Rs. 3.2 Lakh in revenue during night hours.

3. High Value Category
Atta, Rice and Dal has the highest Average Order Value of Rs. 475. Instant Food has an AOV of only Rs. 95. This means Atta-Rice customers give 5x more revenue than Instant Food customers.

Business Recommendations
1. Increase delivery partners in Rohini Store to bring delivery time down from 17.5 min to 12 min.
2. Keep full stock of Atta, Rice and Dal at night as demand is highest after 11 PM.
3. Launch combo offers on Atta, Rice and Dal to further increase the Average Order Value.

Visualizations

Store-wise Average Delivery Time
![Delivery Time](delivery.png)

Category-wise Night Sales
![Night Sales](sales.png)

Average Order Value by Category
![AOV](aov.png)

How to Run This Project
1. Download this repository
2. Upload blinkit_delhi_orders.csv in Google Colab
3. Analyze using Python and Pandas

Author
Rishav Kumar
Aspiring Data Analyst | Python | SQL | Power BI
GitHub: https://github.com/Rishav-97
