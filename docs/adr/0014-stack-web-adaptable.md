# ADR-0014: Stack de desarrollo y aplicación web adaptable

- **Estado:** Propuesto (confirmar según el stack que mejor domine el equipo)
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, modalidad «aplicación web adaptable a dispositivos móviles» y requisito de adaptabilidad

## Contexto

El sistema debe funcionar en computadoras, tabletas y teléfonos. Parte del personal registrará
animales y tomará fotografías desde el teléfono, en el lugar del rescate. Un solo desarrollador
mantendrá el sistema, así que pesa la familiaridad con el stack.

## Decisión

- **Aplicación web full-stack en TypeScript** (propuesta: Next.js) con **diseño mobile-first**.
- **ORM con migraciones: Prisma** sobre PostgreSQL. Alternativa: Drizzle.
- **Zod** para validación compartida entre formulario y servidor.
- Sin aplicación nativa ni PWA offline en la v1.

## Alternativas consideradas

- **Laravel, Django o Rails:** igual de válidos si son el stack dominado.
- **SPA y API separadas:** ver ADR-0022.
- **App móvil nativa:** fuera de la propuesta.

## Consecuencias

- **Positivas:** un lenguaje, tipos compartidos y la cámara del teléfono accesible desde el navegador.
- **Negativas / riesgos:** sin modo sin conexión, el registro en terreno sin señal no es posible.
  Confirmar con el cliente si hace falta.
- **Deuda técnica generada:** ninguna.
