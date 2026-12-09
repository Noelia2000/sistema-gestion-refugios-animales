# ADR-0005: Estados del animal como catálogo administrable

- **Estado:** Propuesto
- **Fecha:** 2026-12-08
- **Fuente:** `docs/propuesta/Refugios_Propuesta.pdf`, módulos 1 y 6 y rol Administrador («gestiona catálogos»)

## Contexto

La propuesta habla del «estado dentro del refugio» y de reportes por animales registrados,
disponibles para adopción, en recuperación, adoptados «y otros estados definidos por el
refugio». El administrador gestiona catálogos.

## Decisión

Los estados del animal viven en una **tabla de catálogo** administrable, no en un enumerado fijo.
Se siembran los estados mínimos: `registrado`, `en_recuperacion`, `disponible_para_adopcion`
y `adoptado`. Los demás los define el administrador.

Los estados que el sistema usa en sus reglas (`disponible_para_adopcion`, `adoptado`) se marcan
como **protegidos**: no se pueden eliminar ni renombrar su significado. Un estado con animales
asociados se **desactiva**, no se borra.

También son catálogos administrables: especies, tamaños y razas sugeridas.

## Alternativas consideradas

- **Enumerado fijo en código:** simple, pero cada estado nuevo exige una nueva versión del sistema.
- **Texto libre:** impide reportes y filtros fiables.

## Consecuencias

- **Positivas:** el refugio adapta sus estados sin cambiar código.
- **Negativas / riesgos:** hay que proteger los estados que alimentan reglas (ADR-0004) y los reportes.
- **Deuda técnica generada:** ninguna.
