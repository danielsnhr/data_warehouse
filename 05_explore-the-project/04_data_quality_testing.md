# Data Quality & Testing

The source data had real problems: duplicates, wrong dates, bad calculations. I found each issue with a SQL check, fixed it, then re-ran the same check to prove it was gone.

## Process

1. Run quality checks on **Bronze** to find issues.
2. Write the fix in the **Silver** transformation.
3. Re-run the same checks on **Silver**. Expected result: no rows returned.
4. Test the **Gold** model for uniqueness and broken links.

## Issues found and how they were fixed

| Table | Issue found | Fix |
|---|---|---|
| CRM customers | Duplicate and null customer IDs | Keep the newest record per ID |
| CRM customers | Extra spaces in names | `TRIM` |
| CRM customers | Coded values (`M`, `F`, `S`) and nulls | Map to full words; nulls → `n/a` |
| CRM products | Cost missing | Replace `NULL` with `0` |
| CRM products | End date earlier than start date | Rebuild end date from the next record's start date |
| CRM sales | Dates stored as integers, some `0` or invalid | Convert to `DATE`; invalid → `NULL` |
| CRM sales | Sales ≠ quantity × price; null or negative values | Recalculate using business rule |
| ERP customers | `NAS` prefix on IDs prevented joins | Remove prefix |
| ERP customers | Birth dates in the future | Set to `NULL` |
| ERP customers | Gender: blanks, `F`, `M`, full words | Standardize to `Male` / `Female` / `n/a` |
| ERP location | Dash in IDs prevented joins; country codes mixed with names | Remove dash; standardize countries |

## Types of tests

| Test | What it catches |
|---|---|
| Duplicate / null primary key | Same record loaded twice |
| Unwanted spaces (`value <> TRIM(value)`) | Dirty text |
| Distinct values on low-cardinality columns | Inconsistent categories |
| Date range and order checks | Impossible or reversed dates |
| Business rule check (sales = quantity × price) | Calculation errors |
| Row count, source file vs Bronze | Data lost during load |
| Join match check (`NOT IN` against the other table) | Keys that cannot connect |
| Surrogate key uniqueness (Gold) | Duplicates after joins |
| Fact-to-dimension `LEFT JOIN ... WHERE key IS NULL` | Orphan sales with no customer or product |

Scripts: `04_tests/quality_checks_silver.sql` and `04_tests/quality_checks_gold.sql`

<p align="center">
  <a href="https://github.com/danielsnhr/data_warehouse">
    <img src="https://img.shields.io/badge/←%20Return%20to%20Menu-181717?style=for-the-badge&logo=github&logoColor=white" alt="Return to Menu">
  </a>
</p>
