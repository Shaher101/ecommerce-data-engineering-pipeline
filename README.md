# E-commerce Data Engineering Pipeline

An end-to-end data engineering project that ingests, validates, transforms, and stores e-commerce data using Python, Pandas, Microsoft SQL Server, and Apache Airflow.

## Project Overview

This project demonstrates the development of a data pipeline for an e-commerce business. It processes customer, product, order, and order-item data, applies data cleaning and validation, and prepares structured data for analytical workloads.

The project uses a layered database architecture to organize data processing and storage.

## Architecture

**Data Sources → Python ETL → SQL Server → Data Warehouse → Analytics**
<img width="1672" height="940" alt="Architecture" src="https://github.com/user-attachments/assets/1b979fda-3425-44e1-bf47-55b9d1003338" />

Apache Airflow orchestrates pipeline tasks, while Docker and Docker Compose provide a reproducible runtime environment.

## Tech Stack

- Python
- Pandas
- Microsoft SQL Server
- SQL
- Apache Airflow
- Docker and Docker Compose
- pytest
- Git and GitHub

## Key Features

- Data extraction from CSV files.
- Data cleaning and transformation using Python and Pandas.
- Structured data layers: Raw, Staging, Warehouse, and Mart.
- Data validation and quality checks.
- Rejected-record tracking and validation reporting.
- Automated workflow orchestration using Apache Airflow.
- Docker-based development environment.
- Logging and pipeline execution auditing.
- Automated tests.
<img width="1672" height="940" alt="Build Schema Step 2" src="https://github.com/user-attachments/assets/32f15870-ce59-4853-b5c4-fd9f91d945db" />

## Database Design

The database is organized into separate schemas:

- **Raw:** Stores source data.
- **Staging:** Holds intermediate processed data.
- **Warehouse:** Organizes structured data for analytical use.
- **Mart:** Supports analytical outputs.

The planned dimensional model includes:

- DimCustomer
- DimProduct
- DimDate
- FactSales

The proposed FactSales grain is one row per order item.

**Note:** The dimensional model is a design target. Only consider the fact and dimension tables implemented when they exist in the SQL scripts.

## Data Quality

The pipeline includes data quality checks for:

- Required fields and missing values.
- Duplicate identifiers.
- Data types and expected formats.
- Business rules.
- Referential integrity.

Invalid records can be tracked with rejection reasons, and pipeline executions can record processing statistics and status.

## Repository Structure

```text
data/       - Sample input data
sql/        - SQL scripts and transformations
src/        - Python ETL modules
dags/       - Airflow DAGs
tests/      - Automated tests
docs/       - Architecture and project documentation
```

## Project Screenshots

**Keep all existing screenshots and image links from the previous README here without changing their paths.**

## Getting Started

1. Install the required tools and dependencies.
2. Configure the SQL Server connection using environment variables.
3. Create the required database, schemas, and tables.
4. Load the sample data.
5. Run the ETL pipeline.
6. Execute the automated tests.
7. Start Airflow using the documented Docker configuration.

Refer to the repository configuration files and documentation for the actual setup commands.

## Testing

The project uses automated tests and data validation procedures to verify pipeline behavior and data reliability.

## Results

This section documents verified pipeline execution results, data quality metrics, SQL query outputs, and screenshots of the implemented components.

## Future Improvements

- API-based data ingestion.
- Incremental data loading.
- CI/CD using GitHub Actions.
- Cloud deployment.
- Advanced monitoring and alerting.

## Author

Shaher Hashem
