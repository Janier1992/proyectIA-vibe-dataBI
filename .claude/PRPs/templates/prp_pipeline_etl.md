# PRP: [Nombre del Pipeline/ETL]

## Goal / Objetivo
[Descripción del pipeline, de dónde provienen los datos, dónde se depositan y su valor]

## Data Profile & Lineage
- **Fuentes Origen**: [APIs, archivos CSV/Parquet, tablas DB de origen]
- **Destino**: [Bodega de datos, tablas de BI, archivos transformados]
- **Frecuencia/Volumen**: [ej: Carga diaria incremental, ~100k filas/día]

### Success Criteria (Criterios de Calidad de Datos)
- [ ] Cero duplicados en llaves primarias de la tabla destino.
- [ ] Campos requeridos (ej. `customer_id`, `created_at`) validados como NOT NULL.
- [ ] Conversión limpia de tipos (ej: strings de fecha a datetime).
- [ ] Logs informativos con recuento de filas procesadas.

---

## All Needed Context

### Esquemas de Entrada y Salida
- **Esquema de Origen**:
  - `campo_1` (tipo): descripción.
- **Esquema de Destino**:
  - `campo_1` (tipo): descripción.

### Gotchas y Casos de Borde Conocidos
- **Gotcha**: Faltas de codificación UTF-8 en archivos crudos de origen.
- **Gotcha**: Cuidado con zonas horarias (UTC vs local).

---

## Implementation Blueprint

### Data Models / Schema validation (Pandera or SQL DDL)
```python
# Ejemplo de esquema Pandera
```

### Lista de Tareas (Task List)
```yaml
Task 1: Setup Ingestion
  CREATE: src/ingestion/loader.py
  VALIDATE: Load raw dataset and display shape

Task 2: Transformation Logic
  CREATE: src/transformations/cleaner.py
  VALIDATE: Verify row count before and after filters

Task 3: Loading to DB
  CREATE: src/utils/db.py
  VALIDATE: Query destination table to check successful insert
```

### Pseudocódigo de Transformaciones
```python
# Lógica paso a paso
```

---

## Validation Loop (Calidad de Datos)

### Level 1: Syntax & Code Quality
```bash
ruff check src/
mypy src/
```

### Level 2: Unit Tests (Transformations Mocking)
```bash
pytest tests/ -v
```

### Level 3: Data Quality Checks (Real Sample)
- [ ] Recuento de nulos: `df.isnull().sum()`
- [ ] Recuento de duplicados: `df.duplicated().sum()`
- [ ] Chequeo de totales agregados.
