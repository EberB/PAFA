# `P1` · Transferencia inmediata push (crédito forzado)

Cubre los 8 escenarios push entre esquemas del Anexo de la Comunicación «A» 8508 (puntos 1.1 a 1.8), entre COELSA y Red Link SA / Newpay SAU, en ambos sentidos y combinando Banco y PSPCP.

- **Formato previsto:** Markdown con Mermaid + guías de uso de **ISO 20022** con ejemplos + casos YAML validados contra [`casos/caso.schema.json`](../../../casos/caso.schema.json).
- **Casos asociados:** `A8508-01` a `A8508-08` (ver [`casos/a8508/README.md`](../../../casos/a8508/README.md)).

## Secuencia general entre esquemas (camino exitoso)

```mermaid
sequenceDiagram
  participant EO as Entidad origen (Banco/PSP)
  participant AO as Administrador origen
  participant AD as Administrador destino
  participant ED as Entidad destino (Banco/PSP)

  EO->>AO: 1. Consulta de titularidad / cuenta activa
  AO->>AD: 2. Consulta CBU/CVU destino (entre administradores)
  AD-->>AO: 3. Respuesta de titularidad / cuenta activa
  AO-->>EO: 4. Respuesta al originante
  EO->>AO: 5. Solicitud de transferencia push (débito autorizado)
  AO->>AD: 6. Notificación de crédito entre administradores
  AD-->>AO: 7. ACK
  AO-->>EO: 8. Confirmación de operación
  AD->>ED: 9. Crédito forzado en entidad destino (y aviso a PSP si aplica)
```

*Nota:* en los casos que involucran PSPCP (1.2, 1.3, 1.4, 1.6, 1.7 y 1.8), intervienen además el débito/acreditación en la CVU y el banco patrocinante (CBU recaudadora). El detalle paso a paso por escenario figura en el Anexo 1.1–1.8 de la Com. «A» 8508.

## Decisiones

### P1-01 · Crédito forzado obligatorio en ambos sentidos

- **Decisión:** todos los escenarios `P1` operan con crédito forzado, tanto del lado de Red Link / Newpay como de COELSA, una vez confirmado el débito en el esquema origen.
- **Por qué:** el Anexo 1.1 a 1.8 de la Com. «A» 8508 fija expresamente crédito forzado y el punto 4.a asigna la garantía al esquema que debita.
- **Fuente / precedente:** BCRA, Com. «A» 8508, punto 4.a y Anexo 1.1–1.8.
- **Estado:** borrador

### P1-02 · Consulta de titularidad / cuenta activa previa al envío

- **Decisión:** toda transferencia `P1` verifica titularidad o cuenta activa antes de iniciar el movimiento de fondos (consulta de titularidad desde LINK/NEWPAY hacia COELSA; consulta de cuenta activa desde COELSA hacia LINK/NEWPAY).
- **Por qué:** refleja la secuencia obligatoria de los puntos 1.1.2 a 1.8.2 del Anexo de la Com. «A» 8508.
- **Fuente / precedente:** BCRA, Com. «A» 8508, Anexo 1.1.2–1.8.2.
- **Estado:** borrador

## Puntos abiertos

- `DECIDIR`: guía de uso de ISO 20022 (por ejemplo, `pacs.008` / `pacs.002`) y su mapeo frente a la mensajería ISO 8583 citada en el Anexo 1.1–1.4.
- `VER`: si en el Anexo 1.3.2 (PSP LINK/NEWPAY → Banco COELSA) el paso 11 («notifica el crédito push al PSP de COELSA») es una errata del Anexo oficial, dado que el destino es un banco y no un PSP.
- `VER`: definiciones de la IEP y del SLA que el BCRA adopte en CIMPRA (Com. «A» 8508, punto 6).
