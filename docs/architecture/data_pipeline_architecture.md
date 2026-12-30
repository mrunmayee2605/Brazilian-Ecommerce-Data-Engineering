# Brazilian E-Commerce Data Pipeline Architecture

## 1. Overview

This project implements a Python-based data engineering pipeline
using the Medallion Architecture (Bronze, Silver, and Gold).

The pipeline processes the Brazilian E-Commerce public dataset
provided by Olist.

The objective is to transform raw transactional data into
structured, analytics-ready datasets.

## 2. Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook
- CSV
- Git and GitHub

## 3. Pipeline Architecture

```mermaid
flowchart TD
    A["Olist Source Datasets<br/>9 CSV Files"] --> B

    subgraph Bronze["Bronze Layer - Raw Ingestion"]
        B["Notebook 02<br/>Bronze Ingestion"]
        C["Bronze CSV Datasets"]
        B --> C
    end

    subgraph Silver["Silver Layer - Transformation"]
        D["Notebook 03<br/>Silver Transformation"]
        E["Cleaned and Standardized<br/>Silver CSV Datasets"]
        D --> E
    end

    subgraph Gold["Gold Layer - Dimensional Modelling"]
        F["Notebook 04<br/>Gold Development"]
        G["Dimension Tables"]
        H["Fact Tables"]
        I["Integrated Sales Dataset"]
        F --> G
        F --> H
        F --> I
    end

    subgraph Validation["Data Quality"]
        J["Notebook 05<br/>Gold Validation"]
        K["Validation Reports"]
        L["Failed Validation Reports"]
        M["Data Quality Exceptions"]
        J --> K
        J --> L
        J --> M
    end

    C --> D
    E --> F
    G --> J
    H --> J
    I --> J

```

## 4. Pipeline Stages

### Bronze Layer
- Ingests the original Olist CSV datasets.
- Stores ingested datasets in CSV format.
- Preserves the initial source structure.

### Silver Layer
- Cleans and standardizes datasets.
- Performs data transformations.
- Prepares structured datasets for analytical modelling.

### Gold Layer
- Implements dimensional modelling.
- Creates dimension tables.
- Creates fact tables.
- Develops an integrated sales dataset.

### Data Quality Validation
- Validates Gold layer datasets.
- Identifies validation failures.
- Generates validation reports.
- Records data quality exceptions.

## 5. Project Notebooks

| Notebook | Purpose |
|---|---|
| 01 | Data Exploration |
| 02 | Bronze Ingestion |
| 03 | Silver Transformation |
| 04 | Gold Development |
| 05 | Gold Validation |

## 6. Data Storage

All datasets are organized under the Data directory:

- Data/raw/
- Data/bronze/
- Data/silver/
- Data/gold/

Large datasets are excluded from Git tracking using .gitignore.

## 7. Expected Outcome

The project demonstrates an end-to-end batch data engineering
workflow, transforming raw e-commerce data into structured,
analytics-ready datasets using Python and the Medallion Architecture.
