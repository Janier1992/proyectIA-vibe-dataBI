---
name: exploratory-data-analysis
description: Perform exploratory data analysis (EDA), statistical profiling, null values imputation, outlier handling, and correlation plotting. Use when analyzing a new dataset or writing statistics scripts.
license: MIT
---

# Exploratory Data Analysis (EDA) Guidelines

## Purpose
Guide developers and AI agents in performing systematic, clean, and insightful exploratory data analysis on raw datasets using Python (Pandas, Numpy, Seaborn, Matplotlib, SciPy).

## When to Use
- When first loaded a dataset to understand its shape, columns, and quality.
- Investigating target distribution (skewness, class imbalances).
- Identifying correlations, outliers, or anomalies in data.
- Deciding data cleaning rules (imputations, trimmings).

## How to Use

### 1. Initial Dataset Profiling
Always start by checking shape, types, nulls, and basic statistical distributions.
```python
import pandas as pd

def profile_dataset(df: pd.DataFrame):
    print("--- Dataset Shape ---")
    print(df.shape)
    
    print("\n--- Data Types & Non-Null Counts ---")
    print(df.info())
    
    print("\n--- Descriptive Statistics ---")
    print(df.describe(include='all'))
    
    print("\n--- Missing Values Count ---")
    print(df.isnull().sum())
```

### 2. Handling Missing Values (Imputation)
Avoid dropping rows blindly. Apply business logic or statistical imputation.
```python
# Impute numerical column with median
df['age'] = df['age'].fillna(df['age'].median())

# Impute categorical column with mode
df['country'] = df['country'].fillna(df['country'].mode()[0])

# Keep record of imputation to avoid data leakage in ML
```

### 3. Detecting and Handling Outliers
Use the IQR (Interquartile Range) method to identify statistical anomalies.
```python
def detect_outliers_iqr(df: pd.DataFrame, column: str) -> pd.DataFrame:
    Q1 = df[column].quantile(0.25)
    Q3 = df[column].quantile(0.75)
    IQR = Q3 - Q1
    lower_bound = Q1 - 1.5 * IQR
    upper_bound = Q3 + 1.5 * IQR
    
    outliers = df[(df[column] < lower_bound) | (df[column] > upper_bound)]
    print(f"Found {len(outliers)} outliers in '{column}'")
    return outliers
```

## Best Practices
- 📊 **Target-First Visualization**: Always plot the target column first (e.g. histogram for regression targets, countplot for classification targets) to check for skewness or imbalances.
- 🚫 **No Placeholders in Charts**: Always use custom titles, label the x and y axes with units (e.g., "Revenue (USD)"), and show legends.
- 🧹 **Check Cardinality**: For categorical fields, print the number of unique categories to detect high-cardinality features before encoding.
