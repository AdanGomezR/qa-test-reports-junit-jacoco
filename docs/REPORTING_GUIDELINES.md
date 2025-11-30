# Lineamientos de reporte de pruebas

Este documento define la estructura y el contenido mínimo de un reporte de
pruebas generado a partir de JUnit + JaCoCo.

## Secciones mínimas

1. Resumen ejecutivo
   - Objetivo de las pruebas.
   - Alcance (módulos, features, versión).
2. Detalles de ejecución
   - Fecha/hora.
   - Entorno (dev, qa, stage, prod-like).
   - Branch / commit.
3. Métricas de pruebas
   - Total de casos, pasados, fallidos, ignorados.
   - Porcentaje de éxito.
4. Cobertura de código (JaCoCo)
   - Cobertura global de líneas, instrucciones, branches.
   - Cobertura por módulo/paquete.
   - Comparación contra umbrales objetivos.
5. Detalle de fallos
   - Lista de tests fallidos con:
     - Nombre del test.
     - Clase.
     - Causa/resumen del error.
6. Conclusiones y recomendaciones
   - ¿Se puede liberar?
   - Riesgos conocidos.
   - Acciones siguientes.

Los reportes generados deben seguir esta estructura, la cual se refleja en
`templates/test-report-general.md`.
