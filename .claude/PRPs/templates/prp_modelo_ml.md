# PRP: [Nombre del Experimento/Modelo ML]

## Goal / Objetivo
[Descripción del problema predictivo o estadístico y cómo ayudará a la toma de decisiones]

## Experiment Design & Target
- **Variable Objetivo (Target)**: [Nombre de la columna y tipo: binaria/continua/multiclase]
- **Métricas de Evaluación Clave**: [ej: F1-Score, ROC-AUC, RMSE, MAE, R2]
- **Estrategia de Validación**: [ej: Stratified 5-Fold CV, TimeSeriesSplit (3 folds)]

### Success Criteria (Criterios de Éxito de Ciencia de Datos)
- [ ] Métrica objetivo alcanzada en el conjunto de test (ej: ROC-AUC > 0.85).
- [ ] Ausencia de fuga de datos (Data Leakage) en las transformaciones.
- [ ] Reproducibilidad garantizada con semillas (`random_state=42`).
- [ ] El modelo se exporta correctamente en formato serializado (.pkl, .joblib, .onnx).

---

## All Needed Context

### Datos de Entrada (Train/Test splits)
- **Ruta de datos de entrenamiento**: `data/train.csv`
- **Ruta de datos de prueba**: `data/test.csv`

### Feature Engineering Plan
- **Variables Categóricas**: [Encoding propuesto: OneHot, Target Encoding]
- **Variables Numéricas**: [Tratamiento: RobustScaler, StandardScaler, log transform]
- **Imputación de Nulos**: [Media, mediana, KNNImputer, flag constante]

---

## Implementation Blueprint

### Model Algorithm & Parameters
```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(
    n_estimators=100,
    max_depth=6,
    random_state=42,
    class_weight="balanced"
)
```

### Lista de Tareas (Task List)
```yaml
Task 1: Baseline Model
  CREATE: src/models/train.py
  VALIDATE: Train baseline model and log baseline metrics on test fold

Task 2: Feature Engineering & pipeline
  CREATE: src/features/build_features.py
  VALIDATE: Compare CV score before and after new features

Task 3: Export & Serialization
  MODIFY: src/models/train.py (add saving logic)
  VALIDATE: Load pickle file and predict on a single mock instance
```

---

## Validation Loop (ML Metrics & Style)

### Level 1: Syntax & Code Quality
```bash
ruff check src/
```

### Level 2: Metric Checks & Overfitting diagnostics
- [ ] Comparar métricas en entrenamiento vs validación.
- [ ] Graficar matriz de confusión o distribución de residuos.
- [ ] Verificar que el tamaño de los inputs coincide en predicción.
