---
description: "Explora y comprende la estructura de un proyecto de datos: datasets, esquemas, pipelines y notebooks."
---

# Explorador de Proyecto de Datos

Explora y comprende el contexto técnico, flujo e integridad de los datos en este espacio de trabajo.

## Pasos de Exploración Analítica

1. **Estructura y Linaje de Datos**
   - Usa `list_dir` o comandos de terminal para ver la organización del proyecto.
   - Identifica carpetas de almacenamiento (`data/raw`, `data/processed`) y scripts del pipeline (`src/`).
   - Ubica notebooks de Jupyter (`notebooks/`) e identifica el orden secuencial del análisis.

2. **Esquema de Bases de Datos e Insumos**
   - Busca archivos de bases de datos locales (`.db`, `.sqlite`, `.parquet`).
   - Inspecciona los archivos de configuración de base de datos o de transformación (`dbt-project.yml`, `config.yaml`).
   - Lee archivos descriptivos de metadatos o el diccionario de datos (`data_dictionary.md` si existe).

3. **Módulos de Transformación y Modelamiento**
   - Examina scripts clave de ingesta (`data_loader.py`) y de limpieza (`clean_data.py`).
   - Revisa dependencias analíticas (`requirements.txt`, `pyproject.toml`) para identificar frameworks en uso.
   - Identifica binarios de modelos guardados (`models/*.pkl`).

## Objetivo

Proporcionar una comprensión sistemática del layout del proyecto analítico, identificando las fuentes, transformaciones y puntos de consumo para asegurar que el agente entienda el flujo completo del linaje de datos.