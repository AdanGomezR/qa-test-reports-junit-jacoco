# Resumen de cobertura - {{serviceName}}

Fecha de ejecución: {{executionDate}}
Versión / Commit: {{versionOrCommit}}

## 1. Cobertura global (JaCoCo)

| Tipo          | Cobertura |
|---------------|-----------|
| Líneas        | {{lineCoverage}}% |
| Branches      | {{branchCoverage}}% |
| Instrucciones | {{instructionCoverage}}% |

## 2. Cobertura por paquete / módulo

{{#each packages}}
- **{{this.name}}**
  - Líneas: {{this.lineCoverage}}%
  - Branches: {{this.branchCoverage}}%
  - Instrucciones: {{this.instructionCoverage}}%
{{/each}}

## 3. Notas

- Umbrales esperados:
  - Líneas: {{expectedLineCoverage}}%
  - Branches: {{expectedBranchCoverage}}%
- Comentarios:
  - {{notes}}
