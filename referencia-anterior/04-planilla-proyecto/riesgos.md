# Riesgos

<!-- Hoja de 'Planilla del proyecto — TallTrack.xlsx' -->

Riesgos

Se atacan primero los de mayor impacto. La iteración indica dónde se reduce cada riesgo.

| ID | Riesgo | Probabilidad | Impacto | Cuándo se ataca | Mitigación | Estado |
|---|---|---|---|---|---|---|
| R-01 | La integración de Firebase Authentication con el backend (tokens, sesión, unificación de identidades) es más compleja de lo previsto. | Media | Alta | Elaboración (esqueleto) | Decidir DP-22 en I1 y probarla de punta a punta en el esqueleto. | Abierto |
| R-02 | El despliegue en AWS (Docker, HTTPS, costos) se demora o falla. | Media | Alta | Elaboración (esqueleto) | Desplegar desde la primera iteración; no dejarlo para el final. | Abierto |
| R-03 | El modelo de la atención (turno, recepción, presupuesto, orden, historial) y sus estados se rompe al crecer. | Alta | Alta | Elaboración (recorrido del auto) | Construir el recorrido completo temprano, en su flujo principal, y sumar los alternativos después. | Abierto |
| R-04 | La aprobación de presupuestos por enlace sin cuenta expone datos o permite aprobaciones no autorizadas. | Media | Alta | Elaboración (recorrido del auto) | Enlace con token de un solo uso, vencimiento y confirmación con código. | Abierto |
| R-05 | La telemetría (ESP32, conectividad, volumen de datos) no se integra bien con el backend. | Media | Alta | Elaboración (telemetría) | Integrarla en Elaboración aprovechando el avance del ESP32; acordar el contrato del endpoint temprano. | Abierto |
| R-06 | Reservas simultáneas de agenda omiten advertencias de capacidad. | Media | Media | Construcción (turnos) | Control de concurrencia en la base y pruebas con reservas simultáneas. | Abierto |
| R-07 | El alcance es demasiado grande para el tiempo disponible. | Alta | Alta | Inicio y cada cierre | Decidir DP-01; priorizar lo Core; revisar el ritmo al cerrar cada iteración. | Abierto |
| R-08 | Curva de aprendizaje de Angular. | Media | Media | Elaboración (esqueleto) | Usar el esqueleto para aprender; repartir el frontend entre al menos dos personas. | Abierto |
| R-09 | No conseguir un taller para el piloto o que no tenga tiempo de usarlo. | Media | Alta | Transición | Acordar el taller piloto durante Construcción y mostrarle avances antes de T1. | Abierto |
| R-10 | Los avisos programados no se ejecutan a tiempo sin un proceso en segundo plano. | Baja | Media | Construcción (avisos) | Definirlo antes de empezar el bloque de avisos. | Abierto |
| R-11 | Los aspectos legales del historial compartido y del directorio (DP-10) no están resueltos. | Media | Media | Construcción (historial) | Decidir DP-10 antes del bloque de historial compartido; si no se resuelve, el historial compartido se limita a permisos explícitos. | Abierto |
| R-12 | Arrancamos sin código: el ritmo real del equipo es desconocido. | Alta | Alta | Elaboración | Medir el ritmo real desde la primera iteración y ajustar la fecha de fin si no alcanza. | Abierto |
