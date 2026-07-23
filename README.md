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

## Caso de estudio: bug de datos por configuración regional

Durante la construcción de este dashboard se detectó que el KPI principal (KWh por tonelada) estaba **10x por debajo del valor real** (11,67 en vez de ~105,21).

**Diagnóstico:** el CSV usa formato numérico en inglés (punto como separador decimal, ej. `64.96`). El paso inicial de Power Query convertía las columnas numéricas a `Int64.Type` usando configuración regional `"es"` (español), donde el punto se interpreta como separador de miles. Esto truncaba `64.96` toneladas a `6496`, antes de que los pasos posteriores de corrección de locale pudieran actuar sobre el dato ya corrompido.

**Corrección:** se reescribió el paso de tipado para convertir directamente a `type number` usando locale `"en-US"` desde el texto original, sin pasar por `Int64` con locale español:

```m
#"Tipo de columna cambiado" = Table.TransformColumnTypes(
    #"Encabezados promovidos",
    {{"Fecha", type date}, {"Planta", type text}, {"Linea", type text}, {"Turno", type text},
     {"Toneladas_Procesadas", type number}, {"KWh_Consumido", type number}},
    "en-US"
)
```

## Autor

Jesús — Ingeniero Industrial, Camanchaca Pesca Norte | Técnico en Análisis de Datos (IACC)
