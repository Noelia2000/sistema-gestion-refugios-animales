# ADR-0020: Despliegue con Docker, PostgreSQL gestionado y respaldos

- **Estado:** Propuesto (confirmar proveedor según costo y presupuesto del refugio)
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, requisito de disponibilidad («acceso durante las actividades habituales del refugio»)

## Contexto

Los refugios suelen tener presupuesto limitado. Se necesita disponibilidad en el horario de
trabajo, y datos médicos y de adopción que no se pueden perder.

## Decisión

- La aplicación se empaqueta como **imagen Docker**, portable entre proveedores.
- **PostgreSQL gestionado con respaldos automáticos**, con restauración probada.
- Almacenamiento de objetos para fotografías con respaldo o versionado (ADR-0015).
- Proveedor a elegir entre un **PaaS** y un **VPS con Docker**, priorizando costo bajo y
  una región cercana. Se evalúan planes con descuento para organizaciones sin fines de lucro.
- Configuración por **variables de entorno**; HTTPS obligatorio; sin secretos en el repositorio.
- Meta de disponibilidad: **horario habitual del refugio**, sin alta disponibilidad costosa.

## Alternativas consideradas

- **PostgreSQL propio en un VPS:** más barato, pero exige gestionar respaldos y actualizaciones.
- **Servidor del refugio:** posible si lo exige; el contenedor lo permite.

## Consecuencias

- **Positivas:** portabilidad, respaldos sin esfuerzo propio y costo contenido.
- **Negativas / riesgos:** costo mensual recurrente para el cliente.
- **Deuda técnica generada:** ninguna.
