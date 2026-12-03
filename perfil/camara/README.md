# Perfil · Cámara

Esta carpeta reúne los flujos vinculados a la cámara electrónica de compensación de bajo valor (CEC-BV), la conciliación de cierre y la réplica de bases de datos.

## Flujos

| Carpeta | Flujo | Formato previsto | Alcance |
|---|---|---|---|
| [`s3-conciliacion/`](s3-conciliacion/README.md) | `S3` | Markdown + Mermaid, guía ISO 20022 con ejemplos | Archivo de conciliación al final del día de compensación y consulta de garantías (punto 8 y Anexo 1.x.3 / 2.x.3) |
| [`s4-replica/`](s4-replica/README.md) | `S4` | Markdown + Mermaid, guía ISO 20022 con ejemplos | Réplica gratuita de base de CVU y correlaciones alias–CBU / alias–CVU (punto 3) |

## Decisiones

### C-01 · Conciliación y réplica como flujos propios de cámara

- **Decisión:** separar los flujos de cámara (`S3` conciliación y garantías, `S4` réplica CVU/alias) de los flujos transaccionales en línea (`P1`, `P2`, `S1`, `S2`).
- **Por qué:** tienen calendario propio en la Com. «A» 8508 (15/02/2027 y 31/03/2027 para `S4`, frente a 06/04/2027 para los flujos transaccionales) y responsabilidades directas de la CEC-BV.
- **Fuente / precedente:** BCRA, Com. «A» 8508, puntos 2, 3, 8 y Anexo 1.x.3 / 2.x.3.
- **Estado:** borrador
