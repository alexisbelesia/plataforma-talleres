# MD-4 Inventario

Repuestos e insumos: catálogo común centralizado, catálogo de artículos de cada taller, existencias, reservas y estadísticas de uso.

## Conceptos de esta vista
CategoriaDeRepuesto, TipoDeRepuesto, Articulo, Equivalencia, Aplicacion, Rentabilidad, Movimiento, Reserva

## Conceptos que vienen de otras vistas (en gris)
Taller, Presupuesto, ItemRepuesto, RepuestoUtilizado

## Casos de uso que la alimentan
- [CU-18 Gestionar artículos y existencias](file:///c:/utn/utn2026/Proyecto/talltrackc(casosUsos)/Casos%20de%20uso/CU-18%20Gestionar%20art%C3%ADculos%20y%20existencias/CU-18%20Gestionar%20art%C3%ADculos%20y%20existencias.md)
- [CU-19 Consultar estadísticas de repuestos](file:///c:/utn/utn2026/Proyecto/talltrackc(casosUsos)/Casos%20de%20uso/CU-19%20Consultar%20estad%C3%ADsticas%20de%20repuestos/CU-19%20Consultar%20estad%C3%ADsticas%20de%20repuestos.md)

---

## Estructura del flujo y trazabilidad con los casos de uso

### 1. Catálogo común centralizado vs. catálogo propio del taller (CU-18)
- **Catálogo común predeterminado:** `CategoriaDeRepuesto` y `TipoDeRepuesto` constituyen un árbol taxonómico común administrado por la plataforma TallTrack (ej. *Frenos > Pastillas delanteras*), idéntico para todos los talleres (RF-INV-01). Los talleres no proponen categorías ni tipos de repuesto; seleccionan directamente del catálogo común.
- **Catálogo propio del taller:** Cada `Taller` mantiene su catálogo de `Articulo`. Cada artículo está clasificado bajo un `TipoDeRepuesto` del catálogo común y registra opcionalmente marca, código de fabricante o de pieza original, unidad de medida, costo y control de existencias (RF-INV-03, RF-INV-04).

### 2. Rentabilidad, costos y precios sugeridos (CU-18)
- **Configuración de rentabilidad:** El taller define su margen en `Rentabilidad`, pudiendo establecerlo a nivel general, por categoría o por artículo específico (RF-INV-12).
- **Cálculo de precio:** TallTrack calcula automáticamente el `precioSugerido` del artículo a partir de su `costo` y la rentabilidad aplicable. El personal puede ajustar manualmente este precio sugerido (RF-INV-11, RF-INV-12).

### 3. Equivalencias y aplicaciones de vehículos (CU-18)
- **Equivalencias:** La clase `Equivalencia` agrupa dos o más artículos del catálogo del taller que cumplen la misma función técnica bajo diferentes marcas o códigos (RF-INV-05), permitiendo sustituciones controladas al ejecutar trabajos.
- **Aplicaciones:** Cada artículo puede vincular múltiples registros de `Aplicacion` especificando marcas, modelos y rangos de años de vehículos compatibles (RF-INV-06).

### 4. Control opcional de existencias, reservas y movimientos (CU-18)
- **Independencia de existencias (RN-17):** Un taller puede presupuestar y utilizar repuestos sin activar control de stock (RF-INV-18). El atributo `controlaExistencias` determina si un artículo específico participa del seguimiento de inventario (RF-INV-19).
- **Auditoría de movimientos:** Para los artículos con control de existencias, todo cambio en el stock físico se registra mediante `Movimiento` (`tipo [entrada / salida / ajuste]`, `cantidad`, `fecha`, `motivo`, `registradoPor`), de modo que la existencia actual es siempre el balance calculado de dichos movimientos (RF-INV-20, RF-INV-28).
- **Reservas por presupuesto:** `Reserva` retiene existencias comprometidas para un `Presupuesto` aprobado, garantizando la disponibilidad del material antes y durante la ejecución de los trabajos.
- **Deducción por uso en reparaciones:** En [MD-1 Atención](file:///c:/utn/utn2026/Proyecto/talltrackc(casosUsos)/Modelo%20de%20dominio/MD-1%20Atenci%C3%B3n/MD-1%20Atenci%C3%B3n.md), cuando el técnico confirma un `RepuestoUtilizado` en una tarea de la orden de trabajo, se genera automáticamente un `Movimiento` de salida por uso únicamente si el artículo tiene activado el control de existencias (`0..1`) (RF-INV-20). Si no lleva control de existencias, se computa el uso técnico sin generar movimiento de inventario (RF-INV-18).

### 5. Estadísticas de consumo y optimización de existencias (CU-19)
- **Métricas de consumo:** TallTrack contabiliza la frecuencia de uso de cada artículo y tipo de repuesto por vehículo, categoría y período (RF-INV-23, RF-INV-25).
- **Detección de agotamiento:** El sistema identifica los artículos con quiebres frecuentes de stock entre aquellos que controlan existencias (RF-INV-25).
- **Existencia recomendada:** A partir del histórico de rotación y frecuencia de uso, el sistema sugiere en `existenciaRecomendada` el volumen óptimo a mantener para evitar faltantes (RF-INV-24).
- **Rentabilidad operativa:** Permite consultar el balance económico de los repuestos (costo real, precio cobrado y ganancia obtenida) discriminado por orden de trabajo y por período (RF-INV-26).

---

## Cómo leerlo
- Cada caja es un concepto del negocio; los atributos son datos que el negocio nombra, sin tipos ni IDs.
- `1`, `0..1`, `*`, `1..*`: cuántos objetos del otro lado participan.
- Las cajas en gris con estereotipo `<<otra vista>>` corresponden a conceptos definidos y detallados en otras vistas del modelo de dominio (`MD-1`, `MD-2`, `MD-3`).

![MD-4 Inventario](MD-4.png)

Fuente: `MD-4.puml`.
