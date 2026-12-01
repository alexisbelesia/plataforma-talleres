# CU-16 Gestionar estado del turno

| | |
|---|---|
| **Actor principal** | Persona / Asesor |
| **Objetivo** | Llevar el turno por sus estados hasta que se atiende o termina. |
| **Módulo** | Turnos |
| **Iteración** | 2 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-3 Agenda y servicios |
| **Votos del equipo** | Core 39 · PF 9 · Futuro 1 |

## Descripción breve
La persona confirma, pide otra fecha o cancela; El taller reprograma, cancela con motivo o marca Ausente vencida la tolerancia. Cada cambio guarda fecha, quién y motivo; los estados finales no se reabren y liberan la agenda. El sistema señala los turnos afectados por demoras o cierres para que el taller los reorganice, y contabiliza ausencias y cancelaciones tardías sin sanciones.

## Reglas y notas
- Estados: Solicitado, Pendiente de confirmación, Confirmado; finales: Rechazado, Cancelado, Vencido, Ausente, Atendido (RF-TUR-06).
- Si la persona informa que no lo solicitó, se abre una disputa (CU-32).

## Requisitos que cubre
- **RF-TUR-06.** Un turno podrá estar en uno de estos estados:
- **RF-TUR-07.** Los turnos no se eliminarán. Cada cambio de estado conservará la fecha, quién lo realizó y, cuando corresponda, el motivo. Un turno en estado final no podrá reabrirse; si hace falta, se registrará un turno nuevo.
- **RF-TUR-15.** La persona con cuenta activa podrá confirmar un turno Pendiente de confirmación, pedir otra fecha, cancelarlo o informar que no lo solicitó. Si pide otra fecha, el turno volverá a Solicitado; si informa que no lo solicitó, se registrará una disputa sin cambiar el estado del turno.
- **RF-TUR-18.** La persona podrá cancelar un turno que no esté en estado final antes de la hora programada. Si cancela después de la anticipación mínima definida por el taller, la cancelación quedará registrada como tardía.
- **RF-TUR-19.** El taller podrá cancelar un turno indicando el motivo y ofreciendo reprogramarlo cuando corresponda.
- **RF-TUR-20.** Reprogramar un turno conservará el historial de fechas. Si el taller reprograma un turno Confirmado, este volverá a Pendiente de confirmación, salvo que la nueva fecha se haya acordado con la persona y se registre el medio.
- **RF-TUR-21.** Vencida la tolerancia de llegada definida por el taller, el personal podrá marcar el turno como Ausente. Un vehículo que llegue tarde podrá recibirse igualmente.
- **RF-TUR-22.** La cancelación, el rechazo, el vencimiento o la ausencia liberarán la agenda reservada por el turno.
- **RF-TUR-23.** TallTrack podrá contabilizar las ausencias y cancelaciones tardías de cada persona. Esa información solo será visible para el personal autorizado del taller donde ocurrieron y no generará sanciones automáticas.
- **RF-TUR-25.** Cuando un trabajo supere su duración estimada, o cuando una cancelación, demora, cierre excepcional, ausencia de personal o indisponibilidad de un recurso afecte la agenda, TallTrack señalará los turnos afectados para que el taller los reorganice, reprograme o cancele. TallTrack no modificará por sí mismo las horas de ingreso acordadas.

## Diagrama
![Diagrama de casos de uso](CU-16_diagrama.png)

Fuente: `CU-16_diagrama.puml`.
