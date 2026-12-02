# Architecture & Design Decisions

Sales data arrives messy from two separate systems. I built a data warehouse that cleans it in three stages, so analysts get one trustworthy place to build reports.

## The problem

Sales data lived in two source systems (**CRM** and **ERP**) as CSV files. Without a warehouse, each analyst would extract and clean data by hand, which causes:

- Slow reporting (days or weeks per report)
- Conflicting numbers (each report built from data of a different age)
- Human errors in manual cleaning
- No way to combine both systems into one report

## Requirements

| Requirement | Decision |
|---|---|
| Data sources | 2 systems (CRM, ERP), 6 CSV files |
| Data quality | Clean issues before analysis |
| Integration | Merge both sources into one analytics-friendly model |
| Scope | Latest data only, no history tracking |
| Documentation | Data model diagram and data catalog for business users |

## Decision 1: Data warehouse (not data lake, lakehouse or data mesh)

The data is fully structured and the goal is reporting and BI. A warehouse is the simplest option that fits. A lake or lakehouse adds flexibility this project does not need.

## Decision 2: Medallion architecture (Bronze → Silver → Gold)

I compared four ways to build a warehouse (Inmon, Kimball, Data Vault, Medallion). I chose **Medallion** because it is easy to understand and keeps the raw data for troubleshooting.

```mermaid
flowchart LR
    A[CRM files] --> B[(Bronze<br/>raw data)]
    C[ERP files] --> B
    B --> D[(Silver<br/>clean data)]
    D --> E[(Gold<br/>business-ready)]
    E --> F[BI, SQL analysis, ML]
```

| | Bronze | Silver | Gold |
|---|---|---|---|
| **Purpose** | Raw data, untouched | Clean, standardized data | Business-ready data |
| **Object type** | Tables | Tables | Views |
| **Load method** | Full load (truncate + insert) | Full load (truncate + insert) | None (views are virtual) |
| **Transformations** | None | Cleaning, standardizing | Integration, business rules |
| **Data model** | Same as source | Same as source | Star schema |
| **Audience** | Data engineers | Engineers, analysts | Analysts, business users |

## Key principle: separation of concerns

Each layer has one job, and no job is duplicated. Cleaning happens only in Silver, business logic only in Gold, and source data always lands in Bronze first. This keeps the pipeline easy to debug and maintain.

## Naming conventions (set before coding)

- `snake_case`, English, no SQL reserved words
- Bronze and Silver: `<source>_<entity>` (e.g. `crm_cust_info`)
- Gold: `<type>_<entity>` (e.g. `dim_customers`, `fact_sales`)
- Surrogate keys end in `_key`; engineer-added columns start with `dw_`
- Stored procedures: `load_<layer>`

<p align="center">
  <a href="https://github.com/danielsnhr/data_warehouse">
    <img src="https://img.shields.io/badge/←%20Return%20to%20Menu-181717?style=for-the-badge&logo=github&logoColor=white" alt="Return to Menu">
  </a>
</p>
