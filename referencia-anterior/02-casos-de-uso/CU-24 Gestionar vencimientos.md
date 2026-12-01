# CU-24 Gestionar vencimientos

| | |
|---|---|
| **Actor principal** | Persona / Taller |
| **Objetivo** | Registrar los vencimientos del vehículo y la licencia. |
| **Módulo** | Vencimientos |
| **Iteración** | 2 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-5 Mantenimiento y telemetría |
| **Votos del equipo** | Core 14 · PF 6 · Futuro 1 |

## Descripción breve
La persona carga oblea y prueba hidráulica de GNC, VTV, seguro (aseguradora, póliza, vencimiento), patente y su licencia. Un taller puede registrar el vencimiento que surge de su trabajo. El sistema muestra si está vigente, próximo o vencido; un taller con permiso ve solo las fechas.

## Reglas y notas
- La licencia es privada de su titular (RN-20). DP-11.

## Requisitos que cubre
- **RF-VTO-01.** TallTrack permitirá registrar vencimientos del vehículo: oblea de GNC, prueba hidráulica de los cilindros de GNC, VTV, seguro y patente.
- **RF-VTO-02.** Para el seguro se registrarán la aseguradora, el número de póliza y el vencimiento.
- **RF-VTO-03.** Cada persona podrá registrar el vencimiento de su licencia de conducir.
- **RF-VTO-04.** Cada vencimiento registrará el tipo, la fecha, el origen (cargado por la persona, registrado por un taller o consultado en una fuente externa), un comprobante opcional y quién lo registró. TallTrack indicará si está vigente, próximo a vencer o vencido.
- **RF-VTO-05.** La Propietaria declarada y las Personas autorizadas podrán registrar y actualizar los vencimientos del vehículo. Solo su titular podrá registrar y consultar la licencia de conducir.
- **RF-VTO-06.** Un taller podrá registrar el vencimiento que resulte de un trabajo que realizó, por ejemplo la renovación de la oblea o la prueba hidráulica. El vencimiento quedará marcado como registrado por ese taller.
- **RF-VTO-08.** Un taller con permiso de consulta podrá ver las fechas de vencimiento del vehículo, sin los comprobantes ni los datos de la póliza, y podrá sugerir a la persona un turno relacionado.

## Diagrama
![Diagrama de casos de uso](CU-24_diagrama.png)

Fuente: `CU-24_diagrama.puml`.
