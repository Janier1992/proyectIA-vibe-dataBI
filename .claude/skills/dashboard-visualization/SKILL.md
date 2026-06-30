---
name: dashboard-visualization
description: Rules for building premium, modern BI dashboards and reports (HSL charting colors, clean layouts, card metrics, date filtering, Streamlit/Dash styling). Use when creating or styling dashboard interfaces.
license: MIT
---

# Dashboard & BI Visualization Guidelines

## Purpose
Ensure that all analytical dashboards, reports, and charts are clean, highly professional, and easy to interpret. This skill provides explicit design tokens, color guidelines, and code snippets to create premium interfaces that avoid visual clutter.

## When to Use
- Designing new data dashboards (Streamlit, Dash, Shiny, or React Charts).
- Configuring visualization layouts and custom Plotly / Seaborn charts.
- Creating status indicators, metric cards, or summary reports.

## Design System Tokens & Guidelines

### 1. Curated Charting Color Palettes (Use HSL/RGB)
Never use default primary colors for categories. Use cohesive, modern color families.
```css
:root {
  /* Sleek Dark Mode Theme (BI Standard) */
  --chart-blue: 217 91% 60%;      /* Category 1 (Primary) */
  --chart-teal: 174 86% 45%;      /* Category 2 (Secondary) */
  --chart-purple: 270 70% 60%;    /* Category 3 */
  --chart-amber: 38 92% 50%;      /* Category 4 (Alert/Warning) */
  --chart-red: 0 84% 60%;         /* Category 5 (Negative/Error) */
  --chart-green: 142 71% 45%;     /* Category 6 (Positive/Success) */
}
```

### 2. High-Tech Glassmorphism Metric Cards
Use semi-transparent backdrops for KPI summary cards.
```css
.kpi-card {
  background: rgba(20, 24, 33, 0.45);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}
```

### 3. Typography & Data Hierarchy
- **Primary KPIs**: Large, bold values (`font-size: 2.25rem`, `font-weight: 700`).
- **Trend Indicators**: Positioned next to the value (e.g. `+12.4%` in green, `-2.1%` in red).
- **Titles**: Clear, semantic typography indicating the aggregation level (e.g. "Monthly Recurring Revenue").

### 4. Interactive Plotly Charts Style (Python Example)
Ensure Plotly graphs match the modern dark theme and remove unnecessary grid lines.
```python
import plotly.express as px

def style_chart(fig, title):
    fig.update_layout(
        title=title,
        template="plotly_dark",
        paper_bgcolor="rgba(0,0,0,0)",
        plot_bgcolor="rgba(0,0,0,0)",
        font=dict(family="Inter, sans-serif", size=12),
        margin=dict(l=40, r=40, t=60, b=40)
    )
    fig.update_xaxes(showgrid=False)
    fig.update_yaxes(showgrid=True, gridcolor="rgba(255,255,255,0.1)")
    return fig
```

### 5. Best Practices
- **Optimize Data-to-Ink Ratio**: Remove background decorations, borders, and grids that do not help explain the data.
- **Interactivity**: Always configure hover text (tooltips) with clean formatting (e.g. `$1,234.50` instead of `1234.5`).
- **Date Alignments**: Maintain consistent date axis intervals on time-series charts.
