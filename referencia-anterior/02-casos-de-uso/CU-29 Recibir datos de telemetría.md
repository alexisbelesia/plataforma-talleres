# CU-29 Recibir datos de telemetría

| | |
|---|---|
| **Actor principal** | Dispositivo (actor sistema) |
| **Actores secundarios** | Persona (recibe eventos y códigos de falla) |
| **Objetivo** | Recibir las muestras del dispositivo, armar las sesiones de conducción y detectar eventos y códigos de falla. |
| **Precondiciones** | El dispositivo está vinculado al vehículo (CU-28). |
| **Postcondiciones** | Las muestras quedan guardadas en una sesión con su resumen. Los eventos técnicos y códigos de falla quedan registrados y notificados. |
| **Módulo** | Telemetría |
| **Iteración** | 2 |
| **Nivel de detalle** | Completo |
| **Vista del modelo de dominio** | MD-5 Mantenimiento y telemetría |
| **Votos del equipo** | Core 7 · PF 9 · Futuro 2 · Descartar 1 · No lo entiendo 1 |

## Flujo principal
1. Al encender el motor, el dispositivo comienza a enviar una muestra por segundo: velocidad, RPM, consumo, carga, temperatura y ubicación (RF-TEL-02).
2. El sistema abre una sesión de conducción y agrega las muestras (RF-TEL-05).
3. El sistema compara cada señal con los valores de referencia del vehículo (RF-TEL-09).
4. Al apagar el motor, el sistema cierra la sesión y calcula su resumen (RF-TEL-06).
5. El sistema actualiza la distancia recorrida y, si el vehículo informa el odómetro, registra una lectura de kilometraje (RF-TEL-03).

## Flujos alternativos
- **1a. Sin conexión:** el dispositivo guarda las muestras y las envía al reconectarse (RF-TEL-04).
- **3a. Una señal se aparta de su referencia:** se registra un evento técnico con fecha, ubicación y valores, y se notifica (RF-TEL-10, CU-26).
- **3b. Aparece o deja de estar activo un código de falla:** se registra con su descripción y fechas (RF-TEL-12); solo lectura (RF-TEL-14).
- **3c. Todavía no hay sesiones suficientes:** se usan valores de referencia generales.

## Reglas y notas
- Las muestras se conservan 30 días; resúmenes y eventos sin límite (RF-TEL-08).
- DP-08: cálculo de referencias. La Guía usa ThingsBoard para el ESP32.

## Requisitos que cubre
- **RF-TEL-02.** Mientras el motor esté en marcha, el dispositivo enviará una muestra por segundo con la velocidad, las RPM, el consumo de combustible, la carga y la temperatura del motor, y la ubicación.
- **RF-TEL-03.** El dispositivo informará la distancia recorrida. Cuando el vehículo informe el kilometraje del odómetro, TallTrack lo registrará como lectura (RF-MAN-01).
- **RF-TEL-04.** Si el dispositivo pierde la conexión, conservará las muestras y las enviará al recuperarla, sin pérdida de datos.
- **RF-TEL-05.** TallTrack agrupará las muestras en sesiones de conducción, desde el encendido hasta el apagado del motor.
- **RF-TEL-06.** Cada sesión tendrá un resumen con el inicio y el fin, la duración, la distancia, el recorrido, la velocidad media y máxima, las RPM máximas, la temperatura máxima, el consumo y la carga media del motor.
- **RF-TEL-08.** Los datos de cada muestra se conservarán durante un plazo definido, inicialmente 30 días. Los resúmenes de sesión y los eventos se conservarán sin límite.
- **RF-TEL-09.** TallTrack calculará valores de referencia de cada señal a partir de las sesiones del propio vehículo que no presenten anomalías. Mientras no haya datos suficientes, usará valores generales.
- **RF-TEL-10.** TallTrack registrará un evento técnico cuando una señal se aparte de su referencia; por ejemplo, temperatura excesiva o RPM o carga del motor altas durante un tiempo prolongado. El evento registrará la fecha, la ubicación y los valores observados.
- **RF-TEL-12.** El dispositivo leerá los códigos de falla del vehículo. TallTrack registrará cada código con su descripción, la fecha en que apareció y la fecha en que dejó de estar activo.
- **RF-TEL-14.** La aplicación solo leerá los códigos de falla; no permitirá borrarlos.

## Diagrama
![Diagrama de casos de uso](CU-29_diagrama.png)

Fuente: `CU-29_diagrama.puml`.
