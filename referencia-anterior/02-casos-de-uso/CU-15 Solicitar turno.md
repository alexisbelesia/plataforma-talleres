# CU-15 Solicitar turno

| | |
|---|---|
| **Actor principal** | Persona con cuenta |
| **Actores secundarios** | Asesor de servicios (programa el turno en la agenda) |
| **Objetivo** | Que una persona con cuenta pida un turno desde la aplicación móvil o web. |
| **Precondiciones** | La persona tiene cuenta activa (RF-TUR-02). El taller está Activo. |
| **Postcondiciones** | Existe un turno Solicitado (no ocupa agenda definitiva) y el taller fue notificado. |
| **Módulo** | Turnos |
| **Iteración** | 2 |
| **Nivel de detalle** | Completo |
| **Vista del modelo de dominio** | MD-3 Agenda y servicios |
| **Votos del equipo** | Core 6 · PF 1 · Futuro 2 · Descartar 1 |

## Flujo principal
1. La persona elige el taller y el vehículo.
2. La persona elige uno o más servicios del catálogo y puede describir el motivo, síntomas y kilometraje informado.
3. El sistema calcula la disponibilidad y muestra un calendario orientativo con indicadores de demanda y disponibilidad (días y franjas horarias habilitadas), bloqueando las fechas que no cumplan las restricciones del taller (cupos diarios de recepción, capacidad máxima o tiempos de aprovisionamiento de repuestos), sin revelar datos internos del personal ni de los recursos (RF-TUR-12).
4. La persona indica su fecha o franja preferida entre las opciones disponibles y si espera o deja el vehículo en el taller.
5. El sistema registra el turno como Solicitado y notifica al taller (RF-NOT-01).
6. El asesor evalúa la solicitud y asigna fecha y hora en la agenda del taller (pasos 3-7 de CU-02); el turno pasa a Pendiente de confirmación o confirmado si la fecha y hora coinciden con su disponibilidad y se notifica a la persona.

## Flujos alternativos
- **1a. El vehículo no está registrado:** Se deriva a CU-10 Registrar vehículo.
- **3a. La fecha o franja deseada no tiene disponibilidad:** El sistema la muestra deshabilitada / bloqueada; la persona debe elegir otra fecha u horario disponible (la persona no recibe ni gestiona advertencias técnicas del taller, RN-12).
- **6a. El taller no responde antes de la fecha deseada:** El turno vence automáticamente y se notifica a ambas partes (CU-26).
- **6b. El asesor rechaza la solicitud:** El turno pasa a Rechazado y se notifica a la persona.

## Reglas y notas
- Una solicitud de turno no ocupa agenda rígida ni constituye un presupuesto o autorización previa (RN-10).
- La vista del cliente oculta cualquier dato interno de ocupación, mecánicos o recursos, resumiendo la disponibilidad en indicadores de nivel de demanda / cupo disponible (RF-TUR-12).

## Requisitos que cubre
- **RF-TUR-01.** Un turno podrá originarse por solicitud de una persona en TallTrack o por registro del personal del taller.
- **RF-TUR-02.** Para solicitar un turno en TallTrack, la persona deberá tener una cuenta activa. El personal del taller podrá registrar turnos para personas sin cuenta.
- **RF-TUR-03.** Un turno requerirá taller, vehículo, Persona de contacto, al menos un servicio del taller o un motivo descripto libremente, y una fecha deseada o franja preferida.
- **RF-TUR-04.** Un turno podrá incluir síntomas, kilometraje informado, observaciones de la persona y si esta esperará o dejará el vehículo.
- **RF-TUR-12.** TallTrack podrá mostrar a la persona franjas orientativas según la disponibilidad del taller, sin revelar datos internos del personal ni de los recursos. La persona no podrá aceptar advertencias.
- **RF-NOT-01.** TallTrack notificará al taller cuando una persona registre una nueva solicitud de turno.
- **RF-RSC-03.** TallTrack calculará la disponibilidad del taller considerando horarios, excepciones, capacidad y condiciones del servicio.

## Diagrama
![Diagrama de casos de uso](CU-15_diagrama.png)

Fuente: `CU-15_diagrama.puml`.
