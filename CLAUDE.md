# Sistema de Gestión de Refugios de Animales

Aplicación web adaptable a móviles para organizar el rescate, la atención médica, las vacunas
y la adopción responsable de animales. Roles: Administrador, Personal del refugio y
Responsable veterinario. Propuesta en `docs/propuesta/Refugios_Propuesta.pdf` (fuente de verdad
del alcance).

<!-- Completa aquí el stack final y cómo ejecutar el proyecto una vez confirmados los ADR 0012-0014. -->

## Decisiones y deuda técnica

- Decisiones de arquitectura (ADR): `docs/adr/` — índice en @docs/adr/README.md
- Deuda técnica (TD): `docs/debt/` — índice en @docs/debt/README.md

## Reglas para trabajar con ADR

- Antes de proponer cambios de arquitectura, revisa los ADR relacionados en el índice.
- No contradigas un ADR en estado "Aceptado". Si hay que cambiarlo, crea un ADR nuevo
  que lo reemplace y marca el anterior como "Reemplazado por ADR-XXXX".
- Un ADR aceptado no se edita (salvo corregir typos o actualizar su estado).
- Numeración correlativa de 4 dígitos: `0023-titulo-en-kebab-case.md`.
- Usa la plantilla `docs/adr/template.md` y actualiza el índice `docs/adr/README.md`.
- Crea un ADR solo para decisiones difíciles de revertir o que afectan varias partes
  del sistema, no para detalles menores.
- Los ADR en estado "Propuesto" son sugerencias hasta que se acepten.

## Reglas de dominio y seguridad

- Los datos médicos y personales son sensibles: aplica siempre la matriz de permisos
  (ADR-0010) en el servidor y nunca los incluyas en logs ni en reportes generales (ADR-0009).
- Las fichas médicas, las vacunas y las adopciones concretadas no se editan ni se borran;
  las correcciones crean un registro nuevo (ADR-0008).
- Los estados del animal son un catálogo; no escribas estados fijos en el código (ADR-0005).

## Reglas para trabajar con deuda técnica (TD)

- Si tomas un atajo consciente, crea una TD en `docs/debt/` con la plantilla
  `docs/debt/template.md` y actualiza el índice `docs/debt/README.md`.
- Deja en el código un comentario `// TODO(TD-XXX)` en el lugar exacto de la deuda.
- Si la deuda nace de una decisión, enlaza TD y ADR en ambos sentidos.
- Al pagar una TD: cambia su estado a "Pagada", muévela a la sección de pagadas del
  índice y referencia su ID en el commit (ej. `refactor: extrae validación (TD-003)`).
- Numeración correlativa: `TD-001-titulo-en-kebab-case.md`.

## Pull requests

- Las plantillas están en `.github/pull_request_template.md` (por defecto) y en
  `.github/PULL_REQUEST_TEMPLATE/` (`bugfix.md`, `adr.md`, `tech-debt.md`). Están en inglés.
- Al abrir un PR, completa la plantilla que corresponda, incluida la sección de ADR y TD.

## Convenciones de commits

- Formato: `tipo: descripción corta` (feat, fix, refactor, docs, chore, test).
- Referencia ADR o TD cuando aplique: `(ADR-0003)`, `(TD-004)`.
- No agregues líneas `Co-Authored-By` en los commits.
