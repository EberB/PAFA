# `S3` · Conciliación y garantías de cámara

Cubre la conciliación al final del día de compensación entre esquemas (Anexo 1.x.3 y 2.x.3 de la Com. «A» 8508) y el intercambio en línea de información sobre adelantos y devoluciones de garantías provisto por la CEC-BV (punto 8).

- **Formato previsto:** Markdown con Mermaid + guías de uso de **ISO 20022** con ejemplos + casos YAML validados contra [`casos/caso.schema.json`](../../../casos/caso.schema.json).

```mermaid
sequenceDiagram
  participant AO as Administrador A
  participant C as CEC-BV / Compensación
  participant AD as Administrador B

  Note over AO,AD: Cierre del día de compensación
  AO->>C: Operaciones pendientes (push sin ACK / pull sin reverso confirmado)
  AD->>C: Posición y archivo de conciliación
  C-->>AO: Resultado de compensación y conciliación
  C-->>AD: Resultado de compensación y conciliación
  AO->>C: Consulta en línea de adelantos y devoluciones de garantías (punto 8)
  C-->>AO: Estado de garantías
```

## Decisiones

### S3-01 · Conciliación de cierre como respaldo obligatorio de `S1`

- **Decisión:** el archivo de conciliación de fin de día debe identificar unívocamente cada operación push sin ACK y cada reverso técnico pull no confirmado en línea, con trazabilidad al identificador de transacción original.
- **Por qué:** la Com. «A» 8508 apoya la resolución definitiva de ambos caminos no exitosos en el archivo de conciliación de cierre.
- **Fuente / precedente:** BCRA, Com. «A» 8508, puntos 4.a, 8 y Anexo 1.x.3 / 2.x.3.
- **Estado:** borrador

## Puntos abiertos

- `DECIDIR`: guía de uso de ISO 20022 (por ejemplo, `camt.053` / `camt.054` o mensaje equivalente) y esquema de campos mínimos del archivo de conciliación.
- `DECIDIR`: contrato de la API en línea gratuita de adelantos y devoluciones de garantías de la CEC-BV (Com. «A» 8508, punto 8; si corresponde OpenAPI 3.1 además de la guía de cámara).
- `VER`: horario de corte del día de compensación y plazo de disponibilidad de los archivos de conciliación que fije el BCRA en CIMPRA.
- `VER`: fecha de entrada en vigencia de la API de garantías del punto 8 (no fijada expresamente en la Com. «A» 8508).
