# ADR-0018: Interfaz con Tailwind CSS y shadcn/ui

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, requisitos de usabilidad y adaptabilidad

## Contexto

La interfaz debe ser clara y sencilla para personal no técnico, y funcionar en teléfonos,
tabletas y computadoras. Hay muchos formularios, listados, fichas y fotografías.

## Decisión

- **Tailwind CSS** con enfoque **mobile-first**.
- **shadcn/ui** (basado en Radix UI) para formularios, tablas, diálogos y menús accesibles.
- **React Hook Form + Zod** reutilizando los esquemas del servidor.
- Tablas que se convierten en tarjetas en pantallas pequeñas; botones táctiles de tamaño adecuado.
- Carga de fotos desde la cámara del dispositivo y vista previa antes de enviar.

## Alternativas consideradas

- **Material UI / Mantine:** completos, pero más pesados.
- **CSS propio o Bootstrap:** más trabajo en accesibilidad y consistencia.

## Consecuencias

- **Positivas:** desarrollo rápido, accesibilidad base y buen uso en móviles.
- **Negativas / riesgos:** los componentes copiados se mantienen a mano.
- **Deuda técnica generada:** ninguna.
