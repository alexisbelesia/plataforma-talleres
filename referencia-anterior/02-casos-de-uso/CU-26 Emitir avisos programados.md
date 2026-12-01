# CU-26 Emitir avisos programados

| | |
|---|---|
| **Actor principal** | Tiempo (proceso automático) |
| **Objetivo** | Ejecutar los procesos que dependen del paso del tiempo y enviar los avisos. |
| **Módulo** | Notificaciones |
| **Iteración** | 2 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-5 Mantenimiento y telemetría |
| **Votos del equipo** | Core 33 · PF 12 · Futuro 1 |

## Descripción breve
Un proceso periódico vence turnos y presupuestos sin respuesta, envía recordatorios de turnos y presupuestos, avisa vencimientos y próximo mantenimiento (con proyección por uso promedio) y pide actualizar el kilometraje. También distribuye las notificaciones de eventos (turnos, órdenes, telemetría) por los canales que eligió cada persona.

## Reglas y notas
- Actor: Tiempo. Las notificaciones no exponen datos a quien no está autorizado (RF-NOT-06).
- La Guía usa polling y FCM para notificar.

## Requisitos que cubre
- **RF-TUR-16.** El taller podrá definir un plazo de confirmación. Vencido ese plazo sin respuesta, el turno pasará a Vencido y liberará la agenda.
- **RF-TUR-17.** Una solicitud que el taller no responda antes de la fecha deseada pasará a Vencido.
- **RF-PRE-11.** Un presupuesto enviado sin respuesta pasará a Vencido al terminar su plazo de validez. Antes de que venza, TallTrack enviará un recordatorio a la persona.
- **RF-NOT-01.** TallTrack notificará al taller las solicitudes de turno y las confirmaciones, cancelaciones y pedidos de cambio que realicen las personas. Las notificaciones dirigidas al taller estarán disponibles para su personal autorizado.
- **RF-NOT-02.** TallTrack notificará a la persona con cuenta activa la creación, programación, rechazo, reprogramación, cancelación y vencimiento de sus turnos, con el motivo cuando corresponda, y los cambios en la fecha estimada de entrega.
- **RF-NOT-03.** TallTrack enviará un recordatorio antes de cada turno Confirmado o Pendiente de confirmación, con la anticipación que defina el taller.
- **RF-NOT-05.** Para personas sin cuenta, el taller podrá generar un mensaje prearmado para enviarlo por un medio externo.
- **RF-VTO-07.** TallTrack notificará a la persona los vencimientos próximos con la anticipación y por los canales que ella elija.
- **RF-MAN-07.** TallTrack notificará a la persona el próximo mantenimiento cuando se acerque la fecha o el kilometraje, lo que ocurra primero, con la anticipación que ella elija. La notificación incluirá la recomendación del técnico, si la hay, y podrá sugerir un turno con el taller que realizó el último servicio.
- **RF-MAN-08.** En vehículos sin dispositivo de telemetría, TallTrack estimará el uso promedio a partir de las lecturas de kilometraje y proyectará la fecha en que se alcanzará el kilometraje del próximo mantenimiento. La proyección se mostrará como estimación y se recalculará con cada lectura.
- **RF-MAN-09.** Si pasa un plazo sin lecturas, TallTrack pedirá a la persona que actualice el kilometraje.
- **RF-TEL-11.** TallTrack notificará a la persona los eventos técnicos y podrá sugerirle un turno.
- **RF-TEL-13.** TallTrack notificará a la persona cada código de falla nuevo, con una descripción comprensible, y podrá sugerirle un turno.

## Diagrama
![Diagrama de casos de uso](CU-26_diagrama.png)

Fuente: `CU-26_diagrama.puml`.
