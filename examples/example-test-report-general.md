# Reporte de pruebas - orders-service

Fecha de ejecución: 2025-01-01 10:30:00
Entorno: qa
Versión / Commit: 1.2.0 (abc1234)

## 1. Resumen ejecutivo

- Objetivo de la ejecución:
  - Validar nueva funcionalidad de descuentos y no romper flujo de órdenes.
- Alcance:
  - Módulos probados: creación de orden, cálculo de total, aplicación de cupones.
  - Tipo de pruebas: unitarias + integración ligera.

## 2. Métricas de pruebas (JUnit)

| Métrica        | Valor |
|----------------|-------|
| Total tests    | 120   |
| Pasados        | 118   |
| Fallidos       | 2     |
| Ignorados      | 0     |
| % éxito        | 98.33% |

## 3. Cobertura de código (JaCoCo)

| Tipo          | Cobertura |
|---------------|-----------|
| Líneas        | 82%       |
| Branches      | 71%       |
| Instrucciones | 85%       |

Comentarios sobre la cobertura:
- Cobertura adecuada para release, pero se recomienda aumentar pruebas en el módulo de cupones.

## 4. Detalle de pruebas fallidas

- **Test:** shouldRejectExpiredCoupon
  - Clase: `OrderDiscountServiceTest`
  - Mensaje: `Expected coupon to be invalid but was accepted`
- **Test:** shouldNotApplyCouponToZeroTotal
  - Clase: `OrderDiscountServiceTest`
  - Mensaje: `Total with coupon should not be negative`

## 5. Riesgos y recomendaciones

- Riesgos detectados:
  - Posible comportamiento incorrecto con cupones específicos.
- Recomendaciones:
  - Agregar casos adicionales para cupones combinados y límites de monto.

## 6. Conclusión

- Estado propuesto: Apto para release con seguimiento en cupones.
