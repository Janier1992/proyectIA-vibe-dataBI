---
description: "Genera una Propuesta de Requerimientos de Producto (PRP) de datos con investigación profunda de datasets, linajes y queries."
argument-hint: "[archivo-requerimientos o descripcion-feature-datos]"
---

# Generador de PRP de Datos

Crea un documento PRP comprensivo enfocado en datos que permita una implementación precisa sin ambigüedades en un solo pase.

## Archivo de Input: $ARGUMENTS
Si se proporciona un archivo (ej: `REQUIREMENTS.md`), se leerá primero. Si es texto, se utilizará como descripción de la feature o del pipeline de datos a construir.

## 🔍 Fase 1: Research y Exploración del Linaje

### 1.1 **Análisis del Codebase de Datos**
**IMPORTANTE: Invoca al subagente adecuado según la naturaleza del requerimiento:**
- **Pipelines ETL, Carga y SQL**: Usa al subagente `arquitecto-datos`.
- **Análisis de Datos, Modelos y Experimentos**: Usa al subagente `cientifico-datos`.
- **Visualización, Dashboards e Informes**: Usa al subagente `analista-bi`.
- **Calidad de Datos, Limpieza y Validación**: Usa al subagente `ingeniero-calidad-datos`.

**Realiza búsquedas directas en el espacio de trabajo:**
- **Estructuras Existentes**: Busca scripts de procesamiento similares (ej. pandas, sql, duckdb).
- **Esquemas de Tablas**: Busca modelos dbt, sentencias DDL o esquemas definidos.
- **Validaciones Existentes**: Busca pruebas unitarias y validaciones de datos (pytest, pandera).

### 1.2 **Investigación Externa**
Si usas nuevas herramientas, realiza búsquedas sobre:
- Buenas prácticas del algoritmo o transformación a usar.
- Documentación de APIs origen o conectores.
- Pitfalls comunes del framework de visualización (ej: caching en Streamlit).

---

## 📝 Fase 2: Generación del PRP

### 2.1 **Selección del Template**
El comando elegirá y completará el template adecuado en `.claude/PRPs/templates/`:
- `prp_pipeline_etl.md` - Para ingesta, transformaciones SQL/Pandas.
- `prp_analisis_visualizacion.md` - Para dashboards, gráficos y reportes.
- `prp_modelo_ml.md` - Para entrenamiento y validación de modelos.
- `prp_base.md` - Caso base para cambios menores o híbridos.

### 2.2 **Contexto Crítico a Incluir**
- **Data Lineage (Linaje)**: Origen -> Transformación -> Destino.
- **Gotchas de Datos**: Fuga de datos, duplicación en joins, nulos inesperados, límites de memoria.
- **Tree deseado**: Muestra qué scripts, notebooks o modelos se crearán o modificarán.

---

## 📦 Formato del Output del PRP de Datos

El archivo generado se guardará en `PRPs/[nombre-feature]-[YYYY-MM-DD].md` con el siguiente formato:

```markdown
# PRP: [Nombre del Requerimiento de Datos]

## Goal / Objetivo
[Descripción de lo que se construirá y su valor de negocio]

## Data Profile & Lineage
- **Origen de datos**: [Rutas, APIs, tablas de origen]
- **Volumen estimado**: [Frecuencia de actualización y tamaño]
- **Esquema de entrada**: [Columnas clave, tipos]
- **Esquema de salida**: [Estructura en la base analítica o dashboard]

## Success Criteria (Métricas Técnicas)
- [ ] [Ej: Cero registros huérfanos tras Join]
- [ ] [Ej: Coeficiente R2 > 0.82 en validación]
- [ ] [Ej: Menos de 1% de registros descartados por nulos]

## Implementation Blueprint
- **Modelos de Datos / Esquemas**: Esquemas Pandera/Pydantic/SQL compilados.
- **Lista de Tareas (Task List)**: Secuencia de desarrollo incremental.
- **Pseudocódigo de Transformaciones**: Detalle paso a paso de la lógica.

## Validation Loop (Calidad de Datos)
- **Nivel 1 (Sintaxis y Tipos)**: Linters de Python, type check.
- **Nivel 2 (Pruebas Unitarias)**: Test unitarios con mocks de datos pequeños.
- **Nivel 3 (Validación de Calidad)**: Test de nulos, duplicados, totales matemáticos y cardinalidad en el set real.

## Confidence Score: _/10
```
