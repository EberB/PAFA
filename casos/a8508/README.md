# Casos · Comunicación «A» 8508 (BCRA)

Mapa de los 16 escenarios de transferencias inmediatas interoperables entre redes del Anexo de la [Comunicación «A» 8508](https://www.bcra.gob.ar/Pdfs/comytexord/A8508.pdf) (05/11/2026), con entrada en vigencia el **06/04/2027** (punto 4).

En todos los casos el administrador y el procesador son la misma entidad, y los créditos son **crédito forzado**.

## Mapa de los 16 casos

| ID | Anexo | Tipo | Origen (red) | Destino (red) | Flujo | Estado | Fecha objetivo | Archivo |
|---|---|---|---|---|---|---|---|---|
| `A8508-01` | 1.1 | Push | Banco (LINK/NEWPAY) | Banco (COELSA) | `P1` | borrador | 06/04/2027 | [`a8508-01.yaml`](a8508-01.yaml) |
| `A8508-02` | 1.2 | Push | PSP (LINK/NEWPAY) | PSP (COELSA) | `P1` | borrador | 06/04/2027 | pendiente |
| `A8508-03` | 1.3 | Push | PSP (LINK/NEWPAY) | Banco (COELSA) | `P1` | borrador | 06/04/2027 | pendiente |
| `A8508-04` | 1.4 | Push | Banco (LINK/NEWPAY) | PSP (COELSA) | `P1` | borrador | 06/04/2027 | pendiente |
| `A8508-05` | 1.5 | Push | Banco (COELSA) | Banco (LINK/NEWPAY) | `P1` | borrador | 06/04/2027 | pendiente |
| `A8508-06` | 1.6 | Push | PSP (COELSA) | PSP (LINK/NEWPAY) | `P1` | borrador | 06/04/2027 | pendiente |
| `A8508-07` | 1.7 | Push | PSP (COELSA) | Banco (LINK/NEWPAY) | `P1` | borrador | 06/04/2027 | pendiente |
| `A8508-08` | 1.8 | Push | Banco (COELSA) | PSP (LINK/NEWPAY) | `P1` | borrador | 06/04/2027 | pendiente |
| `A8508-09` | 2.1 | Pull | Banco (LINK/NEWPAY) | Banco (COELSA) | `P2` | borrador | 06/04/2027 | pendiente |
| `A8508-10` | 2.2 | Pull | PSP (LINK/NEWPAY) | PSP (COELSA) | `P2` | borrador | 06/04/2027 | pendiente |
| `A8508-11` | 2.3 | Pull | PSP (LINK/NEWPAY) | Banco (COELSA) | `P2` | borrador | 06/04/2027 | pendiente |
| `A8508-12` | 2.4 | Pull | Banco (LINK/NEWPAY) | PSP (COELSA) | `P2` | borrador | 06/04/2027 | pendiente |
| `A8508-13` | 2.5 | Pull | Banco (COELSA) | Banco (LINK/NEWPAY) | `P2` | borrador | 06/04/2027 | pendiente |
| `A8508-14` | 2.6 | Pull | PSP (COELSA) | PSP (LINK/NEWPAY) | `P2` | borrador | 06/04/2027 | pendiente |
| `A8508-15` | 2.7 | Pull | PSP (COELSA) | Banco (LINK/NEWPAY) | `P2` | borrador | 06/04/2027 | pendiente |
| `A8508-16` | 2.8 | Pull | Banco (COELSA) | PSP (LINK/NEWPAY) | `P2` | borrador | 06/04/2027 | pendiente |

*Nota sobre los casos pull (`A8508-09` a `A8508-16`):* en la columna *Origen (red)* figura la entidad que solicita fondos e inicia el pull; en *Destino (red)* figura la entidad a la que se le solicitan los fondos (cuenta debitada). Todos los casos incluyen además el camino no exitoso (`S1`) y cierre en conciliación (`S3`).

## Decisiones

### A8508-D01 · Numeración `A8508-01` a `A8508-16` alineada al Anexo

- **Decisión:** asignar los identificadores `A8508-01` a `A8508-08` a los escenarios push (Anexo 1.1 a 1.8) y `A8508-09` a `A8508-16` a los escenarios pull (Anexo 2.1 a 2.8), en el mismo orden del Anexo oficial.
- **Por qué:** permite trazar sin ambigüedad cada caso YAML y cada issue con su sección exacta de la Comunicación «A» 8508.
- **Fuente / precedente:** BCRA, Com. «A» 8508, Anexo secciones 1 y 2.
- **Estado:** borrador

## Puntos abiertos

- `DECIDIR`: fechas objetivo internas de publicación en PAFA para cada uno de los 16 casos (hoy la tabla muestra la fecha normativa `06/04/2027`).
- `DECIDIR`: redacción de los 15 casos YAML restantes (`A8508-02` a `A8508-16`) y su desdoblamiento o inclusión de caminos no exitosos (`S1`).
- `VER`: si las especificaciones de la IEP en CIMPRA modifican o corrigen algún paso del Anexo oficial.
