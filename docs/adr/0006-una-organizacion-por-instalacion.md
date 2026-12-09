# ADR-0006: Una organización por instalación

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, introducción («refugios, albergues y organizaciones»)

## Contexto

La propuesta se dirige a «refugios, albergues y organizaciones de protección animal» en plural,
pero describe un solo conjunto de datos, roles y catálogos. No dice si un mismo sistema
atenderá a varias organizaciones.

## Decisión

La v1 atiende **una sola organización por instalación** (sin multi-tenencia). Cada refugio
adicional se despliega como una instalación aparte, con su propia base de datos.

## Alternativas consideradas

- **Multi-tenencia desde el inicio:** exige aislamiento de datos, administración de organizaciones
  y permisos entre ellas; no aparece en la propuesta.
- **Una base compartida con columna de organización:** riesgo de fuga de datos personales entre refugios.

## Consecuencias

- **Positivas:** modelo simple y aislamiento total de datos sensibles (ADR-0009).
- **Negativas / riesgos:** pasar a multi-organización requerirá migrar el modelo. Si el cliente
  ya piensa en varios refugios, hay que revisar este ADR antes de empezar.
- **Deuda técnica generada:** ninguna; es un límite asumido.
