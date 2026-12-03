# Método de medición

## Principio rector

La Comunicación «A» 8508 exige dos cosas medibles:

1. **Paridad de nivel de servicio (punto 1 / 1.2.6):** una transferencia inmediata entre dos esquemas distintos debe operar en las mismas condiciones de nivel de servicio que una resuelta dentro del propio esquema.
2. **Acuerdo de Nivel de Servicio (punto 6 / 4.2):** las metas formales de SLA serán especificadas por el BCRA previa consulta no vinculante en CIMPRA.

## Dimensiones propuestas

- **Latencia y disponibilidad transaccional (`P1`, `P2`):** tiempo punta a punta y tiempo de respuesta de los pasos inter-esquema (consulta de titularidad/cuenta activa, notificación de crédito con ACK, solicitud sincrónica de débito), comparados contra la línea base intra-esquema.
- **Resolución de caminos no exitosos (`S1`, `S3`):** proporción de notificaciones push sin ACK resueltas dentro de las 24 h vs conciliación de fin de día; proporción de solicitudes pull con timeout resueltas por reverso técnico en línea vs conciliación de fin de día.
- **Oportunidad de la réplica de cámara (`S4`):** cumplimiento del archivo diario (desde 15/02/2027) y latencia de propagación de novedades en la interfaz en línea sincrónica (desde 31/03/2027).
- **Cobertura de casos (`A8508-01` a `A8508-16`):** qué casos tienen especificación verificada y evidencia reproducible en entornos de prueba.

## Puntos abiertos

- `DECIDIR`: ventana de agregación (horaria, diaria, mensual) y percentiles de latencia (`p50`, `p95`, `p99`) para comparar intra-esquema vs inter-esquema.
- `VER`: indicadores y umbrales oficiales que fije el BCRA en el SLA de la IEP (Com. «A» 8508, punto 6).
