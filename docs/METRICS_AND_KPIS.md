# Métricas y KPIs de pruebas

Estas son las métricas mínimas que debe contener un reporte.

## Métricas de ejecución (JUnit)

- `totalTests`: número total de casos ejecutados.
- `passedTests`: número de casos exitosos.
- `failedTests`: número de casos fallidos.
- `skippedTests`: número de casos ignorados / saltados.
- `%success`: `(passedTests / totalTests) * 100`.

## Métricas de cobertura (JaCoCo)

A nivel global:

- `lineCoverage`: porcentaje de líneas cubiertas.
- `branchCoverage`: porcentaje de branches cubiertos.
- `instructionCoverage`: porcentaje de instrucciones cubiertas.

A nivel paquete/módulo (opcional pero recomendado):

- Cobertura por paquete o módulo relevante.

## KPIs sugeridos

- Cobertura mínima recomendada:
  - Backend crítico: ≥ 80% líneas, ≥ 70% branches.
- Tolerancia de fallos:
  - 0 tests fallidos en suites críticas (smoke / regresión principal).
- Tendencia:
  - Monitorear si la cobertura baja entre builds consecutivos.
