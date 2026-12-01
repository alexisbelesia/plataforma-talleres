# CU-08 Entregar vehículo

| | |
|---|---|
| **Actor principal** | Asesor de servicios |
| **Actores secundarios** | Persona que retira el vehículo |
| **Objetivo** | Devolver el vehículo y cerrar la orden para que no se modifique. |
| **Precondiciones** | La orden está Finalizada. |
| **Postcondiciones** | La orden queda Entregada e inmodificable. Queda registrado quién retiró, cuándo y la garantía aplicada. |
| **Módulo** | Órdenes de trabajo |
| **Iteración** | 1 |
| **Nivel de detalle** | Completo |
| **Vista del modelo de dominio** | MD-1 Atención |
| **Votos del equipo** | Core 5 · PF 1 |

## Flujo principal
1. El asesor busca la orden finalizada del vehículo.
2. El sistema muestra el resumen: trabajos, repuestos, total aprobado, recomendaciones, próximo mantenimiento y garantía de cada trabajo (RF-ORD-19).
3. El asesor registra quién retira el vehículo y, opcionalmente, su conformidad.
4. El sistema registra fecha y hora, pasa la orden a Entregada y la bloquea para edición (RF-ORD-21).

## Flujos alternativos
- **3a. Lo retira una persona distinta de la que lo trajo:** se registra como Persona de contacto del retiro.
- **4a. Hay que corregir algo después de entregada:** se registra como corrección, con quién la hizo (RF-ORD-21).

## Reglas y notas
- DP-06: cómo registrar la conformidad de entrega.

## Requisitos que cubre
- **RF-ORD-18.** La entrega registrará quién retira el vehículo, la fecha y hora y, de forma opcional, su conformidad.
- **RF-ORD-19.** Cada taller podrá definir la garantía que ofrece por la mano de obra de sus servicios y, si lo desea, por los repuestos, con su plazo y condiciones. La orden registrará la garantía aplicada a cada trabajo.
- **RF-ORD-21.** Una orden entregada no podrá modificarse. Las correcciones posteriores quedarán registradas como tales, con quién las realizó.

## Diagrama
![Diagrama de casos de uso](CU-08_diagrama.png)

Fuente: `CU-08_diagrama.puml`.
