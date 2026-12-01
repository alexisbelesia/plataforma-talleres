# CU-07 Finalizar orden de trabajo

| | |
|---|---|
| **Actor principal** | Técnico de taller |
| **Actores secundarios** | Asesor de servicios (recibe el aviso); Persona (recibe el aviso de retiro) |
| **Objetivo** | Cerrar el trabajo técnico, dejar el kilometraje y el próximo mantenimiento, y documentar la intervención en el historial. |
| **Precondiciones** | Todas las tareas de la orden tienen fin registrado, o el presupuesto de reparación fue rechazado. |
| **Postcondiciones** | La orden queda Finalizada con una lectura de kilometraje. Se generó la intervención en el historial técnico del vehículo. Si era preventiva, quedó calculado el próximo mantenimiento. |
| **Módulo** | Órdenes de trabajo |
| **Iteración** | 1 |
| **Nivel de detalle** | Completo |
| **Vista del modelo de dominio** | MD-1 Atención |
| **Votos del equipo** | Core 27 · PF 2 |

## Flujo principal
1. El técnico registra el kilometraje del odómetro (única lectura de la orden, RF-MAN-01).
2. El técnico registra recomendaciones y vencimientos que resultan del trabajo (RF-ORD-17, RF-VTO-06).
3. Si la orden es preventiva, el sistema calcula el próximo mantenimiento: intervalo del vehículo + fecha de inicio y kilometraje de la orden (RF-MAN-05).
4. El técnico confirma o ajusta la fecha y el kilometraje calculados y agrega una recomendación opcional (RF-MAN-06).
5. Al registrarse el fin de la última tarea, el sistema avisa al asesor que el vehículo está listo (RF-ORD-14), la orden pasa a estado finalizada.
6. El sistema genera la intervención en el historial técnico, incluidos los códigos de falla diagnosticados (RF-ORD-20, RF-TEL-15), y notifica a la persona que puede retirar el vehículo.
7. El asesor pasa la orden a entregada cuando se entrega el vehiculo al cliente.

## Flujos alternativos
- **1a. La lectura es menor que la última registrada:** queda señalada como observada (RF-MAN-03).
- **3a. La orden es correctiva:** no se modifica el próximo mantenimiento (RN-22).
- **4a. Falta la lectura de kilometraje:** el sistema no permite finalizar.
- **Cualquier paso a. Se rechazó el presupuesto de reparación:** la orden se finaliza solo con el diagnóstico, que se cobra (RF-ORD-07).

## Requisitos que cubre
- **RF-MAN-01.** TallTrack registrará lecturas de kilometraje del vehículo con la fecha, el origen (taller, persona o dispositivo de telemetría) y quién la registró. Cada orden de trabajo generará una única lectura del taller, que registrará el técnico antes de finalizar la orden. La orden no podrá finalizarse sin esa lectura.
- **RF-MAN-03.** Una lectura menor que la última registrada quedará señalada como observada.
- **RF-MAN-05.** Al finalizar una orden preventiva, TallTrack calculará el próximo mantenimiento sumando el intervalo del vehículo a la fecha de inicio y al kilometraje registrado en esa orden. Las órdenes correctivas no modificarán el próximo mantenimiento.
- **RF-MAN-06.** El técnico podrá ajustar la fecha y el kilometraje calculados y agregar, de forma opcional, una recomendación sobre el mantenimiento a realizar. Si el vehículo no tiene órdenes preventivas, la Propietaria declarada podrá registrar la fecha y el kilometraje de su último mantenimiento para calcular el próximo.
- **RF-ORD-07.** Si la persona rechaza el presupuesto de reparación después del diagnóstico, la orden se finalizará solo con el diagnóstico, que se cobrará según su presupuesto, y el vehículo se entregará.
- **RF-ORD-14.** Al registrarse el fin de la última tarea, TallTrack avisará al personal que atiende la recepción que el vehículo está listo para entregar.
- **RF-ORD-17.** Al finalizar la orden, el taller registrará las recomendaciones y los vencimientos que resulten del trabajo (RF-VTO-06). TallTrack notificará a la persona que el vehículo está listo para retirar.
- **RF-ORD-20.** Al finalizarse la orden, TallTrack generará la intervención correspondiente en el historial técnico del vehículo (RF-HIS-01).
- **RF-HIS-01.** El historial técnico pertenecerá al vehículo y se construirá a partir de las intervenciones documentadas en órdenes de trabajo finalizadas.
- **RF-HIS-02.** Cada intervención podrá registrar las fechas de ingreso, inicio y entrega, el taller, el kilometraje, el motivo, el diagnóstico, las tareas, los repuestos, las evidencias, los códigos de falla, las recomendaciones y los próximos mantenimientos.
- **RF-TEL-15.** Un código de falla pasará al historial técnico cuando un taller lo diagnostique en una orden de trabajo (RF-ORD-15).

## Diagrama
![Diagrama de casos de uso](CU-07_diagrama.png)

Fuente: `CU-07_diagrama.puml`.
