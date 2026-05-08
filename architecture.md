# Architecture

The project is organized around a target table. A user selects a final table, and the agent builds only the metadata, dbt files, validation steps, and reports needed for that target.

The public showcase uses `fact_transactions` as the main example because it exercises a realistic fact-table path: two upstream staging models, a join, filters, derived business columns, incremental dbt materialization, validation, and optional orchestration output.

## Flow

```mermaid
sequenceDiagram
    participant User
    participant CLI as main.py
    participant Agent as LangGraph agent
    participant Scripts as Metadata/dbt scripts
    participant dbt as dbt + Snowflake
    participant Reports as Logs and reports

    User->>CLI: Select dbt code gen and target table
    CLI->>Agent: Invoke pipeline state
    Agent->>Scripts: Classify tables and build lineage
    Scripts->>Scripts: Build target execution order
    Scripts->>Scripts: Parse SQL Server procedures
    Scripts->>Scripts: Generate dbt SQL and YAML
    Agent->>User: Review generated dbt files
    User->>Agent: Approve or request changes
    Agent->>dbt: debug, parse, run, test
    dbt->>Reports: Write validation report
    Agent->>Scripts: Advisory SQL Server vs Snowflake comparison
    Scripts->>Reports: Write JSON and Markdown comparison reports
    Agent->>CLI: Return final state
    CLI->>User: Print structured summary
```

For `fact_transactions`, the target model order is:

```text
1. stg_accounts
2. stg_transactions
3. fact_transactions
```

## Core Components

| Component | Responsibility |
| --- | --- |
| `main.py` | Terminal entry point and final summary formatting. |
| `agent/graph.py` | Orchestrates prepare, review, validation, comparison, and fix nodes. |
| `agent/nodes.py` | Runs scripts, manages review prompts, stores reports, and routes retries. |
| `scripts/generate_dbt_models.py` | Converts parsed SQL metadata into dbt model SQL, `schema.yml`, sources, and tests. |
| `scripts/execute_validate_dbt.py` | Validates profiles, sources, dbt project structure, dbt run/test, and row counts. |
| `scripts/compare_sqlserver_snowflake.py` | Produces advisory comparison reports between legacy and migrated outputs. |
| `metadata/` | Stores extracted schemas, procedure SQL, lineage, parsed logic, and execution order. |
| `dbt_project/` | Contains generated Snowflake dbt models, sources, tests, and project config. |
| `airflow/workflows/` | Stores optional workflow metadata for generated orchestration demos. |

## Design Choices

- Terminal-first UX keeps the demo simple and makes the migration workflow easy to record.
- A review gate prevents generated dbt from running without human approval.
- The generator validates refs, source mappings, dependency order, and SQL Server string-comparison semantics before writing files.
- Validation separates hard failures from advisory comparison warnings so data drift can be investigated without blocking code generation.
- Local logs and dbt artifacts are ignored because they are regenerated during every run.

## Optional Airflow Path

The `airflow/` folder is kept only for optional orchestration demos. The main showcase does not require a web app, Docker, Render, or Astro runtime. The terminal workflow remains:

```powershell
python main.py
```
