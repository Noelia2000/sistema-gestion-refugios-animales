# ADR-0007: Modelo de datos centrado en el animal

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, módulos 1 a 5 y requisito «asociar fichas médicas y vacunas a cada animal»

## Contexto

Casi toda la información gira alrededor del animal: sus datos, fichas médicas, vacunas y
adopciones. Los interesados se relacionan con el animal mediante solicitudes.

## Decisión

Modelo relacional con estas entidades principales:

- **Animal:** código único, especie, raza (opcional), sexo, edad aproximada, tamaño, color,
  fecha y lugar de rescate, descripción, observaciones y estado (ADR-0005).
- **Fotografía:** pertenece a un animal; el archivo vive fuera de la base de datos (ADR-0015).
- **Ficha médica:** consulta de un animal con fecha, motivo, diagnóstico, tratamiento,
  medicamentos, próxima revisión y **usuario responsable**.
- **Vacuna aplicada:** animal, vacuna, fecha, dosis, responsable y próxima fecha programada.
- **Interesado:** datos de contacto y preferencias.
- **Solicitud de adopción:** interesado, animal, estado y evaluación (ADR-0003).
- **Adopción concretada:** solicitud, fecha, animal y adoptante.
- **Usuario y rol; catálogos** (estados, especies, tamaños, vacunas).

Edad aproximada se guarda como **fecha de nacimiento estimada o rango**, no como número fijo,
para que no quede desactualizada. Las claves foráneas y restricciones garantizan la integridad.

## Alternativas consideradas

- **Tabla única con muchos campos:** difícil de validar y de consultar.
- **Almacén de documentos:** el modelo es relacional y los reportes cruzan entidades.

## Consecuencias

- **Positivas:** integridad fuerte y reportes sencillos con SQL.
- **Negativas / riesgos:** el adoptante puede ser un interesado ya registrado; hay que definir
  si se copian sus datos al concretar la adopción para conservar el historial.
- **Deuda técnica generada:** ninguna.
