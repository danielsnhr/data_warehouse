# ETL Pipeline

 Every run, the pipeline copies the raw files into the database, cleans them, and rebuilds the final tables. One command per layer, with timing and error messages built in.

## Pipeline design choices

| Step | Choice |
|---|---|
| Extraction | Pull, full extraction, from CSV files |
| Processing | Batch (scheduled), not streaming |
| Load method | Full load: truncate table, then insert |
| History | None (overwrite with latest data) |

## How data moves

```mermaid
flowchart LR
    A[CSV files] -->|BULK INSERT| B[Bronze tables]
    B -->|clean + standardize| C[Silver tables]
    C -->|join + model| D[Gold views]
```

1. **Bronze load** (`load_bronze`): `TRUNCATE` each table, then `BULK INSERT` from the CSV. No changes to the data.
2. **Silver load** (`load_silver`): `TRUNCATE`, then `INSERT` the cleaned result of each Bronze table.
3. **Gold**: views that read from Silver. No load step needed.

Run order: `EXEC bronze.load_bronze;` then `EXEC silver.load_silver;`

## Engineering details

- **Stored procedures** wrap each layer so a full refresh is a single command.
- **Error handling:** `TRY...CATCH` prints the error message, number and state.
- **Monitoring:** each table and each batch prints its load duration.
- **Metadata column:** every Silver table has `dw_create_date` (default `GETDATE()`), showing when each row was loaded, to help trace issues.
- **Repeatable:** truncating before inserting means re-running never creates duplicates.

## Transformations performed in Silver

| Type | Example |
|---|---|
| Remove duplicates | Keep the newest record per customer (`ROW_NUMBER` by create date) |
| Trim spaces | Names with leading or trailing spaces |
| Standardize codes | `M`/`F` → `Male`/`Female`; `S`/`M` → `Single`/`Married` |
| Handle missing values | `NULL` → `n/a`; missing cost → `0` |
| Derive columns | Category ID and product key split from one combined key |
| Fix data types | Integer dates (`20130115`) → real `DATE` |
| Fix invalid data | Future birth dates set to `NULL`; sales recalculated when wrong |
| Enrich data | Product end date rebuilt using `LEAD()` |

<p align="center">
  <a href="https://github.com/danielsnhr/data_warehouse">
    <img src="https://img.shields.io/badge/←%20Return%20to%20Menu-181717?style=for-the-badge&logo=github&logoColor=white" alt="Return to Menu">
  </a>
</p>
