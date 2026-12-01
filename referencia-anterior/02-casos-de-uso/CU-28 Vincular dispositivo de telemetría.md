# CU-28 Vincular dispositivo de telemetría

| | |
|---|---|
| **Actor principal** | Propietaria declarada |
| **Objetivo** | Asociar un dispositivo de telemetría al vehículo. |
| **Módulo** | Telemetría |
| **Iteración** | 2 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-5 Mantenimiento y telemetría |
| **Votos del equipo** | Core 1 · PF 1 |

## Descripción breve
La Propietaria declarada vincula el dispositivo ingresando su identificador; el dispositivo queda asociado a un solo vehículo. Puede desvincularlo cuando quiera.

## Reglas y notas
- Ver proyecto SII (ESP32 + OBD-II).

## Requisitos que cubre
- **RF-TEL-01.** La Propietaria declarada podrá vincular y desvincular un dispositivo de telemetría con su vehículo. Un dispositivo estará vinculado a un solo vehículo a la vez.

## Diagrama
![Diagrama de casos de uso](CU-28_diagrama.png)

Fuente: `CU-28_diagrama.puml`.
