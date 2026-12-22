# Databricks Auto Loader

## 1. What is Databricks Auto Loader?

**Auto Loader** is a Databricks feature used to automatically detect and incrementally process new files arriving in cloud storage or supported Unity Catalog Volumes.

It is commonly used to ingest data from different file formats such as JSON, CSV, Parquet, and Avro into Delta Lake tables.

Instead of manually identifying and loading newly arrived files, Auto Loader tracks file-processing progress and processes newly discovered files automatically.

### Example

Imagine an Uber Eats application continuously generating files containing:

- Orders
- Payments
- Customers
- Restaurants
- Delivery Partner Locations

Auto Loader detects newly arriving files and incrementally ingests them into the Bronze layer.

## 2. How Auto Loader Works

```text
            Source Storage
                   |
             JSON / CSV Files
                   |
                   v
          Databricks Auto Loader
             (cloudFiles)
                   |
          +--------+--------+
          |                 |
          v                 v
      Checkpoint         Schema Location
      Location           (Schema Tracking)
          |                 |
          +--------+--------+
                   |
                   v
            Structured Streaming
                   |
                   v
             Delta Lake
                   |
                   v
             Bronze Layer
```

### Working Steps

1. Source files arrive in a storage location.
2. Auto Loader discovers newly available files.
3. It reads files using the configured file format.
4. Schema information is tracked using the schema location.
5. Checkpoint information tracks processing progress.
6. Data is written into Delta Lake tables.
7. During subsequent executions, previously processed files are tracked and newly discovered files are processed.

## 3. Why Do We Need Auto Loader?

Suppose your source folder contains the following files.

**First Execution:**

```text
orders/
    orders_001.json
    orders_002.json
    orders_003.json
```

Auto Loader processes all three files.

**Second Execution:**

```text
orders/
    orders_001.json
    orders_002.json
    orders_003.json
    orders_004.json
    orders_005.json
```

Auto Loader uses its checkpoint to track previously processed files and processes the two newly discovered files.

### Benefits

- Automatic file discovery.
- Incremental data ingestion.
- Checkpoint-based processing progress.
- Schema inference.
- Schema evolution support.
- Handles large volumes of incoming files.
- Supports multiple file formats.
- Integrates with Delta Lake and Structured Streaming.

## 4. Auto Loader Syntax

Auto Loader is activated using the `cloudFiles` source format.

```python
raw_df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", schema_path)
    .option("cloudFiles.inferColumnTypes", "true")
    .load(source_path)
)
```

### Explanation

| Configuration | Description |
|---|---|
| `spark.readStream` | Creates a streaming DataFrame reader. |
| `format("cloudFiles")` | Activates Databricks Auto Loader. |
| `cloudFiles.format` | Specifies the incoming file format. |
| `cloudFiles.schemaLocation` | Specifies where schema information is stored. |
| `cloudFiles.inferColumnTypes` | Enables data type inference. |
| `load(source_path)` | Reads files from the source location. |

**Important:** `cloudFiles` is the Databricks Auto Loader source format. It is not a file format like JSON or CSV.

## 5. What is Checkpointing?

A checkpoint is a storage location used by Structured Streaming to save processing progress and state.

Auto Loader uses checkpoint information to track which files have already been processed.

### Example

```text
checkpoint_volume/
    autoloader/
        orders/
        payments/
        refunds/
        ratings/
```

Each dataset has its own checkpoint directory.

### Why Do We Need Checkpointing?

Suppose:

- First execution processes 100 files.
- Second execution receives 20 new files.
- Auto Loader uses its checkpoint to track the previous processing progress.
- It processes the newly discovered files.

Checkpointing also supports recovery after failures.

**Important:** Never casually delete a checkpoint directory. Resetting it can cause previously processed files to be discovered again.

## 6. What is Schema Location?

Schema location stores the schema information used by Auto Loader.

For example, the initial JSON file contains:

```json
{
    "order_id": 101,
    "customer_id": 501,
    "amount": 450
}
```

Later, a new file contains an additional column:

```json
{
    "order_id": 102,
    "customer_id": 502,
    "amount": 650,
    "app_version": "2.1"
}
```

Auto Loader can track the evolving schema and handle newly discovered columns according to the configured schema evolution mode.

### Configuration

```python
.option("cloudFiles.schemaLocation", schema_path)
```

### Difference Between Checkpoint and Schema Location

| Checkpoint Location | Schema Location |
|---|---|
| Tracks streaming processing progress and state. | Stores schema information. |
| Supports recovery and incremental processing. | Supports schema inference and evolution. |
| Used by Structured Streaming. | Used by Auto Loader for schema management. |

## 7. Schema Evolution

Schema evolution means handling changes in the source data structure over time.

For example, initially:

```json
{
    "order_id": 101,
    "amount": 450
}
```

Later:

```json
{
    "order_id": 102,
    "amount": 650,
    "app_version": "2.1"
}
```

The new field `app_version` is introduced.

### Configuration

```python
.option("cloudFiles.schemaEvolutionMode", "addNewColumns")
```

This allows Auto Loader to handle newly discovered columns by evolving the schema.

**Note:** With `addNewColumns`, discovering a new column can stop the current streaming query with a schema-evolution exception. The query needs to restart with the updated schema.

## 8. Rescued Data Column

The rescued data column helps preserve data that cannot be properly mapped to the expected schema.

### Configuration

```python
.option("rescuedDataColumn", "_rescued_data")
```

For example, a source record might contain an unexpected field or a value with an incompatible data type.

Auto Loader can preserve certain unexpected or incompatible data in `_rescued_data` instead of silently discarding it.

This is useful for investigating source data quality issues.

## 9. Auto Loader with JSON

```python
from pyspark.sql import functions as F

raw_df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", schema_path)
    .option("cloudFiles.inferColumnTypes", "true")
    .option("cloudFiles.schemaEvolutionMode", "addNewColumns")
    .option("rescuedDataColumn", "_rescued_data")
    .load(source_path)
)

(
    raw_df.writeStream
    .option("checkpointLocation", checkpoint_path)
    .trigger(availableNow=True)
    .toTable("catalog.bronze.orders_raw")
)
```

## 10. Auto Loader with CSV

```python
raw_df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("cloudFiles.schemaLocation", schema_path)
    .option("cloudFiles.inferColumnTypes", "true")
    .option("header", "true")
    .option("rescuedDataColumn", "_rescued_data")
    .load(source_path)
)

(
    raw_df.writeStream
    .option("checkpointLocation", checkpoint_path)
    .trigger(availableNow=True)
    .toTable("catalog.bronze.payments_raw")
)
```

### Difference Between JSON and CSV Configuration

| Configuration | JSON | CSV |
|---|---|---|
| `cloudFiles.format` | `json` | `csv` |
| `cloudFiles.schemaLocation` | Required for this setup | Required for this setup |
| `inferColumnTypes` | Supported | Supported |
| `header` | Not applicable in the same way | `true` when the first row contains column names |
| `rescuedDataColumn` | Supported | Supported |

## 11. Auto Loader Triggers

Triggers control when Spark processes data and whether the query continues running.

### A. Available Now

```python
.trigger(availableNow=True)
```

- Processes all currently available data.
- May process data in multiple micro-batches.
- Stops after the available data is consumed.
- Useful for scheduled incremental ingestion.

### B. Processing Time

```python
.trigger(processingTime="1 minute")
```

- Runs recurring micro-batches.
- Checks for new data at the configured processing interval.
- Continues running until stopped or terminated.

### Difference

| Available Now | Processing Time |
|---|---|
| Processes currently available data and stops. | Continues processing recurring micro-batches. |
| Suitable for scheduled batch-style ingestion. | Suitable for continuously running ingestion. |
| Does not remain active after completion. | Remains active until stopped. |

## 12. Auto Loader vs Normal Spark Read

| Feature | Normal Spark Read | Auto Loader |
|---|---|---|
| API | `spark.read` | `spark.readStream` |
| File discovery | Reads files through a batch read. | Incrementally discovers new files. |
| Checkpointing | Not built in. | Supported through streaming checkpoints. |
| Schema evolution | Requires separate handling. | Provides schema evolution options. |
| Incremental ingestion | Requires additional logic. | Designed for incremental file ingestion. |
| Main use case | Static or batch file processing. | Incremental file ingestion. |

## 13. Auto Loader vs Structured Streaming

These two concepts are related but different.

| Auto Loader | Structured Streaming |
|---|---|
| Databricks file ingestion capability. | Apache Spark streaming processing engine. |
| Automatically discovers incoming files. | Processes streaming data through streaming queries. |
| Uses `cloudFiles` as its source format. | Supports different streaming sources and sinks. |
| Commonly used for incremental file ingestion. | Used for streaming data processing more broadly. |

**Remember:** Auto Loader is built on Structured Streaming.

Example:

```python
spark.readStream.format("cloudFiles")
```

Here, Auto Loader discovers files and Structured Streaming processes them.

## 14. Real-World Project Implementation

### Uber Eats Marketplace Lakehouse

In this project, Auto Loader is used to incrementally ingest 12 datasets into Bronze Delta tables.

| No. | Dataset | File Format | Target Table |
|---:|---|---|---|
| 1 | Orders | JSON | `orders_raw` |
| 2 | Order Events | JSON | `order_events_raw` |
| 3 | Order Items | JSON | `order_items_raw` |
| 4 | Refunds | JSON | `refunds_raw` |
| 5 | Ratings | JSON | `ratings_raw` |
| 6 | Courier Locations | JSON | `courier_locations_raw` |
| 7 | Support Tickets | JSON | `support_tickets_raw` |
| 8 | Merchant Snapshots | JSON | `merchant_snapshots_raw` |
| 9 | Customer Snapshots | JSON | `customer_snapshots_raw` |
| 10 | Courier Snapshots | JSON | `courier_snapshots_raw` |
| 11 | Menu Item Snapshots | JSON | `menu_item_snapshots_raw` |
| 12 | Payments | CSV | `payments_raw` |

### Ingestion Metadata

The project also adds metadata columns:

```python
.withColumn("_ingest_ts", F.current_timestamp())
.withColumn("_source_file", F.col("_metadata.file_path"))
.withColumn("_source_dataset", F.lit(dataset_name))
```

| Column | Purpose |
|---|---|
| `_ingest_ts` | Records the ingestion timestamp. |
| `_source_file` | Stores the original source file path. |
| `_source_dataset` | Identifies the originating dataset. |

## 15. Interview Questions

**Q1. What is Databricks Auto Loader?**

Auto Loader is a Databricks feature used for incremental file ingestion. It automatically discovers newly arriving files in supported storage locations and processes them using Structured Streaming.

**Q2. What is the `cloudFiles` format?**

`cloudFiles` is the source format used to activate Databricks Auto Loader.

**Q3. What is the purpose of checkpointing?**

Checkpointing stores streaming progress and state, allowing the query to recover and continue processing after failures.

**Q4. What is schemaLocation?**

It is the location where Auto Loader stores schema information used for schema inference and evolution.

**Q5. What is schema evolution?**

Schema evolution is the ability to handle changes in the structure of incoming data, such as newly added columns.

**Q6. What is a rescued data column?**

It preserves certain unexpected or incompatible source data that cannot be mapped correctly to the expected schema.

**Q7. Can Auto Loader process CSV and JSON files?**

Yes. Auto Loader supports multiple file formats, including JSON, CSV, Parquet, Avro, ORC, text, and binary files.

**Q8. What is the difference between Auto Loader and Structured Streaming?**

Structured Streaming is Spark's streaming processing engine, whereas Auto Loader is a Databricks feature built on Structured Streaming for incremental file discovery and ingestion.

**Q9. What is `availableNow=True`?**

It processes all currently available data, potentially across multiple micro-batches, and stops after processing is complete.

**Q10. Does Auto Loader continuously run?**

Not necessarily. Its execution depends on the configured trigger. With `availableNow=True`, it stops after consuming available files.

---

## 16. Important Points to Remember

- Auto Loader is used for incremental file ingestion.
- `cloudFiles` activates Auto Loader.
- `checkpointLocation` tracks streaming progress and state.
- `schemaLocation` stores schema information.
- Schema evolution handles changes in source structure.
- Rescued data helps preserve unexpected or incompatible data.
- Auto Loader works with Structured Streaming.
- `availableNow=True` is useful for scheduled incremental ingestion.
- Use separate checkpoints for independent datasets.
- Checkpointing does not automatically remove duplicate business records from the source data.

### One-Line Interview Answer

**Databricks Auto Loader = Automatic File Discovery + Incremental Ingestion + Checkpointing + Schema Management.**

## 17. Official Documentation

- [Databricks Auto Loader](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/)
- [Auto Loader Schema Evolution](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema)
- [Structured Streaming](https://spark.apache.org/docs/latest/streaming/index.html)
