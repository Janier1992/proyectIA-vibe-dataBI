---
description: "Inicializa el contexto del proyecto de datos para el asistente AI. Utilízalo al comenzar una conversación para que Claude entienda el stack de datos de inmediato."
---

# Primer: Contexto Inicial del Proyecto de Datos

Proporciona un resumen estructurado del proyecto de datos al asistente AI para que comprenda de inmediato las fuentes, transformaciones, esquemas y objetivos analíticos.

---

## Proceso de Contextualización de Datos

### 1. **Leer Documentación y Configuración**
El asistente leerá el proyecto en el siguiente orden de prioridad:
1. **CLAUDE.md** - Reglas y convenciones analíticas del proyecto.
2. **README.md** - Arquitectura de datos, orígenes y métricas de negocio.
3. **data_dictionary.md** o carpetas de metadatos (si existen) - Definición de tablas y columnas.
4. **requirements.txt** o **pyproject.toml** - Dependencias de transformación y modelado (pandas, scikit-learn, duckdb, dbt).

### 2. **Analizar Estructura del Directorio de Datos**
El asistente buscará patrones de organización de datos:
- `data/raw/`, `data/processed/` - Dónde se almacenan los sets de datos locales.
- `src/ingestion/`, `src/transformations/` - Scripts del pipeline ETL.
- `notebooks/` - Experimentos estadísticos o modelamiento en Jupyter.
- `models/` - Archivos binarios de modelos de Machine Learning.

### 3. **Mapear el Stack y Fuentes de Datos**
El asistente identificará:
- **Fuentes**: APIs externas, archivos planos (CSV, Parquet), o bases de datos (Postgres, DuckDB, Snowflake).
- **Herramientas de Procesamiento**: Pandas, Polars, DuckDB, PySpark o dbt.
- **Herramientas de Visualización**: Streamlit, Plotly, Dash o integraciones de Power BI.
- **Librerías de ML**: Scikit-Learn, XGBoost, PyTorch, MLflow para tracking.

### 4. **Presentar Resumen Ejecutivo al Usuario**
El asistente generará un reporte de inicialización:

```markdown
# 📊 Resumen Ejecutivo del Proyecto de Datos

## 🎯 Objetivo de Negocio y KPIs
[Explicación de qué decisiones de negocio se guían con estos datos y los KPIs clave]

## 🏗️ Arquitectura de Datos
- **Tipo de Proyecto**: [ETL Pipeline / Dashboard de BI / Modelo Predictivo / Híbrido]
- **Storage**: [Local (DuckDB/Parquet/CSV) o Remoto (Snowflake/Postgres)]
- **Orquestación**: [Scripts de Python / dbt / Prefect / Airflow]

## 🛠️ Stack Tecnológico
- **Procesamiento**: [Pandas, Polars, SQL]
- **Visualización/Consumo**: [Streamlit, Dash, Plotly]
- **Ciencia de Datos / ML**: [Scikit-Learn, XGBoost, MLflow]

## 📂 Estructura de Directorios Clave
```
[Árbol resumido de carpetas y archivos principales]
```

## 🔌 Fuentes y Destinos de Datos
- **Entrada (Ingesta)**: [Archivos de origen, APIs, tablas origen]
- **Salida (Consumo)**: [Esquema de bodega de datos, tablas de BI, archivos parquet]

## 🧼 Gobernanza y Calidad de Datos
- **Validación de Esquema**: [Pandera, Pydantic, dbt tests, None]
- **Tests de Calidad**: [pytest, dbt test]

## 🚀 Siguiente Paso
Tengo el contexto de tus datos. ¿En qué transformación, reporte o modelo quieres que trabajemos?
```
