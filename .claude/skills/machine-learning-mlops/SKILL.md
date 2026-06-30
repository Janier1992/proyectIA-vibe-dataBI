---
name: machine-learning-mlops
description: Structuring machine learning workflows (feature engineering, cross-validation splits, metrics logging, serialization, model registry). Use when training or deploying models.
license: MIT
---

# Machine Learning & MLOps Guidelines

## Purpose
Provide standard guidelines and design patterns for training machine learning models, ensuring high quality, reproducibility, and smooth transitions from Jupyter notebooks to production scripts.

## When to Use
- Implementing training scripts (Scikit-Learn, LightGBM, XGBoost).
- Setting up cross-validation splits and evaluation logic.
- Saving trained models to files or logging to MLflow.
- Preparing feature engineering pipelines.

## How to Use

### 1. Robust Cross-Validation & Seed setting
Always use a fixed random seed and appropriate splitting logic to evaluate the generalization capacity of the model.
```python
from sklearn.model_selection import StratifiedKFold
import numpy as np

# Set global seed for reproducibility
RANDOM_SEED = 42
np.random.seed(RANDOM_SEED)

def train_with_cv(X, y):
    # Use StratifiedKFold for classification to maintain class balance in folds
    skf = StratifiedKFold(n_splits=5, shuffle=True, random_state=RANDOM_SEED)
    
    scores = []
    for fold, (train_idx, val_idx) in enumerate(skf.split(X, y)):
        X_train, y_train = X.iloc[train_idx], y.iloc[train_idx]
        X_val, y_val = X.iloc[val_idx], y.iloc[val_idx]
        
        # Fit and evaluate model...
        # scores.append(fold_score)
```

### 2. Standard Evaluation Metrics
Report appropriate metrics for the problem type. Do not rely solely on accuracy for imbalanced datasets.
```python
from sklearn.metrics import classification_report, roc_auc_score

def log_evaluation_metrics(y_true, y_pred, y_prob):
    print("Classification Report:")
    print(classification_report(y_true, y_pred))
    
    auc = roc_auc_score(y_true, y_prob)
    print(f"ROC-AUC: {auc:.4f}")
```

### 3. Model Serialization (Saving)
Export models together with their feature engineering preprocessors (using Pipeline) to avoid mismatch errors in production.
```python
import joblib
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier

def export_pipeline(X_train, y_train, model_path: str):
    # Encapsulate preprocessors and estimator in a single Pipeline object
    pipeline = Pipeline([
        ('scaler', StandardScaler()),
        ('classifier', RandomForestClassifier(random_state=RANDOM_SEED))
    ])
    
    # Train entire pipeline
    pipeline.fit(X_train, y_train)
    
    # Save pipeline object
    joblib.dump(pipeline, model_path)
    print(f"Saved model pipeline to {model_path}")
```

## Best Practices
- 🚫 **No Data Leakage**: Fit encoders or scalers only on training folds. Never fit on the entire dataset before splitting.
- 📦 **Save Pipeline, Not Just Model**: Always serialize preprocessors and models together.
- 🪵 **Track Experiments**: Log parameters, hyperparameters, and test metrics to MLflow or a structured log file.
