# Guía de integración con GitHub Actions

Esta guía describe, a alto nivel, cómo usar las plantillas de este repo
desde un pipeline de CI en GitHub Actions.

## Flujo general

1. Ejecutar pruebas con Maven:
   - `mvn test` (y `mvn verify` si aplica).
2. Generar reporte JaCoCo:
   - Asegúrate de tener configurado el plugin de JaCoCo.
3. Ejecutar un script (Java, Kotlin, Python, etc.) que:
   - Lea los XML de JUnit y JaCoCo.
   - Calcule las métricas definidas en `docs/METRICS_AND_KPIS.md`.
   - Rellene la plantilla `templates/test-report-general.md`.
   - Guarde el resultado en `reports/test-report-<fecha>.md`.
4. Publicar el reporte:
   - Como artifact del workflow.
   - Opcionalmente, como comentario en la Pull Request.

Este repo NO contiene el script final, porque se espera que Copilot lo
genere adaptado a cada proyecto, tomando estos documentos como referencia.
