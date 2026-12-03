# `S4` · Réplica de bases de CVU y correlaciones de alias

Cubre la obligación de la CEC-BV de poner a disposición en forma gratuita, para los administradores de esquemas autorizados por el BCRA, réplicas de la base de datos de CVU y del registro único de correlaciones alias–CBU y alias–CVU (Com. «A» 8508, punto 3).

- **Formato previsto:** Markdown con Mermaid + guías de uso de **ISO 20022** con ejemplos + casos YAML validados contra [`casos/caso.schema.json`](../../../casos/caso.schema.json).

## Hitos normativos (Com. «A» 8508, punto 3)

| Mecanismo | Vigencia | Alcance |
|---|---|---|
| Réplica masiva inicial | `15/02/2027` | Carga completa inicial de base CVU y correlaciones alias–CBU / alias–CVU |
| Archivo diario de novedades | `15/02/2027` | Totalidad de altas, bajas y modificaciones del día |
| Interfaz en línea sincrónica | `31/03/2027` | Recepción sincrónica de altas, bajas y modificaciones |

```mermaid
sequenceDiagram
  participant C as CEC-BV
  participant A as Administrador autorizado (COELSA / Red Link / Newpay)

  Note over C,A: 15/02/2027
  C->>A: Réplica masiva inicial (CVU + alias-CBU / alias-CVU)
  loop Diario (desde 15/02/2027)
    C->>A: Archivo diario de altas, bajas y modificaciones
  end
  loop En línea sincrónico (desde 31/03/2027)
    C->>A: Novedad sincrónica (alta / baja / modificación)
    A-->>C: Confirmación de recepción
  end
```

## Decisiones

### S4-01 · Doble canal de sincronización (diario + en línea sincrónico)

- **Decisión:** modelar `S4` con tres artefactos diferenciados pero consistentes sobre el mismo modelo de datos: carga masiva inicial, archivo diario de novedades e interfaz en línea sincrónica, permitiendo reconciliar la copia local contra el corte diario.
- **Por qué:** el punto 3 de la Com. «A» 8508 exige ambos mecanismos tras la réplica inicial y habilita que la obligación de acceso a la base de alias (TO SNP – Servicios de Pago, punto 3.9) se cumpla consultando estas réplicas.
- **Fuente / precedente:** BCRA, Com. «A» 8508, puntos 2 y 3.
- **Estado:** borrador

## Puntos abiertos

- `DECIDIR`: estructura de campos, codificación, firma/integridad y guía de uso de ISO 20022 para la carga masiva y el archivo diario.
- `DECIDIR`: criterios de consistencia entre una novedad recibida por la interfaz en línea y el archivo diario (idempotencia, orden de eventos, reintentos).
- `VER`: definiciones técnicas que adopte el BCRA previa consulta no vinculante en CIMPRA a COELSA, Red Link SA y Newpay SAU (Com. «A» 8508, punto 3).
