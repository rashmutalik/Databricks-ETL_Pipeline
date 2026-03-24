# Databricks-ETL_Pipeline

## Overview
An end-to-end ETL pipeline built on Databricks that ingests, 
transforms, and stores flight data using PySpark and Delta Lake.

## Tech Stack
- Databricks (Free Edition, Serverless compute)
- PySpark
- Delta Lake / Unity Catalog
- Databricks Workflows (scheduled automation)
- Python / Spark SQL

## Pipeline Steps
1. Ingest raw CSV flight data from web into a Spark DataFrame
2. Transform data — rename columns, filter noise, cast types, add timestamps
3. Store as a managed Delta table in Unity Catalog
4. Automated daily via Databricks Workflows

## Key Concepts Demonstrated
- PySpark DataFrame API
- Spark SQL
- Delta Lake ACID transactions and time travel
- Unity Catalog managed tables
- Pipeline automation with Databricks Workflows

## How to Run
1. Create a Databricks Free Edition account at databricks.com
2. Create a new notebook and paste the code from `task1.ipynb`
3. Run all cells in order
4. Optionally schedule via Jobs & Pipelines
