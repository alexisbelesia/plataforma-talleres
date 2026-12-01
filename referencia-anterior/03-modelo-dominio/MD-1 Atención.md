# MD-1 Atención

Lo que ocurre desde que el vehículo entra hasta que se entrega: recepción, presupuestación, autorización, orden de trabajo, tareas operativas e insumos/repuestos.

## Conceptos de esta vista
Recepcion, Evidencia, OrdenDeTrabajo, Tarea, Presupuesto, ItemPresupuesto, ItemManoDeObra, ItemRepuesto, ServicioAplicado, Envio, AutorizacionDeTrabajos, RepuestoUtilizado, Entrega, GarantiaAplicada, Disputa

## Conceptos que vienen de otras vistas (en gris)
Vehiculo, Persona, Personal, Turno, Articulo, ServicioTaller, CategoriaDeServicio, LecturaKilometraje, Intervencion

## Casos de uso que la alimentan
- CU-01 Registrar ingreso del vehículo
- CU-03 Confeccionar y enviar presupuesto
- CU-04 Responder presupuesto
- CU-05 Ejecutar orden de trabajo
- CU-06 Ampliar presupuesto
- CU-07 Finalizar orden de trabajo
- CU-08 Entregar vehículo
- CU-32 Disputar una operación

---

## Estructura del flujo: Catálogo, Presupuesto y Ejecución

Para comprender el modelo y evitar confusiones habituales entre lo **comercial/contractual** y lo **operativo de taller**, se distinguen con precisión los siguientes conceptos:

### 1. Plantilla de Catálogo vs. Servicio Aplicado
- **`ServicioTaller` (Catálogo predeterminado - MD-3):** Es la plantilla predefinida que el taller configura una sola vez (por ejemplo: *"Service 10.000 km"* o *"Cambio de aceite y filtros"*). Define tiempos estimados de mano de obra y sugiere los repuestos/insumos habituales desde los catálogos del sistema (`Articulo` y categorías de mano de obra). Su propósito es que el taller **no tenga que tipear ni configurar todo de cero** cada vez que atiende un vehículo.
- **`ServicioAplicado` (Presupuesto):** Al confeccionar un presupuesto (`CU-03`), el asesor selecciona el servicio predeterminado del catálogo. El sistema genera una "foto" o copia congelada en ese presupuesto (`ServicioAplicado`), la cual agrupa los ítems concretos (`ItemManoDeObra` e `ItemRepuesto`) calculados con los precios y costos vigentes en ese momento. Esto garantiza que si más adelante se actualizan los precios del catálogo general, el presupuesto ya emitido permanezca inalterado.

### 2. Ítems de Presupuesto vs. Tareas Operativas
- **`ItemPresupuesto` (`ItemManoDeObra`, `ItemRepuesto`):** Representa el desglose comercial y económico presentado al cliente.
  - Cada `ItemManoDeObra` especifica horas estimadas o monto fijo y su categoría tarifaria.
  - Cada `ItemRepuesto` especifica el artículo del catálogo, cantidad, costo interno y precio de venta.
  - El presupuesto consolida todos los ítems, define el precio total y las condiciones de validez, y se envía al cliente para su aprobación total o parcial (`CU-04`).
- **`Tarea` (Orden de Trabajo):** Es la **unidad operativa de trabajo** asignada en el taller a un técnico mecánico (`Personal`).
  - Una orden de trabajo se compone de una o más tareas (`OrdenDeTrabajo 1 *-- 1..* Tarea`).
  - Cada tarea surge directamente de un `ItemManoDeObra` previamente aprobado por el cliente (por ejemplo: una tarea es *"Cambio de aceite"* realizada por el técnico Juan, y otra *"Cambio de filtros"* realizada por Pedro).
  - La tarea registra su ciclo de vida real: `inicioPlanificado`, `finEstimado`, `inicioReal`, `finReal` y `duracionReal`.

### 3. Asignación de Repuestos a las Tareas (`RepuestoUtilizado`)
- **Imputación por tarea:** Los repuestos e insumos no quedan sueltos a nivel global de la orden de trabajo, sino que **se imputan a la `Tarea` que efectivamente los consume** (`Tarea 1 -- * RepuestoUtilizado`).
- **Previsto vs. Usado:** Cada `RepuestoUtilizado` mantiene la trazabilidad con el `ItemRepuesto` aprobado en el presupuesto (`previsto en >`):
  - Registra `cantidadPrevista` (la aprobada en el presupuesto) y `cantidadUsada` (la efectivamente instalada en el vehículo).
  - Si un repuesto previsto finalmente no fue necesario (por ejemplo, al inspeccionar el filtro de aire se constata que está nuevo), se consigna `cantidadUsada = 0`.
- **Repuestos equivalentes:** Durante la ejecución (`CU-05`), el técnico puede colocar un repuesto alternativo/equivalente del catálogo (`Articulo`) si hay faltante del original o reemplazo de marca, marcando el atributo `equivalente = true`, siempre bajo la regla de negocio de que el costo no supere lo pactado.
- **Control de ampliaciones (`CU-06`):** **No se pueden cargar ni consumir repuestos que no hayan sido aprobados en el presupuesto.** Si durante la ejecución de una tarea se detecta la necesidad de repuestos no previstos o tareas adicionales:
  1. La orden pasa transitoriamente a estado `En espera`.
  2. Se confecciona un **Presupuesto de Ampliación (`CU-06`)** vinculado al presupuesto base (`Presupuesto 0..1 -- * Presupuesto : ampliación de <`).
  3. Una vez autorizado por el cliente (`CU-04`), los nuevos ítems aprobados habilitan la creación de las nuevas tareas y/o repuestos en la orden con la marca `porAmpliacion = true`.

---

## Trazabilidad con los casos de uso

- **Recepción (CU-01):** Registra el ingreso físico del vehículo con motivo y estado al ingresar (daños, combustible, objetos y evidencias fotográficas/documentales). Vincula a la persona como *Persona de contacto* de la atención y asocia el turno atendido. Origina una nueva orden o se suma a una orden abierta.
- **Presupuestos y Envíos (CU-03, CU-06):** Confecciona presupuestos de diagnóstico o reparación estructurados en ítems de mano de obra y repuestos (agrupados o no por `ServicioAplicado`), con control de versiones y envíos multicanal. Una ampliación (`CU-06`) genera un presupuesto adicional vinculado al original.
- **Respuesta y Autorización (CU-04):** Si la persona (o el asesor en su nombre) aprueba total o parcialmente el presupuesto, se genera la `AutorizacionDeTrabajos` (registrando firmante/contacto, fecha, medio, alcance e importe autorizado) y la reserva de existencias en inventario. Un rechazo no genera autorización y permite archivar o renegociar.
- **Ejecución y Tareas (CU-05, CU-06):** La orden transita sus estados (`Abierta`, `Planificada`, `En ejecución`, `En espera`, `Finalizada`). Cada tarea tiene su técnico responsable, cronograma planificado y real, diagnóstico, códigos de falla y sus insumos en `RepuestoUtilizado` (indicando si proviene del taller o del cliente, si es equivalente o si surge por ampliación).
- **Cierre del trabajo (CU-07):** El técnico registra la única `LecturaKilometraje` de la orden, recomendaciones, vencimientos y el cálculo del próximo mantenimiento para servicios preventivos. Al finalizar, la orden genera la `Intervencion` en el historial técnico del vehículo.
- **Entrega (CU-08):** Registra fecha/hora, conformidad opcional, la persona que retira el vehículo y la `GarantiaAplicada` individual para cada tarea, bloqueando la orden para modificaciones posteriores.
- **Disputas (CU-32):** Permite reclamar sobre un turno, presupuesto, orden de trabajo o tarea específica no reconocida. No altera ni borra la operación: preserva las autorizaciones y evidencias, bloquea la alteración de evidencias y queda sujeta a mediación y resolución administrativa.

---

## Cómo leerlo

- Cada caja es un concepto del negocio; los atributos son datos que el negocio nombra, sin tipos de datos de base de datos ni IDs técnicos.
- `1`, `0..1`, `*`, `1..*`: multiplicidad de cuántos objetos del otro lado participan en la relación.
- El rombo negro (composición `*--`) indica que la parte no existe sin el todo; por ejemplo, un ítem sin su presupuesto o una tarea sin su orden de trabajo.
- El triángulo blanco (generalización `<|--`) indica subtipos: `ItemManoDeObra` e `ItemRepuesto` *son* subtipos especializados de `ItemPresupuesto` (el cual es una clase abstracta).
- Las cajas en gris con estereotipo `<<otra vista>>` corresponden a conceptos definidos y detallados en otras vistas del modelo de dominio (`MD-2`, `MD-3`, `MD-4`, `MD-5`).

![MD-1 Atención](MD-1.png)

Fuente: `MD-1.puml`.
