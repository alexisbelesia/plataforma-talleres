# CU-17 Configurar agenda y capacidad

| | |
|---|---|
| **Actor principal** | Responsable del taller |
| **Objetivo** | Configurar cuándo, con qué recursos y bajo qué límites de capacidad atiende el taller. |
| **Módulo** | Agenda |
| **Iteración** | 2 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-3 Agenda y servicios |
| **Votos del equipo** | Core 16 · PF 16 · Futuro 1 · Descartar 1 · No lo entiendo 1 |

## Descripción breve
El Responsable define los días y horarios habituales de atención, feriados y cierres excepcionales (RF-HOR-01), la disponibilidad y especialidades del personal (RF-HOR-02), los recursos físicos y sus indisponibilidades (RF-RSC-01), y la capacidad máxima simultánea de vehículos en las instalaciones junto con los cupos diarios de recepción (RF-RSC-02).

A partir de esta configuración, el sistema alimenta dos mecanismos complementarios:
1. **Para la solicitud externa de clientes (CU-15):** Calcula la disponibilidad orientativa (semáforo de demanda) y bloquea fechas u horarios que hayan agotado cupos o capacidad, sin exponer datos internos.
2. **Para la gestión interna del taller (CU-02, CU-16):** Evalúa la agenda operativa y emite advertencias técnicas sin bloquear la operación (RF-RSC-04), permitiendo al personal autorizado confirmar sobrecargas o excepciones bajo registro de auditoría (RN-12).

## Reglas y notas
- Las advertencias operativas son exclusivas del personal del taller; no se exponen al cliente final (RF-TUR-12, RN-12).
- La confirmación de cualquier advertencia que supere la capacidad o disponibilidad declarada queda registrada con fecha y usuario responsable (RF-RSC-04).

## Requisitos que cubre
- **RF-HOR-01.** El taller podrá configurar sus días y horarios habituales de atención, feriados, cierres excepcionales y cambios temporales de horario.
- **RF-HOR-02.** El taller podrá registrar, para cada integrante del personal, su disponibilidad laboral habitual, sus ausencias y sus especialidades técnicas.
- **RF-RSC-01.** El taller podrá registrar sus recursos y sus períodos de mantenimiento o indisponibilidad.
- **RF-RSC-02.** El taller podrá definir su capacidad máxima simultánea de vehículos y límites de recepción.
- **RF-RSC-03.** TallTrack calculará la disponibilidad del taller considerando horarios y excepciones, personal y ausencias, especialidades técnicas, recursos, capacidad, turnos programados y vehículos que permanecen en el taller.
- **RF-RSC-04.** Cuando una operación supere la capacidad o la disponibilidad declarada, TallTrack mostrará una advertencia sin bloquearla. Para continuar se requerirá la confirmación de personal autorizado, y TallTrack conservará quién la confirmó.

## Diagrama
![Diagrama de casos de uso](CU-17_diagrama.png)

Fuente: `CU-17_diagrama.puml`.
