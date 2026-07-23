# Dashboard de Consumo Energético y Eficiencia — Planta de Procesamiento Pesquero

Dashboard en Power BI que analiza el consumo energético (KWh) y la eficiencia (KWh por tonelada procesada) de dos plantas de procesamiento, cada una con dos líneas de producción y turnos día/noche, entre enero y junio de 2025.

## Objetivo

Simular el rol de un **Analista de Control y Gestión** en una planta industrial: construir un dashboard que permita monitorear consumo energético por planta, línea y turno, detectar desviaciones de eficiencia, y apoyar decisiones operativas.

## Stack técnico

- **Power Query (M)** — extracción y transformación de datos
- **Power BI Desktop** — modelado y visualización
- **DAX** — medidas de KPI (KWh por tonelada, estado de cumplimiento)

## Estructura del repositorio

```
├── data/
│   └── consumo_energetico.csv          # dataset fuente (simulado)
├── power_bi/
│   └── dashboard_consumo_energetico.pbix
├── docs/
│   └── screenshots/                    # capturas del dashboard
└── README.md
```

## KPIs del dashboard

- KWh por tonelada procesada (global, por planta, por línea, por turno, por mes)
- Total KWh consumido
- Total toneladas procesadas
- Estado de cumplimiento de meta de eficiencia


## Autor

Jesús — Ingeniero Industrial, Camanchaca Pesca Norte | Técnico en Análisis de Datos (IACC)
