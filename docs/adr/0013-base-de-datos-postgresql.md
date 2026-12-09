# ADR-0013: Base de datos relacional con PostgreSQL

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, requisitos de integridad y módulo 6 «Reportes»

## Contexto

Los datos son relacionales y los reportes filtran por fecha, especie y estado, con
agregaciones. Se pide validar los datos para evitar registros incompletos o inconsistentes.

## Decisión

Usar **PostgreSQL** con migraciones versionadas y restricciones de integridad
(claves foráneas, `NOT NULL`, `CHECK`, índices únicos como el código del animal).
Las agregaciones de reportes se resuelven con SQL.

## Alternativas consideradas

- **MySQL/MariaDB:** válido; sin ventaja clara aquí.
- **SQLite:** limita concurrencia y respaldos en producción.
- **MongoDB:** el modelo es relacional y los reportes cruzan entidades.

## Consecuencias

- **Positivas:** integridad fuerte, transacciones y consultas de reporte sencillas.
- **Negativas / riesgos:** requiere hospedaje y respaldos planificados (ADR-0020).
- **Deuda técnica generada:** ninguna.
