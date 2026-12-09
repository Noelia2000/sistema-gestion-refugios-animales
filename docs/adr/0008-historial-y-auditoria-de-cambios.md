# ADR-0008: Historial y auditoría de cambios

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, requisito funcional «mantener el historial de cambios importantes y adopciones concretadas» y módulo 2 («identificar al responsable»)

## Contexto

La propuesta exige conservar el historial de cambios importantes y saber quién registró cada
dato médico. No define qué es «importante».

## Decisión

- Registro de auditoría **de solo inserción** (sin UPDATE ni DELETE desde la aplicación) con:
  entidad, identificador, acción, usuario, fecha y hora, y valores anterior y nuevo cuando aplique.
- Se auditan como cambios importantes: cambios de **estado del animal**, cambios de estado de
  **solicitudes**, adopciones concretadas, creación y corrección de **fichas médicas y vacunas**,
  y cambios de usuarios, roles y permisos.
- Las **fichas médicas y las vacunas no se editan ni se borran**: una corrección crea un nuevo
  registro que referencia al anterior, para conservar quién dijo qué y cuándo.
- El cambio y su registro de auditoría ocurren en la **misma transacción**.

## Alternativas consideradas

- **Auditar todo campo de toda tabla:** mucho ruido y volumen sin valor claro.
- **Solo columnas `creado_por` y `actualizado_en`:** no conserva el historial.
- **Event sourcing completo:** excesivo para el alcance.

## Consecuencias

- **Positivas:** trazabilidad médica y de adopciones confiable.
- **Negativas / riesgos:** mostrar «el dato vigente» exige elegir la última versión; la lista de
  eventos auditables debe validarse con el cliente.
- **Deuda técnica generada:** ninguna.
