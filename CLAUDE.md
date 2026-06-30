# Proyecto: Motor Agéntico de BI y Ciencia de Datos

Este archivo es la fuente de verdad para el desarrollo en cualquier proyecto de datos que utilice este espacio de trabajo. Establece las reglas globales, los principios de desarrollo y el protocolo agéntico de datos para **Claude Code**, **Gemini** y otros asistentes de IA.

---

## 🎯 Principios de Desarrollo (Context Engineering para Datos)

### Filosofía de Diseño
- **KISS (Keep It Simple, Stupid)**: Prefiere transformaciones directas y legibles en dataframes y queries. Evita la sobre-ingeniería en pipelines pequeños.
- **YAGNI (You Aren't Gonna Need It)**: Limpia y procesa únicamente las columnas y filas necesarias para responder a las necesidades de negocio del sprint.
- **DRY (Don't Repeat Yourself)**: Minimiza la duplicación. Encapsula lógica de conexión de datos, transformaciones de limpieza y graficado en utilidades comunes.
- **SOLID / Modularidad**: Desacopla la ingesta, transformación y consumo.

### Límites de Archivo y Funciones
- **Scripts y Módulos de Python**: Máximo 500 líneas por archivo para garantizar la modularidad.
- **Notebooks de Jupyter**: Máximo 30 celdas de código. Estructurar con títulos claros de Markdown y documentar la interpretación de los resultados intermedios.
- **Funciones/Transformaciones**: Máximo 50 líneas.

---

## 📝 Convenciones de Nomenclatura para Datos

- **Variables y Funciones (Python/SQL)**: `snake_case` (ej: `load_sales_data`, `clean_nulls`, `df_sales`)
- **Clases**: `PascalCase` (ej: `DataIngestor`, `ModelTrainer`)
- **Constantes**: `UPPER_SNAKE_CASE` (ej: `RAW_DATA_PATH`, `DB_PORT`)
- **Archivos y Carpetas**: `snake_case` para archivos de Python (ej: `etl_pipeline.py`) y `kebab-case` para configuraciones generales.
- **Notebooks de Jupyter**: Numeración secuencial (ej: `01_eda.ipynb`, `02_model_training.ipynb`).
- **Esquemas de Base de Datos**: `snake_case` para tablas y columnas (ej: `fact_sales`, `dim_customers`, `customer_id`).

---

## 🔄 Protocolo de Desarrollo Agéntico de Datos (Bucle Agéntico)

Para tareas de datos complejas, se debe seguir estrictamente este flujo:

1. **Delimitar el Problema de Datos**: Definir el alcance (fuentes de datos, volumen), KPIs objetivo y criterios de éxito técnicos (ej. métricas de modelos, velocidad de carga).
2. **Análisis de Contexto e Ingeniería Inversa**: Explorar el esquema de datos crudos, identificar nulos, duplicados y linaje de datos actual.
3. **Planificación Jerárquica (PRP de Datos)**: Crear una Propuesta de Requerimientos de Producto (PRP) usando la plantilla correspondiente (`prp_pipeline_etl.md`, `prp_analisis_visualizacion.md` o `prp_modelo_ml.md`).
4. **Ejecución Iterativa (0% -> 100%)**: Implementar por tareas, validando el shape y data types de los DataFrames tras cada bloque lógico.
5. **Validación Continua**: Ejecutar lints, formateadores, pruebas unitarias y de calidad de datos (duplicados, consistencia matemática, huérfanos).
6. **Reporte Final**: Mostrar métricas del modelo, resumen de calidad del ETL e imágenes/reportes generados.

---

## 🛠️ Comandos del Motor Agéntico (Claude Code Commands)

Este kit contiene comandos agénticos listos para ser invocados en la línea de comandos de Claude Code o interpretados por otros agentes:

### 1. Inicialización de Contexto
- `/primer` - Ejecuta `.claude/commands/primer.md`. Lee la configuración, mapea las fuentes de datos del proyecto, esquemas y la arquitectura de datos existente.

### 2. Generación y Ejecución de PRPs
- `/generar-prp [archivo-requerimientos | "descripción"]` - Ejecuta `.claude/commands/generar-prp.md`. Realiza una exploración del codebase de datos y crea un plan estructurado (PRP) en `PRPs/` basado en el tipo de feature (ETL, Visualización o ML).
- `/ejecutar-prp PRPs/[nombre-prp].md` - Ejecuta `.claude/commands/ejecutar-prp.md`. Lee el plan e implementa las tareas secuencialmente, autoverificando esquemas y resultados.

### 3. Exploración de Datos
- `/explorador` - Ejecuta `.claude/commands/explorador.md`. Inspecciona la estructura de los datasets (.csv, .parquet, bases de datos locales), tablas SQL, esquemas y notebooks.

---

## ❌ Prácticas Prohibidas (Critical Anti-Patterns de Datos)

- ❌ **Ignorar la calidad y distribución de datos**: No ignores duplicados, nulos inexplicados u outliers sin justificación o imputación controlada.
- ❌ **Hardcodear rutas absolutas**: Usa siempre rutas relativas basadas en el directorio del proyecto o variables de entorno para ubicar datasets.
- ❌ **Saltarse la validación de esquemas**: No asumas que los datos de entrada mantendrán siempre la misma estructura. Usa guards o validaciones preventivas.
- ❌ **Realizar joins sin validar cardinalidad**: Evita joins cartesianos involuntarios que multipliquen filas exponencialmente.
- ❌ **Falta de logging en pipelines**: No dejes correr procesos de ETL o entrenamientos a ciegas; loggea siempre el número de registros leídos, descartados e insertados.
- ❌ **Ignorar la fuga de datos (Data Leakage)**: En Machine Learning, nunca utilices información del conjunto de test durante el feature engineering o entrenamiento.
