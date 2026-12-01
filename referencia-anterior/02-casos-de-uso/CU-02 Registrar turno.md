# CU-02 Registrar turno

| | |
|---|---|
| **Actor principal** | Asesor de servicios |
| **Actores secundarios** | Persona (por teléfono, WhatsApp o en el mostrador) |
| **Objetivo** | Agendar la atención de un vehículo en una fecha y hora definidas por el taller. |
| **Precondiciones** | El asesor inició sesión en un taller Activo. |
| **Postcondiciones** | Existe un turno Pendiente de confirmación o Confirmado, con su reserva de agenda. Quedan registrados el origen, el medio y quién lo cargó (RF-TUR-01). |
| **Módulo** | Turnos |
| **Iteración** | 1 |
| **Nivel de detalle** | Completo |
| **Vista del modelo de dominio** | MD-3 Agenda y servicios |
| **Votos del equipo** | Core 46 · PF 9 |

## Flujo principal
1. El asesor identifica el vehículo y la Persona de contacto.
2. El asesor elige uno o más servicios del taller o describe el motivo, y opcionalmente síntomas, kilometraje informado, si la persona espera o deja el vehículo y notas internas.
3. El sistema estima la reserva según la modalidad de planificación de los servicios (RF-TUR-11) y muestra la agenda del taller.
4. El asesor asigna fecha y hora de ingreso; el sistema calcula inicio estimado y entrega estimada.
5. El sistema verifica la disponibilidad (RF-RSC-03).
6. El asesor indica si la fecha ya fue acordada con la persona.
7. El sistema registra el turno como Pendiente de confirmación y notifica a la persona (CU-26).

## Flujos alternativos
- **1a. El vehículo o la persona no existen en el sistema:** CU-10 / CU-09 con datos mínimos, sin impedir el turno (RF-TUR-05).
- **4a. Fecha pasada o taller suspendido/cerrado:** el sistema no permite continuar (RF-TUR-13).
- **5a. Fuera de horario, sin capacidad, recurso o especialidad no disponible, personal ausente o superposición:** el sistema advierte; el asesor confirma y queda registrado quién lo confirma (RF-TUR-14, RN-12).
- **6a. La fecha se acordó por otro medio:** el turno se registra directamente como Confirmado, indicando el medio (RF-TUR-09).
- **7a. La persona no tiene cuenta:** el sistema arma un mensaje para enviarlo por un medio externo (RF-NOT-05).

## Reglas y notas
- Un turno no es un presupuesto ni una autorización (RN-10).

## Requisitos que cubre
- **RF-TUR-01.** Un turno podrá originarse por solicitud de una persona en TallTrack o por registro del personal del taller. TallTrack conservará el origen, el medio por el que se solicitó y quién lo registró.
- **RF-TUR-03.** Un turno requerirá taller, vehículo, Persona de contacto, al menos un servicio del taller o un motivo descripto libremente, y una fecha deseada o franja preferida.
- **RF-TUR-04.** Un turno podrá incluir síntomas, kilometraje informado, observaciones de la persona, si esta esperará o dejará el vehículo, y notas internas del taller que no serán visibles para la persona.
- **RF-TUR-05.** Si el vehículo no está registrado, podrá registrarse con los datos mínimos sin impedir la creación del turno.
- **RF-TUR-08.** El taller asignará la fecha y hora definitivas a partir de la preferencia de la persona. Solo el personal con permiso podrá asignar, modificar o rechazar turnos.
- **RF-TUR-09.** Al asignar fecha y hora, el turno pasará a Pendiente de confirmación. Si la fecha fue acordada con la persona por otro medio, el taller podrá registrar el turno directamente como Confirmado, indicando ese medio.
- **RF-TUR-10.** Un turno programado indicará la hora de ingreso del vehículo, el inicio estimado del trabajo y la entrega estimada. El técnico y los recursos podrán asignarse después.
- **RF-TUR-11.** TallTrack calculará una estimación inicial de la reserva según la modalidad de planificación de los servicios elegidos, y el taller podrá ajustarla al programar:
- **RF-TUR-13.** TallTrack impedirá crear turnos con fecha pasada o en talleres suspendidos o cerrados.
- **RF-TUR-14.** TallTrack advertirá, según RF-RSC-04, cuando un turno quede fuera del horario de atención, supere la capacidad, requiera recursos o especialidades técnicas no disponibles, se asigne a personal ausente o se superponga con otro turno del mismo vehículo.
- **RF-TUR-24.** El Responsable del Taller y el Asesor de Servicios podrán consultar la agenda general del taller; el Técnico de Taller, su agenda personal; y la persona, sus turnos y su estado. La agenda podrá visualizarse por día y por semana.

## Diagrama
![Diagrama de casos de uso](CU-02_diagrama.png)

Fuente: `CU-02_diagrama.puml`.
