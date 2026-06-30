# Reglas del Workspace - proyectIA-vibe-coding (BI, Analítica y Ciencia de Datos)

Este archivo establece las directrices de desarrollo, convenciones de codificación y protocolos del motor agéntico que deben seguir todos los asistentes de IA (incluyendo Gemini) al programar en este espacio de trabajo enfocado en datos.

---

## 🎯 Principios de Desarrollo de Datos

### Filosofía de Diseño
- **KISS (Keep It Simple, Stupid)**: Prefiere transformaciones paso a paso legibles. Evita el uso de expresiones lambda ultra complejas o consultas SQL anidadas de forma ilegible.
- **YAGNI (You Aren't Gonna Need It)**: No almacenes ni transformes datos que no se vayan a utilizar para resolver la pregunta de negocio actual o los KPIs definidos.
- **DRY (Don't Repeat Yourself)**: Extrae a funciones o módulos reutilizables las conexiones a bases de datos, lógica de limpieza común y visualizaciones recurrentes.
- **SOLID / Modularidad**: Desacopla estrictamente las fases de tu proyecto:
  1. *Ingesta* (extracción de fuentes de origen).
  2. *Transformación* (limpieza, normalización y agregación).
  3. *Consumo* (entrenamiento de modelos, reportería o dashboards de BI).

### Límites de Archivo y Código
- **Scripts y Módulos de Python**: Máximo de 500 líneas de código para asegurar mantenibilidad.
- **Notebooks de Jupyter (`.ipynb`)**: Estructurados jerárquicamente con celdas de Markdown explicativas. Máximo 30 celdas de código por notebook para evitar archivos inmanejables.
- **Funciones/Transformaciones**: Máximo de 50 líneas de código. Cada función debe realizar una única operación lógica sobre los datos.

---

## 📝 Convenciones de Nomenclatura para Datos

- **Variables y Funciones (Python/SQL)**: `snake_case` (ej: `load_sales_data`, `clean_null_values`, `sales_df`).
- **Clases**: `PascalCase` (ej: `DataIngestor`, `ModelTrainer`).
- **Constantes**: `UPPER_SNAKE_CASE` (ej: `RAW_DATA_DIR`, `TARGET_COLUMN`, `MYSQL_PORT`).
- **Archivos de Código (Python)**: `snake_case` (ej: `data_processing.py`, `feature_engineering.py`).
- **Notebooks de Jupyter**: Prefijo numérico ordenado para el pipeline de análisis (ej: `01_exploratory_analysis.ipynb`, `02_model_training.ipynb`).
- **Tablas y Columnas en Base de Datos**: `snake_case` (ej: `fact_sales`, `dim_customers`, `customer_id`).
- **Tipado Estático**: En Python, usa type hints (`pandas.DataFrame`, `str`, `int`, `Optional`, etc.) en todas las firmas de funciones para prevenir errores de tipo durante la ejecución.

---

## 🔄 Protocolo de Desarrollo: Bucle Agéntico para Datos

Para cualquier requerimiento, sigue de forma estricta el **Bucle Agéntico de Datos**:

1. **Delimitar el Problema de Datos**:
   - Identificar las fuentes de datos (CSV, SQL, APIs) y el volumen esperado.
   - Definir las preguntas de negocio y los KPIs/Métricas objetivo.
   - Definir los criterios de éxito técnicos (ej: Accuracy > 0.85, query execution < 2s, pipeline de ETL sin nulos en campos clave).

2. **Ingeniería Inversa y Análisis de Contexto**:
   - Explorar el esquema de datos crudos (tipos, nulos, cardinalidad).
   - Analizar el linaje de datos existente en el codebase (dónde se cargan y transforman actualmente).
   - Validar que las librerías necesarias (`pandas`, `duckdb`, `scikit-learn`, etc.) estén disponibles.

3. **Planificación Jerárquica (PRP de Datos)**:
   - Diseñar el plan en base a las plantillas específicas: `prp_pipeline_etl.md` (ETL), `prp_analisis_visualizacion.md` (Visualización/Dashboards) o `prp_modelo_ml.md` (Modelado).

4. **Ejecución Iterativa y Validación de Esquemas (0% -> 100%)**:
   - Realizar transformaciones paso a paso.
   - Validar el tamaño y esquema (`shape`, `columns`, `dtypes`) de los DataFrames tras cada paso de transformación.
   - Si ocurre un error, verificar anomalías en los datos de entrada (nulos inesperados, tipos cambiados).

5. **Validación de Calidad Continua**:
   - Ejecutar pruebas de calidad de datos (chequear duplicados, filas huérfanas en joins, consistencia matemática de totales agregados).
   - Ejecutar los tests unitarios creados para las funciones de limpieza.

6. **Reporte Final**:
   - Presentar resumen del linaje de datos, cambios en los esquemas, rendimiento técnico y visualizaciones de los resultados.

---

## 🔌 Protocolo de Error-First (Manejo Predictivo de Excepciones de Datos)

- **Validación Preventiva (Schema Guards)**: Antes de realizar operaciones de transformación, valida que las columnas requeridas existan en el dataset. Lanza excepciones explícitas y descriptivas si faltan columnas.
- **Robustez en Conexiones**: Incluye bloques `try/except` con reintentos y timeouts al conectar a bases de datos o APIs de datos externas.
- **Manejo de Datos Vacíos/Anómalos**: Define de antemano el comportamiento frente a nulos o duplicados (ej: imputación, eliminación o alerta).
- **Logs de Auditoría de ETL**: Cada pipeline debe loggear métricas clave al ejecutarse:
  - 📥 Número de filas leídas.
  - 🧼 Número de filas filtradas/eliminadas por mala calidad.
  - 📤 Número de filas escritas en el destino.
  - ⏱️ Tiempo total de procesamiento.
