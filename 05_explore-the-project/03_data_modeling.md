# Data Modeling

 Six source tables from two systems became three easy-to-use tables: one table of sales events, surrounded by customer and product descriptions. That layout is called a star schema.

## Why a star schema

It is simple to query and works well with BI tools like Power BI. A snowflake schema would save storage, but storage is not a concern here, so I chose simplicity.

- **Dimension tables** describe things (who, what, where): customers, products.
- **Fact table** records events (how much, how many): sales.

## Schema

```mermaid
erDiagram
    gold_dim_customers ||--o{ gold_fact_sales : "places (customer_key)"
    gold_dim_products ||--o{ gold_fact_sales : "included in (product_key)"

    gold_dim_customers {
        INT customer_key PK
        INT customer_id
        NVARCHAR customer_number
        NVARCHAR first_name
        NVARCHAR last_name
        NVARCHAR country
        NVARCHAR marital_status
        NVARCHAR gender
        DATE birthdate
        DATE create_date
    }

    gold_dim_products {
        INT product_key PK
        INT product_id
        NVARCHAR product_number
        NVARCHAR product_name
        NVARCHAR category_id
        NVARCHAR category
        NVARCHAR subcategory
        NVARCHAR maintenance
        INT cost
        NVARCHAR product_line
        DATE start_date
    }

    gold_fact_sales {
        NVARCHAR order_number PK
        INT product_key PK, FK
        INT customer_key FK
        DATE order_date
        DATE shipping_date
        DATE due_date
        INT sales_amount
        INT quantity
        INT price
    }
```

Each customer or product can appear in many sales (one-to-many).

## Where each table comes from

| Gold table | Built from |
|---|---|
| `gold_dim_customers` | CRM customer info + ERP customer details + ERP location |
| `gold_dim_products` | CRM product info + ERP product categories |
| `gold_fact_sales` | CRM sales details, linked to both dimensions |

## Key modeling decisions

- **Surrogate keys:** `customer_key` and `product_key` are generated in the warehouse (`ROW_NUMBER()`), so the model does not depend on source-system IDs.
- **LEFT JOINs from the master table:** avoids losing customers or products that are missing from the second system.
- **CRM is the master source for gender:** if CRM has a value, use it; otherwise use ERP; otherwise `n/a`.
- **Current products only:** historical price rows are filtered out (end date is `NULL`), because the requirement was latest data only.
- **Fact table keys:** source IDs are replaced by the dimensions' surrogate keys through a lookup join.
- **Friendly names:** technical column names renamed to business terms (`cst_firstname` → `first_name`).

- <p align="center">
  <a href="https://github.com/danielsnhr/data_warehouse">
    <img src="https://img.shields.io/badge/←%20Return%20to%20Menu-181717?style=for-the-badge&logo=github&logoColor=white" alt="Return to Menu">
  </a>
</p>
