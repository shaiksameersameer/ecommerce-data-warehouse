E-Commerce Data Warehouse

AWS Glue | Amazon Redshift | S3 | QuickSight | Python | SQL

A production-style end-to-end Data Engineering project that ingests raw sales data from Amazon S3, transforms it using AWS Glue, loads it into an Amazon Redshift Star Schema warehouse, and visualizes insights using Amazon QuickSight. The pipeline is fully automated using AWS Glue Triggers.

📌 Project Objective

Build a scalable cloud-based data warehouse to transform raw CSV sales data into analytics-ready datasets and enable stakeholders to monitor revenue trends, product performance, and growth metrics.

🏗 Architecture Overview
Raw CSV (S3)
   ↓
AWS Glue ETL
   ↓
Amazon Redshift (Star Schema)
   ↓
Materialized View
   ↓
Amazon QuickSight Dashboard
   ↓
Automated Daily Refresh (Glue Trigger)

🛠 Technologies Used
Component	Service Used
Storage	Amazon S3
ETL	AWS Glue
Data Warehouse	Amazon Redshift Serverless
Visualization	Amazon QuickSight
Scheduling	Glue Trigger
Language	Python (Glue) + SQL
📊 Data Model – Star Schema
Fact Table

fact_sales

sale_id

date_id

customer_id

product_id

region_id

quantity

unit_price

total_amount

Dimension Tables

dim_product

product_id

category

brand

price

dim_region

region_id

city

country

dim_customer

customer_id

customer_name

email

dim_date

date_id

date

month

year

🔄 ETL Pipeline

Raw CSV stored in Amazon S3

AWS Glue performs schema mapping, null handling, and transformations

Data loaded into Redshift via JDBC

Materialized view created for BI queries

Automated daily execution using Glue Trigger

⚡ Performance Optimization

Implemented Redshift sort keys

Optimized fact-dimension joins

Created materialized view for BI performance

Improved query performance by ~40%

📈 Dashboard (QuickSight)

Includes:

Total Revenue KPI

Category-wise Revenue

Monthly Revenue Trend

Product Performance Table

Month-over-Month Growth

Daily dataset refresh scheduled.

🧩 Challenges Faced

IAM permission configuration for Glue → Redshift

Handling null values & inconsistent product IDs

Optimizing Redshift distribution style

Automating end-to-end refresh

📦 Deliverables

✔ Fully automated S3 → Glue → Redshift → QuickSight pipeline
✔ Star Schema warehouse design
✔ Performance-optimized SQL
✔ Business-ready analytics dashboard
