# Roles en PAFA

## Roles en los flujos de la Com. «A» 8508

La Comunicación «A» 8508 del BCRA organiza la interoperabilidad de transferencias inmediatas entre las tres redes (**COELSA**, **Red Link SA** y **Newpay SAU**) alrededor de los siguientes roles:

| Rol | Qué hace en el flujo | Observación normativa |
|---|---|---|
| **Entidad financiera (Banco)** | Origina o recibe transferencias sobre cuentas CBU; actúa también como banco patrocinante de PSPCP. | Punto 4.b y 4.c: debe recibir acreditaciones inmediatas de cualquier administrador y puede elegir un único administrador/esquema. |
| **PSPCP (PSP)** | Ofrece cuentas de pago (CVU), origina o recibe transferencias inmediatas a través de un banco patrocinante y su administrador. | Punto 2: accede a la base de CVU de la CEC-BV mediante al menos un banco patrocinante. Punto 4.c: puede elegir un único administrador/esquema. |
| **Administrador de esquema / Procesador** | Administra el esquema de transferencias inmediatas (COELSA, Red Link SA o Newpay SAU), resuelve consultas de titularidad/cuenta activa, cursa débitos/créditos entre redes y participa de la conciliación. | El Anexo aclara que, en todos los flujos (1.1–1.8 y 2.1–2.8), **administrador y procesador son siempre la misma entidad**. |
| **CEC-BV** | Cámara Electrónica de Compensación de Bajo Valor: opera y administra la base de CVU, entrega réplicas gratuitas de CVU/alias (punto 3) y provee la API en línea de garantías (punto 8). | Puntos 2, 3 y 8. |
| **Titular / cliente** | Ordena una transferencia push o autoriza una transferencia pull; recibe notificaciones de confirmación sin denominaciones `DEBIN`/`CREDIN`. | Punto 7 (TO SNP – Transferencias – NC, punto 2.5). |
| **Regulador (BCRA)** | Fija la norma, la IEP y el SLA previa consulta no vinculante en CIMPRA. | Puntos 3 y 6 (4.2). |

## Relación con el ecosistema de finanzas abiertas

- En los flujos sobre FAPI 2.0, cada entidad financiera o PSPCP conserva su propia identidad y responsabilidad jurídica, aunque delegue operación técnica en un tercero (TO de Gestión de Riesgos de Tecnología y Seguridad de la Información del BCRA, Sección 10).
- `DECIDIR`: cómo se mapean formalmente los roles de la Com. «A» 8508 (banco, PSPCP, banco patrocinante, administrador de esquema) a los roles FAPI 2.0 (cliente, servidor de autorización, servidor de recursos) cuando convivan transferencias pull con consentimientos de finanzas abiertas.
- `VER`: alcance de roles adicionales cuando el BCRA reglamente otros casos de uso del Decreto 353/2025.
