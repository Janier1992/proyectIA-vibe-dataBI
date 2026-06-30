# PRP: [Nombre del Requerimiento de Datos]

## Goal / Objetivo
[Descripción del resultado analítico, predictivo o del pipeline de datos a construir y su impacto]

## Why / Por qué
- [Valor de negocio: ¿Qué decisiones se tomarán con esta información?]
- [Integración con reportes, dashboards o pipelines existentes]
- [Problemas de calidad o de negocio que resuelve]

## What / Qué
[Comportamiento esperado del procesamiento, visualización o modelamiento de datos]

### Success Criteria (Criterios de Éxito)
- **Técnicos**: [ej: Tiempo de procesamiento < 10s, Coeficiente R2 > 0.85, 0% duplicados]
- **De Negocio**: [ej: Mapeo completo de las ventas por canal y su margen]

---

## All Needed Context

### Data Lineage & Sources (Linaje y Orígenes)
```yaml
Data_Sources:
  - path: [ruta/al/archivo/o/tabla]
    format: [CSV / Parquet / SQL Table]
    critical_columns: [lista de columnas clave]
    
Data_Target:
  - path: [ruta/al/destino]
    format: [DuckDB table / Parquet / Dashboard view]
```

### Known Gotchas (Casos de Borde y Limitaciones de Datos)
- **Gotcha**: [Valores nulos en variables de agrupamiento]
- **Gotcha**: [Duplicación de registros en Joins debido a relaciones N:M]

---

## Implementation Blueprint

### Data Models & Schema Validation
```python
# Ejemplo de esquema Zod, Pydantic, Pandera o sentencias DDL
```

### Lista de Tareas (Task List)
```yaml
Task 1: Ingestion
  CREATE/MODIFY: src/ingestion/
  VALIDATE: Verify shape and dtypes of input datasets

Task 2: Transformation
  CREATE/MODIFY: src/transformations/
  VALIDATE: Check row count and total value matches target balances

Task 3: Consuming Layer
  CREATE/MODIFY: src/models/ or src/app.py
  VALIDATE: Verify model metrics or chart renders correctly
```

### Pseudocódigo de las Tareas
```python
# Lógica de transformación paso a paso
```

---

## Validation Loop (Calidad y Código)

### Level 1: Syntax & Style (Python/SQL)
```bash
ruff check src/
mypy src/
```

### Level 2: Unit Tests (pytest)
```bash
pytest tests/ -v
```

### Level 3: Data Integrity Checks
- [ ] Chequeo de duplicados.
- [ ] Chequeo de nulos en columnas obligatorias.
- [ ] Validación de la consistencia matemática de sumas acumuladas.