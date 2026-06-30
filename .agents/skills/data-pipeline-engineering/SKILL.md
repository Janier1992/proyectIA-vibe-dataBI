---
name: data-pipeline-engineering
description: Develop ETL/ELT pipelines, SQL transformations, incremental loading logic, database schema migrations, and data orchestration. Use when designing pipelines or writing data ingestion scripts.
license: MIT
---

# Data Pipeline Engineering Guidelines

## Purpose
Guide developers and AI assistants in building robust, scalable, and idempotent ETL/ELT data pipelines using Python, SQL, DuckDB, Pandas, and dbt.

## When to Use
- Building new data ingestion scripts (fetching APIs, parsing flat files).
- Writing transformation layers (dbt models, Pandas aggregation scripts, DuckDB views).
- Designing target schemas for data warehouses or databases.
- Structuring incremental load configurations (append, upsert, merge).

## How to Use

### 1. Ingestion & File Parsing (Python & Pandas)
Always parse columns and types explicitly during ingestion. Log the count of rows ingested.
```python
import pandas as pd
import logging

logging.basicConfig(level=logging.INFO)

def ingest_csv(file_path: str) -> pd.DataFrame:
    try:
        # Load data explicitly defining schema or dtypes to avoid memory issues
        df = pd.read_csv(
            file_path,
            dtype={"customer_id": "Int64", "country": "category"},
            parse_dates=["transaction_date"]
        )
        logging.info(f"Ingested {len(df)} rows from {file_path}")
        return df
    except Exception as e:
        logging.error(f"Failed to ingest {file_path}: {e}")
        raise e
```

### 2. Analytical Storage (DuckDB Local Database)
Use DuckDB for fast local SQL execution on columnar files (Parquet/CSV).
```python
import duckdb

def query_local_data():
    # Connect to local database file
    conn = duckdb.connect("data/serving/warehouse.db")
    
    # Query parquet directly using SQL
    conn.execute("""
        CREATE OR REPLACE TABLE monthly_sales AS
        SELECT 
            strftime('%Y-%m', transaction_date) as month,
            SUM(amount) as total_sales,
            COUNT(DISTINCT customer_id) as unique_customers
        FROM 'data/processed/*.parquet'
        GROUP BY 1
    """)
    conn.close()
```

### 3. Idempotent Incremental Loads (Upsert SQL Pattern)
Ensure that running the pipeline multiple times does not duplicate records.
```sql
-- PostgreSQL / SQLite Upsert pattern
INSERT INTO dim_customers (customer_id, customer_name, email, updated_at)
VALUES (1, 'Jane Doe', 'jane@example.com', CURRENT_TIMESTAMP)
ON CONFLICT (customer_id) 
DO UPDATE SET 
    customer_name = EXCLUDED.customer_name,
    email = EXCLUDED.email,
    updated_at = CURRENT_TIMESTAMP;
```

## Best Practices
- 🔄 **Idempotency is Mandatory**: Running a pipeline twice with the same inputs must produce the same outputs. Use `UPSERT`, `MERGE` or clean target partitions before writing.
- 🪵 **Log Audit Columns**: Every target table must include `inserted_at` and `batch_id` to trace back runs.
- ⚙️ **Chunking / Streaming**: For huge files, use chunking (`chunksize` in Pandas) or Polars to avoid out-of-memory errors.
