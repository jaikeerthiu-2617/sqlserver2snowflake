# SQL Migration Agent

Automates SQL Server to Snowflake migration workflows using a LangGraph multi-agent pipeline, dbt model generation, validation, and advisory data comparison.

## Repository Scope

This is a public showcase repository. It intentionally keeps the production implementation, credentials, generated metadata, dbt artifacts, and runtime logs out of git.

For private implementation access, architecture discussions, interview walkthroughs, or client collaborations, contact:

- Email: jaikeerthiu@gmail.com
- LinkedIn: https://www.linkedin.com/in/jaikeerthiu/

## Demo

Demo video link: https://www.loom.com/share/ef5b729feb8f4439936e351d776c78ef

The recommended demo target is `fact_transactions`, because it shows a realistic fact-table migration with multiple upstream models, a join, business rules, filtering, incremental dbt configuration, and downstream validation.

## The Problem

Migrating one fact table manually usually means:

- Reading stored procedures and lineage by hand
- Recreating transformation logic in dbt
- Mapping SQL Server semantics to Snowflake SQL
- Debugging dbt build and test failures
- Comparing legacy and migrated outputs
- Repeating the same process for every target table

That can easily become a multi-week effort for a single high-value fact table.

## What This Project Does

In the private runnable project, the terminal entry point is:

```powershell
python main.py
```

The agent then:

- Discovers upstream SQL Server tables and procedures
- Builds target-specific lineage and execution order
- Parses SQL Server procedure logic into structured metadata
- Generates Snowflake-ready dbt staging and mart models
- Pauses for a human review gate before validation
- Runs dbt debug, parse, run, test, and source checks
- Compares SQL Server and Snowflake outputs with advisory reports
- Applies conservative fix loops when validation issues are detected

The current showcase focuses on `fact_transactions`.

## What It Demonstrates

| Capability | What the project does |
| --- | --- |
| Metadata extraction | Pulls SQL Server schemas and stored procedures into JSON/SQL metadata files. |
| Lineage discovery | Finds the upstream tables required for a selected target such as `fact_transactions`. |
| dbt generation | Converts staging and fact logic into dbt SQL models, YAML metadata, and tests. |
| Review gate | Pauses after generation so the user can approve or request targeted LLM edits. |
| Snowflake validation | Runs dbt debug, parse, run, test, source checks, and row-count validation. |
| Advisory comparison | Compares SQL Server and Snowflake outputs with row, column, sample, and aggregate checks. |
| Auto-fix loop | Applies conservative rule-based fixes and optional LLM review for dbt issues. |
| Optional orchestration | Emits Airflow workflow metadata for generated dbt model order. |

## Architecture

```mermaid
flowchart LR
    A[SQL Server tables and procedures] --> B[Metadata extraction]
    B --> C[Classification and lineage]
    C --> D[Target build order]
    D --> E[Procedure parser]
    E --> F[dbt model generator]
    F --> G[Human review gate]
    G --> H[dbt run and test in Snowflake]
    H --> I[SQL Server vs Snowflake comparison]
    I --> J[Reports and optional fix loop]
```

Detailed architecture notes live in [architecture.md](architecture.md). Sanitized demo examples live in [examples.md](examples.md).

## Private Implementation Layout

The private project uses this structure:

```text
agent/                 LangGraph workflow, review gate, LLM helpers, and fix loop
ai/                    Prompting notes and design rules for agent behavior
dbt_project/           Generated dbt project for Snowflake models and tests
metadata/              Extracted schemas, procedures, lineage, parsed logic, and build order
scripts/               Extraction, parsing, generation, validation, and comparison scripts
airflow/               Optional generated Airflow workflow/DAG output
main.py                Terminal entry point for the showcase
```

Generated runtime folders such as `logs/`, `dbt_project/target/`, `dbt_project/logs/`, `__pycache__/`, and local vector memory are ignored.

## Local Demo Setup

The public repo is documentation-first. The following setup applies to the private runnable project used for the recorded demo.

1. Create and activate a virtual environment.

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

2. Configure SQL Server connection values if your local setup differs from the defaults.

```powershell
$env:SQLSERVER_DRIVER="ODBC Driver 17 for SQL Server"
$env:SQLSERVER_SERVER="DESKTOP-2PP6VSI\SQLEXPRESS"
$env:SQLSERVER_DATABASE="BANKING_DB"
$env:SQLSERVER_SCHEMA="dbo"
```

3. Configure the dbt Snowflake profile at `~/.dbt/profiles.yml`.

```yaml
sqlserver_migration:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: "<account>"
      user: "<user>"
      password: "<password>"
      role: "<role>"
      warehouse: "<warehouse>"
      database: DEV_DB
      schema: MARTS
```

4. Run the terminal showcase.

```powershell
python main.py
```

Choose `1. dbt code gen`, enter `fact_transactions`, review the generated files, then approve the dbt validation step.

## Example Output

After a successful dbt generation and validation run, the CLI prints a compact summary instead of dumping the full internal state:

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

Parsed SQL logic:
  - sources: stg_transactions, stg_accounts
  - joins: 1
  - filters: 1
  - derived columns: 3
  - aggregations: 0
```

## Showcase Plan

| Public repo | Private repo |
| --- | --- |
| README, architecture diagram, sanitized examples, screenshots, demo video link | Actual implementation, metadata, generated dbt code, and credentials-free configs |
| Explain the workflow and technical decisions | Keep runnable code and local environment details private |
| Use sanitized `fact_transactions` examples | Keep real extraction and validation assets private |

Suggested demo flow:

1. Open the architecture diagram and explain the migration stages.
2. Run `python main.py`.
3. Choose dbt code generation for `fact_transactions`.
4. Show generated `stg_accounts.sql`, `stg_transactions.sql`, `fact_transactions.sql`, `schema.yml`, and `sources.yml`.
5. Approve the review gate and show the final structured summary.
6. Open the comparison report if Snowflake validation produces advisory warnings.
7. Optionally show the generated Airflow workflow for `fact_transactions`.

## Notes

- Airflow output remains optional and is generated under `airflow/` for orchestration demos.
- Keep `.env`, `profiles.yml`, local logs, dbt targets, generated metadata, and vector memory out of git.
- This public repository is meant to showcase the migration design and demo narrative without exposing private implementation details.
