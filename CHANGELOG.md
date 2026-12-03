# Changelog

Versionado semántico del perfil, independiente de la versión de cada contrato o esquema. Una versión es lo que hay en el tag `pafa-vX.Y.Z`.

## [No publicado]

## [0.1.0] — 2026-12-03

Reinicio del repositorio como perfil abierto de Argentina sobre FAPI 2.0 ordenado por la Comunicación «A» 8508 del BCRA (05/11/2026).

### Agregado
- `README.md`: alcance y límites de PAFA, tabla de estado de los 16 casos de la Com. «A» 8508 y mapa del repositorio.
- `LICENSE-docs`: licencia CC BY 4.0 para textos y documentación (se mantiene `LICENSE` Apache 2.0 para casos, esquemas y ejemplos).
- `CONTRIBUTING.md` y `.github/ISSUE_TEMPLATE/caso.md`: reglas de participación, formato de decisiones y plantilla de issue por caso.
- `norma/`: síntesis de la Com. «A» 8508 (`a8508.md`), hitos normativos (`fechas.md`) y trazabilidad norma → flujo → caso (`trazabilidad.yaml`).
- `perfil/`: formatos de especificación, `roles.md`, `seguridad.md` y carpetas `transaccion/` (`p1-push`, `p2-pull`, `s1-no-exitoso`, `s2-revocacion`), `camara/` (`s3-conciliacion`, `s4-replica`) y `confianza/` (`R1`, `R2`).
- `casos/`: esquema mínimo propio `caso.schema.json` (Apache 2.0), mapa de los 16 casos en `casos/a8508/` y primer caso de ejemplo validado.
- `medicion/`: método (`metodo.md`) y catálogo inicial de métricas (`metricas.yaml`).

### Retirado
- Las cinco carpetas de capa iniciales (`01-identidad-y-confianza/` a `05-gobernanza/`). Se conservan en el historial bajo el tag `pafa-v0.0.1`.

## [0.0.1] — 2026-09-24

Nace el repositorio con la estructura del perfil y sin contenido: la Introducción a PAFA se publica primero, y cada capa entra cuando su escrito está publicado.

### Agregado
- `README.md`: qué es PAFA, las cinco capas y su estado, cómo se ve una decisión, cómo participar.
- Una carpeta por capa (`01-…` a `05-…`), cada una con un README que dice qué va a aparecer ahí.
- `LICENSE` (Apache 2.0) y este changelog.
