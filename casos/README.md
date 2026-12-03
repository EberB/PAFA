# Casos · Decisiones

Esta carpeta contiene el esquema propio de validación de casos de PAFA ([`caso.schema.json`](caso.schema.json)) y los conjuntos de casos agrupados por norma.

## Contenido

- [`caso.schema.json`](caso.schema.json): esquema JSON Schema (Draft 2020-12, Apache 2.0) que define la estructura mínima de cada caso YAML.
- [`a8508/`](a8508/README.md): mapa y casos de la Comunicación «A» 8508 del BCRA.

## Decisiones

### K-01 · Esquema propio de caso en PAFA (Apache 2.0)

- **Decisión:** publicar y mantener [`caso.schema.json`](caso.schema.json) dentro de este repositorio bajo Apache 2.0, de modo que cualquier persona o herramienta pueda escribir y validar casos de PAFA sin depender de software propietario.
- **Por qué:** un perfil abierto necesita que sus casos sean legibles, portables y validables con cualquier validador estándar de JSON Schema.
- **Fuente / precedente:** JSON Schema Draft 2020-12; licencia Apache 2.0 ([`LICENSE`](../LICENSE)).
- **Estado:** borrador

### K-02 · Un archivo YAML por caso

- **Decisión:** cada caso vive en su propio archivo YAML dentro de la carpeta de la norma correspondiente (por ejemplo, `casos/a8508/a8508-01.yaml`), referenciando explícitamente la norma, el flujo, los actores, los pasos y los criterios esperados.
- **Por qué:** permite revisar, versionar, discutir por issue y validar cada caso de manera independiente.
- **Fuente / precedente:** plantilla [`.github/ISSUE_TEMPLATE/caso.md`](../.github/ISSUE_TEMPLATE/caso.md).
- **Estado:** borrador

## Puntos abiertos

- `DECIDIR`: si el CI del repositorio valida automáticamente todos los archivos `casos/**/*.yaml` contra [`caso.schema.json`](caso.schema.json) en cada pull request.
- `DECIDIR`: si los caminos no exitosos (`S1`) se modelan como archivos YAML separados (`a8508-01-sin-ack.yaml`) o como bloques dentro del mismo archivo de caso.
