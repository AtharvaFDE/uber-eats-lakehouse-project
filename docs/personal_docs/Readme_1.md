# Unity Catalog Setup | Uber Eats Marketplace Lakehouse

## 1. Overview

In this notebook, we create the initial Unity Catalog infrastructure required for our Uber Eats Marketplace Lakehouse project.

Before starting data ingestion and transformation, we need to prepare our Databricks environment.

We create the following objects:

1. Catalog
2. Schemas
3. Volumes
4. Audit Tables
5. Data Quality Tables

**Objective:** Prepare the complete storage and management structure required for our Bronze, Silver, and Gold data pipelines.

---

## 2. Notebook Header

```python
# Databricks notebook source

# This notebook creates the Unity Catalog objects used by the marketplace lakehouse.
# It is intentionally idempotent so a failed pipeline can be executed again without
# manual cleanup.
```

### Explanation

These comments describe the purpose of the notebook.

The important concept here is **Idempotency**.

### What is Idempotency?

Idempotency means executing the same operation multiple times should produce the same final result without creating duplicate resources.

For example:

```sql
CREATE SCHEMA IF NOT EXISTS bronze;
```

- First execution: Creates the schema.
- Second execution: Schema already exists, so it is not created again.
- Third execution: Still no duplicate schema.

**Why do we need it?**

In real-world Data Engineering pipelines, failures can happen. Idempotency allows us to rerun our notebooks without manually deleting previously created objects.

---

## 3. Creating Databricks Widgets

### Code

```python
dbutils.widgets.text(
    "catalog",
    "ue_marketplace_lakehouse_dev",
    "Unity Catalog catalog"
)

catalog = dbutils.widgets.get("catalog")
```

### What is a Widget?

A Databricks Widget allows us to pass input values dynamically into a notebook.

Instead of hardcoding the catalog name inside every SQL query, we create a widget and retrieve its value.

### Understanding the Arguments

```python
dbutils.widgets.text(
    "catalog",
    "ue_marketplace_lakehouse_dev",
    "Unity Catalog catalog"
)
```

| Argument | Meaning |
|---|---|
| `catalog` | Widget name |
| `ue_marketplace_lakehouse_dev` | Default value |
| `Unity Catalog catalog` | Display label |

### Getting the Widget Value

```python
catalog = dbutils.widgets.get("catalog")
```

This retrieves the current value entered in the widget and stores it in the Python variable `catalog`.

**Example 1: If the user enters a value**

```python
catalog = "ue_marketplace_lakehouse_prod"
```

**Example 2: If the user does not change the value**

```python
catalog = "ue_marketplace_lakehouse_dev"
```

The default value is used.

### How Does It Connect with Databricks Asset Bundles?

Our Databricks Asset Bundle can pass the catalog name into the notebook through job parameters.

For example, in `databricks.yml`:

```yaml
variables:
  catalog:
    description: Unity Catalog name
    default: ue_marketplace_lakehouse_dev
```

In the job resource configuration:

```yaml
notebook_task:
  notebook_path: ../src/setup_catalog.py

  base_parameters:
    catalog: ${var.catalog}
```

The execution flow is:

```text
databricks.yml
      |
      v
Bundle Variable
      |
      v
Databricks Job Parameter
      |
      v
Notebook Widget
      |
      v
Python Variable: catalog
```

**Remember:** The Bundle variable does not automatically connect to the widget. The job configuration passes the value to the notebook.

---

## 4. Defining Schemas and Volumes

### Code

```python
schemas = [
    "bronze",
    "silver",
    "gold",
    "dq",
    "audit",
    "config"
]

bronze_volumes = [
    "landing_volume",
    "checkpoint_volume",
    "schema_volume",
    "artifact_volume"
]
```

### What are Schemas?

A Schema is a logical container inside a Catalog used to organize related tables, views, and volumes.

We define six schemas for our project.

| Schema | Purpose |
|---|---|
| `bronze` | Stores raw ingested data. |
| `silver` | Stores cleaned and transformed data. |
| `gold` | Stores business-ready analytical data. |
| `dq` | Stores Data Quality results. |
| `audit` | Stores pipeline execution and monitoring information. |
| `config` | Stores project configuration information. |

### What are Volumes?

A Volume provides a governed storage location for non-tabular files inside Unity Catalog.

For example:
- CSV files
- JSON files
- Parquet files
- Checkpoint files
- Schema files

We define four volumes inside the Bronze schema.

| Volume | Purpose |
|---|---|
| `landing_volume` | Stores incoming source files. |
| `checkpoint_volume` | Stores Auto Loader checkpoint information. |
| `schema_volume` | Stores inferred and evolving schemas. |
| `artifact_volume` | Stores generated project artifacts. |

### Example Directory Structure

```text
ue_marketplace_lakehouse_dev/
│
└── bronze/
    │
    ├── landing_volume/
    │   ├── orders/
    │   ├── customers/
    │   └── restaurants/
    │
    ├── checkpoint_volume/
    │
    ├── schema_volume/
    │
    └── artifact_volume/
```

**Remember:**

- Catalog organizes schemas.
- Schema organizes tables and volumes.
- Volume stores files.
- Delta tables store structured tabular data.

---

## 5. Creating the Catalog

### Code

```python
try:
    spark.sql(f"CREATE CATALOG IF NOT EXISTS {catalog}")

except Exception as exc:
    print(f"Catalog creation skipped for {catalog}: {exc}")

spark.sql(f"USE CATALOG {catalog}")
```

### Step 1: Create Catalog

```python
spark.sql(f"CREATE CATALOG IF NOT EXISTS {catalog}")
```

Here:

- `spark.sql()` executes SQL commands through Spark.
- `CREATE CATALOG` creates a Unity Catalog catalog.
- `IF NOT EXISTS` prevents an error if the catalog already exists.
- `{catalog}` dynamically inserts the catalog name.

For example, the generated SQL could be:

```sql
CREATE CATALOG IF NOT EXISTS ue_marketplace_lakehouse_dev;
```

### Step 2: Exception Handling

```python
try:
    spark.sql(f"CREATE CATALOG IF NOT EXISTS {catalog}")

except Exception as exc:
    print(f"Catalog creation skipped for {catalog}: {exc}")
```

Some Databricks Free Edition workspaces may not allow catalog creation with the current permissions.

The `try-except` block catches the exception and prints the error instead of immediately terminating execution.

**Important:** If catalog creation fails, the next `USE CATALOG` statement still needs the catalog to exist and be accessible.

### Step 3: Select Catalog

```python
spark.sql(f"USE CATALOG {catalog}")
```

This selects the catalog for subsequent SQL operations.

For example:

```sql
USE CATALOG ue_marketplace_lakehouse_dev;
```

Now we can work with the schemas inside this catalog.

---

## 6. Creating Schemas Using a For Loop

### Code

```python
for schema_name in schemas:

    spark.sql(
        f"CREATE SCHEMA IF NOT EXISTS {catalog}.{schema_name}"
    )
```

### Explanation

Instead of writing six separate SQL statements, we use a Python `for` loop to create all schemas dynamically.

The loop takes one schema name at a time from the `schemas` list.

### Execution Example

| Iteration | schema_name | Operation |
|---|---|---|
| 1 | bronze | Create Bronze schema |
| 2 | silver | Create Silver schema |
| 3 | gold | Create Gold schema |
| 4 | dq | Create DQ schema |
| 5 | audit | Create Audit schema |
| 6 | config | Create Config schema |

For example, during the first iteration:

```python
schema_name = "bronze"
```

The SQL becomes:

```sql
CREATE SCHEMA IF NOT EXISTS
ue_marketplace_lakehouse_dev.bronze;
```

The same process repeats for all six schemas.

**Concept Learned:** Python loops + Dynamic SQL Execution.

---

## 7. Creating Volumes Using a For Loop

### Code

```python
for volume_name in bronze_volumes:

    spark.sql(
        f"CREATE VOLUME IF NOT EXISTS {catalog}.bronze.{volume_name}"
    )
```

### Explanation

This loop creates four volumes inside the Bronze schema.

Instead of manually executing four SQL statements, we use one reusable loop.

### Example

During the first iteration:

```python
volume_name = "landing_volume"
```

The generated SQL becomes:

```sql
CREATE VOLUME IF NOT EXISTS
ue_marketplace_lakehouse_dev.bronze.landing_volume;
```

Similarly, it creates:

```text
ue_marketplace_lakehouse_dev.bronze.landing_volume

ue_marketplace_lakehouse_dev.bronze.checkpoint_volume

ue_marketplace_lakehouse_dev.bronze.schema_volume

ue_marketplace_lakehouse_dev.bronze.artifact_volume
```

**Concept Learned:** Dynamic Resource Creation.

---

## 8. Creating Audit Tables

Audit tables help us monitor pipeline execution, track processing progress, and investigate failures.

We create two tables inside the Audit schema.

### 8.1 pipeline_watermarks

#### Code

```python
spark.sql(
    f"""
CREATE TABLE IF NOT EXISTS {catalog}.audit.pipeline_watermarks (
  pipeline_name STRING COMMENT 'Logical pipeline name.',
  target_table STRING COMMENT 'Table controlled by the watermark.',
  last_processed_ts TIMESTAMP COMMENT 'Largest ingestion timestamp processed successfully.',
  updated_at TIMESTAMP COMMENT 'Timestamp when the watermark was updated.'
)
USING DELTA
TBLPROPERTIES ('delta.enableChangeDataFeed' = 'true')
"""
)
```

#### What is a Watermark?

A Watermark is a value that helps a pipeline identify how far it has processed data.

It is commonly used in Incremental Data Loading.

For example, suppose our Orders pipeline processes records using an update timestamp.

Initially, our watermark table contains:

| pipeline_name | target_table | last_processed_ts |
|---|---|---|
| orders_pipeline | bronze.orders | 2026-12-10 10:00:00 |

When the next pipeline execution starts, it reads records updated after the previous successful processing point.

Example:

```sql
SELECT *
FROM source_orders
WHERE order_updated_at > '2026-12-10 10:00:00';
```

After successfully processing the new records, the pipeline updates the watermark.

#### Why do we need it?

- Incremental Data Loading.
- Avoid unnecessary full-table processing.
- Track processing progress.
- Support recovery after failures.

#### Understanding Delta Properties

```sql
USING DELTA
```

Creates the table using Delta Lake format.

```sql
TBLPROPERTIES (
    'delta.enableChangeDataFeed' = 'true'
)
```

Enables Change Data Feed (CDF) on this table.

CDF allows downstream processes to read row-level changes made to a Delta table.

**Important:** This property enables CDF only on `pipeline_watermarks`, not on every table in the project.

### 8.2 pipeline_runs

#### Code

```python
spark.sql(
    f"""
CREATE TABLE IF NOT EXISTS {catalog}.audit.pipeline_runs (
  run_id STRING COMMENT 'Unique identifier for each pipeline execution.',
  task_name STRING COMMENT 'Databricks task or notebook name.',
  status STRING COMMENT 'started, succeeded, failed, or skipped.',
  started_at TIMESTAMP COMMENT 'Task start timestamp.',
  finished_at TIMESTAMP COMMENT 'Task finish timestamp.',
  details STRING COMMENT 'JSON or text payload with operational detail.'
)
USING DELTA
"""
)
```

#### What is pipeline_runs?

This table stores the execution history of our Data Engineering pipelines.

For example:

| run_id | task_name | status |
|---|---|---|
| RUN001 | bronze_ingestion | succeeded |
| RUN002 | silver_transformation | failed |
| RUN003 | gold_aggregation | succeeded |

We can identify:

- Which pipeline executed?
- When did it start?
- When did it finish?
- Did it succeed or fail?
- What error occurred?

**Concept Learned:** Pipeline Monitoring and Audit Logging.

---

## 9. Creating Data Quality Tables

Data Quality means checking whether our data satisfies defined business and technical requirements.

For example:

- Order ID must not be NULL.
- Customer ID must not be NULL.
- Order amount must be greater than zero.
- Duplicate order IDs are not allowed.

We create three tables inside the DQ schema.

### 9.1 dq_run_summary

#### Code

```python
spark.sql(
    f"""
CREATE TABLE IF NOT EXISTS {catalog}.dq.dq_run_summary (
  run_id STRING,
  dq_scope STRING,
  started_at TIMESTAMP,
  finished_at TIMESTAMP,
  total_rules INT,
  failed_rules INT,
  critical_failed_rules INT,
  status STRING
)
USING DELTA
"""
)
```

#### Explanation

This table stores the overall summary of Data Quality execution.

Example:

| run_id | total_rules | failed_rules | status |
|---|---:|---:|---|
| RUN001 | 10 | 2 | warning |
| RUN002 | 10 | 0 | passed |

It tells us how many rules were checked and how many failed.

### 9.2 dq_rule_results

#### Code

```python
spark.sql(
    f"""
CREATE TABLE IF NOT EXISTS {catalog}.dq.dq_rule_results (
  run_id STRING,
  rule_id STRING,
  source_table STRING,
  severity STRING,
  description STRING,
  failed_record_count BIGINT,
  status STRING,
  checked_at TIMESTAMP
)
USING DELTA
"""
)
```

#### Explanation

This table stores the result of each individual Data Quality rule.

Example:

| rule_id | source_table | severity | failed_record_count |
|---|---|---|---:|
| DQ001 | bronze.orders | critical | 5 |
| DQ002 | bronze.customers | warning | 2 |
| DQ003 | bronze.restaurants | critical | 0 |

It helps us identify which data quality rules failed and how serious the failures are.

### 9.3 dq_failed_records

#### Code

```python
spark.sql(
    f"""
CREATE TABLE IF NOT EXISTS {catalog}.dq.dq_failed_records (
  run_id STRING,
  rule_id STRING,
  source_table STRING,
  severity STRING,
  failed_at TIMESTAMP,
  source_record_json STRING
)
USING DELTA
"""
)
```

#### Explanation

This table stores the actual records that failed Data Quality validation.

For example, suppose an order contains:

```json
{
  "order_id": null,
  "customer_id": "C101",
  "amount": 500
}
```

This record violates the rule:

`order_id` must not be NULL.

We can store the original record in JSON format inside `source_record_json`.

This helps us investigate data issues and decide whether the records should be corrected, rejected, or reprocessed.

### Difference Between the Three DQ Tables

| Table | Responsibility |
|---|---|
| dq_run_summary | Overall Data Quality execution summary |
| dq_rule_results | Individual Data Quality rule results |
| dq_failed_records | Actual records that failed validation |

---

## 10. Displaying Setup Confirmation

### Code

```python
display(
    spark.sql(
        f"""
        SELECT
            'catalog_ready' AS setup_status,
            '{catalog}' AS catalog_name,
            current_timestamp() AS checked_at
        """
    )
)
```

### Explanation

After creating the catalog, schemas, volumes, and tables, we display a confirmation result.

Let's understand each part:

| SQL Expression | Meaning |
|---|---|
| `'catalog_ready'` | Static confirmation message |
| `AS setup_status` | Column name |
| `{catalog}` | Dynamically selected catalog |
| `current_timestamp()` | Current execution timestamp |
| `display()` | Displays the query result in Databricks |

### Expected Output

| setup_status | catalog_name | checked_at |
|---|---|---|
| catalog_ready | ue_marketplace_lakehouse_dev | Current timestamp |

This confirms that execution reached the final query.

**Note:** This is a confirmation query. It does not independently verify the existence of every created object.

---

## 11. Complete Execution Flow

The notebook executes the following operations in sequence:

```text
              START
                |
                v
        Read Catalog Widget
                |
                v
        Define Schema List
                |
                v
        Define Volume List
                |
                v
         Create Catalog
                |
                v
          Use Catalog
                |
                v
         Create Schemas
                |
                v
         Create Volumes
                |
                v
      Create Audit Tables
                |
                v
        Create DQ Tables
                |
                v
      Display Confirmation
                |
                v
               END
```

---

## 12. Concepts Learned

By implementing this notebook, we have covered the following Data Engineering concepts.

| Concept | Implementation |
|---|---|
| Unity Catalog | Catalog creation and management |
| Databricks Widgets | Dynamic catalog input |
| Bundle Variables | Passing environment configuration |
| Idempotency | IF NOT EXISTS |
| Exception Handling | try-except |
| Python Lists | Schema and volume definitions |
| Python For Loops | Dynamic resource creation |
| Dynamic SQL | spark.sql() with f-strings |
| Delta Lake | Audit and DQ tables |
| Volumes | File storage |
| Incremental Loading | Watermark table |
| Change Data Feed | Delta table property |
| Audit Logging | Pipeline run tracking |
| Data Quality | DQ tables and failed records |

---


