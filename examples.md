# Examples

These examples are sanitized around the `fact_transactions` target so they can be used in a public showcase without exposing the full private implementation.

## Input Procedure

The SQL Server stored procedure loads a transaction fact table from staged transactions and accounts.

```sql
CREATE PROCEDURE load_fact_transactions
AS
BEGIN
    TRUNCATE TABLE fact_transactions;

    INSERT INTO fact_transactions (
        txn_id,
        account_id,
        customer_id,
        branch_id,
        txn_amount,
        txn_type,
        txn_date,
        is_high_value,
        txn_month
    )
    SELECT
        t.txn_id,
        a.account_id,
        a.customer_id,
        t.branch_id,
        CASE
            WHEN t.txn_type = 'debit' THEN -t.txn_amount
            ELSE t.txn_amount
        END AS txn_amount,
        t.txn_type,
        t.txn_date,
        CASE
            WHEN t.txn_amount > 5000 THEN 1
            ELSE 0
        END AS is_high_value,
        DATENAME(MONTH, t.txn_date) AS txn_month
    FROM stg_transactions t
    JOIN stg_accounts a
        ON t.account_id = a.account_id
    WHERE t.txn_amount > 0;
END;
```

## Parsed Metadata

The parser extracts target table, source tables, joins, filters, and derived business rules into structured metadata used by the dbt generator.

```json
{
  "target_table": "fact_transactions",
  "source_tables": ["stg_transactions", "stg_accounts"],
  "materialization": "incremental",
  "unique_key": "txn_id",
  "joins": [
    {
      "type": "inner",
      "left_table": "stg_transactions",
      "right_table": "stg_accounts",
      "condition": "t.account_id = a.account_id"
    }
  ],
  "filters": [
    "t.txn_amount > 0"
  ],
  "derived_columns": [
    {
      "column": "txn_amount",
      "expression": "CASE WHEN t.txn_type = 'debit' THEN -t.txn_amount ELSE t.txn_amount END"
    },
    {
      "column": "is_high_value",
      "expression": "CASE WHEN t.txn_amount > 5000 THEN 1 ELSE 0 END"
    },
    {
      "column": "txn_month",
      "expression": "DATENAME(MONTH, t.txn_date)"
    }
  ]
}
```

## Target Build Order

The agent builds only the models needed for the selected target.

```json
[
  "stg_accounts",
  "stg_transactions",
  "fact_transactions"
]
```

## Generated dbt Model

The generated Snowflake dbt model keeps the fact table incremental, normalizes SQL Server string comparison behavior, and uses `ref()` for generated upstream models.

```sql
{{ config(materialized='incremental', unique_key='txn_id') }}

WITH joined AS (

    SELECT
        t.txn_id AS txn_id,
        t.account_id AS account_id,
        a.customer_id AS customer_id,
        t.branch_id AS branch_id,
        CASE WHEN LOWER(TRIM(t.txn_type)) = 'debit' THEN -t.txn_amount ELSE t.txn_amount END AS txn_amount,
        t.txn_type AS txn_type,
        t.txn_date AS txn_date,
        CASE WHEN t.txn_amount > 5000 THEN 1 ELSE 0 END AS is_high_value,
        TO_CHAR(t.txn_date, 'MMMM') AS txn_month
    FROM {{ ref('stg_transactions') }} t
    JOIN {{ ref('stg_accounts') }} a
        ON t.account_id = a.account_id
    WHERE t.txn_amount > 0

)

SELECT
    txn_id AS txn_id,
    account_id AS account_id,
    customer_id AS customer_id,
    branch_id AS branch_id,
    txn_amount AS txn_amount,
    txn_type AS txn_type,
    txn_date AS txn_date,
    is_high_value AS is_high_value,
    txn_month AS txn_month
FROM joined
```

## Generated Model Tests

The generated `schema.yml` includes basic integrity tests for keys required by the fact model.

```yaml
version: 2
models:
  - name: fact_transactions
    columns:
      - name: txn_id
        tests:
          - not_null
          - unique
      - name: account_id
        tests:
          - not_null
      - name: customer_id
        tests:
          - not_null
      - name: branch_id
        tests:
          - not_null
```

## Optional Airflow Workflow

For orchestration demos, the private project can emit workflow metadata that preserves the dbt dependency order.

```yaml
name: dbt_fact_transactions_workflow
final_table: fact_transactions
dag_id: dbt_fact_transactions
models_in_order:
  - stg_accounts
  - stg_transactions
  - fact_transactions
tasks:
  - id: run_stg_accounts
    command: dbt run --select stg_accounts
  - id: run_stg_transactions
    command: dbt run --select stg_transactions
  - id: run_fact_transactions
    command: dbt run --select fact_transactions
  - id: test_fact_transactions
    command: dbt test --select fact_transactions
```

## Structured CLI Summary

```text
========================================================================
dbt Code Generation Summary
========================================================================
Target table : fact_transactions
Final status : SUCCESS
dbt status   : success

Target dependency order:
  1. stg_accounts
  2. stg_transactions
  3. fact_transactions

Generated/validated models:
  1. stg_accounts
  2. stg_transactions
  3. fact_transactions

Run artifacts:
  - logs/agent_prepare.log
  - logs/agent_review.log
  - logs/phase4_validation_report.json
  - logs/table_compare_report.md
```

## Portfolio Talking Points

- The agent does not blindly convert SQL. It extracts dependencies, validates model order, and pauses for review before dbt execution.
- The fact example shows a realistic join across transactions and accounts, not just a single-table dimension load.
- The generated dbt uses `source()` for raw/existing Snowflake tables and `ref()` for models created in the current build.
- SQL Server case-insensitive comparisons are normalized with `LOWER(TRIM(...))` where needed.
- SQL Server `DATENAME(MONTH, ...)` is converted to Snowflake `TO_CHAR(..., 'MMMM')`.
- Validation checks both dbt correctness and migration confidence through advisory SQL Server vs Snowflake comparisons.
