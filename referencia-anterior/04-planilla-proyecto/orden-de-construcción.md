# Orden de construcción

<!-- Hoja de 'Planilla del proyecto — TallTrack.xlsx' -->

Casos de uso: orden de construcción

Los 36 casos de uso en el orden en que se construyen. «¿Entra?» sale sola de la votación; los que no entran no cuentan en el plan. Cuando uno queda terminado, se marca: así se mide el ritmo real.

| ID | Caso de uso | Bloque | ¿Entra en el PF? | Fase | Por qué en este orden | Decisiones abiertas (de «Decisiones») | Estado | Terminado el |
|---|---|---|---|---|---|---|---|---|
| CU-11 | Crear cuenta | 1. Esqueleto | Entra | Elaboración | Base de todo y prueba del ingreso con Firebase y del despliegue (riesgo técnico). | DP-16, DP-22 | Pendiente |  |
| CU-12 | Registrar taller | 1. Esqueleto | Entra | Elaboración | Base de todo y prueba del ingreso con Firebase y del despliegue (riesgo técnico). | DP-17 | Pendiente |  |
| CU-09 | Registrar persona | 1. Esqueleto | Entra | Elaboración | Base de todo y prueba del ingreso con Firebase y del despliegue (riesgo técnico). | DP-16 | Pendiente |  |
| CU-10 | Registrar vehículo | 1. Esqueleto | Entra | Elaboración | Base de todo y prueba del ingreso con Firebase y del despliegue (riesgo técnico). | DP-02 | Pendiente |  |
| CU-01 | Registrar ingreso del vehículo | 2. Recorrido del auto | Entra | Elaboración | Es el corazón del sistema y el modelo más complejo: si funciona, la arquitectura sirve. | DP-06 | Pendiente |  |
| CU-03 | Confeccionar y enviar presupuesto | 2. Recorrido del auto | Entra | Elaboración | Es el corazón del sistema y el modelo más complejo: si funciona, la arquitectura sirve. | DP-05, DP-07 | Pendiente |  |
| CU-04 | Responder presupuesto | 2. Recorrido del auto | Entra | Elaboración | Es el corazón del sistema y el modelo más complejo: si funciona, la arquitectura sirve. | DP-05, DP-15 | Pendiente |  |
| CU-05 | Ejecutar orden de trabajo | 2. Recorrido del auto | Entra | Elaboración | Es el corazón del sistema y el modelo más complejo: si funciona, la arquitectura sirve. | DP-06 | Pendiente |  |
| CU-07 | Finalizar orden de trabajo | 2. Recorrido del auto | Entra | Elaboración | Es el corazón del sistema y el modelo más complejo: si funciona, la arquitectura sirve. |  | Pendiente |  |
| CU-08 | Entregar vehículo | 2. Recorrido del auto | Entra | Elaboración | Es el corazón del sistema y el modelo más complejo: si funciona, la arquitectura sirve. | DP-06 | Pendiente |  |
| CU-20 | Consultar historial técnico | 2. Recorrido del auto | Entra | Elaboración | Es el corazón del sistema y el modelo más complejo: si funciona, la arquitectura sirve. |  | Pendiente |  |
| CU-28 | Vincular dispositivo de telemetría | 3. Telemetría | Entra | Elaboración | Riesgo técnico alto (ESP32) y componente diferencial. | DP-21 | Pendiente |  |
| CU-29 | Recibir datos de telemetría | 3. Telemetría | Entra | Elaboración | Riesgo técnico alto (ESP32) y componente diferencial. | DP-08, DP-10, DP-21 | Pendiente |  |
| CU-30 | Consultar telemetría | 3. Telemetría | Entra | Elaboración | Riesgo técnico alto (ESP32) y componente diferencial. | DP-08, DP-21 | Pendiente |  |
| CU-02 | Registrar turno | 4. Completar grupo 1 | Entra | Construcción | Termina el núcleo sobre lo ya probado. |  | Pendiente |  |
| CU-06 | Ampliar presupuesto | 4. Completar grupo 1 | Entra | Construcción | Termina el núcleo sobre lo ya probado. |  | Pendiente |  |
| CU-13 | Gestionar personal y roles | 4. Completar grupo 1 | Entra | Construcción | Termina el núcleo sobre lo ya probado. | DP-14 | Pendiente |  |
| CU-14 | Gestionar servicios del taller | 4. Completar grupo 1 | Entra | Construcción | Termina el núcleo sobre lo ya probado. |  | Pendiente |  |
| CU-15 | Solicitar turno | 5. Turnos y agenda | Entra | Construcción | Turnos pedidos por la persona y capacidad del taller. |  | Pendiente |  |
| CU-16 | Gestionar estado del turno | 5. Turnos y agenda | Entra | Construcción | Turnos pedidos por la persona y capacidad del taller. |  | Pendiente |  |
| CU-17 | Configurar agenda y capacidad | 5. Turnos y agenda | Entra | Construcción | Turnos pedidos por la persona y capacidad del taller. |  | Pendiente |  |
| CU-21 | Gestionar permisos de consulta | 6. Historial compartido | Entra | Construcción | Propiedad, permisos y directorio entre talleres. | DP-10 | Pendiente |  |
| CU-22 | Declarar propiedad y personas autorizadas | 6. Historial compartido | Entra | Construcción | Propiedad, permisos y directorio entre talleres. | DP-12 | Pendiente |  |
| CU-23 | Buscar persona en el directorio compartido | 6. Historial compartido | Entra | Construcción | Propiedad, permisos y directorio entre talleres. | DP-10, DP-17 | Pendiente |  |
| CU-24 | Gestionar vencimientos | 7. Vencimientos y avisos | Entra | Construcción | Avisos programados al propietario. | DP-11 | Pendiente |  |
| CU-25 | Registrar kilometraje e intervalo | 7. Vencimientos y avisos | Entra | Construcción | Avisos programados al propietario. |  | Pendiente |  |
| CU-26 | Emitir avisos programados | 7. Vencimientos y avisos | Entra | Construcción | Avisos programados al propietario. |  | Pendiente |  |
| CU-27 | Configurar preferencias de notificación | 7. Vencimientos y avisos | Entra | Construcción | Avisos programados al propietario. |  | Pendiente |  |
| CU-18 | Gestionar artículos y existencias | 8. Inventario | Entra | Construcción | Integrado a presupuestos y órdenes; menos riesgoso. | DP-07 | Pendiente |  |
| CU-31 | Transferir propiedad | 9. Propiedad e identidades | Entra | Construcción | Casos especiales que dependen de decisiones abiertas (DP-02, DP-03, DP-04). | DP-02 | Pendiente |  |
| CU-33 | Resolver identidades duplicadas | 9. Propiedad e identidades | Entra | Construcción | Casos especiales que dependen de decisiones abiertas (DP-02, DP-03, DP-04). | DP-03, DP-04, DP-16 | Pendiente |  |
| CU-34 | Resolver conflicto de patente | 9. Propiedad e identidades | Entra | Construcción | Casos especiales que dependen de decisiones abiertas (DP-02, DP-03, DP-04). | DP-02, DP-04 | Pendiente |  |
| CU-19 | Consultar estadísticas de repuestos | 10. Administración y otros | Entra | Construcción | Menor riesgo o dependen de decisiones abiertas (DP-04, DP-07, DP-09). | DP-07 | Pendiente |  |
| CU-32 | Disputar una operación | 10. Administración y otros | Entra | Construcción | Menor riesgo o dependen de decisiones abiertas (DP-04, DP-07, DP-09). |  | Pendiente |  |
| CU-35 | Registrar datos de facturación | 10. Administración y otros | Entra | Construcción | Menor riesgo o dependen de decisiones abiertas (DP-04, DP-07, DP-09). | DP-09 | Pendiente |  |
| CU-36 | Atender excepciones de talleres y catálogos globales | 10. Administración y otros | Entra | Construcción | Menor riesgo o dependen de decisiones abiertas (DP-04, DP-07, DP-09). | DP-04, DP-17 | Pendiente |  |
