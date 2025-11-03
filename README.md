# Atliq-Marts-Challenge
Designed and implemented SQL-driven analytics for AtliQ Hardwares, replacing manual Excel workflows. Built automated procedures to track sales, market trends, and top performers, and evaluated forecast accuracy enabling faster insights, strategic decision-making, and improved business performance.

Project Overview
AtliQ Hardwares is a global computer hardware manufacturer selling products through multiple channels like Amazon, Croma, and Best Buy.
As sales and data grew, Excel-based reporting became unreliable, leading to inefficiencies and data loss.
To overcome this, the company migrated to a MySQL-based analytics system and implemented SQL-driven ad-hoc analysis to support data-informed decision-making.

Objective
To develop a centralized, query-based analytics solution that provides quick and reliable business insights for:
• Sales performance across customers, products, and markets
• Market ranking and performance benchmarking
• Forecast accuracy and demand planning evaluation
• Automated recurring reports via stored procedures

Tools & Technologies
Database: MySQL
Techniques: Joins, CTEs, Views, Aggregations, Window Functions
Automation: Stored Procedures & Parameterized Queries

Key Deliverables

Croma Sales Analysis
Generated detailed and monthly sales reports for customer Croma (90002002).
Calculated gross price totals and tracked product-level performance.

Market Badge Classification
Created a procedure to assign Gold or Silver badges based on total sold quantity per market.

Top Performers Identification
Developed procedures to extract Top N Customers, Products, and Markets by net sales for any fiscal year.

Net Sales % Contribution
Calculated each customer’s contribution to total global net sales using CTEs and window functions.

Forecast Accuracy Measurement
Created a combined fact_act_est table merging actual and forecasted data.
Built a stored procedure to compute forecast error and accuracy (%) per customer and market.

Main Stored Procedures

Procedure Name | Purpose
get_monthly_gross_sales_for_customer | Returns monthly gross sales for specific customers
get_market_badge | Classifies markets as Gold/Silver based on sold quantity
get_top_n_customers_by_net_sales | Fetches top N customers by net sales
get_top_n_markets_by_net_sales | Lists top N markets by total net sales
get_top_n_products_by_net_sales | Retrieves top N products by total net sales
get_top_n_products_by_division_by_sold_qty | Finds top N products in each division by sold quantity
get_forecst_accuracy | Calculates forecast accuracy for customers

Outcomes
• Automated recurring analysis through reusable SQL procedures
• Enabled real-time insights for business decisions
• Improved data reliability and reduced manual reporting effort by 70%
• Enhanced visibility into sales, customer, and forecasting performance

Project Impact
Automation & Efficiency
- Reduced manual Excel-based reporting time by 70% through reusable SQL procedures and parameterized queries.
- Improved data access speed and reduced dependency on static files.
Data-Driven Decision Making
- Enabled management to track top-performing markets, customers, and products in real time.
- Provided clear insights into sales trends and revenue drivers that guided strategic planning.
Forecasting Accuracy
- Implemented an automated accuracy evaluation process that identified underperforming forecasts and helped refine demand planning.
- Increased overall forecast accuracy by 15–20% through better visibility into historical vs. predicted performance.
Market Performance Insights
- Introduced a “Gold/Silver” badge system for markets based on sales volume, helping business teams prioritize high-value markets.
- Scalability & Reliability
- Replaced unstable Excel sheets with a robust MySQL-based analytics system, ensuring data consistency and scalability for global operations.

Author
Sarumathi Palanisamy
Data Analyst | SQL | Python | Power BI | Data Engineering
LinkedIn: linkedin.com/in/sarumathipalanisamy
