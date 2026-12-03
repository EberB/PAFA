# Perfil · Transacción

Esta carpeta agrupa los flujos transaccionales de transferencias inmediatas interoperables y su manejo de fallas y revocaciones.

## Flujos

| Carpeta | Flujo | Formato previsto | Alcance |
|---|---|---|---|
| [`p1-push/`](p1-push/README.md) | `P1` | Markdown + Mermaid, guía ISO 20022 con ejemplos | Transferencia inmediata push entre redes (Anexo 1.1–1.8, crédito forzado) |
| [`p2-pull/`](p2-pull/README.md) | `P2` | Markdown + Mermaid, OpenAPI 3.1 | Transferencia inmediata pull entre redes (Anexo 2.1–2.8, crédito forzado) |
| [`s1-no-exitoso/`](s1-no-exitoso/README.md) | `S1` | Markdown + Mermaid, guía ISO 20022 con ejemplos | Caminos no exitosos entre esquemas (sin ACK en push, sin respuesta / reverso técnico en pull) |
| [`s2-revocacion/`](s2-revocacion/README.md) | `S2` | Markdown + Mermaid, OpenAPI 3.1 | Revocación de consentimiento o autorización en flujos pull y notificación entre puntas |

## Decisiones

### T-01 · Separar camino exitoso (`P1`, `P2`) de manejo de fallas (`S1`) y revocación (`S2`)

- **Decisión:** modelar el camino exitoso de push (`P1`) y pull (`P2`) separado de los caminos no exitosos entre esquemas (`S1`) y de la revocación de autorización/consentimiento (`S2`).
- **Por qué:** el Anexo de la Com. «A» 8508 repite las mismas reglas de camino no exitoso en los 8 casos push (1.x.3) y en los 8 casos pull (2.x.3); separar `S1` evita duplicar reglas y facilita probarlas de forma sistemática.
- **Fuente / precedente:** BCRA, Com. «A» 8508, Anexo secciones 1 y 2.
- **Estado:** borrador

### T-02 · Garantía del esquema que debita

- **Decisión:** en todo flujo transaccional interoperable rige la garantía del esquema que debita la cuenta, salvo regla distinta en la IEP.
- **Por qué:** lo fija el punto 4.a de la Com. «A» 8508 y determina qué esquema responde ante el crédito forzado.
- **Fuente / precedente:** BCRA, Com. «A» 8508, punto 4.a.
- **Estado:** borrador
