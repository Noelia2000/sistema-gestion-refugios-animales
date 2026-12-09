# ADR-0003: Estados de la solicitud de adopción y registro de la adopción concretada

- **Estado:** Aceptado
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, módulo 5 «Seguimiento de adopciones»

## Contexto

La propuesta indica que las solicitudes de adopción tienen estados como pendiente, en
evaluación, aprobada o rechazada, y que al concretarse una adopción se registran la
fecha, el animal adoptado y los datos del adoptante, conservando el historial.

## Decisión

- Estados de la solicitud: `pendiente`, `en_evaluacion`, `aprobada` y `rechazada`.
- Flujo: `pendiente` → `en_evaluacion` → `aprobada` o `rechazada`.
- Una adopción **concretada** se registra como un **hecho propio** (fecha, animal, adoptante)
  vinculado a una solicitud aprobada. No es un quinto estado de la solicitud.
- Las adopciones concretadas **no se borran**: quedan como historial.

## Alternativas consideradas

- **Agregar el estado `concretada` a la solicitud:** mezcla el trámite con el hecho de la entrega.
- **Guardar fecha y adoptante solo en el animal:** pierde historial si el animal vuelve al refugio.

## Consecuencias

- **Positivas:** el historial de adopciones es consultable aunque cambie el estado del animal.
- **Negativas / riesgos:** la propuesta dice «estados como», así que el cliente podría necesitar
  más estados (por ejemplo `cancelada` o `devuelta`). El modelo debe permitir agregarlos.
- **Deuda técnica generada:** ninguna.
