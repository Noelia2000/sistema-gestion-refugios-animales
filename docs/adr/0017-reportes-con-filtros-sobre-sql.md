# ADR-0017: Reportes con filtros sobre consultas SQL

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, módulo 6 «Reportes de animales»

## Contexto

Los reportes resumen animales registrados, disponibles, en recuperación, adoptados y otros
estados, filtrables por fechas, especie o estado. La propuesta no menciona exportación ni gráficos.

## Decisión

- Reportes calculados en el momento con **consultas SQL agregadas** (conteos por estado, especie y período).
- Filtros: rango de fechas, especie y estado; resultados en tablas y totales.
- Los reportes se restringen por rol (ADR-0010) y **no incluyen datos personales** de interesados (ADR-0009).
- **Exportación (CSV o PDF) y gráficos quedan fuera de la v1** hasta que el cliente los pida.
- Si el volumen crece, se agregan índices o vistas; no se crea una base de reportes aparte.

## Alternativas consideradas

- **Herramienta de BI externa:** costo y complejidad sin necesidad.
- **Tablas de resumen precalculadas:** innecesarias con el volumen esperado.

## Consecuencias

- **Positivas:** datos siempre actuales y poco código.
- **Negativas / riesgos:** el cliente probablemente querrá exportar; conviene confirmarlo pronto.
- **Deuda técnica generada:** ninguna.
