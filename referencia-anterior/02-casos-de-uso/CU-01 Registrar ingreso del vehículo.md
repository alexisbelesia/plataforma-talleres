# CU-01 Registrar ingreso del vehículo

| | |
|---|---|
| **Actor principal** | Asesor de servicios |
| **Actores secundarios** | Persona que trae el vehículo |
| **Objetivo** | Dejar registrado que el vehículo entró al taller y abrir el trabajo a realizar. |
| **Precondiciones** | El asesor inició sesión en su taller. |
| **Postcondiciones** | Existe una recepción y una orden de trabajo abierta (o la recepción se sumó a una abierta). Si había turno, quedó Atendido. |
| **Módulo** | Recepción |
| **Iteración** | 1 |
| **Nivel de detalle** | Completo |
| **Vista del modelo de dominio** | MD-1 Atención |
| **Votos del equipo** | Core 36 · PF 3 · Futuro 1 · Descartar 1 · No lo entiendo 1 |

## Flujo principal
1. El asesor identifica el vehículo: ingresa la patente o lo elige de los turnos del día.
2. El sistema muestra el vehículo, sus personas vinculadas y el turno del día si existe.
3. El asesor indica quién trae el vehículo (Persona de contacto de la atención).
4. El asesor registra el motivo y, opcionalmente, el estado al ingresar con fotos (RF-REC-05).
5. El asesor clasifica la orden como preventiva o correctiva.
6. El sistema registra la recepción, abre la orden de trabajo con número visible y pasa el turno a Atendido.
7. Si el turno tenía un presupuesto aprobado, el sistema lo vincula a la orden.

## Flujos alternativos
- **2a. El vehículo no existe:** se ejecuta CU-10 Registrar vehículo y se sigue en 3.
- **2b. No hay turno:** la recepción se registra igual, se crea un turno como ATENDIDO.
- **3a. La persona no está registrada:** se ejecuta CU-09 Registrar persona.
- **3b. Lo trae alguien que no es titular ni autorizado:** queda como Persona de contacto de esta atención, sin acceso al vehículo (RF-REC-03, RF-VIN-03).
- **6a. El vehículo ya tiene una orden abierta:** la recepción se vincula a esa orden (RF-REC-04).
- **7a. No hay presupuesto y hace falta diagnosticar:** la orden queda En diagnóstico con un presupuesto de diagnóstico aprobado. Luego se puede crear una ampliación de presupuesto.(CU-03, RF-AUT-04).

## Reglas y notas
- El kilometraje no se carga en la recepción: lo registra el técnico en CU-07 (RF-MAN-01).

## Requisitos que cubre
- **RF-REC-01.** El taller registrará cada recepción con la fecha, el vehículo, la persona que lo presenta, el motivo y el integrante del personal que la registró.
- **RF-REC-02.** La recepción podrá registrarse con o sin turno previo. Un ingreso sin turno creará un turno y ocupará capacidad del taller igual que una recepción con turno.
- **RF-REC-03.** Presentar un vehículo no convertirá a la persona en Propietaria declarada; quedará registrada como Persona de contacto de la atención.
- **RF-REC-04.** Una recepción originará una orden de trabajo o se vinculará con una orden abierta del mismo vehículo.
- **RF-REC-05.** La recepción podrá registrar el estado del vehículo al ingresar: daños visibles, nivel de combustible y objetos que quedan en el vehículo, con fotos.
- **RF-TUR-26.** Un turno podrá vincularse con un presupuesto aprobado. Al registrarse la recepción del vehículo, el turno pasará a Atendido.
- **RF-ORD-01.** Cada orden de trabajo tendrá un número visible y se vinculará con la recepción del vehículo, con el turno cuando exista y con sus presupuestos de diagnóstico, de reparación y de ampliación.
- **RF-ORD-02.** La orden registrará a la Persona de contacto que entrega y retira el vehículo, con sus datos de contacto, y a la persona que aprueba los presupuestos. La Propietaria declarada no se registra en la orden; se consulta desde el vehículo.
- **RF-ORD-22.** Cada orden de trabajo se clasificará como preventiva o correctiva.
- **RF-AUT-04.** Cuando primero sea necesario diagnosticar, la orden de trabajo podrá iniciarse con un presupuesto de diagnóstico aprobado (RF-PRE-08). Antes de ejecutar la reparación, el taller deberá presupuestarla y la persona deberá aprobarla.

## Diagrama
![Diagrama de casos de uso](CU-01_diagrama.png)

Fuente: `CU-01_diagrama.puml`.
