# `P2` · Transferencia inmediata pull (crédito forzado)

Cubre los 8 escenarios pull entre esquemas del Anexo de la Comunicación «A» 8508 (puntos 2.1 a 2.8), entre COELSA y Red Link SA / Newpay SAU, en ambos sentidos y combinando Banco y PSPCP.

- **Formato previsto:** Markdown con Mermaid + **OpenAPI 3.1** + casos YAML validados contra [`casos/caso.schema.json`](../../../casos/caso.schema.json).
- **Casos asociados:** `A8508-09` a `A8508-16` (ver [`casos/a8508/README.md`](../../../casos/a8508/README.md)).

## Secuencia general entre esquemas (camino exitoso)

```mermaid
sequenceDiagram
  participant ES as Entidad solicitante (Banco/PSP)
  participant AS as Administrador solicitante
  participant AO as Administrador origen (débito)
  participant EO as Entidad origen (Banco/PSP)

  ES->>AS: 1. Inicialización de transferencia pull + JWT
  AS->>AS: 2. Validación de JWT (rechazo o aprobación)
  AS->>AO: 3. Consulta de titularidad CBU/CVU origen (cuando corresponde)
  AO-->>AS: 4. Respuesta de titularidad
  AS->>AO: 5. Solicitud de débito (API sincrónica)
  AO->>EO: 6. Validación de saldo y autorización de débito
  EO-->>AO: 7. Confirmación de débito
  AO-->>AS: 8. Confirmación sincrónica de débito
  AS->>ES: 9. Crédito forzado y resultado de la transacción
```

*Nota:* cuando el origen o el destino es un PSPCP (2.2, 2.3, 2.4, 2.6, 2.7 y 2.8), intervienen la validación de saldo y débito/acreditación en CVU y en el banco patrocinante.

## Decisiones

### P2-01 · Inicialización con validación de JWT y solicitud de débito sincrónica por API HTTP

- **Decisión:** el flujo `P2` valida el JWT de inicialización antes de cursar la operación entre esquemas y ejecuta la solicitud de débito entre administradores sobre una interfaz HTTP sincrónica especificada en OpenAPI 3.1 bajo el perfil de seguridad de [`seguridad.md`](../../seguridad.md).
- **Por qué:** el Anexo 2.1–2.8 de la Com. «A» 8508 describe explícitamente la validación inicial del JWT y una API sincrónica de solicitud de débito entre administradores.
- **Fuente / precedente:** BCRA, Com. «A» 8508, Anexo 2.1.2–2.8.2 y 2.1.3–2.8.3; OpenAPI 3.1.0; FAPI 2.0.
- **Estado:** borrador

### P2-02 · Prohibición de denominaciones `DEBIN` / `CREDIN` al cliente

- **Decisión:** los contratos y ejemplos de `P2` no deben exponer ni requerir etiquetas orientadas al cliente con los términos `DEBIN`, `CREDIN` o similares.
- **Por qué:** el punto 7 de la Com. «A» 8508 (TO SNP – Transferencias – NC, punto 2.5) prohíbe su uso en la información e interfaces exhibidas a clientes.
- **Fuente / precedente:** BCRA, Com. «A» 8508, punto 7.
- **Estado:** borrador

## Puntos abiertos

- `DECIDIR`: especificación OpenAPI 3.1 de la API de consulta de titularidad, solicitud de débito y reverso técnico.
- `DECIDIR`: claims obligatorios, emisor y vigencia del JWT de inicialización y su alineación con FAPI 2.0.
- `VER`: tiempo máximo acordado entre administradores para la respuesta de la API de solicitud de débito (Anexo 2.x.3).
- `VER`: definiciones de la IEP y SLA que el BCRA publique en CIMPRA (Com. «A» 8508, punto 6).
