# CU-32 Disputar una operación

| | |
|---|---|
| **Actor principal** | Persona |
| **Actores secundarios** | Administrador de TallTrack (recibe y revisa la disputa) |
| **Objetivo** | Reclamar por una operación que la persona no reconoce. |
| **Módulo** | Disputas |
| **Iteración** | 3 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-1 Atención |
| **Votos del equipo** | Core 3 · PF 9 · Futuro 3 |

## Descripción breve
1. La persona disputa un turno, presupuesto, orden de trabajo o trabajo específico que no reconoce (RF-DIS-01), como informar que no solicitó un turno agendado (RF-TUR-15).
2. La operación no se elimina del sistema (RN-09): queda marcada como disputada conservando registros, autorizaciones, modificaciones y evidencias (RF-DIS-02)
3. Su evidencia queda bloqueada para edición mientras la disputa permanezca abierta (RF-DIS-03). 
4. La revisión y resolución del conflicto quedan a cargo de la administración de la plataforma (DP-03, DP-04).

## Reglas y notas
- **RN-09.** Una disputa no elimina la operación ni su evidencia.
- **DP-03 / DP-04.** Qué evidencia se aceptará y el procedimiento de resolución por el Administrador de TallTrack forman parte de las decisiones pendientes de definición.

## Requisitos que cubre
- **RF-DIS-01.** Una persona podrá disputar un turno, presupuesto, orden de trabajo o trabajo que no reconozca.
- **RF-DIS-02.** Una disputa no eliminará la operación: TallTrack la marcará como disputada y conservará registros, autorizaciones, modificaciones y evidencias.
- **RF-DIS-03.** Mientras una disputa esté abierta, no podrá alterarse la evidencia relacionada.
- **RF-TUR-15.** Si la persona informa que no solicitó un turno, se registrará una disputa sin cambiar el estado del turno.

## Diagrama
![Diagrama de casos de uso](CU-32_diagrama.png)

Fuente: `CU-32_diagrama.puml`.
