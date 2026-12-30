Brazilian E-Commerce Data Engineering Project

An end-to-end data engineering project using the Brazilian E-Commerce (Olist) dataset, Python, Pandas, and Medallion Architecture.

Project Overview

This project demonstrates how raw e-commerce data can be transformed into structured, business-ready analytical datasets using a Medallion Architecture.

The pipeline follows four main data layers:

Raw: Original source datasets.
Bronze: Initial ingestion of source data.
Silver: Data cleaning, standardization, and transformation.
Gold: Business-ready analytical datasets organized using dimensional modeling.

A dedicated validation notebook evaluates the quality, consistency, and reliability of the Gold layer.

Architecture
text
                 Olist E-Commerce Dataset
                           |
                           v
                     RAW LAYER
                           |
                           v
                    BRONZE LAYER
                    Data Ingestion
                           |
                           v
                    SILVER LAYER
               Cleaning and Transformation
                           |
                           v
                     GOLD LAYER
                Dimensional Data Modeling
                           |
                           v
                  GOLD VALIDATION
                 Data Quality Checks
                           |
                           v
                Validation Reports

Technology Stack
Technology	Purpose
Python	Programming language
Pandas	Data manipulation and transformation
NumPy	Numerical operations
Jupyter Notebook	Development and execution
VS Code	Development environment
Git	Version control
GitHub	Source code hosting
Project Structure
text
Brazilian-Ecommerce-Data-Engineering/
│
├── .gitignore
├── README.md
├── requirements.txt
│
├── 01_data_exploration.ipynb
│
├── notebooks/
│   ├── 02_bronze_ingestion.ipynb
│   ├── 03_silver_transformation.ipynb
│   ├── 04_gold_development.ipynb
│   └── 05_gold_validation.ipynb
│
├── Data/
│   ├── raw/
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── scripts/
├── sql/
└── dashboards/


Note: Dataset files are excluded from the public GitHub repository. Users must obtain the source data separately.

Project Workflow
01 - Data Exploration
Understand the source datasets.
Inspect schemas and data types.
Identify missing values and duplicates.
Explore relationships between datasets.
02 - Bronze Ingestion
Ingest original source datasets.
Store data in the Bronze layer.
Preserve the initial dataset structure.
03 - Silver Transformation
Clean and standardize datasets.
Handle missing values.
Transform data types.
Prepare datasets for analytical modeling.
04 - Gold Development
Build dimension tables.
Create fact tables.
Develop a bridge table.
Implement dimensional data modeling.
05 - Gold Validation
Validate schemas and primary keys.
Check referential integrity.
Validate business rules.
Reconcile fact tables.
Validate date relationships.
Generate data quality reports.
Gold Layer Data Model

The Gold layer contains 11 analytical datasets.

Dimension Tables

dim_customers
dim_date
dim_geolocation
dim_orders
dim_products
dim_reviews
dim_sellers

Fact Tables

fact_order_items
fact_payments
fact_sales

Bridge Table

bridge_review_orders
Gold Layer Validation Results

The validation notebook executed 54 data quality checks.

Metric	Result
Total checks	54
Passed	51
Failed	3
Pass percentage	94.44%
Identified Data Quality Issues

Three unresolved issues were identified:

Two payment records contain zero installment values.
1,359 orders have approval timestamps later than carrier handover timestamps.
23 orders have customer delivery timestamps earlier than carrier handover timestamps.

These exceptions were documented and exported for further investigation.

No source records were deleted or modified during validation.

Generated Validation Reports
gold_validation_report.csv
gold_validation_issues.csv
gold_data_quality_exceptions.csv

These reports are generated locally and are not included in the public repository.

Getting Started
1. Clone the repository
bash
git clone https://github.com/mrunmayee2605/Brazilian-Ecommerce-Data-Engineering.git

2. Navigate to the project
bash
cd Brazilian-Ecommerce-Data-Engineering

3. Create a virtual environment
bash
python -m venv venv

4. Activate the environment

Windows:

bash
venv\Scripts\activate

5. Install dependencies
bash
pip install -r requirements.txt

6. Obtain the source dataset

Download the Brazilian E-Commerce Public Dataset by Olist and place the original CSV files in the appropriate local data directory.

The expected directory structure is:

text
Data/
├── raw/
├── bronze/
├── silver/
└── gold/

7. Execute the notebooks

Run the notebooks in numerical order, starting with data exploration and ending with Gold validation.

Future Improvements

Potential extensions to this project include:

PostgreSQL integration for analytical storage.
PySpark for distributed data processing.
Apache Airflow for workflow orchestration.
Docker for environment management.
Power BI for business intelligence dashboards.

These are planned learning and development opportunities, not currently implemented pipeline features.

Author

Brazilian E-Commerce Data Engineering Project

Developed as a practical data engineering portfolio project using Python and Medallion Architecture.

GitHub Repository:

https://github.com/mrunmayee2605/Brazilian-Ecommerce-Data-Engineering