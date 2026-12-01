# MD-5 Mantenimiento y telemetría

Lo que sigue al vehículo fuera del taller: kilometraje, mantenimiento, vencimientos, notificaciones y datos del dispositivo.

## Conceptos de esta vista
LecturaKilometraje, IntervaloMantenimiento, ProximoMantenimiento, Vencimiento, Notificacion, PreferenciaDeNotificacion, Dispositivo, SesionDeConduccion, Muestra, ValorDeReferencia, EventoTecnico, CodigoDeFalla

## Conceptos que vienen de otras vistas (en gris)
Vehiculo, Persona, OrdenDeTrabajo, Taller

## Casos de uso que la alimentan
- CU-24 Gestionar vencimientos
- CU-25 Registrar kilometraje e intervalo
- CU-26 Emitir avisos programados
- CU-27 Configurar preferencias de notificación
- CU-28 Vincular dispositivo de telemetría
- CU-29 Recibir datos de telemetría
- CU-30 Consultar telemetría

## Cómo leerlo
- Cada caja es un concepto del negocio; los atributos son datos que el negocio nombra, sin tipos ni IDs.
- `1`, `0..1`, `*`, `1..*`: cuántos objetos del otro lado participan.
- El rombo negro (composición) indica que la parte no existe sin el todo; por ejemplo, un ítem sin su presupuesto.
- El triángulo blanco (generalización) indica subtipos: un ItemManoDeObra y un ItemRepuesto *son* ítems de presupuesto; el nombre en cursiva es una clase abstracta (no hay ítems "genéricos").
- No hay tecnología: el DER y las clases de Django se derivan de acá en diseño.

![MD-5 Mantenimiento y telemetría](MD-5.png)

Fuente: `MD-5.puml`.
