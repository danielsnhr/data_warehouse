# SQL Data Warehouse

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge)
![T-SQL](https://img.shields.io/badge/T--SQL-0078D4?style=for-the-badge)
![Data Engineering](https://img.shields.io/badge/Data_Engineering-333333?style=for-the-badge)
![ETL](https://img.shields.io/badge/ETL-217346?style=for-the-badge)

**Reliable business decisions start with reliable data.**

When sales and customer data live in disconnected systems, reporting becomes fragmented, inconsistent, and difficult to maintain.

This project builds a SQL Server data warehouse that integrates CRM and ERP data into a centralized, analytics-ready data model using a three-layer Medallion architecture.

---

## The Problem

Sales and customer information is distributed across two source systems, CRM and ERP, with inconsistent formats, missing values, and data quality issues.

Without a standardized data pipeline, combining these sources for reporting requires repeated manual transformations, creating opportunities for errors and inconsistent results.

**The challenge:** Build a reliable data foundation that consolidates both sources, resolves data quality issues, and supports consistent business reporting.

## The Solution

Designed an end-to-end data warehouse using SQL Server, separating ingestion, transformation, and business modeling into three layers.

![Data Warehouse Architecture](Workflow-diagram.jpg)

| Layer | Responsibility |
|---|---|
| **Bronze** | Ingest raw CRM and ERP data while preserving source structure |
| **Silver** | Clean, validate, and standardize data using SQL transformations |
| **Gold** | Integrate sources into a dimensional model optimized for analytical reporting |

**Technical approach:** Batch processing, full loads, SQL stored procedures, data quality checks, and dimensional modeling.

---

## Explore the Project

1. [Architecture & Design Decisions](05_explore-the-project/01_architecture_decisions.md): Why the Medallion architecture was selected and how data flows between layers.
2. [ETL Pipeline](05_explore-the-project/02_etl_pipeline.md): How source data is ingested, transformed, and prepared for analytics.
3. [Data Modeling](05_explore-the-project/03_data_modeling.md): How CRM and ERP data is integrated into fact and dimension tables.
4. [Data Quality & Testing](05_explore-the-project/04_data_quality_testing.md): Validation rules, data quality issues, and the SQL tests used to verify results.
5. [Results & Limitations](05_explore-the-project/05_results_and_limitations.md): Final deliverables, technical tradeoffs, and opportunities for improvement.
---

## Results & Key Decisions

The final implementation is intended to deliver:

- A centralized SQL Server warehouse integrating CRM and ERP data.
- Repeatable batch-loading procedures across Bronze and Silver layers.
- Standardized customer, product, and sales data.
- A Gold-layer dimensional model supporting business analytics.
- SQL-based validation checks and documented data definitions.

**Design tradeoffs:** The pipeline uses full refreshes rather than incremental loading and does not preserve historical changes. These choices simplify the implementation but may require reconsideration as data volume and historical reporting requirements grow

## License

Licensed under the [MIT License](LICENSE).
