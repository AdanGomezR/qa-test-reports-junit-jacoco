# Reporte de pruebas - {{serviceName}}

Fecha de ejecución: {{executionDate}}
Entorno: {{environment}}
Versión / Commit: {{versionOrCommit}}

## 1. Resumen ejecutivo

- Objetivo de la ejecución:
  - {{objective}}
- Alcance:
  - Módulos probados: {{modules}}
  - Tipo de pruebas: {{testTypes}} (unitarias, integración, etc.)

## 2. Métricas de pruebas (JUnit)

| Métrica        | Valor          |
|----------------|----------------|
| Total tests    | {{totalTests}} |
| Pasados        | {{passedTests}}|
| Fallidos       | {{failedTests}}|
| Ignorados      | {{skippedTests}}|
| % éxito        | {{successRate}}% |

## 3. Cobertura de código (JaCoCo)

| Tipo          | Cobertura |
|---------------|-----------|
| Líneas        | {{lineCoverage}}% |
| Branches      | {{branchCoverage}}% |
| Instrucciones | {{instructionCoverage}}% |

Comentarios sobre la cobertura:
- {{coverageComments}}

## 4. Detalle de pruebas fallidas

{{#if hasFailures}}
A continuación se listan los casos fallidos más relevantes:

{{#each failedTests}}
- **Test:** {{this.testName}}
  - Clase: `{{this.className}}`
  - Mensaje: `{{this.message}}`
{{/each}}
{{else}}
No se registraron pruebas fallidas en esta ejecución.
{{/if}}

## 5. Riesgos y recomendaciones

- Riesgos detectados:
  - {{risks}}
- Recomendaciones:
  - {{recommendations}}

## 6. Conclusión

- Estado propuesto: {{status}} (Apto / No apto para release)
