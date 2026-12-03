# PAFA — Perfil Argentino de Finanzas Abiertas

> Trabajo independiente · no oficial · en borrador

PAFA es el perfil abierto de Argentina sobre **FAPI 2.0**: «el caso A 8508 en un ecosistema de finanzas abiertas» (`CONTESTAR`: texto final de la frase).

La [Comunicación «A» 8508](https://www.bcra.gob.ar/Pdfs/comytexord/A8508.pdf) del BCRA (05/11/2026) es el primer caso de interoperabilidad que ordena este perfil: entre las tres redes (**COELSA**, **Red Link** y **Newpay**), de a pares, con fechas solo para ellas.

PAFA **no** es un operador, **no** certifica producción, **no** compite con FAPI y **no** reemplaza la homologación de cada red. No tiene vínculo con el BCRA ni con ninguna entidad gubernamental.

- **Sitio del proyecto:** [pafa.ar](https://pafa.ar)
- **Cómo opinar y proponer cambios:** [`CONTRIBUTING.md`](CONTRIBUTING.md)
- **Historial de versiones:** [`CHANGELOG.md`](CHANGELOG.md)

## Estado de los 16 casos (Com. «A» 8508)

Los 16 escenarios de transferencias inmediatas interoperables entre redes del Anexo de la Comunicación «A» 8508 (crédito forzado). El detalle completo está en [`casos/a8508/`](casos/a8508/README.md) y su trazabilidad normativa en [`norma/trazabilidad.yaml`](norma/trazabilidad.yaml).

| Caso | Anexo | Escenario | Flujo | Estado | Fecha objetivo |
|---|---|---|---|---|---|
| `A8508-01` | 1.1 | Push · Banco LINK/NEWPAY → Banco COELSA | `P1` | borrador | 06/04/2027 |
| `A8508-02` | 1.2 | Push · PSP LINK/NEWPAY → PSP COELSA | `P1` | borrador | 06/04/2027 |
| `A8508-03` | 1.3 | Push · PSP LINK/NEWPAY → Banco COELSA | `P1` | borrador | 06/04/2027 |
| `A8508-04` | 1.4 | Push · Banco LINK/NEWPAY → PSP COELSA | `P1` | borrador | 06/04/2027 |
| `A8508-05` | 1.5 | Push · Banco COELSA → Banco LINK/NEWPAY | `P1` | borrador | 06/04/2027 |
| `A8508-06` | 1.6 | Push · PSP COELSA → PSP LINK/NEWPAY | `P1` | borrador | 06/04/2027 |
| `A8508-07` | 1.7 | Push · PSP COELSA → Banco LINK/NEWPAY | `P1` | borrador | 06/04/2027 |
| `A8508-08` | 1.8 | Push · Banco COELSA → PSP LINK/NEWPAY | `P1` | borrador | 06/04/2027 |
| `A8508-09` | 2.1 | Pull · Banco LINK/NEWPAY ← Banco COELSA | `P2` | borrador | 06/04/2027 |
| `A8508-10` | 2.2 | Pull · PSP LINK/NEWPAY ← PSP COELSA | `P2` | borrador | 06/04/2027 |
| `A8508-11` | 2.3 | Pull · PSP LINK/NEWPAY ← Banco COELSA | `P2` | borrador | 06/04/2027 |
| `A8508-12` | 2.4 | Pull · Banco LINK/NEWPAY ← PSP COELSA | `P2` | borrador | 06/04/2027 |
| `A8508-13` | 2.5 | Pull · Banco COELSA ← Banco LINK/NEWPAY | `P2` | borrador | 06/04/2027 |
| `A8508-14` | 2.6 | Pull · PSP COELSA ← PSP LINK/NEWPAY | `P2` | borrador | 06/04/2027 |
| `A8508-15` | 2.7 | Pull · PSP COELSA ← Banco LINK/NEWPAY | `P2` | borrador | 06/04/2027 |
| `A8508-16` | 2.8 | Pull · Banco COELSA ← PSP LINK/NEWPAY | `P2` | borrador | 06/04/2027 |

*Nota:* los estados posibles son `borrador`, `en revisión` y `publicado`. La columna *Fecha objetivo* muestra la fecha de vigencia fijada en el punto 4 de la Com. «A» 8508; las fechas objetivo internas de publicación de cada caso en PAFA quedan por definir (`DECIDIR`).

## Estructura del repositorio

| Carpeta / archivo | Contenido |
|---|---|
| [`norma/`](norma/README.md) | Lectura técnica de la Com. «A» 8508, calendario de hitos y trazabilidad norma → flujo → caso |
| [`perfil/`](perfil/README.md) | Roles, seguridad sobre FAPI 2.0, formatos de especificación y flujos (`transaccion/`, `camara/`, `confianza/`) |
| [`casos/`](casos/README.md) | Esquema propio de validación ([`caso.schema.json`](casos/caso.schema.json)) y casos por norma ([`a8508/`](casos/a8508/README.md)) |
| [`medicion/`](medicion/README.md) | Método y catálogo de métricas de interoperabilidad y nivel de servicio |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Cómo opinar, abrir issues por caso y redactar decisiones |

## Versiones

Cada cambio queda registrado en [`CHANGELOG.md`](CHANGELOG.md). Los tags siguen `pafa-vX.Y.Z`. La estructura inicial de cinco capas se conserva en el tag `pafa-v0.0.1`.

## Licencias

- **Casos, esquemas y ejemplos:** [Apache License 2.0](LICENSE).
- **Textos y documentación:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-docs).
