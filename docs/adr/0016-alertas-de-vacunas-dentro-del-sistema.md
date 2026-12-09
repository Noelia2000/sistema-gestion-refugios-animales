# ADR-0016: Alertas de vacunas dentro del sistema

- **Estado:** Aceptado
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, módulo 3 «Control de vacunas» («listados y alertas dentro del sistema»)

## Contexto

La propuesta pide consultar vacunas pendientes o próximas a vencer mediante listados y alertas
**dentro del sistema**. No menciona correo, SMS ni mensajería.

## Decisión

- Las alertas se **calculan por consulta** a partir de la «próxima fecha programada» de cada vacuna;
  no se guardan como registros separados.
- Se muestran como listados filtrables (vencidas, próximas, al día) y un indicador visible en el
  inicio. El umbral de «próxima a vencer» (por ejemplo 15 días) es configurable.
- **Sin notificaciones externas** (correo, SMS, WhatsApp) en la v1.

## Alternativas consideradas

- **Notificaciones por correo o mensajería:** útiles, pero no están en la propuesta.
- **Tabla de alertas generada por un proceso programado:** más piezas sin necesidad.

## Consecuencias

- **Positivas:** simple, siempre actualizado y sin tareas programadas.
- **Negativas / riesgos:** si nadie abre el sistema, nadie se entera. Si el cliente lo necesita,
  se evalúan notificaciones en una etapa posterior.
- **Deuda técnica generada:** ninguna.
