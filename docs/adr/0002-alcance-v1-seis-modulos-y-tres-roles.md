# ADR-0002: Alcance de la v1: seis módulos y tres roles

- **Estado:** Aceptado
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, secciones «Módulos y funcionalidades principales» y «Tipos de usuarios y roles»

## Contexto

La propuesta define el sistema como una aplicación web adaptable a móviles que centraliza
el rescate, la atención médica, las vacunas y la adopción responsable de animales. Enumera
seis módulos y tres roles de usuario.

## Decisión

La v1 incluye exactamente estos módulos:

1. Registro de animales rescatados.
2. Fichas médicas.
3. Control de vacunas.
4. Gestión de interesados en adoptar.
5. Seguimiento de adopciones.
6. Reportes de animales.

Y estos roles de usuario: **Administrador**, **Personal del refugio** y **Responsable veterinario**.

Los interesados en adoptar y los adoptantes son **datos del sistema, no usuarios**: no inician sesión.

## Alternativas consideradas

- **Agregar módulos adicionales** (donaciones, voluntarios, inventario, adopción en línea): la propuesta no los menciona.
- **Portal público para adoptantes:** exigiría cuentas externas y moderación; fuera del texto de la propuesta.

## Consecuencias

- **Positivas:** alcance claro y verificable contra la propuesta.
- **Negativas / riesgos:** cualquier funcionalidad no listada requiere acuerdo con el cliente antes de construirse.
- **Deuda técnica generada:** ninguna; son límites de alcance.
