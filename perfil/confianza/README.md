# Perfil · Confianza (`R1`, `R2`)

Esta carpeta define **qué exige PAFA del registro de confianza**, no cómo lo implementa ni quién lo opera.

## Qué exige PAFA del registro

### `R1` · Identidad, estado y claves de participantes (OpenAPI 3.1)

Todo registro de confianza que soporte flujos HTTP de PAFA debe permitir consultar en forma automatizada:

1. Identificador estable de cada participante y su asociación normativa (CUIT / código de entidad).
2. Roles habilitados y estado operativo vigente (activo, suspendido, de baja) con marca de tiempo.
3. Claves públicas de transporte y de firma (JWKS) y metadatos de conexión necesarios para validar identidad y firmas.
4. Historial de cambios de estado y claves para reconstrucción ante disputas y auditoría.

### `R2` · Propagación de cambios de estado y revocación (OpenAPI 3.1 / webhooks)

1. Notificación oportuna de suspensiones, bajas y rotación/revocación de claves, con mecanismo de reconciliación por consulta.
2. Separación entre revocación de certificado (emitida por la CA) y suspensión/baja en el registro: ninguna reemplaza a la otra.
3. Comportamiento definido ante indisponibilidad temporal del registro (uso de última copia válida dentro de ventana acotada).

## Decisiones

### R-01 · Requisitos funcionales sin prescribir implementación ni operador

- **Decisión:** PAFA especifica únicamente las capacidades verificables del registro (`R1` y `R2`) y sus contratos OpenAPI 3.1, sin definir quién lo opera ni su arquitectura interna.
- **Por qué:** la interoperabilidad depende de lo que cada participante puede verificar en tiempo de ejecución, no de la solución o infraestructura elegida para alojar el registro.
- **Fuente / precedente:** FAPI 2.0 Security Profile; RFC 7517 (JWK); antecedentes regulatorios regionales (CMF Chile, SBS Perú, CDR Australia).
- **Estado:** borrador

### R-02 · Separación entre certificado y habilitación

- **Decisión:** el certificado X.509 acredita la posesión de una clave vinculada a una entidad; la habilitación operativa y los roles se verifican contra el registro (`R1`).
- **Por qué:** desacopla la raíz de confianza (CA) del ciclo de vida operativo del participante y permite cambiar de CA sin rehacer el perfil.
- **Fuente / precedente:** ARCA WSAA (precedente local de separación autenticación/autorización); Open Banking UK DCR.
- **Estado:** borrador

## Puntos abiertos

- `DECIDIR`: contrato OpenAPI 3.1 mínimo para `R1` (consulta de participantes y JWKS) y `R2` (webhook firmado y endpoint de sondeo).
- `DECIDIR`: ventana máxima de propagación de cambios de estado en `R2` y criterio de expiración de caché ante caída del registro.
- `VER`: si el BCRA incorpora un registro técnico de participantes dentro de la IEP (Com. «A» 8508, punto 6) o en la reglamentación del Decreto 353/2025.
