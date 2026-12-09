# ADR-0009: Protección de datos personales de interesados y adoptantes

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, módulo 4 («acceso limitado al personal autorizado») y requisito de seguridad

## Contexto

El sistema guarda datos de contacto de personas. La propuesta pide limitar el acceso al
personal autorizado y proteger las credenciales, pero no fija reglas de privacidad ni de retención.

## Decisión

- **Minimización:** solo se piden y guardan los datos necesarios para evaluar la adopción.
- **Acceso restringido** por rol (ADR-0010); el responsable veterinario no ve datos de interesados.
- Los datos personales **no aparecen** en reportes generales ni en registros de error o de log.
- Comunicación solo por HTTPS; respaldos cifrados (ADR-0020).
- Un interesado se puede **anonimizar** a solicitud o por política de retención, conservando
  los datos del animal y las estadísticas, sin borrar el historial de adopciones.
- La política de retención y el consentimiento se definen con el cliente según la normativa
  local aplicable, que debe verificarse con asesoría legal.

## Alternativas consideradas

- **Guardar todo indefinidamente:** riesgo innecesario y sin base legal clara.
- **Borrado físico al pedir eliminación:** rompería el historial de adopciones.

## Consecuencias

- **Positivas:** menor exposición de datos sensibles.
- **Negativas / riesgos:** la normativa y los plazos de retención están sin definir; depende del cliente.
- **Deuda técnica generada:** ninguna por ahora; la anonimización puede quedar como TD si se difiere.
