# CU-06 Ampliar presupuesto

| | |
|---|---|
| **Actor principal** | Técnico / Asesor |
| **Actores secundarios** | Persona (aprueba la ampliación) |
| **Objetivo** | Pedir aprobación para trabajos o repuestos que no estaban en el presupuesto aprobado. |
| **Precondiciones** | La orden tiene un presupuesto aprobado y está en ejecución o en diagnóstico. |33
| **Postcondiciones** | Existe una ampliación vinculada al presupuesto original, enviada a la persona. La orden queda En espera hasta la respuesta. |
| **Módulo** | Presupuestos |
| **Iteración** | 1 |
| **Nivel de detalle** | Completo |
| **Vista del modelo de dominio** | MD-1 Atención |
| **Votos del equipo** | Core 14 |

## Flujo principal
1. El técnico informa lo que falta (trabajo, repuesto o más horas de diagnóstico).
2. El asesor crea la ampliación: un presupuesto vinculado al original solo con los ítems adicionales (RF-PRE-21).
3. El sistema pasa la orden a En espera con motivo "ampliación pendiente".
4. El asesor envía la ampliación (pasos 7-8 de CU-03).
5. La persona responde la ampliación (CU-04).
6. Si se aprueba, el sistema agrega las tareas y repuestos a la orden marcados como "por ampliación" (RF-PRE-22) y la orden vuelve a En ejecución.

## Flujos alternativos
- **5a. La persona rechaza la ampliación:** la orden continúa solo con lo aprobado o se finaliza (CU-07).

## Reglas y notas
- Lo ya aprobado no se modifica (RF-PRE-21). La Guía Back modifica el mismo presupuesto: a decidir.

## Requisitos que cubre
- **RF-AUT-03.** Los trabajos o repuestos adicionales y los aumentos de importe requerirán una ampliación del presupuesto aprobada por la persona.
- **RF-PRE-21.** Una ampliación será un presupuesto vinculado al presupuesto original, con los ítems adicionales y su propia aprobación. No modificará lo ya aprobado.
- **RF-PRE-22.** Una orden de trabajo se vinculará con su presupuesto aprobado y con sus ampliaciones, y distinguirá los ítems aprobados al inicio de los incorporados por ampliación.
- **RF-ORD-06.** Cuando falten trabajos o repuestos, la orden pasará a En espera hasta que la persona apruebe la ampliación del presupuesto (RF-AUT-03).

## Diagrama
![Diagrama de casos de uso](CU-06_diagrama.png)

Fuente: `CU-06_diagrama.puml`.
