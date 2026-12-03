# `S2` · Revocación de consentimiento y autorización

Cubre la revocación del permiso que habilita a una entidad solicitante a iniciar operaciones en nombre del titular (flujos pull con consentimiento previo y finanzas abiertas sobre FAPI 2.0) y su notificación entre puntas.

- **Formato previsto:** Markdown con Mermaid + **OpenAPI 3.1** (incluidos webhooks de notificación) + casos YAML validados contra [`casos/caso.schema.json`](../../../casos/caso.schema.json).

```mermaid
sequenceDiagram
  participant T as Titular
  participant P1 as Punta donde revoca
  participant P2 as Otra punta

  T->>P1: Revoca autorización / consentimiento
  P1->>P1: Invalida permiso y tokens asociados
  P1->>P2: Notificación firmada de revocación (OpenAPI 3.1 / webhook)
  P2-->>P1: Acuse de recibo (2xx)
  P2->>P2: Detiene nuevas solicitudes bajo ese permiso
```

## Decisiones

### S2-01 · Revocación simétrica y efectiva

- **Decisión:** el titular debe poder revocar desde cualquiera de las dos puntas y la punta donde ocurre la revocación debe notificar a la otra de forma verificable; a partir de la revocación no deben aceptarse nuevas solicitudes bajo ese permiso.
- **Por qué:** evita permisos huérfanos en flujos pull y preserva el control efectivo del titular exigido en finanzas abiertas.
- **Fuente / precedente:** Decreto 353/2025; FAPI 2.0 Security Profile; RFC 7009 (OAuth 2.0 Token Revocation).
- **Estado:** borrador

## Puntos abiertos

- `DECIDIR`: especificación OpenAPI 3.1 del endpoint de revocación y del webhook firmado de notificación (mecanismo de reintentos y reconciliación por consulta).
- `DECIDIR`: ventana máxima aceptable de propagación de la revocación entre puntas.
- `VER`: cómo vincula el BCRA la revocación del consentimiento pull (Transferencias 3.0 Pull / Decreto 353/2025) con la validación de JWT de los flujos 2.1–2.8 de la Com. «A» 8508 (el Anexo de la A 8508 no detalla el ciclo de vida de revocación del consentimiento).
