<img width="1317" height="702" alt="Captura de pantalla 2026-07-22 231753" src="https://github.com/user-attachments/assets/499c8bc2-7b86-4f73-b348-05e53da8f151" />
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

## ¿Para qué le serviría este dashboard a una empresa?

En una planta de procesamiento pesquero, la energía es uno de los costos operativos más altos y más difíciles de controlar en tiempo real, porque depende de variables que cambian turno a turno: volumen procesado, estado de los equipos, tipo de materia prima, condiciones de la línea. Sin un panel como este, esa información suele estar dispersa en planillas separadas por planta o por turno, y se revisa recién a fin de mes — cuando ya no se puede actuar sobre la desviación.

### Problemas que soluciona

- **Visibilidad tardía del gasto energético.** Sin el dashboard, una ineficiencia en una línea puede pasar semanas sin detectarse porque nadie cruza los datos de consumo con toneladas procesadas turno a turno.
- **Comparaciones difíciles entre plantas y líneas.** Consolidar manualmente el consumo de dos plantas, con dos líneas cada una y turnos día/noche, en una planilla es lento y propenso a errores.
- **Falta de un indicador único de eficiencia.** Sin un KPI estandarizado (KWh por tonelada), es difícil saber si una planta está realmente más eficiente que otra o si solo procesó más volumen.
- **Sin alerta de cumplimiento.** No hay forma rápida de saber si una línea está dentro o fuera de la meta de eficiencia sin revisar los números en detalle.

### Beneficios para la empresa

- **Detección temprana de desviaciones**, comparando turnos, líneas y plantas en el mismo panel, en vez de esperar el cierre mensual.
- **Base objetiva para decisiones de mantenimiento**, por ejemplo si una línea consume sistemáticamente más KWh por tonelada, eso puede indicar un equipo con baja eficiencia o que necesita mantención.
- **Apoyo directo a la reducción de costos operativos**, ya que la energía es un gasto variable importante en el procesamiento pesquero, y visibilizar el KWh/tonelada permite fijar metas y hacer seguimiento real de su cumplimiento.
- **Estandarización del reporte entre plantas**, eliminando la dependencia de planillas manuales distintas por planta o por turno.
- **Escalable a más plantas o líneas** sin rehacer el análisis desde cero, porque el modelo de datos y las medidas ya están construidos.


## Autor

Jesús — Ingeniero Industrial, Camanchaca Pesca Norte | Técnico en Análisis de Datos (IACC)
