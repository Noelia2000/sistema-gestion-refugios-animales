# ADR-0021: Integración continua con GitHub Actions

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, requisitos de integridad y seguridad (la propuesta no define CI)

## Contexto

Trabajando solo no hay revisión de pares. La automatización es la red de seguridad mínima
antes de integrar o desplegar cambios.

## Decisión

Un flujo de **GitHub Actions** que en cada push y pull request ejecute:

1. Instalación de dependencias.
2. Lint y verificación de tipos.
3. Pruebas unitarias e integración (PostgreSQL como servicio del job).
4. Compilación de la aplicación.
5. Auditoría de dependencias con alertas de vulnerabilidades conocidas.

Las pruebas E2E corren en la rama principal o antes de un despliegue.

## Alternativas consideradas

- **GitLab CI u otros:** válidos si el repositorio vive allí.
- **Sin CI:** depende de la disciplina manual.

## Consecuencias

- **Positivas:** detecta regresiones antes de producción, sin costo operativo.
- **Negativas / riesgos:** mantenimiento del flujo y límites del plan gratuito.
- **Deuda técnica generada:** ninguna.
