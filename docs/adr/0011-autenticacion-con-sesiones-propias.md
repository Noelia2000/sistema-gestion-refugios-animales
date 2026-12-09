# ADR-0011: Autenticación con sesiones propias en PostgreSQL

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, requisitos «iniciar sesión» y «proteger las credenciales»

## Contexto

Pocos usuarios internos, sin registro público y sin proveedores externos de identidad. Hay datos
personales y médicos que proteger.

## Decisión

- **Sesiones en servidor** con cookie `HttpOnly`, `Secure` y `SameSite`; tabla `sesion` en PostgreSQL.
- Identificador de sesión aleatorio; se guarda su hash. Expiración absoluta y por inactividad.
- Contraseñas con **Argon2id**; límite de intentos por usuario e IP; protección CSRF.
- **Sin registro público:** el administrador crea los usuarios y puede desactivarlos.
- Autorización siempre en el servidor, según la matriz del ADR-0010.

Se reutiliza este enfoque porque encaja igual de bien: usuarios internos y sin SSO.

## Alternativas consideradas

- **Librería de autenticación (Auth.js, Better Auth u otra):** válida; es la opción de respaldo si se exige SSO.
- **JWT sin estado:** complica la revocación de sesiones.

## Consecuencias

- **Positivas:** control total, sesiones revocables, pocas dependencias.
- **Negativas / riesgos:** código sensible a mantener; requiere pruebas de seguridad.
- **Deuda técnica generada:** ninguna.
