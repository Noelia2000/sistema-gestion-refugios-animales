# ADR-0004: Reglas de negocio de las adopciones

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, módulo 5 y requisitos de integridad (la propuesta no detalla estas reglas)

## Contexto

La propuesta define los estados de la solicitud (ADR-0003) pero no las reglas que evitan
inconsistencias: qué pasa si dos personas piden el mismo animal, si hay que justificar un
rechazo o qué ocurre con un animal ya adoptado.

## Decisión

- Varias solicitudes pueden coexistir para un mismo animal, pero **solo una puede concretarse**.
  Al concretar una adopción, las demás solicitudes abiertas de ese animal pasan a `rechazada`
  con motivo automático «animal adoptado».
- **Rechazar una solicitud exige una justificación** escrita.
- Solo un animal en estado «disponible para adopción» puede concretarse.
- Concretar una adopción cambia el estado del animal a «adoptado» en la misma transacción.
- Una adopción concretada no se edita; si la adopción se deshace, se registra un nuevo
  movimiento (por ejemplo devolución) y el animal vuelve al refugio con estado explícito.

## Alternativas consideradas

- **Una única solicitud activa por animal:** simple, pero impide comparar interesados.
- **Rechazo sin justificación:** pierde trazabilidad para decisiones sensibles.

## Consecuencias

- **Positivas:** evita adopciones duplicadas y estados inconsistentes.
- **Negativas / riesgos:** son reglas supuestas; el cliente debe validarlas antes de aceptar este ADR.
- **Deuda técnica generada:** ninguna.
