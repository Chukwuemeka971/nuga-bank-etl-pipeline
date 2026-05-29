# Nuga Bank ETL Pipeline with PySpark & PostgreSQL

## Project Overview

This project demonstrates the design and implementation of an end-to-end ETL (Extract, Transform, Load) pipeline for banking transaction analytics using PySpark and PostgreSQL.

The pipeline extracts raw banking transaction data from CSV, performs data cleaning and transformation using PySpark, models the data into a dimensional warehouse, stores transformed outputs in Parquet format, and loads the warehouse tables into PostgreSQL for analytics and reporting.

---

## Business Problem

Raw transactional data is often difficult to analyze due to:

- Missing values
- Inconsistent structures
- Lack of analytical modeling
- Poor reporting performance

This project transforms raw banking transaction data into an analytics-ready warehouse using dimensional modeling techniques.

---

## Tech Stack

- Python
- PySpark
- PostgreSQL
- JDBC
- Parquet
- SQLAlchemy
- Jupyter Notebook
- dotenv
- Git & GitHub

---

## Architecture

```text
Raw CSV Data
      ↓
PySpark Extraction
      ↓
Data Cleaning & Transformation
      ↓
Dimensional Modeling
      ↓
Parquet Storage Layer
      ↓
PostgreSQL Data Warehouse
      ↓
Analytics & Reporting
```

---

## Key Features

### Data Extraction

- Extracted raw banking transaction data from CSV files
- Automatically inferred data schema using PySpark

### Data Cleaning & Transformation

- Performed null value analysis
- Applied datatype-specific null handling
- Standardized timestamp fields
- Validated data quality after transformation

### Dimensional Modeling

Designed and implemented a star schema consisting of:

#### Fact Table

- fact_transactions

#### Dimension Tables

- dim_customer
- dim_category
- dim_payment
- dim_transaction_type
- dim_date

### Surrogate Key Generation

Generated warehouse surrogate keys using PySpark window functions (`row_number()`):

- customer_id
- category_id
- payment_id
- transaction_type_id
- transaction_id

Date keys were generated using the `yyyyMMdd` format.

### Data Standardization

- Converted all warehouse column names to lowercase
- Improved PostgreSQL compatibility
- Simplified SQL querying

### Data Storage

- Stored transformed tables as Parquet files
- Loaded warehouse tables into PostgreSQL using Spark JDBC

---

## Data Cleaning Strategy

### Null Handling

| Datatype | Strategy |
|-----------|-----------|
| String Columns | Filled with `"Unknown"` |
| Numeric Columns | Filled with `0` |
| Timestamp Columns | Filled using `current_timestamp()` |

---

## Warehouse Design

The warehouse follows a star schema design:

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

This design supports efficient analytical queries and reporting workloads.

---

## Data Storage Strategy

| Layer | Format |
|---------|---------|
| Raw Layer | CSV |
| Transformed Layer | Parquet |
| Warehouse Layer | PostgreSQL |

Parquet was selected because it provides:

- Columnar storage
- Schema preservation
- Better compression
- Improved analytical performance

---

## PostgreSQL Warehouse Loading

The transformed warehouse tables were loaded into PostgreSQL using Spark JDBC integration.

### Loaded Tables

- dim_customer
- dim_category
- dim_payment
- dim_transaction_type
- dim_date
- fact_transactions

Database credentials were managed securely using environment variables stored in a `.env` file.

---

## Project Structure

```text
NUGA_BANK_ETL_PIPELINE/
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

## Key Data Engineering Concepts Demonstrated

- ETL Pipeline Development
- PySpark Data Processing
- Data Cleaning & Validation
- Dimensional Modeling
- Star Schema Design
- Surrogate Key Generation
- Window Functions
- PostgreSQL Data Warehousing
- Spark JDBC Integration
- Parquet Data Storage
- Environment Variable Management
- Git Version Control

---

## Future Improvements

Potential future enhancements include:

- Apache Airflow orchestration
- Incremental loading strategies
- Slowly Changing Dimensions (SCD Type 2)
- Docker containerization
- Cloud deployment (AWS/Azure)
- Power BI dashboard integration

---

## Author

**Chukwuemeka Nwankwo**

Aspiring Data Engineer focused on building scalable ETL pipelines, modern data warehouse solutions, and analytics-ready data platforms.