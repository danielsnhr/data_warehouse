# Results & Limitations

The warehouse works end to end and is documented. It is a learning-scale project, so a few real-world features were left out on purpose.

## What was delivered

- **6 source CSV files** from 2 systems loaded into **6 Bronze** and **6 Silver** tables
- **3 Gold views** (2 dimensions, 1 fact) in a star schema
- **2 stored procedures** (`load_bronze`, `load_silver`) with error handling and load timing
- **SQL quality checks** for Silver and Gold
- **Documentation:** architecture diagram, data flow / lineage diagram, data integration diagram, data model diagram, data catalog

## Tradeoffs made on purpose

| Choice | Benefit | Cost |
|---|---|---|
| Full load (truncate + insert) | Simple, fast, easy to debug | Does not scale to very large tables |
| No history (overwrite) | Matches the requirement; simpler model | Past prices and changes are lost |
| Gold as views | No extra load process; always current | Recomputed on every query |
| Current products only | One row per product | Cannot analyze price history |
| Star schema over snowflake | Easy to query and report on | Some repeated data in dimensions |

## Limitations

- Data is small and runs on a local SQL Server, so load times are under 1 second and say little about real-world performance.
- Some cleaning rules (e.g. how to fix sales amounts) are assumptions that would normally be confirmed with the business owner.
- Errors are printed to the output, not stored in a logging table.
- The pipeline is run manually, not scheduled.
- Quality checks are run by hand, not automated after each load.

## Possible improvements

- Incremental loads instead of full reloads
- A logging table for load history and errors
- Historical tracking of changing records (SCD Type 2)
- Scheduled runs and automated test checks
- An analytics layer on top (exploratory analysis, KPI reporting)

<p align="center">
  <a href="https://github.com/danielsnhr/data_warehouse">
    <img src="https://img.shields.io/badge/←%20Return%20to%20Menu-181717?style=for-the-badge&logo=github&logoColor=white" alt="Return to Menu">
  </a>
</p>
