# Bucle Agéntico para Proyectos de Datos

Metodología sistemática para resolver problemas analíticos y de datos mediante deconstrucción, planificación jerárquica y ejecución iterativa paso a paso.

## Concepto

El **bucle agéntico de datos** es un proceso donde el agente:
1. Delimita el problema de datos (KPIs, orígenes, volumen).
2. Realiza ingeniería inversa analítica (inspección de calidad, nulos, esquemas).
3. Genera un plan de desarrollo estructurado (PRP de Datos).
4. Ejecuta de forma iterativa de 0% a 100%, validando el esquema y shape de los DataFrames tras cada paso.

## Proceso de Ejecución

### 1. **DELIMITAR PROBLEMA(S)**
   - Identificar el objetivo analítico o predictivo.
   - Definir KPIs de negocio y métricas técnicas del modelo o pipeline.
   - Definir criterios de éxito (ej: R2 > 0.85, 100% de consistencia de montos agregados).
   - Establecer el volumen y formato de los datos de entrada (CSV, SQL, API).

### 2. **INGENIERÍA INVERSA ANALÍTICA**
   - ¿Qué tablas o campos de origen componen los datos?
   - ¿Qué dependencias de joins o llaves existen?
   - ¿Cuál es la proporción de valores nulos o atípicos?
   - ¿Qué transformaciones intermedias se requieren?

**Ejemplo de Deconstrucción:**
```
Requerimiento: "Crear un reporte de Churn de clientes"
↓ Ingeniería Inversa:
- ¿Origen? (Tabla fact_events, dim_customers)
- ¿Definición de Churn? (Clientes sin actividad en los últimos 90 días)
- ¿Granularidad? (Mensual, regional)
- ¿Transformación? (Agregación por cliente, cálculo de fecha de última actividad)
- ¿Validación? (Cero IDs duplicados en el reporte final)
```

### 3. **PLANIFICACIÓN JERÁRQUICA (TodoTask)**
   - Crear un plan estructurado dividido en tareas secuenciales (ingesta -> limpieza -> agregación -> consumo).
   - Estimar complejidad y prever validaciones en cada etapa.

### 4. **EJECUCIÓN ITERATIVA (0→100)**

**Bucle por cada tarea de datos:**
```
WHILE tareas pendientes:
  1. Marcar tarea como in_progress
  2. Implementar transformación o query
  3. Validar resultado (imprimir shapes, columnas, chequear nulos y duplicados)
  4. IF error o inconsistencia:
       - Analizar anomalía en los datos origen
       - Ajustar la lógica de limpieza
       - Re-ejecutar
     ELSE:
       - Marcar como completed
  5. Pasar a siguiente tarea
```

---

## Ejemplo de Planificación y Progreso

**Problema:** "ETL de Ventas Mensuales e Inyección en DWH local"

**TodoTask Generado:**
```
✅ Ingesta de datos crudos
   ✅ Leer CSVs origen y validar codificación UTF-8
   ✅ Crear base de datos local DuckDB
   ✅ Insertar datos crudos en la tabla raw_sales
   
🔄 Transformaciones de limpieza y negocio
   ✅ Limpiar montos negativos y formatear fechas
   🔄 Calcular comisiones agregadas por vendedor (en progreso)
   ⏳ Validar joins contra tabla dim_employees (evitar huérfanos)
   
⏳ Carga y Reporte final
   ⏳ Cargar resultados en la tabla fact_monthly_sales
   ⏳ Generar reporte estático con Plotly en PDF
   
⏳ Calidad y Pruebas
   ⏳ Crear test unitario en pytest para lógica de comisiones
   ⏳ Validar totales agregados finales contra totales origen
```

**Progreso:** 50% (4 de 8 subtareas completadas)

## Cuándo usar este enfoque
- ✅ Construcción de pipelines de datos y procesos ETL.
- ✅ Análisis Exploratorios complejos (EDA).
- ✅ Desarrollo y entrenamiento de modelos predictivos de Machine Learning.
- ✅ Construcción de reportes de BI y dashboards interactivos.
- ❌ Correcciones ortográficas en comentarios o scripts de un solo paso.
