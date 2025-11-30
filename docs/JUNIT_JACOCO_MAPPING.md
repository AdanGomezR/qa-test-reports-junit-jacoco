# Mapeo de resultados JUnit + JaCoCo

Este documento describe de dónde se obtienen los datos que alimentan
las métricas del reporte.

## JUnit

Por convención, se esperan resultados en formato XML JUnit, típicamente en:

- `target/surefire-reports/*.xml`
- o `target/failsafe-reports/*.xml` para pruebas de integración.

De esos XML se extraen:

- `tests`, `failures`, `errors`, `skipped` por suite.
- Nombres de tests fallidos y sus mensajes de error.

## JaCoCo

Se espera el archivo XML de JaCoCo en:

- `target/site/jacoco/jacoco.xml`

De ese archivo se extraen:

- Cobertura global de `LINE`, `BRANCH`, `INSTRUCTION`.
- Cobertura por paquete/clase si se requiere mayor detalle.

Estos valores se usan para rellenar las secciones de métricas y cobertura
de las plantillas en `templates/`.
