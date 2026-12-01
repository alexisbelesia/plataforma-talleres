# MD-3 Agenda y servicios

Qué ofrece el taller y cuándo puede atender: catálogo de servicios, solicitud y asignación de turnos, horarios, capacidad operativa, personal y recursos.

## Conceptos de esta vista
CategoriaDeServicio, ServicioGlobal, ServicioTaller, Turno, HorarioDeAtencion, Excepcion, DisponibilidadPersonal, Especialidad, Recurso

## Conceptos que vienen de otras vistas (en gris)
Taller, Vehiculo, Persona, Personal, Presupuesto, TipoDeRepuesto, Disputa

## Casos de uso que la alimentan
- CU-02 Registrar turno
- CU-14 Gestionar servicios del taller
- CU-15 Solicitar turno
- CU-16 Gestionar estado del turno
- CU-17 Configurar agenda y capacidad

---

## Estructura del flujo y trazabilidad con los casos de uso

### 1. Catálogo de servicios del taller (CU-14)
- **Catálogo global vs. catálogo del taller:** `ServicioGlobal` pertenece a una `CategoriaDeServicio` del catálogo común administrado por la plataforma. Cada `ServicioTaller` se basa en un servicio global (o en "Otros" si es propio del taller, pudiendo proponerse a revisión global según RF-SER-03).
- **Parámetros propios:** El taller define su código interno, descripción, precio indicativo, modalidad de planificación (fija, estimada, diagnóstico o abierta), duración estimada de mano de obra (`duracionEstimada`), compatibilidad con vehículos y visibilidad.
- **Sugerencias y requerimientos:** El servicio asocia las especialidades técnicas (`Especialidad`) y recursos físicos (`Recurso`) indispensables para realizarlo, y sugiere tipos de repuesto (`TipoDeRepuesto`) que luego se resuelven en artículos de inventario al presupuestar en [MD-1 Atención](file:///c:/utn/utn2026/Proyecto/talltrackc(casosUsos)/Modelo%20de%20dominio/MD-1%20Atenci%C3%B3n/MD-1%20Atenci%C3%B3n.md).

### 2. Capacidad, horarios y disponibilidad (CU-17)
- **Horarios y excepciones:** `Taller` define sus días y franjas habituales (`HorarioDeAtencion`) y registra feriados, cierres excepcionales y cambios de horario en `Excepcion` (RF-HOR-01).
- **Parámetros de capacidad y tiempos:** El taller configura su `capacidadMaximaSimultanea` (vehículos en custodia en las instalaciones, RF-RSC-02), `cupoRecepcionDiaria` (límite de vehículos que ingresan por jornada para no saturar la recepción), `plazoConfirmacion` de turnos, `toleranciaLlegada` y `anticipacionCancelacion`.
- **Personal y recursos:** Registra la disponibilidad habitual y ausencias del personal (`DisponibilidadPersonal`) con sus especialidades, y los recursos físicos del taller (`Recurso`) con su estado operativo.
- **Dualidad de disponibilidad:**
  - *Vista externa (CU-15):* El sistema calcula la disponibilidad orientativa (semáforo de demanda) y bloquea fechas u horarios que hayan agotado cupos o capacidad, sin exponer datos internos.
  - *Vista interna (CU-02, CU-16):* El motor de agenda advierte al personal sobre falta de capacidad, superposiciones o ausencias, permitiendo confirmar el sobrepaso bajo registro de auditoría (RF-RSC-04, RN-12).

### 3. Solicitud de turno desde la app (CU-15)
- La persona con cuenta registrada solicita un turno eligiendo servicios del taller o describiendo motivos y síntomas, kilometraje informado y si espera en el taller o deja el vehículo (`esperaElVehiculo`).
- El turno se crea en estado `solicitado` (no compromete agenda rígida).
- La persona solo visualiza disponibilidad orientativa por niveles de demanda y franjas habilitadas, sin acceder a advertencias técnicas ni datos del personal o recursos (RF-TUR-12).

### 4. Registro y programación de turno en el taller (CU-02)
- El asesor de servicios programa solicitudes existentes o crea turnos recibidos por teléfono, WhatsApp o mostrador.
- Asigna la fecha/hora definitiva de ingreso (`fechaHoraIngreso`), calculando el inicio estimado del trabajo y la entrega estimada (RF-TUR-10).
- Asigna el asesor responsable y puede asignar el técnico responsable de inmediato o con posterioridad.
- Si la fecha fue acordada previamente por otro medio, pasa directamente a `confirmado` indicando el medio; de lo contrario, pasa a `pendiente confirmación` para que el cliente lo valide (RF-TUR-09).
- Si la asignación genera advertencias de disponibilidad o capacidad, el asesor puede confirmar la excepción (RF-TUR-14, RF-RSC-04).

### 5. Ciclo de vida y estados del turno (CU-16)
- **Máquina de estados:** `Turno` transita por sus estados: `solicitado` ➔ `pendiente confirmación` ➔ `confirmado` ➔ estados finales (`atendido`, `rechazado`, `cancelado`, `vencido`, `ausente`). Los estados finales liberan la agenda reservada (RF-TUR-22).
- **Cancelaciones y ausencias:**
  - El taller controla si la cancelación se produce dentro de la anticipación mínima configurada (RF-TUR-18, RF-TUR-23).
  - Vencida la tolerancia de llegada, el personal puede marcar el turno como `ausente` (RF-TUR-21).
- **Turnos afectados:** Ante demoras de trabajos en ejecución, ausencias imprevistas o indisponibilidad de recursos, el sistema señala los turnos afectados para que el asesor los reorganice o reprograme (RF-TUR-25).
- **Disputas (CU-32):** Si la persona manifiesta no haber solicitado el turno, se registra una `Disputa` vinculada al turno sin alterar su registro histórico (RF-TUR-15).

---

## Cómo leerlo
- Cada caja es un concepto del negocio; los atributos son datos que el negocio nombra, sin tipos ni IDs.
- `1`, `0..1`, `*`, `1..*`: multiplicidad de cuántos objetos del otro lado participan.
- Las cajas en gris con estereotipo `<<otra vista>>` corresponden a conceptos definidos y detallados en otras vistas del modelo de dominio (`MD-1`, `MD-2`, `MD-4`).

![MD-3 Agenda y servicios](MD-3.png)

Fuente: `MD-3.puml`.
