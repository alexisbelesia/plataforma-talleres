# CU-04 Responder presupuesto

| | |
|---|---|
| **Actor principal** | Persona (o asesor que registra la respuesta) |
| **Actores secundarios** | Asesor de servicios (registra la respuesta dada por otro medio) |
| **Objetivo** | Que la persona apruebe, apruebe en parte o rechace un presupuesto, y quede la autorización de trabajos. |
| **Precondiciones** | Existe un presupuesto Enviado y vigente. |
| **Postcondiciones** | El presupuesto queda Aprobado, Aprobado parcialmente o Rechazado. Si se aprobó, existe una autorización de trabajos (quién, fecha, medio, alcance) y los artículos con control de existencias quedan reservados. |
| **Módulo** | Presupuestos |
| **Iteración** | 1 |
| **Nivel de detalle** | Completo |
| **Vista del modelo de dominio** | MD-1 Atención |
| **Votos del equipo** | Core 17 · PF 2 · Futuro 4 · No lo entiendo 1 |

## Flujo principal
1. La persona abre el presupuesto desde la aplicación o el enlace recibido.
2. El sistema muestra los ítems, subtotales, total, observaciones y vencimiento.
3. La persona aprueba el presupuesto completo.
4. El sistema registra la autorización de trabajos (RF-AUT-02) y pasa el presupuesto a Aprobado.
5. El sistema reserva los artículos con control de existencias (RF-INV-22), vincula el presupuesto a la orden y avisa al taller.

## Flujos alternativos
- **4a. Aprueba algunos ítems y rechaza otros:** queda Aprobado parcialmente (RF-PRE-17; ver DP-05).
- **4b. Rechaza el presupuesto, con motivo opcional:** queda Rechazado. Si era de reparación tras un diagnóstico, la orden se finaliza solo con el diagnóstico (RF-ORD-07).
- **1a. La persona responde por teléfono, WhatsApp o en persona:** el asesor registra la respuesta indicando el medio (RF-PRE-18). El asesor de servicios registra la autorización de trabajos (RF-AUT-02) y pasa el presupuesto a Aprobado. 
- **1b. El presupuesto venció:** no puede responderse (CU-26). El presupuesto queda con estado VENCIDO.

## Reglas y notas
- Sin presupuesto aprobado no se ejecuta ningún trabajo (RN-16, RF-AUT-01).

## Requisitos que cubre
- **RF-PRE-09.** Un presupuesto podrá estar en Borrador, Enviado, Aprobado, Aprobado parcialmente, Rechazado, Vencido o Cancelado. Solo los presupuestos enviados serán visibles para la persona.
- **RF-PRE-17.** La persona podrá aprobar el presupuesto completo, aprobar algunos ítems y rechazar otros, o rechazarlo, indicando opcionalmente el motivo.
- **RF-PRE-18.** Cuando la persona exprese su respuesta por otro medio, el personal podrá registrarla según RF-AUT-02.
- **RF-AUT-01.** Los trabajos y repuestos solo podrán ejecutarse con una autorización de trabajos, otorgada mediante la aprobación de un presupuesto por la persona. La aprobación podrá darse en TallTrack o registrarla el personal cuando la persona la exprese por otro medio.
- **RF-AUT-02.** Cada autorización de trabajos registrará quién la otorgó, la fecha, el medio utilizado y el alcance o importe aprobado.
- **RF-INV-22.** Al aprobarse un presupuesto, los artículos con control de existencias quedarán reservados. La reserva se liberará al confirmarse el uso o al cancelarse o vencer el presupuesto.

## Diagrama
![Diagrama de casos de uso](CU-04_diagrama.png)

Fuente: `CU-04_diagrama.puml`.
