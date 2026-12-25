# Overall Data Architecture Implementation Plan

**Build one banking analytics system in twelve small lessons.** Start with a single SQL query you can verify by hand. Then follow the same transactions through Python ETL, warehouse ELT and Kafka. Each lesson has a runnable entry point and a check. The complete workflow reuses those entry points.

This is the blueprint for a separate practice repository called **Data-Architecture-Lab**. The commands below define the interface to implement there. To transfer the plan, copy this file to the new repository root as `IMPLEMENTATION-PLAN.md` and copy both `banking-lab-*.puml` files and their SVGs under `docs/architecture/`. All diagram links are relative.

## Study map

- [Architecture and learning modes](#architecture-and-learning-modes)
- [Banking data and expected results](#banking-data-and-expected-results)
- [Repository and Docker Compose](#repository-and-docker-compose)
- [Twelve hands-on lessons](#twelve-hands-on-lessons)
- [Integration and recovery checks](#integration-and-recovery-checks)
- [Optional architecture pattern exercises](#optional-architecture-pattern-exercises)
- [Optional exercises for media, lineage and monitoring](#optional-exercises-for-media-lineage-and-monitoring)
- [Advanced extensions](#advanced-extensions)

## Architecture and learning modes

> **Start with a business question.** For each branch I can access, how much did the bank disburse in cash loans during November, and how much was on deposit at the close of November 30?

![The same PostgreSQL records feed Python ETL into a lake and Iceberg, SQL and dbt ELT into a warehouse, and Kafka into a separate live projection. DuckDB combines the approved summaries.](docs/architecture/banking-lab-overview.svg)

[Full-size architecture](docs/architecture/banking-lab-overview.svg) · [PlantUML source](docs/architecture/banking-lab-overview.puml)

| How to practice | What to run | What to observe |
| --- | --- | --- |
| One concept | `python scripts/lab.py lesson 06` | Prepare the minimum prerequisites from fixtures, inspect the Iceberg table and compare snapshots. |
| Several connected modules | `seed` → `etl` → `elt` → `lakehouse` → `fabric` | Follow a record across storage boundaries and compare the two reporting paths. |
| Complete system | `python scripts/lab.py full` | Observe an Airflow run, Kafka replay, data checks and a Metabase report. |

**Why modular?** A learner can run the warehouse lesson with just PostgreSQL and the runner. The lakehouse lesson adds object storage. The two paths meet when a report needs both products. A shared fixture, data contracts and verification queries keep the lessons comparable.

| Concept | Tool choice | What it contributes |
| --- | --- | --- |
| Operational sources | PostgreSQL, Python and Faker | Generate repeatable synthetic records and enforce source keys. |
| Object storage and lake | SeaweedFS, boto3, JSON, PyArrow and Parquet | Learn bucket APIs, raw retention and columnar reads. |
| ETL and ELT | Python, pandas, SQL, dbt Core v1 and dbt-postgres | Compare transformation before and after loading the analytical target. |
| Warehouse and marts | PostgreSQL | Model integrated history and expose domain-specific views. |
| Lakehouse | Apache Iceberg, PyIceberg, PostgreSQL SQL catalog | Publish table snapshots over files in SeaweedFS. |
| Streaming | Apache Kafka in KRaft mode and Python consumers | Retain, replay and process keyed events. |
| Orchestration | Apache Airflow | Coordinate finite tasks, quality gates and recovery. |
| Data mesh | YAML contracts, dbt tests and PostgreSQL roles | Practice domain ownership and common rules. |
| Data fabric | Python metadata catalog and DuckDB | Discover approved datasets and combine PostgreSQL with Iceberg. |
| Consumption and verification | Metabase OSS, SQL and pytest | Inspect dashboards and compare independent results. |

Use open-source community distributions. Pin compatible container images, Python packages and DuckDB extensions after a clean smoke test. Record tested versions and licenses in the practice README. Keep dbt Core v1 and its PostgreSQL adapter in a separate virtual environment from Airflow. [PostgreSQL adapter](https://docs.getdbt.com/docs/local/connect-data-platform/postgres-setup) · [PyIceberg configuration](https://py.iceberg.apache.org/configuration/) · [DuckDB PostgreSQL extension](https://duckdb.org/docs/stable/extensions/postgres)

## Banking data and expected results

Use synthetic identifiers only. Default to November 2026, AZN and the Asia/Baku business calendar. Store event timestamps in UTC and derive the business date before grouping. Use decimal amounts with two fractional digits. The date interval includes November 1 and excludes December 1.

| Branch | Posted November disbursements | Opening deposits | November deposit movements | Expected November loan total | Expected closing deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| B01 | 100 + 200 | 800 | +150 and −50 | 300.00 | 900.00 |
| B02 | 150 | 400 | +75 | 150.00 | 475.00 |
| **All authorized branches** | | | | **450.00** | **1,375.00** |

Seed one account per branch with opening balances dated October 31. Place B01 loans on November 1 and 30, B02's loan on November 15, credits on November 5 and the withdrawal on November 20. Add a cancelled November loan and posted loans on October 31 and December 1 to exercise filtering. Use stable IDs, a fixed Faker seed and a configurable row count for a separate larger dataset.

> **Flows and balances.** Add posted loan amounts over the period. For deposits, add signed movements to each account's opening balance and carry balances forward on days without activity. Sum the closing account balances once per branch. Adding daily balances would count the same money repeatedly.

## Repository and Docker Compose

![Local Docker Compose deployment with two PostgreSQL services, a Python runner and optional SeaweedFS, Kafka, Airflow and Metabase services.](docs/architecture/banking-lab-deployment.svg)

[Full-size deployment](docs/architecture/banking-lab-deployment.svg) · [PlantUML source](docs/architecture/banking-lab-deployment.puml)

### File layout

```text
Data-Architecture-Lab/
├── README.md
├── IMPLEMENTATION-PLAN.md
├── compose.yaml
├── .env.example
├── .gitignore
├── pyproject.toml
├── docs/
│   ├── architecture/             # PlantUML sources and rendered SVGs
│   └── lessons/                  # 01 through 12
├── infrastructure/
│   ├── postgres/                 # Roles, databases and initialization
│   ├── runner/                   # Python image and locked dependencies
│   ├── seaweedfs/
│   ├── kafka/
│   ├── airflow/
│   └── metabase/
├── src/
│   ├── common/                   # Connections, dates, logging and run IDs
│   ├── data_generator/
│   ├── ingestion/
│   ├── etl/
│   ├── lake/
│   ├── lakehouse/
│   ├── streaming/
│   ├── mesh/
│   └── fabric/
├── sql/                          # sources, warehouse, marts, validation
├── dbt/banking_analytics/
│   ├── models/                   # staging, intermediate, dwh, marts
│   ├── macros/
│   └── tests/
├── airflow/dags/
├── contracts/                    # cash_loans.yml and deposits.yml
├── scripts/lab.py                # Cross-platform host CLI
└── tests/                        # unit, integration, end_to_end
```

Keep source DDL, grants and independent verification queries in `sql/`. Keep each analytical model's SQL in dbt. The Python runner and Airflow tasks call the same module functions with a business date, run ID and configuration. Each task reports its input count, output count, rejected rows, completed interval and published version.

### Service configuration

Use one Compose project with a private network. Service names resolve inside the network. Publish browser ports on `127.0.0.1` only. Use `docker compose exec` for SQL inspection. Start the runner on demand with `docker compose run --rm runner …`. [Docker Compose profiles](https://docs.docker.com/compose/how-tos/profiles/)

| Profile | Services and endpoints | Configuration and readiness |
| --- | --- | --- |
| Default | `source-db:5432`, `analytics-db:5432`, `runner` | Separate named volumes `source_pg` and `analytics_pg`. Check PostgreSQL readiness and apply versioned schema migrations. |
| `lake` | `seaweed:8333` | Single-node S3-compatible endpoint, path-style addressing, `seaweed_data` volume. Verify authenticated bucket listing. |
| `streaming` | `kafka:9092`, `consumer` | One combined broker/controller, replication factor 1 and `kafka_data`. Verify topic listing before starting the consumer. |
| `orchestration` | `airflow:8080` | Local standalone Airflow, `airflow_home` and dedicated PostgreSQL metadata database. Check scheduler and DAG import status. |
| `bi` | `metabase:3000` | Separate PostgreSQL application database and read-only reporting connection. Wait for the application health endpoint. |

Use `bank_source` on the source instance. Create `bank_analytics`, `iceberg_catalog`, `airflow_meta` and `metabase_app` on the analytical instance with separate owners. Keep local credentials in an ignored `.env`. Document each variable in `.env.example`, including database names, service URLs, bucket names, Kafka group, time zone and fixture seed. Give each service only the credentials it needs.

```powershell
docker compose config --quiet
docker compose up -d source-db analytics-db
docker compose --profile lake up -d
docker compose --profile streaming up -d
docker compose --profile "*" up -d
```

Each command shows a startup option. The host CLI should select the required services automatically and wait for readiness. Use the lake and orchestration profiles together for the integrated DAG. Enable the consumer's optional S3 archive when the lake profile is active. Keep host dependencies to Python and Docker Compose. PlantUML is needed only for editing diagrams.

## Twelve hands-on lessons

For each lesson, write a short introduction, prerequisites, a diagram, an annotated configuration and a step-by-step SQL/Python exercise. Explain each configuration setting when first introduced. Finish with exact commands, expected output, a deliberate failure, recovery steps, a design trade-off and two recall questions. Each lesson must run from a clean lab through `python scripts/lab.py lesson NN`. Reuse prerequisite tasks and provide small fixture inputs for dependencies outside the lesson.

### 01 — Create the source systems

Use `seed` to initialize PostgreSQL and load the reference data. Create `branches`, `customers`, `loans`, `loan_disbursements`, `deposit_accounts`, `opening_balances` and `deposit_transactions`. Use foreign keys, unique event IDs, status constraints and indexes on branch and date. Store loan principal and repayments separately so outstanding principal can be calculated. Draw the operational ERD and verify that a duplicate input leaves the same source counts.

### 02 — Practice object storage

Use `objects` to create `bank-raw`, `bank-curated` and `bank-lakehouse`. Upload a JSON export with boto3, list its prefix, inspect metadata, download it and compare its checksum. Explain how a bucket, key and prefix relate to the S3 API. Show what happens when a key is missing.

### 03 — Build the lake with Python ETL

Use `etl` to extract source rows, preserve the original JSON and validate types, keys, statuses and amounts. Send invalid records to a quarantine prefix with reasons. Write accepted rows to partitioned Parquet with PyArrow. Use keys such as `cash_loans/business_date=2026-11-01/part-000.parquet` under `bank-curated`. Publish a batch manifest after the files are complete. Query the selected files with DuckDB and verify the 450 AZN total. Draw ETL and ELT side by side.

### 04 — Build the warehouse with SQL and dbt

Use `elt` to load raw records into PostgreSQL first. Run dbt models through `raw` → `staging` → `intermediate` → `dwh`. Explain `source()`, `ref()`, compiled SQL and view/table materialization. Create `dim_customer`, `dim_branch`, `dim_date`, `fact_loan_disbursement`, `fact_deposit_transaction` and `fact_daily_deposit_balance`. The first two facts have one row per posted event. The last has one row per account and date. Draw the dimensional ERD. Verify uniqueness, relationships and source totals with `dbt build` and independent SQL.

### 05 — Publish domain data marts

Use `marts` to build the following dbt outputs. Grant readers access through the approved schemas. Run the contract tests before publishing a new reporting version.

| Relation | Grain | Definition |
| --- | --- | --- |
| `cash_loan.disbursement_daily` | Branch and business date | Posted disbursements in AZN |
| `cash_loan.portfolio_summary` | Branch and reporting date | Outstanding principal after posted principal repayments |
| `deposit.balance_daily` | Branch and business date | Sum of account closing balances |
| `deposit.inflow_monthly` | Branch and month | Posted deposit credits, excluding withdrawals |

Check November inflows of 150 and 75 AZN. Explain why a mart may be a view over warehouse tables and when a physical table improves response time.

### 06 — Add managed Iceberg tables

Use `lakehouse` with a PostgreSQL-backed PyIceberg SQL catalog and SeaweedFS for table data and metadata. Map raw inputs to Bronze, validated records to Silver and branch summaries to Gold. Load the curated Parquet through PyArrow into Iceberg and publish `gold.deposit_balance_daily`. Commit a second batch, inspect snapshot IDs, compare a historical read with the latest one, add a nullable field and practice a bounded overwrite. Track processed batch IDs so retries preserve totals. Draw the catalog, files and reader/writer relationships. [PyIceberg table operations](https://py.iceberg.apache.org/reference/pyiceberg/table/)

### 07 — Stream and replay transactions

Use `streaming-demo` to publish source events to `banking.loan.disbursed`, `banking.deposit.transaction` and `banking.deposit.balance.updated`. Key by loan or account ID. Carry `event_id`, `event_type`, `occurred_at`, `business_date`, `branch_id`, `entity_id`, `amount_azn` and `schema_version`. A balance update represents a snapshot. Only transaction events contribute to movement totals.

The Python consumer writes an event ledger and projection in one PostgreSQL transaction, then commits Kafka offsets. Enforce uniqueness on `event_id`. Keep the live projection separate from batch facts. Archive raw events using stable keys when enabled. Demonstrate partition assignment and replay with a second consumer group. Draw the producer, broker, consumer and commit sequence.

### 08 — Orchestrate with Airflow

Use `orchestrate` to trigger `banking_daily` for a specific business date. Schedule it after the daily close in Asia/Baku. Mount the DAG and shared package into the Airflow environment. Use Airflow's own task runtime to run Python and dbt. [Airflow local setup](https://airflow.apache.org/docs/apache-airflow/stable/start.html)

```text
Validate source cutoff
    ├── Extract → validate → Parquet → Iceberg summary
    └── Load raw PostgreSQL → dbt warehouse → candidate marts
                         ↓
             Reconcile both completed branches
                         ↓
             Publish the approved reporting version
```

Draw this dependency graph. Retry transient failures twice with backoff. Stop on contract violations. Record a successful release with the mart batch ID and Iceberg snapshot ID so readers can select a matching pair. Backfill a missed date and verify that running it twice preserves totals. Keep the long-running Kafka consumer independent of the daily DAG.

### 09 — Practice data mesh ownership

Use `mesh` to register two synthetic domain teams. Each YAML contract declares owner, business definition, identifiers, column types, grain, currency, freshness deadline, allowed roles and change policy. Apply shared naming rules and test access with a Loans reader, Deposits reader and cross-domain analyst. Draw the ownership boundaries and shared services. Introduce an incompatible column change and verify that publication stops until the contract is reconciled.

### 10 — Implement a lightweight data fabric

Use `fabric` to discover both approved products through a Python catalog built from contracts and release metadata. Resolve the authenticated lab role's branch scope before reading data. Attach PostgreSQL read-only through DuckDB. Read the matching Iceberg snapshot through PyIceberg and register an authorized Arrow result in the same DuckDB session. Limit the demo to small datasets and keep unrestricted credentials inside the query service.

Aggregate the November loan rows by branch and filter deposits to November 30 before joining the two summaries to the authorized branch list. Preserve missing results as unavailable. Return the unit, reporting dates and release IDs with the result. Draw the discovery, authorization and query paths. Withhold the closing snapshot to demonstrate how active metadata prevents a misleading report.

### 11 — Build the dashboards

Use `bi` to start Metabase OSS and connect its read-only reporting account. Document UI setup, saved SQL and expected charts for daily disbursements, monthly inflows, branch performance, outstanding principal and freshness. Show the business date and publication status. Verify the dashboard values against the same SQL checks used in lesson 05. Record the dashboard definitions and setup steps so another learner can recreate them.

### 12 — Run the complete system

Use `full` to start the profiles, seed inputs, register contracts, run the November batch workflow, publish and consume Kafka records, reconcile the live projection, query the fabric and start BI. Wait for the expected event IDs with a bounded timeout. Run `verify` and print a summary of each check, the dashboard URL and the reporting version. Draw a numbered end-to-end sequence following one disbursement from source to report.

## Integration and recovery checks

Implement `scripts/lab.py` with Python's standard library. Expose the commands named in each lesson plus `verify`, `down` and `reset --confirm`. Each task returns a nonzero exit code on failure. Preserve named volumes on `down`. Limit reset to the lab's own Compose project and require explicit confirmation before deleting its volumes.

```powershell
python scripts/lab.py seed
python scripts/lab.py etl
python scripts/lab.py elt
python scripts/lab.py marts
python scripts/lab.py lakehouse
python scripts/lab.py streaming-demo
python scripts/lab.py full
python scripts/lab.py verify
python scripts/lab.py down
```

| Exercise | Acceptance check |
| --- | --- |
| Fresh start and rerun | All twelve lessons bootstrap their own prerequisites. Two full runs return the same reference totals. |
| ETL versus ELT | Parquet and warehouse summaries agree per branch and day. Cancelled and out-of-period transactions are excluded. |
| Failed transformation | An invalid record is quarantined, the last approved release stays available and a corrected rerun publishes once. |
| Kafka replay | Restart after the database commit and before the offset commit. The duplicate event leaves the projection unchanged. |
| Iceberg recovery | A prior snapshot reproduces its original totals after a later update. A corrected release references the intended version. |
| Scope and freshness | B01-only access returns 300 and 900 AZN. Missing closing data triggers an explicit warning. Unauthorized domains are denied. |
| New event | Add a posted B01 disbursement of 50 AZN. The live projection updates first. After the batch refresh the November bank total is 500 AZN and deposits remain 1,375 AZN. |

Use pytest for unit tests of transformations, integration tests against the Compose services and end-to-end fixture reconciliation. Finish each lesson by comparing a direct SQL or object inspection with the expected result. Keep the default fixture small enough to inspect manually.

## Optional architecture pattern exercises

Use the November fixture from [Banking data and expected results](#banking-data-and-expected-results). Run each exercise independently after its prerequisite lessons. Put practice SQL in `sql/patterns/`, isolate derived tables in a `practice` schema and reuse the existing runner, services and access rules. Give streaming exercises their own consumer groups and output tables.

| Exercise | Start after | Build and verify |
| --- | --- | --- |
| **Operational data store** | 01, 04 | Combine the latest loan status and deposit balance per customer with separate source timestamps. Deliver an older version late. Verify that the latest state wins and dated warehouse facts remain queryable. |
| **Batch versus streaming** | 07, 08 | Run November SQL and consume the same posted events through the month-end cutoff. Compare by branch. Both paths should yield B01 = 300 and B02 = 150 AZN after catch-up. |
| **Lambda** | 07, 08 | Save a batch subtotal of 100 AZN for B01 and the last included Kafka offset per partition. Add only later November postings from the live path. Advance the batch and its offsets together to include the 200 AZN posting. The combined result must stay at 300 AZN. |
| **Kappa** | 07 | Replay November events with the same consumer logic into a new projection. Inject a duplicate and verify 450 AZN across both branches. Compare offsets and totals before switching a reporting view to the new projection. Stop if required history has expired. |
| **Virtualization and federation** | 10 | Expose the DuckDB join as a virtual view over the permitted PostgreSQL and Iceberg inputs. Compare it with a saved report at the same cutoff. Verify a B01-only reader sees 300 AZN in loans and 900 AZN on deposit. |
| **Hub-and-spoke** | 04, 05 | Give B01 different source codes in a fixture copy. Map both to B01 in a shared PostgreSQL hub and publish Lending and Treasury views. Check that both use the same mapping and flag unknown codes. |
| **Kimball** | 04, 05 | Join separate loan and deposit summaries through shared Date and Branch dimensions. Verify that three posted loan events total 450 AZN and the closing balances total 1,375 AZN. |
| **Inmon** | 04, 05 | Create normalized Customer, Loan, Branch and Disbursement tables in the practice schema. Derive the lending mart and compare every branch total with the dimensional version. |
| **Data Vault** | 04 | Load customer and loan hubs, a borrower link and two loan-status satellite records. Give the second change a later arrival date. Recover the status effective on a given date and the status known at an earlier load cutoff. Verify replay adds no duplicates. |

For each exercise, record the input version, validation query and observed result. Explain which requirement justified the additional processing, storage or coordination. Keep the baseline `full` run independent of these optional exercises.

## Optional exercises for media, lineage and monitoring

Run these independently against the original November fixture. Keep the twelve lessons and the default `full` run unchanged.

### Unstructured data in object storage

After lessons 02, 03 and 06, attach four synthetic files to a sample loan application. Use an image, an audio clip, a short video and a PDF. Upload the originals to `bank-raw` in SeaweedFS. Publish one row per file in an Iceberg table called `silver.loan_attachments` with the application ID, bucket, object key, media type, byte size and checksum.

**Check.** Count four attachments using table metadata alone. Retrieve one file by its bucket and key and verify the checksum. Change a test row to reference a missing key and confirm the verification job flags that row. Restore the key and rerun.

### Column-level lineage from source to dashboard

After lessons 04, 05 and 11, trace the **November disbursements** figure in Metabase back to the source. Use the saved dashboard SQL and compiled dbt SQL to document each amount column, filter, join and grouping key. Draw the path in PlantUML.

`loan_disbursements` → dbt staging → `fact_loan_disbursement` → `cash_loan.disbursement_daily` → Metabase monthly total

**Check.** Start with B01’s **300 AZN** and identify the two source events worth 100 and 200 AZN. Show where the cancelled loan is excluded and where the November date range is applied. Verify the result against the source using independent SQL.

### Pipeline observability and freshness alerts

After lessons 08 and 12, add an optional Docker Compose profile with a Python metrics exporter, Prometheus, Grafana and Alertmanager. Have the exporter read persisted run and release records. Prometheus collects the metrics and evaluates alert rules. Grafana shows run duration, failed runs, quarantined rows and the latest approved business date. Alertmanager routes notifications to a local test receiver.

**Check.** Simulate a missed November 30 publication using a test clock and the contract’s Asia/Baku deadline. Verify that the freshness alert fires even when the last run succeeded. Confirm the notification identifies the affected dataset, expected date, last published date and recovery steps. Backfill November 30, verify the alert resolves and confirm the closing balance returns to **1,375 AZN** across both branches.

## Advanced extensions

Once the baseline passes, change one component at a time and rerun the same checks.

| Learning goal | Extension |
| --- | --- |
| Distributed batch processing and shuffles | Replace a pandas job with Spark. |
| Stateful event-time windows | Implement a Flink consumer alongside the Python projection. |
| Cross-engine catalogs and distributed SQL | Introduce Apache Polaris and Trino for Iceberg tables. |
| Automated metadata discovery | Integrate OpenMetadata or DataHub with the existing contracts. |
| Continuous source capture | Replace the fixture publisher with Debezium CDC. |
| Compare BI interfaces | Recreate the branch dashboard in Apache Superset. |
| Natural-language analytics | Give a LangGraph AI Analyst a restricted tool for the approved report and evaluate it against the fixture. |

The single-node setup teaches data flow and recovery within a local lab. Multi-node failover, production identity infrastructure and real banking data are outside the exercise.
