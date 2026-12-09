# ADR-0010: Permisos por rol y por módulo

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, sección «Tipos de usuarios y roles» (la propuesta indica «según sus permisos» sin detallar)

## Contexto

La propuesta define tres roles con responsabilidades generales. El Administrador «puede
consultar todos los módulos». No dice si el personal puede ver fichas médicas, ni si el
veterinario puede ver reportes o interesados.

## Decisión

Control de acceso por rol (RBAC) con una **matriz explícita** verificada siempre en el servidor:

| Módulo | Administrador | Personal del refugio | Responsable veterinario |
|---|---|---|---|
| Animales | Leer y editar | Leer y editar | Leer |
| Fichas médicas | Leer | Leer | Leer y registrar |
| Vacunas | Leer | Leer | Leer y registrar |
| Interesados | Leer y editar | Leer y editar | Sin acceso |
| Adopciones | Leer y editar | Leer y editar | Sin acceso |
| Reportes | Todos | Los de su alcance | Solo de salud y vacunas |
| Usuarios, roles y catálogos | Gestionar | Sin acceso | Sin acceso |

- Un usuario tiene **un rol** en la v1.
- El personal puede **leer** las fichas médicas (necesita saber si un animal está apto para adopción), pero **no registrarlas**.

## Alternativas consideradas

- **Permisos por usuario individual:** flexible, pero difícil de administrar.
- **Roles más finos:** innecesarios para tres roles.

## Consecuencias

- **Positivas:** matriz clara, fácil de probar (ADR-0019).
- **Negativas / riesgos:** la matriz es una suposición; hay que validarla con el cliente.
- **Deuda técnica generada:** ninguna.
