---
name: data-quality-governance
description: Implement data quality checks, schema validation (Pandera/Pydantic), drift checks, and write data catalogs or metadata dictionaries. Use when creating testing layers for data.
license: MIT
---

# Data Quality & Governance Guidelines

## Purpose
Establish strict rules, testing mechanisms, and documentation standards to guarantee data integrity, schema consistency, and transparency of definitions across the project.

## When to Use
- Writing quality tests for ETL outputs or ML inputs.
- Defining database table schemas and documentation.
- Writing data profiling tests using pytest, Pandera, or Great Expectations.
- Documenting calculations, metric definitions, and column meanings.

## How to Use

### 1. Schema Validation (Pandera DataFrame Schema)
Define a validation schema for DataFrames to verify column types, null presence, and values ranges before applying transformations.
```python
import pandas as pd
import pandera as pa

# Define schema
sales_schema = pa.DataFrameSchema({
    "transaction_id": pa.Column(str, unique=True, nullable=False),
    "customer_id": pa.Column(int, nullable=False),
    "amount": pa.Column(float, checks=pa.Check.greater_than_or_equal_to(0)),
    "payment_method": pa.Column(str, checks=pa.Check.isin(["card", "cash", "paypal"]), nullable=True),
    "transaction_date": pa.Column(pd.Timestamp, nullable=False)
})

def validate_sales(df: pd.DataFrame) -> pd.DataFrame:
    try:
        return sales_schema.validate(df)
    except pa.errors.SchemaErrors as err:
        print("Schema validation failed:")
        print(err.failure_cases)
        raise err
```

### 2. Basic Integrity Checks (Nulls and Duplicates)
Always write simple tests to verify key properties of transactional tables.
```python
def check_data_integrity(df: pd.DataFrame, pk_col: str):
    # Check for duplicates in primary keys
    duplicates_count = df[pk_col].duplicated().sum()
    assert duplicates_count == 0, f"Found {duplicates_count} duplicated values in PK {pk_col}"
    
    # Check for nulls in primary keys
    nulls_count = df[pk_col].isnull().sum()
    assert nulls_count == 0, f"Found {nulls_count} null values in PK {pk_col}"
    
    print("Integrity checks passed successfully!")
```

### 3. Creating a Data Dictionary (Metadata Governance)
Always maintain a `data_dictionary.md` in the project root to map columns and calculations.
```markdown
# Data Dictionary: Sales Model

## Table: `fact_sales`
| Column | Data Type | Nullable | Description |
|--------|-----------|----------|-------------|
| `transaction_id` | VARCHAR | No | Primary key. Unique hash identifying a sale. |
| `amount` | NUMERIC | No | Gross sale value in USD. |
| `inserted_at` | TIMESTAMPTZ | No | Audit timestamp. Ingestion time of the batch. |
```

## Best Practices
- 🛡️ **Fail Fast**: Run schema validations on raw input data before running heavy transformation queries.
- 🧪 **Assert Assert Assert**: Write tests that fail if critical business columns contain unexpected nulls.
- 🗃️ **Track Changes**: Maintain a metadata catalog of table descriptions to prevent field drift.
