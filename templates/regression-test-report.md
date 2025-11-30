# Reporte de pruebas de regresión - {{serviceName}}

Fecha de ejecución: {{executionDate}}
Entorno: {{environment}}
Versión / Commit: {{versionOrCommit}}

## 1. Resumen

- Objetivo: validar que cambios recientes no rompieron funcionalidad existente.
- Alcance de regresión:
  - {{regressionScope}}

## 2. Resultados de ejecución

| Métrica                     | Valor          |
|-----------------------------|----------------|
| Total tests regresión       | {{totalTests}} |
| Pasados                     | {{passedTests}}|
| Fallidos                    | {{failedTests}}|
| Ignorados                   | {{skippedTests}}|
| % éxito                     | {{successRate}}% |

## 3. Módulos / features cubiertos

- {{modules}}

## 4. Fallos relevantes

{{#if hasFailures}}
{{#each failedTests}}
- **Test:** {{this.testName}}
  - Clase: `{{this.className}}`
  - Impacto: {{this.impact}}
  - Nota: {{this.note}}
{{/each}}
{{else}}
No se detectaron fallos en la regresión ejecutada.
{{/if}}

## 5. Conclusión

- Estado: {{status}} (Regresión aprobada / con observaciones / rechazada)
- Comentarios adicionales:
  - {{comments}}
