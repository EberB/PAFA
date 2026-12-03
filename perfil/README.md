# Perfil · Decisiones y formatos

Esta carpeta define los roles, el perfil de seguridad sobre FAPI 2.0 y los flujos interoperables de PAFA.

## Contenido

- [`roles.md`](roles.md): actores y roles en el ecosistema y en la Com. «A» 8508.
- [`seguridad.md`](seguridad.md): perfil de seguridad sobre FAPI 2.0.
- [`transaccion/`](transaccion/README.md): flujos transaccionales (`p1-push`, `p2-pull`, `s1-no-exitoso`, `s2-revocacion`).
- [`camara/`](camara/README.md): flujos de cámara (`s3-conciliacion`, `s4-replica`).
- [`confianza/`](confianza/README.md): requisitos de PAFA sobre el registro de confianza (`R1`, `R2`), sin prescribir cómo lo implementa nadie.

## Formatos de los flujos

Cada tipo de artefacto usa un único formato estándar:

| Tipo de artefacto | Flujos / uso | Formato |
|---|---|---|
| Decisiones y secuencias | Todos los flujos | Markdown con diagramas **Mermaid** |
| Interfaces HTTP | `P2`, `S2`, `R1`, `R2` y webhooks | **OpenAPI 3.1** |
| Mensajería de pagos y cámara | `P1`, `S1`, `S3`, `S4` | **Guías de uso de ISO 20022** con ejemplos |
| Casos de prueba y conformidad | Todos los flujos | **Un YAML por caso**, validado contra [`casos/caso.schema.json`](../casos/caso.schema.json) |
| Mensajería asincrónica por broker | Solo si un día hay broker | **AsyncAPI** (no aplica hoy) |

## Decisiones

### P-01 · FAPI 2.0 como base de seguridad

- **Decisión:** adoptar **FAPI 2.0** (OpenID Foundation) como perfil base de seguridad para las interfaces HTTP de finanzas abiertas y los flujos de autorización.
- **Por qué:** evita inventar un perfil criptográfico propio, cuenta con pruebas de conformidad públicas y coincide con la adopción regional (Colombia y Chile).
- **Fuente / precedente:** OpenID Foundation, FAPI 2.0 Security Profile (final, 22/02/2025) y FAPI 2.0 Message Signing (final, 25/09/2025).
- **Estado:** borrador

### P-02 · Formatos diferenciados según el transporte

- **Decisión:** usar Markdown + Mermaid para decisiones y secuencias; OpenAPI 3.1 para interfaces HTTP (`P2`, `S2`, `R1`, `R2`, webhooks); guías de uso de ISO 20022 con ejemplos para `P1`, `S1`, `S3` y `S4`; un YAML por caso validado contra `casos/caso.schema.json`; y reservar AsyncAPI solo para el caso en que exista un broker.
- **Por qué:** cada formato responde a la naturaleza real de su intercambio (HTTP/REST vs mensajería de pagos y conciliación) y evita acoplar los casos a una herramienta externa.
- **Fuente / precedente:** OpenAPI 3.1.0, ISO 20022, JSON Schema Draft 2020-12.
- **Estado:** borrador

### P-03 · Convivencia de ISO 8583 del Anexo A 8508 con las guías ISO 20022

- **Decisión:** `DECIDIR` cómo se mapean o conviven los mensajes ISO 8583 referenciados en el Anexo 1.1–1.4 de la Com. «A» 8508 con las guías de uso de ISO 20022 propuestas por PAFA para `P1`, `S1`, `S3` y `S4`.
- **Por qué:** el Anexo de la Com. «A» 8508 menciona explícitamente mensajería ISO 8583 en la notificación de crédito push entre redes, mientras la IEP definitiva todavía debe especificarse en CIMPRA.
- **Fuente / precedente:** BCRA, Com. «A» 8508, punto 6 (4.1–4.2) y Anexo 1.1.2–1.4.2.
- **Estado:** borrador
