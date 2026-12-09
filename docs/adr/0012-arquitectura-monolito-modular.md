# ADR-0012: Arquitectura de monolito modular

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, módulos 1 a 6 (la propuesta no define arquitectura)

## Contexto

Un solo desarrollador, una organización por instalación (ADR-0006) y seis módulos relacionados
que comparten el animal como entidad central.

## Decisión

Una **sola aplicación desplegable** con módulos internos de límites claros:

- **Identidad y acceso:** usuarios, roles, sesión.
- **Catálogos:** estados, especies, tamaños, vacunas.
- **Animales:** registro y fotografías.
- **Salud:** fichas médicas y vacunas.
- **Adopciones:** interesados, solicitudes y adopciones concretadas.
- **Reportes:** consultas y resúmenes.
- **Auditoría:** historial transversal (ADR-0008).

Los módulos se comunican por interfaces internas, sin acceder a las tablas de otros.

## Alternativas consideradas

- **Microservicios:** costo operativo injustificado.
- **SPA y API separadas:** ver ADR-0022.

## Consecuencias

- **Positivas:** un despliegue y depuración sencilla; cruzar animal, salud y adopciones es directo.
- **Negativas / riesgos:** sin disciplina, los módulos se acoplan.
- **Deuda técnica generada:** ninguna.
