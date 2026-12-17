# RetailOpsAI: Azure Retail Data Engineering Pipeline

An end-to-end retail data engineering project on Microsoft Azure. Data moves from Azure SQL Database through Azure Data Factory into ADLS Gen2, then through Azure Databricks into a Delta Lake Medallion architecture (Bronze, Silver, Gold) governed by Unity Catalog.

## Project Status

| Component | Status |
|---|---|
| Azure SQL source tables and config tables | Done |
| ADF ingestion pipeline (config-driven, watermark-based) | Done |
| ADLS Gen2 landing zone (Parquet) | Done |
| Unity Catalog setup (`retail_catalog`: bronze, silver, gold) | Done |
| Bronze layer (`01_bronze_load`) | Done |
| Silver layer | Planned |
| Gold layer (business KPI tables) | Planned |
| Agentic AI over Gold tables | Future enhancement |

## Architecture

```text
Azure SQL Database
        |
        v
Azure Data Factory  (config-driven, watermark-based extraction)
        |
        v
ADLS Gen2 Landing  (Parquet, retail/<table>/yyyy/MM/dd/<RunId>/)
        |
        v
Azure Databricks + Delta Lake + Unity Catalog
        |
        +--> Bronze  (raw Delta tables, batch-tracked)     [done]
        |
        +--> Silver  (cleaned, deduplicated, merged)       [planned]
        |
        +--> Gold    (business KPI tables)                 [planned]
```

## Source Data

The pipeline processes 11 retail tables from Azure SQL Database.

| Table | Load type | Watermark column |
|---|---|---|
| customers | Incremental | updated_at |
| customer_history | Incremental | updated_at |
| dim_products | Incremental | updated_at |
| dim_stores | Incremental | updated_at |
| inventory | Incremental | updated_at |
| raw_sales | Incremental | updated_at |
| orders | Incremental | updated_at |
| order_items | Incremental | updated_at |
| returns | Incremental | updated_at |
| promotions | Full | none |
| business_calendar | Full | none |

Totals: 9 incremental tables and 2 full-load tables.

## Layer Details

### 1. Ingestion: Azure Data Factory

The pipeline `pl_retail_incremental_ingestion` is driven by configuration in `dbo.source_config`. It reads the active tables, sorted by load order, and processes each one in turn.

- **Incremental tables:** read the previous watermark from `dbo.watermark_table`, extract rows where `updated_at` is greater than the previous watermark and at most the new upper bound, copy them to Parquet, then update the watermark.
- **Full tables:** copy the complete table without a watermark filter.
- **No new data:** no copy, no output folder, and no file is created.
- **Audit logging:** each table run is recorded through `dbo.usp_log_pipeline_run`.
- **Watermark timing:** the watermark is updated only after a successful copy.

Landing path pattern:

```text
landing/retail/<landing_folder>/yyyy/MM/dd/<pipeline_RunId>/<file>.parquet
```

### 2. Bronze Layer: Databricks (`01_bronze_load`)

One generic, configuration-driven notebook loads all 11 tables into `retail_catalog.bronze`.

- Discovers batch folders (one folder per ADF run ID) at any depth.
- Loads only batches that have not already been loaded successfully.
- **Incremental tables:** append each new batch. A retry first deletes any leftover rows for that batch.
- **Full tables:** load only the newest batch and overwrite the Bronze table in one atomic write. If the write fails, the previous snapshot is kept.
- Adds three metadata columns: `run_id`, `source_file`, `ingested_at`.
- Writes a status log (`PROCESSING`, `SUCCESS`, `FAILED`) with the row count and error message for each batch.
- Isolates failures, so one bad batch does not stop the others.
- Preserves source values. No casting, cleansing, or deduplication happens in Bronze.

**Design choices:**
- Bronze does not use Auto Loader. ADF already controls what lands, and batch processing is simpler to explain and operate.
- Bronze does not read Azure SQL directly. It works from the landing files, so the two layers stay independent.

### 3. Silver Layer (planned)

- Read all Bronze data on each run.
- Trim string columns and drop rows with null primary keys, logging the number dropped.
- Remove duplicates per primary key, keeping the newest `updated_at` (with ingestion time as the tie-breaker).
- Use Delta MERGE on the primary key for incremental tables.
- Overwrite `promotions` and `business_calendar` with the latest snapshot.
- Add Silver metadata (`silver_loaded_at`, `run_id`) and write a run log.

Further cleaning rules will be added only after profiling the real data.

### 4. Gold Layer (planned)

| Gold table | Business question |
|---|---|
| overall_business_kpis | Overall revenue, orders, customers, and average order value |
| revenue_by_category | Which product categories earn the most |
| revenue_by_city | Which cities earn the most |
| revenue_by_region | Which regions earn the most |
| revenue_by_payment_mode | How customers pay |
| net_revenue_after_returns | Revenue after returned sales |
| return_rate | Share of sales that are returned |
| low_stock_items | Products at risk of running out |
| promotion_performance | Which promotions drive sales |

Gold will read only from Silver and will include reconciliation checks against Silver totals.

## Repository Structure

```text
RetailOpsAI/
│
├── README.md
│
├── adf/              # ADF pipeline definition (exported JSON)
│
├── databricks/
│   ├── bronze/       # 01_bronze_load
│   ├── silver/       # planned
│   └── gold/         # planned
│
├── sql/              # source table, config, and watermark scripts
│
└── docs/             # architecture notes
```

## Technology Stack

- **Azure SQL Database:** source system and configuration tables
- **Azure Data Factory:** orchestration and incremental extraction
- **Azure Data Lake Storage Gen2:** landing and Delta storage
- **Azure Databricks:** processing (PySpark, SQL)
- **Delta Lake:** Bronze, Silver, and Gold table format
- **Unity Catalog:** governance, with managed identity access through an Access Connector (no storage keys in code)
- **Parquet:** landing file format

## Key Concepts Demonstrated

- Configuration-driven ingestion
- Watermark-based incremental loading
- Full versus incremental load strategies
- Batch tracking and safe retry
- Medallion architecture
- Unity Catalog governance

## Known Limitations

- **Hard deletes are not captured.** ADF extracts changed and new rows only, so rows deleted in Azure SQL remain in the lake and in Bronze. Silver will not remove them either until a delete strategy is chosen.
- **Empty full tables are skipped.** If a full-load source table becomes empty, ADF creates no new batch and Bronze keeps the previous snapshot.
- **Failed-copy cleanup needs verification.** The ADF cleanup activity may target a different path from the one the copy writes to. Bronze does not rely on folder existence alone, but the cleanup should be fixed.
- **Silver and Gold are not yet implemented.** The designs above are planned, not tested.

## Author

**Tejas Waghmare**
GitHub: [github.com/Tejass555](https://github.com/Tejass555)
