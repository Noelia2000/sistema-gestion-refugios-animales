# ADR-0001: Registrar decisiones de arquitectura

- **Estado:** Aceptado
- **Fecha:** 2026-12-08

## Contexto

Las decisiones técnicas se toman a lo largo del proyecto y con el tiempo se olvida
el motivo. Esto dificulta el mantenimiento, el traspaso a otras personas y la
revisión de decisiones pasadas.

## Decisión

Documentar las decisiones de arquitectura relevantes como ADR en `docs/adr/`,
en Markdown, versionadas junto con el código, usando la plantilla `template.md`.

## Alternativas consideradas

- **Wiki externa:** se desactualiza y se separa del código.
- **No documentar:** cero costo inicial, pero se pierde el contexto de las decisiones.

## Consecuencias

- **Positivas:** historial claro de por qué se hizo cada cosa; las decisiones viajan con el repositorio.
- **Negativas / riesgos:** requiere disciplina para mantener el índice al día.
- **Deuda técnica generada:** ninguna.
