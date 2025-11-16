E-commerce Data Warehouse (AWS Glue + Redshift + QuickSight)

A complete end-to-end Data Engineering project that ingests raw sales data from S3, transforms it using AWS Glue, loads it into an Amazon Redshift star-schema warehouse, and builds a QuickSight dashboard for business insights. The pipeline is fully automated using AWS Glue Triggers.

Project Overview

This project demonstrates an enterprise-level ETL + Data Warehouse pipeline:

1️⃣ Extract → Raw CSV sales data stored in S3
2️⃣ Transform → Glue ETL cleans + maps into fact/dimension format
3️⃣ Load → Data goes into Amazon Redshift (Fact Sales + Dimensions)
4️⃣ Model → Built a complete Star Schema
5️⃣ Visualize → QuickSight dashboard (Revenue, Category Trends, Growth)
6️⃣ Automate → Glue Trigger refreshes Redshift + QuickSight updates dashboards

Folder Structure
ecommerce-data-warehouse/
│
├── README.md
│
├── glue_script/
│   └── redshift_load_fixed.py
│
├── sql/
│   ├── create_tables.sql
│   ├── view_sales_metrics.sql
│   └── sample_queries.sql
│
├── screenshots/
│   ├── dashboard.png
│   ├── redshift_tables.png
│   ├── glue_job_success.png
│   ├── trigger.png
│   └── dataset_refresh.png
│
└── architecture/
    └── architecture.png


Technologies Used

Component	Service

Storage	    Amazon S3

ETL	         AWS Glue

Data Warehouse	 Amazon Redshift Serverless

Dashboard	     AWS QuickSight

Scheduling	    Glue Trigger

Language	     Python + SQL

Star Schema Design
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

ETL Pipeline Explanation

🔹 Input

S3 path:
s3://my-glue-input-bucket-sameer123/

🔹 Glue Script

Located at:
glue_script/redshift_load_fixed.py

Functions:

Reads raw CSV

Applies data types

Writes directly to Redshift fact_sales using JDBC

SQL Files
1. create_tables.sql

Creates all dimension + fact tables.

2. view_sales_metrics.sql

Materialized view for QuickSight:

revenue

quantity

category

month

3. sample_queries.sql

Contains:

Top category

Monthly revenue

Average order value

Visualization in QuickSight

Dashboard includes:

Total Revenue KPI

Category-wise Revenue Pie Chart

Monthly Trend Line Chart

Product Performance Table

Monthly Growth Chart

🔄 Automation Setup
Glue Trigger

Runs the ETL job daily at 10:30 AM

Loads new S3 data → Redshift

QuickSight Refresh

Dataset scheduled refresh: 10:35 AM

Ensures dashboard always stays updated

📦 Final Deliverables

✔ Fully working S3 → Glue → Redshift → QuickSight pipeline
✔ Star Schema in Redshift
✔ Automated ETL refresh
✔ QuickSight business dashboard
✔ GitHub portfolio project

🧠 What I Learned

Building an end-to-end analytical data pipeline

AWS Glue ETL best practices

Data modeling (Star Schema)

Redshift SQL performance tuning

QuickSight dashboards

Automation with Glue triggers

Portfolio-level documentation
