# `S1` · Caminos no exitosos entre esquemas

Agrupa el tratamiento de fallas de comunicación en los puntos de interacción entre administradores para transferencias push (`P1`) y pull (`P2`).

- **Formato previsto:** Markdown con Mermaid + guías de uso de **ISO 20022** con ejemplos + casos YAML validados contra [`casos/caso.schema.json`](../../../casos/caso.schema.json).

## Reglas de la Com. «A» 8508

### En push (`P1`, Anexo 1.1.3–1.8.3)
- Los créditos son forzados tanto en Red Link / Newpay como en COELSA.
- Si no se recibe el **ACK** a la notificación de crédito en la mensajería ISO, se **reintenta el envío del aviso hasta 24 horas** y se informa la operación al final del día de compensación en el **archivo de conciliación** (`S3`).

### En pull (`P2`, Anexo 2.1.3–2.8.3)
- Ante ausencia de respuesta de la API de solicitud de débito dentro del tiempo máximo acordado entre administradores (estado incierto del movimiento de fondos):
  1. El administrador solicitante envía una **solicitud de reverso técnico** al administrador origen.
  2. El administrador origen reversa los fondos al banco origen (o banco patrocinante / PSP) y notifica el reverso.
  3. Si no hay respuesta al reverso, se ejecuta un **esquema de reintentos** (cantidad y periodicidad a definir entre administradores).
  4. Agotados los reintentos sin poder reversar, la operación se reversa al final del día de compensación en el **archivo de conciliación** (`S3`).

```mermaid
sequenceDiagram
  participant AS as Administrador solicitante (pull)
  participant AO as Administrador origen
  participant C as Conciliación fin de día (S3)

  AS->>AO: Solicitud de débito (API)
  Note over AS,AO: Timeout sin respuesta (estado incierto)
  loop Esquema de reintentos acordado
    AS->>AO: Solicitud de reverso técnico
    AO-->>AS: Confirmación de reverso (o sin respuesta)
  end
  alt Reverso no confirmado tras reintentos
    AS->>C: Informar para reverso en archivo de conciliación
  end
```

## Decisiones

### S1-01 · Cierre determinístico en conciliación (`S3`)

- **Decisión:** todo camino no exitoso sin confirmación en línea (falta de ACK en `P1` tras 24 h o falta de confirmación de reverso técnico en `P2` tras agotar reintentos) converge obligatoriamente en el archivo de conciliación de fin de día (`S3`).
- **Por qué:** garantiza consistencia contable entre esquemas aun ante cortes prolongados de comunicación.
- **Fuente / precedente:** BCRA, Com. «A» 8508, Anexo 1.1.3–1.8.3 y 2.1.3–2.8.3.
- **Estado:** borrador

## Puntos abiertos

- `DECIDIR`: política de reintentos (intervalos, backoff, tope) para el aviso de crédito push hasta 24 h y para el reverso técnico en pull (pendiente de acuerdo entre administradores / IEP).
- `DECIDIR`: códigos de error normalizados e idempotencia del reverso técnico (guía ISO 20022 `pacs.004` / `camt.056` o equivalente HTTP).
- `VER`: en el Anexo 1.5.3–1.8.3 el texto repite «en caso de que no se reciba el ACK por parte de COELSA a la notificación de crédito de LINK/NEWPAY» pese a que el sentido es inverso (COELSA → LINK/NEWPAY); confirmar simetría en la IEP oficial.
