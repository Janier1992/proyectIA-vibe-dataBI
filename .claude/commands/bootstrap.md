---
description: "Inicializa un nuevo proyecto de datos con una estructura limpia según el stack seleccionado por el usuario. Uso: /bootstrap [pipeline-etl | dashboard-bi | ciencia-datos]"
argument-hint: "[pipeline-etl | dashboard-bi | ciencia-datos]"
---

# Comando `/bootstrap` - Inicialización de Proyectos de Datos

Este comando automatiza el andamiaje inicial del stack de datos seleccionado por el usuario, creando las carpetas y los archivos base listos para procesar, modelar o visualizar.

---

## 🛠️ Stacks Soportados

### 1. **`pipeline-etl` (Ingeniería de Datos)**
Crea una estructura robusta en Python para ingesta, limpieza y almacenamiento utilizando DuckDB o Pandas.
**Estructura a Generar**:
```
project/
├── data/
│   ├── raw/                 # Datos de origen (CSVs, JSONs, Parquet)
│   ├── processed/           # Datos limpios y procesados
│   └── serving/             # Bodega local (ej. database.db de DuckDB)
├── src/
│   ├── ingestion/           # Extracción y lectura de fuentes
│   │   └── data_loader.py
│   ├── transformations/     # Lógica de limpieza y agregación
│   │   └── clean_data.py
│   ├── utils/               # Conexión DB y logger estructurado
│   │   ├── db_connection.py
│   │   └── logger.py
│   └── main.py              # Orquestador principal del pipeline
├── tests/                   # Pruebas unitarias de transformaciones
│   └── test_clean_data.py
├── config.yaml              # Parámetros del ETL y rutas
└── requirements.txt         # pandas, duckdb, pyyaml, pytest
```

### 2. **`dashboard-bi` (Visualización y Reportería)**
Crea una aplicación interactiva en Python usando Streamlit con diseño premium y HSL adaptados.
**Estructura a Generar**:
```
project/
├── assets/
│   └── style.css            # Estilos personalizados y tokens HSL
├── src/
│   ├── components/          # Tarjetas de KPI, gráficos reutilizables
│   │   └── metrics_cards.py
│   ├── data_provider.py     # Carga e inicialización de caché de datos
│   └── app.py               # Entrada del Dashboard de Streamlit
├── data/                    # Mocks o datos locales
│   └── sales_mock.csv
├── requirements.txt         # streamlit, pandas, plotly, plotly-express
└── README.md                # Guía de KPIs e interpretación del tablero
```

### 3. **`ciencia-datos` (Modelado y Analítica Avanzada)**
Crea un entorno de experimentación basado en Jupyter Notebooks y scikit-learn.
**Estructura a Generar**:
```
project/
├── notebooks/               # Notebooks ordenados de experimentación
│   ├── 01_exploratory_analysis.ipynb
│   └── 02_model_training.ipynb
├── src/
│   ├── features/            # Feature Engineering e imputación
│   │   └── feature_engineering.py
│   ├── models/              # Scripts de entrenamiento y predicción
│   │   └── train_model.py
│   └── utils.py
├── models/                  # Binarios de modelos entrenados (.pkl, .joblib)
├── data/
│   ├── train.csv
│   └── test.csv
└── pyproject.toml           # Configuración de Poetry (scikit-learn, mlflow, ipykernel)
```

---

## 🔄 Proceso de Ejecución de `/bootstrap`

1. **Detectar Argumento**: Leer el tipo de proyecto seleccionado (`$ARGUMENTS`).
2. **Crear Estructura**: Crear de forma recursiva los directorios de la estructura correspondiente en la raíz del proyecto (sin pisar las carpetas de configuración agéntica `.claude/` y `.agents/`).
3. **Generar Archivos Base**:
   - Crear los archivos de punto de entrada (`main.py`, `app.py` o los notebooks secuenciales).
   - Escribir mock de datos de prueba para asegurar que el pipeline o dashboard funcione inmediatamente tras la inicialización.
   - Inyectar el logger estructurado o variables CSS para asegurar el estilo estético del dashboard.
4. **Instalar Dependencias Básicas**: Proponer el comando de instalación de paquetes correspondientes (ej: `pip install -r requirements.txt` o `poetry install`).
5. **Configurar Entorno**: Crear archivo `.env.example` con las credenciales necesarias (ej: si se conecta a un DWH remoto como Snowflake o BigQuery).
6. **Reportar Éxito**: Mostrar el árbol del proyecto inicializado y los comandos para ejecutar el pipeline o arrancar el servidor local del dashboard.
