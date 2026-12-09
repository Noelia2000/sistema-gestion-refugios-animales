# ADR-0019: Estrategia de pruebas con Vitest y Playwright

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, requisitos de seguridad e integridad

## Contexto

Las reglas críticas son de permisos (datos médicos y personales), integridad de los registros
y consistencia de estados de animales y adopciones.

## Decisión

- **Vitest** para reglas de negocio: estados de adopción, reglas del ADR-0004, matriz de permisos.
- **Pruebas de integración contra PostgreSQL real**, incluidas las transacciones de adopción.
- **Playwright** solo para flujos principales: registrar animal, registrar ficha y vacuna,
  procesar una solicitud hasta la adopción, y accesos denegados por rol.
- Prioridad de cobertura: **permisos y estados** antes que la interfaz.

## Alternativas consideradas

- **Jest o Cypress:** válidos; se elige Vitest y Playwright por afinidad con el stack.
- **Solo pruebas manuales:** riesgo alto en permisos y datos personales.

## Consecuencias

- **Positivas:** las reglas críticas quedan protegidas ante cambios.
- **Negativas / riesgos:** las pruebas de integración requieren una base de datos; las E2E son lentas.
- **Deuda técnica generada:** ninguna.
