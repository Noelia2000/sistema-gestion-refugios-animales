# ADR-0022: Un solo proyecto, sin separar frontend y backend

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, modalidad «aplicación web» (la propuesta no define la división técnica)

## Contexto

Un solo desarrollador, una organización por instalación y ningún otro cliente que consuma una API.

## Decisión

Mantener **un único repositorio y una única aplicación** con interfaz y lógica de servidor.
La lógica de negocio vive en `src/modules/*` (servicios), separada de las rutas y de los
componentes de UI.

```
src/
├── app/        # páginas y rutas (capa fina)
├── modules/    # identidad, catalogos, animales, salud, adopciones, reportes, auditoria
└── lib/        # utilidades compartidas
```

## Alternativas consideradas

- **Dos proyectos (SPA + API):** doble despliegue y CORS sin beneficio.
- **Monorepo con dos paquetes:** útil con varios equipos o clientes.

## Criterios de revisión

Reconsiderar si aparece una app móvil nativa, un portal público para adoptantes que consuma
una API, equipos separados o integraciones externas.

## Consecuencias

- **Positivas:** un despliegue, tipos y validación compartidos, sesiones en el mismo origen.
- **Negativas / riesgos:** si se salta la capa de servicios, la lógica se mezcla con la UI.
- **Deuda técnica generada:** ninguna.
