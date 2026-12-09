# ADR-0015: Almacenamiento de fotografías de animales

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, módulo 1 «Registro de animales rescatados» (fotografías)

## Contexto

Cada animal puede tener varias fotografías, tomadas muchas veces desde teléfonos. Guardar
imágenes en la base de datos la infla y encarece los respaldos. La propuesta no define límites.

## Decisión

- Las imágenes se guardan en **almacenamiento de objetos compatible con S3**
  (proveedor a definir en el ADR-0020); la base solo guarda la ruta y los metadatos.
- Se validan tipo (JPEG, PNG, WebP) y tamaño máximo en el servidor.
- Se **redimensiona y comprime** al subir; se conserva una miniatura para los listados.
- Las imágenes **no son públicas**: se sirven mediante URL firmadas o a través de la aplicación.
- Se eliminan los metadatos EXIF, incluida la ubicación, al procesar la imagen.

## Alternativas consideradas

- **Guardar en la base de datos:** simple, pero respaldos y rendimiento sufren.
- **Disco local del servidor:** se pierde al cambiar de servidor y complica los respaldos.

## Consecuencias

- **Positivas:** base ligera, imágenes optimizadas y menos exposición de datos.
- **Negativas / riesgos:** un servicio más que contratar; requiere respaldo del almacenamiento.
- **Deuda técnica generada:** ninguna.
