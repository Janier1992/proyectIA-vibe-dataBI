# PRP: [Nombre del Dashboard/Visualización]

## Goal / Objetivo
[Descripción de las preguntas de negocio que responde este reporte y su audiencia]

## User Experience & UI Layout
- **KPI Cards (Top)**: [Métricas principales, ej: Ventas Totales, Margen %, Nuevos Clientes]
- **Charts (Middle)**: [Tipos de gráficos, ej: Tendencia de ventas mensual (Línea), Margen por categoría (Barras)]
- **Filters (Sidebar/Header)**: [Filtro de fecha, multiselect de categoría, selector de región]
- **Details (Bottom)**: [Tabla transaccional detallada con ordenamiento y paginación]

### Success Criteria (Criterios de Éxito Visual y de Rendimiento)
- [ ] data-to-ink ratio optimizado (cero decoraciones innecesarias, foco en los datos).
- [ ] Paleta de colores HSL consistente con branding analítico (ej. evitar rojos chillones excepto para alertas).
- [ ] Tiempos de recarga de gráficos < 1.5s (uso eficiente de cache/`st.cache_data` en Streamlit).
- [ ] Interactividad activa (tooltips legibles, links a detalles).

---

## All Needed Context

### Métricas y Fórmulas
- **Métrica 1**: [Nombre]
  - **Fórmula**: `metric = SUM(revenues) / SUM(costs) - 1`
  - **Interpretación**: [Cómo leerlo]

### Fuentes y Consultas SQL / Pandas
- **DataFrame de entrada**: `df_processed_sales`
- **Agrupación requerida**: `df.groupby(['region', 'month']).agg({'revenue': 'sum'})`

---

## Implementation Blueprint

### Dashboard Structure & Wireframe
- **Sidebar**:
  - `st.date_input("Rango de Fechas")`
  - `st.multiselect("Categorías")`
- **Main Panel**:
  - `col1, col2, col3 = st.columns(3)` -> KPI Cards
  - `st.plotly_chart(fig_trend)`
  - `st.dataframe(df_details)`

### Lista de Tareas (Task List)
```yaml
Task 1: Design components
  CREATE: src/components/metrics.py
  VALIDATE: Renders cards with static mock values

Task 2: Integrated charts
  CREATE: src/components/charts.py
  VALIDATE: Verify Plotly figure renders correctly in isolation

Task 3: Layout and filtering wiring
  MODIFY: src/app.py
  VALIDATE: Verify filters refresh graphs on click without error
```

---

## Validation Loop (UI & Performance)

### Level 1: Syntax & Code Quality
```bash
ruff check src/
```

### Level 2: Component Tests
- [ ] Comprobar que el data provider entrega DataFrames no vacíos.
- [ ] Comprobar que los selectores manejan valores nulos o selecciones vacías sin crashear la aplicación.
