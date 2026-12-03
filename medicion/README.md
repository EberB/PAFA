# Medición · Decisiones

Esta carpeta define cómo se mide la interoperabilidad y el cumplimiento del nivel de servicio entre esquemas.

## Contenido

- [`metodo.md`](metodo.md): criterios de medición y paridad de nivel de servicio (SLA).
- [`metricas.yaml`](metricas.yaml): catálogo inicial de métricas trazadas a la Com. «A» 8508.

## Decisiones

### M-01 · Paridad de nivel de servicio como referencia obligatoria

- **Decisión:** medir toda métrica de interoperabilidad entre esquemas en comparación directa contra el desempeño intra-esquema de cada administrador.
- **Por qué:** el punto 1 de la Com. «A» 8508 (TO SNP – Transferencias – NC, punto 1.2.6) exige que las transferencias interoperables se cursen «en las mismas condiciones en términos de nivel de servicio que una transferencia que se resuelva dentro del propio esquema».
- **Fuente / precedente:** BCRA, Com. «A» 8508, puntos 1 y 6 (4.2).
- **Estado:** borrador

### M-02 · Sin umbrales inventados antes del SLA oficial

- **Decisión:** definir la fórmula y unidad de cada métrica en [`metricas.yaml`](metricas.yaml), dejando sus umbrales numéricos marcados `DECIDIR` hasta que el BCRA publique el SLA de la IEP.
- **Por qué:** el punto 6 (4.2) de la Com. «A» 8508 asigna al BCRA la especificación del SLA previa consulta en CIMPRA.
- **Fuente / precedente:** BCRA, Com. «A» 8508, punto 6 (4.2).
- **Estado:** borrador
