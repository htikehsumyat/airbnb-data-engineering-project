# Airbnb End-To-End Data Engineering Project | DBT + Snowflake + AWS

## 📌 Project Overview
This project demonstrates the implementation of an **end-to-end data engineering pipeline** using **AWS, Snowflake and dbt**. It follows the Medallion Architecture (Bronze, Silver, and Gold) to build a scalable data pipeline, covering data ingestion, transformation, incremental loading, dimensional modeling, and data quality testing.

## 🏗️ Architecture
The project follows the Medallion Architecture:
- Bronze Layer: Ingests and stores raw data from AWS S3 into Snowflake.
- Silver Layer: Cleans, transforms, standardizes, and validates data using dbt.
- Gold Layer: Creates analytics-ready datasets using dimensional modeling and Star Schema.

## 🛠️ Technology Stack
- Cloud Platform: AWS
- Data Warehouse: Snowflake
- Data Transformation: dbt (Data Build Tool)
- Programming Language: Python, SQL
- Storage: Amazon S3
- Version Control: Git & GitHub
- Development Environment: VS Code

## 🚀 Key Implementations
- Configured AWS S3 buckets for data storage.
- Integrated Snowflake with AWS using IAM roles and external stages.
- Built Bronze, Silver, and Gold layers using dbt.
- Developed modular dbt models and source definitions.
- Implemented incremental data loading and upsert operations.
- Used dbt Jinja functions and macros for reusable transformations.
- Built metadata-driven data pipelines.
- Designed a Star Schema dimensional data model.
- Implemented dbt snapshots for Slowly Changing Dimension (SCD) Type 2.
- Applied dbt data tests to validate data quality.
