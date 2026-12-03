# Cómo contribuir a PAFA

La crítica técnica concreta vale más que el acuerdo general: «este campo sobra», «este paso no coincide con el Anexo 1.4», «esta condición rompe el reverso técnico».

## Cómo opinar

1. **Sobre un caso puntual:** abrí un issue usando la plantilla [`.github/ISSUE_TEMPLATE/caso.md`](.github/ISSUE_TEMPLATE/caso.md), indicando el identificador del caso (`A8508-01` a `A8508-16`), el flujo (`P1`, `P2`, `S1`–`S4`, `R1`–`R2`) y el punto de la norma.
2. **Sobre una decisión de perfil o medición:** proponé el cambio por issue o pull request citando siempre una fuente primaria (comunicación del BCRA, RFC, especificación de FAPI 2.0 o ISO 20022).
3. **Nada se borra:** si una decisión cambia, se marca como `superada` indicando cuál la reemplaza y por qué.

## Los cuatro campos de una decisión

Cada carpeta del repositorio tiene un `README.md` de decisiones. Cada decisión se registra con cuatro campos:

- **Decisión:** qué fija el perfil en forma verificable.
- **Por qué:** el motivo técnico o normativo detrás de esa elección.
- **Fuente / precedente:** norma, RFC, especificación o antecedente que la respalda.
- **Estado:** `borrador` · `en revisión` · `vigente` · `superada`.

> `VER`: confirmar los nombres exactos de los cuatro campos contra el documento Marcas del proyecto.

## Marcas de trabajo abierto

En el repositorio se usan tres marcas explícitas cuando falta información o definición:

- `DECIDIR`: punto técnico o de diseño que todavía requiere definición explícita.
- `VER`: dato normativo, operativo o de referencia que necesita verificación antes de cerrarse.
- `CONTESTAR`: texto o pregunta abierta que requiere respuesta editorial.

## Licencias de los aportes

Al enviar un aporte a este repositorio:

- Los **casos, esquemas y ejemplos** se licencian bajo [Apache License 2.0](LICENSE).
- Los **textos y documentación** se licencian bajo [CC BY 4.0](LICENSE-docs).

## Verificación antes de proponer cambios

- Revisar Markdown con `markdownlint-cli2` según [`.markdownlint-cli2.yaml`](.markdownlint-cli2.yaml).
- Verificar que todos los enlaces relativos resuelvan sin errores.
- Validar cada caso YAML contra [`casos/caso.schema.json`](casos/caso.schema.json).
