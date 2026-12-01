# CU-25 Registrar kilometraje e intervalo

| | |
|---|---|
| **Actor principal** | Persona |
| **Objetivo** | Mantener el kilometraje y el intervalo de mantenimiento del vehículo. |
| **Módulo** | Mantenimiento |
| **Iteración** | 2 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-5 Mantenimiento y telemetría |
| **Votos del equipo** | Core 3 · PF 1 |

## Descripción breve
La persona registra una lectura del odómetro cuando quiere o cuando el sistema se lo pide, y ajusta el intervalo (por defecto 10.000 km y 12 meses). Si nunca hizo un servicio preventivo en TallTrack, registra la fecha y el kilometraje del último. El kilometraje actual es la última lectura más la distancia informada por telemetría.

## Requisitos que cubre
- **RF-MAN-02.** El kilometraje actual será la última lectura registrada más la distancia recorrida que informe el dispositivo de telemetría desde esa lectura. Cada nueva lectura reemplazará el valor acumulado.
- **RF-MAN-04.** Cada vehículo tendrá un intervalo de mantenimiento por distancia y por tiempo, por defecto 10.000 km y 12 meses, que podrán modificar la Propietaria declarada o un taller.

## Diagrama
![Diagrama de casos de uso](CU-25_diagrama.png)

Fuente: `CU-25_diagrama.puml`.
