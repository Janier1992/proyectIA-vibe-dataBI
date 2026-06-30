# proyectIA-vibe-coding - Motor Agéntico de BI, Analítica y Ciencia de Datos

Este es un kit de inicio y motor de desarrollo agéntico universal optimizado para **proyectos de Inteligencia de Negocios (BI), Ingeniería de Datos, Analítica y Ciencia de Datos asistidos por Inteligencia Artificial (AI-Assisted Data Engineering & Science)**. Es compatible nativamente con **Gemini**, **Claude Code**, **Cursor**, **Windsurf** y otros LLMs o IDEs.

Contiene las instrucciones de contexto, agentes analíticos especializados, comandos de terminal personalizados, plantillas de requerimientos y habilidades (skills) que estructuran y automatizan el ciclo de vida de los datos, desde la extracción e ingesta hasta el modelado predictivo y la visualización de dashboards.

---

## 📂 Estructura del Kit de Datos

```
proyectIA-vibe-coding/
├── .claude/                   # Motor agéntico para Claude Code
│   ├── PRPs/                  # Historial y plantillas de Requerimientos de Producto (Datos)
│   │   └── templates/
│   │       ├── prp_base.md        # Plantilla genérica base de requerimientos de datos
│   │       ├── prp_pipeline_etl.md # Plantilla para Ingesta, SQL, dbt y Pipelines ETL/ELT
│   │       ├── prp_analisis_visualizacion.md # Plantilla para Reportes, BI y Dashboards
│   │       └── prp_modelo_ml.md   # Plantilla para Ciencia de Datos y Machine Learning
│   ├── agents/                # Sub-agentes especializados
│   │   ├── arquitecto-datos.md # Diseña DWH, esquemas de tablas SQL y orquestadores
│   │   ├── cientifico-datos.md # Realiza EDA, feature engineering y modelos ML
│   │   ├── analista-bi.md      # Diseña dashboards, KPIs, y documenta metadatos
│   │   └── ingeniero-calidad-datos.md # QA de datos, tests de transformaciones y calidad
│   ├── commands/              # Comandos personalizados (/primer, /bootstrap, /explorador)
│   └── skills/                # Habilidades estructuradas para Claude Code
├── .agents/                   # Configuración de contexto para Gemini
│   ├── AGENTS.md              # Reglas de codificación y calidad de datos de Gemini
│   └── skills/                # Habilidades estructuradas de datos para Gemini
├── CLAUDE.md                  # Reglas del proyecto y comandos rápidos para Claude Code
├── .cursorrules               # Reglas de contexto y comportamiento de datos para Cursor
├── .windsurfrules             # Reglas para Cascade en Windsurf
├── example.mcp.json           # Configuración de servidores MCP (bases de datos, filesystem, etc.)
└── README.md                  # Este manual de uso
```

---

## 🛠️ Cómo iniciar un nuevo proyecto con este Kit

1. **Copia las carpetas `.claude/` y `.agents/`**, junto con los archivos de la raíz (`CLAUDE.md`, `.cursorrules`, `.windsurfrules`, `README.md` y `example.mcp.json`) en la raíz de tu nuevo repositorio de datos.
2. **Inicializa tu stack con un comando**: Escribe `/bootstrap pipeline-etl`, `/bootstrap dashboard-bi` o `/bootstrap ciencia-datos` para generar el andamiaje inicial automatizado.
3. **Configura tu entorno**: Instala dependencias con `pip` o `poetry` según el stack seleccionado.
4. **Conecta tus herramientas de datos**: Puedes configurar tu archivo `example.mcp.json` para dar acceso al agente a bases de datos relacionales (Postgres, SQLite) u orquestadores si están activos.
5. **Comienza a trabajar con la IA**: Pídele a tu asistente que use el comando `/primer` al iniciar una nueva conversación para que entienda de inmediato las fuentes de datos, esquemas y la arquitectura del proyecto.

---

## 🔄 El Bucle Agéntico de Datos y la Metodología PRP

El motor está estructurado sobre una metodología rigurosa para evitar la improvisación de transformaciones incorrectas:

1. **Investigación (Fase 1 - Data Profiling)**: Se analiza la forma de los datos, tipos de columnas, distribución y anomalías antes de proponer código.
2. **Planificación (Fase 2 - PRP)**: Se genera un documento PRP en `PRPs/` basado en la plantilla adecuada (`prp_pipeline_etl.md`, `prp_analisis_visualizacion.md` o `prp_modelo_ml.md`). Se describe detalladamente el plan de transformación y las validaciones correspondientes.
3. **Validación (Fase 3 - Data Gates)**: Se ejecutan pruebas de calidad (null checks, shape checks, total balances) de forma iterativa hasta asegurar la validez de los datos al 100%.

---

## 🧠 Habilidades (Skills) de Datos Incorporadas

El kit incluye las siguientes habilidades estructuradas en `.agents/skills/` y `.claude/skills/`:

1. **`skill-creator`**: Permite crear nuevas habilidades enfocadas en procesos analíticos para el motor agéntico.
2. **`data-pipeline-engineering`**: Directrices para construir ETLs eficientes, escribir SQL modular (estilo dbt/DuckDB) y manejar cargas incrementales.
3. **`exploratory-data-analysis`**: Patrones de código para limpiezas estadísticas, perfiles de datos iniciales y graficado de correlaciones.
4. **`data-quality-governance`**: Reglas para validación de esquemas (Pydantic/Pandera), control de drifts y generación de catálogos de metadatos.
5. **`dashboard-visualization`**: Buenas prácticas de visualización de datos, layouts premium de dashboards (Streamlit/Dash) y diseño cromático adaptado.
6. **`machine-learning-mlops`**: Patrones para estructurar experimentos de ML, cross-validation, métricas de clasificación/regresión y tracking.
