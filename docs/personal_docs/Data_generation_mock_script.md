# Data Generation – Mock Script

## Overview
This Python script generates realistic synthetic Uber Eats marketplace data to simulate real-world operational data sources.

It creates multiple datasets required to build and test our Databricks Lakehouse platform.

## Key Features
- Generates mock customers, merchants, couriers and menu items.
- Generates orders, payments, refunds, ratings and delivery events.
- Supports incremental daily batch generation.
- Simulates historical changes for SCD Type 2.
- Introduces controlled bad records for Data Quality testing.
- Simulates schema evolution.
- Supports JSONL and CSV file formats.
- Generates a manifest file for auditing.

## Output Datasets
- Orders
- Order Items
- Payments
- Merchants
- Customers
- Couriers
- Menu Items
- Refunds
- Ratings
- Order Events
- Courier Locations
- Support Tickets

## Purpose
The generated data will be used to implement and test:

1. Bronze Layer – Incremental ingestion using Auto Loader.
2. Silver Layer – Data cleansing and quality checks.
3. Gold Layer – Fact and Dimension modelling.
4. SCD Type 2 – Historical data tracking.
5. Data Quality – Invalid record detection and quarantine.

**Note:** All generated data is synthetic and does not represent actual Uber Eats customer transactions.