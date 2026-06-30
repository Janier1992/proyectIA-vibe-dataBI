# 🎯 Skills System - BI y Ciencia de Datos

**Skills** son carpetas con instrucciones que enseñan a Claude y Gemini cómo hacer tareas analíticas especializadas. Son el corazón de la extensibilidad del motor agéntico.

## 📚 Estructura de un Skill

```
skill-name/
├── SKILL.md              # Requerido: Metadatos + Instrucciones
├── scripts/              # Opcional: Código ejecutable (Python/SQL)
│   ├── validation.py
│   └── helper.py
└── references/           # Opcional: Documentos de referencia
    └── api_docs.md
```

## SKILL.md - Estructura Mínima
```yaml
---
name: skill-name              # Identificador único (lowercase, hyphens)
description: What this skill does and when to activate it.
license: MIT
---

# Skill Title

## Purpose
Objetivo del skill.

## When to Use
Cuándo activarlo.

## How to Use
Paso a paso.
```

---

## 🛠️ Habilidades Disponibles en este Kit

1. **`skill-creator`**
   - Herramienta para crear, estructurar y validar nuevas habilidades dentro del motor.
   - Ubicación: `skills/skill-creator/`

2. **`data-pipeline-engineering`**
   - Guía para el diseño de ETL/ELT estructurados, transformaciones modulares con dbt/pandas y queries SQL eficientes.
   - Ubicación: `skills/data-pipeline-engineering/`

3. **`exploratory-data-analysis`**
   - Reglas y mejores prácticas para realizar análisis estadísticos, limpieza de valores atípicos e imputación inteligente.
   - Ubicación: `skills/exploratory-data-analysis/`

4. **`data-quality-governance`**
   - Instrucciones para validaciones de esquemas (Pandera/Pydantic), chequeo de duplicados y redacción de diccionarios de metadatos.
   - Ubicación: `skills/data-quality-governance/`

5. **`dashboard-visualization`**
   - Guías de diseño visual de BI (Streamlit/Dash), paletas HSL para charts y optimización del data-to-ink ratio.
   - Ubicación: `skills/dashboard-visualization/`

6. **`machine-learning-mlops`**
   - Metodología estructurada para Feature Engineering, Cross-Validation, métricas y empaquetado/registro de modelos.
   - Ubicación: `skills/machine-learning-mlops/`
