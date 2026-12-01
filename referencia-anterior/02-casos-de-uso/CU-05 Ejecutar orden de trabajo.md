# CU-05 Ejecutar orden de trabajo

|  |  |
| :---- | :---- |
| **Actor principal** | Técnico de taller |
| **Actores secundarios** | Asesor de servicios (planifica) |
| **Objetivo** | Planificar las tareas de la orden y registrar el trabajo realizado y los repuestos usados. |
| **Precondiciones** | La orden tiene un presupuesto aprobado (de diagnóstico o de reparación). |
| **Postcondiciones** | Las tareas tienen técnico, fechas y fin registrado. Los repuestos usados están confirmados, con su origen y salida de existencias cuando corresponde. |
| **Módulo** | Órdenes de trabajo |
| **Iteración** | 1 |
| **Nivel de detalle** | Completo |
| **Vista del modelo de dominio** | MD-1 Atención |
| **Votos del equipo** | Core 39 · PF 10 · No lo entiendo 1 |

&nbsp;

## Flujo principal

1. El asesor planifica la orden: el sistema propone las tareas a partir de los ítems aprobados (RF-ORD-09).  
2. El asesor asigna técnico responsable, recursos, inicio planificado y fin estimado de cada tarea; la orden pasa a Planificada.  
3. El técnico consulta su agenda y abre la tarea; el sistema propone un horario de inicio y el técnico puede modificarlo (RF-ORD-11). El tecnico comienza a trabajar y pasa la orden a En ejecución.  
4. El técnico registra el diagnóstico, códigos de falla, evidencias y pruebas que correspondan (RF-ORD-15).  
5. El técnico confirma los repuestos e insumos usados, a partir de los previstos (RF-INV-14, RF-INV-15), indicando si son del taller o del cliente.  
6. El sistema genera la salida de existencias de los artículos controlados y guarda la diferencia entre previstos y usados (RF-INV-17, RF-INV-21).  
7. El técnico registra el fin de la tarea; el sistema calcula la duración real (RF-ORD-12).  
8. Se repiten 3 a 7 hasta terminar todas las tareas.

## Flujos alternativos

- **5a. Cambia cantidad o reemplaza por un equivalente sin aumentar el importe:** se registra sin ampliación.  
- **<!-- gdoc_comment_begin: c1 -->5b. Faltan trabajos o repuestos:** se ejecuta CU-06 Ampliar presupuesto y la orden pasa a En espera (RF-ORD-06).<!-- gdoc_comment_end: c1 -->  
- **Cualquier paso a. Falta un repuesto u otro impedimento:** la orden pasa a En espera indicando el motivo (RF-ORD-05).  
- **Cualquier paso b. Se cancela la orden:** pasa a Cancelada con motivo.

## Reglas y notas

- La orden muestra duración estimada vs real y fecha estimada de entrega; sus cambios se notifican (RF-ORD-13).  
- DP-06: cómo automatizar el inicio de las tareas.

## Requisitos que cubre

- **RF-ORD-03.** Podrán abrir, planificar y entregar órdenes de trabajo el Responsable del Taller, el Asesor de Servicios y quienes tengan ese permiso. El Técnico de Taller registrará su trabajo en las tareas que tenga asignadas.  
- **RF-ORD-04.** Una orden de trabajo podrá estar Abierta, En diagnóstico, Esperando aprobación, Planificada, En ejecución, En espera, Finalizada, Entregada o Cancelada.  
- **RF-ORD-05.** Pasar a En espera o a Cancelada requerirá indicar el motivo; por ejemplo, falta de repuestos o una ampliación pendiente de aprobación.  
- **RF-ORD-09.** La orden se compondrá de tareas que surgirán de los ítems aprobados del presupuesto y de sus ampliaciones.  
- **RF-ORD-10.** Cada tarea tendrá un técnico responsable, los recursos que utiliza, un inicio planificado y un fin estimado. La planificación ocupará la capacidad del taller y de sus recursos.  
- **RF-ORD-11.** TallTrack propondrá el inicio de cada tarea según la planificación. El técnico responsable podrá modificarlo.  
- **RF-ORD-12.** El técnico responsable registrará, como mínimo, el fin de cada tarea. TallTrack calculará la duración real.  
- **RF-ORD-13.** La orden mostrará la duración estimada, tomada de los presupuestos aprobados, y la duración real; las fechas planificadas y reales; y la fecha estimada de entrega, cuyos cambios se notificarán según RF-NOT-02.  
- **RF-ORD-15.** La orden registrará el diagnóstico, los códigos de falla, las evidencias y las pruebas realizadas antes de la entrega.  
- **RF-ORD-16.** La orden podrá incluir observaciones visibles para la persona y notas internas visibles solo para el taller.  
- **RF-INV-14.** Los repuestos e insumos de un presupuesto aprobado se incorporarán a la orden de trabajo como previstos.  
- **RF-INV-15.** Al ejecutar la orden, el personal confirmará los repuestos e insumos usados. Podrá ajustar cantidades o reemplazar un artículo por uno equivalente cuando no se agreguen trabajos ni aumente el importe aprobado; si faltan repuestos o trabajos, deberá solicitar una ampliación del presupuesto (RF-AUT-03).  
- **RF-INV-16.** Cada repuesto usado registrará su origen: del taller o provisto por el cliente. Los repuestos provistos por el cliente no afectarán las existencias.  
- **RF-INV-17.** TallTrack conservará la diferencia entre los repuestos previstos y los usados en cada orden de trabajo.  
- **RF-INV-21.** Confirmar el uso de un artículo con control de existencias en una orden de trabajo generará automáticamente su salida.

## Diagrama

![Diagrama de casos de uso](CU-05_diagrama.png)

Fuente: `CU-05_diagrama.puml`.

---
gdoc_comments:
  c1:
    status: ACTIVE
    token: AUxaQ1lC3XQyknMmU2_QSCwB-MGEmMjFuPlER0UCkeDV9lkSHrnXuqJ3wwYab8Wy5xI2HuIKzSIO_teHvIfmNAuPIM8wvcFAUrVlJFqpYl9FFrJwvKV-7QyTZenXfA4itTUfDqWGNxbK3b14XIhsaBPRF6MrGJinuEJCaQNLS_4J5XPOB9M3FX7L-nM_4poOTta4I5Z4bPEfVwagQNFmmb_xgFGCvcpBa5ILoo6eHTz84e6B8nDPUmHQwcoQpya1kMd3-EuS-YUI6W85er5f0BtawlwXw9Bdn9QZjul8bMuBgQqjQfmMEYznPTeKn-X-Zq9lH43MQE4_f5prMNoCVZsnpcQkqA0KzTllK2mlA5JNQwXugidZiKfVOVgVaqE2X0LC0Q
    head:
      author: Nicole
      time: '2026-10-13T16:34:24.845Z'
      body: se frena el trabajo hasta que se apruebe el presupuesto ampliado?
      quote: '5b. Faltan trabajos o repuestos: se ejecuta CU-06 Ampliar presupuesto
        y la orden pasa a En espera (RF-ORD-06).'
---
