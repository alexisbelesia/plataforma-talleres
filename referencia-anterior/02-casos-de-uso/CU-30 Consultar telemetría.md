# CU-30 Consultar telemetría

| | |
|---|---|
| **Actor principal** | Persona / Taller autorizado |
| **Objetivo** | Ver los datos de conducción del vehículo. |
| **Módulo** | Telemetría |
| **Iteración** | 2 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-5 Mantenimiento y telemetría |
| **Votos del equipo** | Core 2 · PF 2 |

## Descripción breve
La persona ve sus sesiones con gráficos por señal, el recorrido en un mapa, los eventos y los códigos de falla. Un taller puede verlos si tiene un permiso de consulta que lo incluya.

## Reglas y notas
- Los datos de conducción no se transfieren (RN-21).

## Requisitos que cubre
- **RF-TEL-07.** La persona y los talleres autorizados podrán consultar los datos de cada sesión en gráficos por señal y el recorrido en un mapa.
- **RF-TEL-16.** La Propietaria declarada y las Personas autorizadas podrán consultar las sesiones, los eventos y los códigos de falla del vehículo. Un taller podrá consultarlos, incluidos los datos de cada muestra, si tiene un permiso de consulta que lo incluya.

## Diagrama
![Diagrama de casos de uso](CU-30_diagrama.png)

Fuente: `CU-30_diagrama.puml`.
