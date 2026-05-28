# Nuga Bank ETL & OLAP Data Warehouse Pipeline

## Project Overview

This project demonstrates the design and implementation of an end-to-end ETL (Extract, Transform, Load) pipeline for banking transaction analytics using PySpark and PostgreSQL.

The pipeline extracts raw banking transaction data from CSV, performs data cleaning and transformation in PySpark, models the data into an OLAP star schema, and loads the transformed warehouse tables into PostgreSQL for downstream analytics and reporting.

The project was designed to simulate a modern data engineering workflow using industry-relevant tools and best practices.

---

# Business Problem

Financial transaction datasets are often:
- large
- inconsistent
- poorly structured for analytics
- difficult to query efficiently

This project transforms raw transactional data into a structured analytical warehouse optimized for:
- reporting
- OLAP analytics
- dashboarding
- business intelligence workflows

---

# Tech Stack

- Python
- PySpark
- PostgreSQL
- JDBC
- Parquet
- Jupyter Notebook
- SQLAlchemy
- Git & GitHub

---

# Architecture

```text
Raw CSV Data
      ↓
PySpark Extraction
      ↓
Data Cleaning & Transformation
      ↓
OLAP Star Schema Modeling
      ↓
Parquet Warehouse Layer
      ↓
PostgreSQL Data Warehouse
      ↓
Analytics / BI Consumption
```

---

# Key Features

## ETL Pipeline

- Extracted banking transaction data from CSV
- Built scalable PySpark transformation workflows
- Applied datatype-aware null handling strategies
- Performed schema validation and data quality checks

## OLAP Data Warehouse Modeling

Designed and implemented a star schema consisting of:
- Fact table
- Multiple dimension tables

### Fact Table
- `fact_transactions`

### Dimension Tables
- `dim_customer`
- `dim_category`
- `dim_payment`
- `dim_transaction_type`
- `dim_date`

---

# Data Cleaning & Transformation

Implemented production-style data cleaning techniques including:
- datatype-specific null handling
- timestamp normalization
- surrogate key generation
- schema validation
- dimensional modeling

## Null Handling Strategy

| Datatype | Strategy |
|---|---|
| String Columns | Filled with `"Unknown"` |
| Numeric Columns | Filled with `0` |
| Last_Updated Columns | Filled with `current_timestamp()` |

---

# OLAP Star Schema

```text
                    dim_customer
                           |
                           |
dim_transaction_type --- fact_transactions --- dim_payment
                           |
                           |
                     dim_category
                           |
                           |
                        dim_date
```

---

# Data Storage Strategy

| Layer | Format |
|---|---|
| Raw Layer | CSV |
| Transformed Layer | Parquet |
| Warehouse Layer | PostgreSQL |

Parquet was used for transformed outputs to improve:
- compression
- schema preservation
- Spark query performance
- analytical efficiency

---

# PostgreSQL Warehouse Loading

The transformed dimension and fact tables were loaded into PostgreSQL using Spark JDBC integration.

Warehouse loading included:
- table overwrite strategy
- JDBC configuration
- environment variable management using `.env`
- modular warehouse loading logic

---

# Project Structure

```text
NUGA_BANK/
│
├── dataset/
│   ├── raw/
│   └── transformed/
│
├── drivers/
│   └── postgresql-42.7.3.jar
│
├── notebooks/
│   └── etl_pipeline.ipynb
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

---

# Key Data Engineering Concepts Demonstrated

- ETL Pipeline Development
- PySpark Transformations
- Data Cleaning
- Dimensional Modeling
- Star Schema Design
- OLAP Warehousing
- JDBC Integration
- PostgreSQL Loading
- Parquet Data Storage
- Surrogate Key Generation
- Environment Variable Management
- Git Version Control

---

# Future Improvements

Potential future enhancements include:
- Apache Airflow orchestration
- Incremental loading strategies
- Slowly Changing Dimensions (SCD Type 2)
- Docker containerization
- Cloud storage integration (AWS S3 / Azure Data Lake)
- Power BI dashboard integration

---

# Author

Chukwuemeka Nwankwo

Aspiring Data Engineer focused on building scalable ETL pipelines, modern data warehouse solutions, and analytics-ready data platforms.