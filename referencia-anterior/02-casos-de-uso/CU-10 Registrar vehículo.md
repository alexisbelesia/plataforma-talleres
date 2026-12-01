<!-- Convertido desde PDF: CU-10 Registrar vehículo.pdf -->

CU-10 Registrar vehículo

 Actor principal       Asesor / Persona

 Objetivo              Registrar un vehículo para atenderlo o porque una persona lo quiere cargar como propio, sin
                       duplicar vehículos existentes.

 Precondiciones        El actor inició sesión. En una atención, el asesor ya identificó a la persona (CU-09).

 Postcondiciones       El vehículo queda registrado con identidad pendiente, o se usa el registro existente. Queda
                       definida la relación de la persona con el vehículo (Propietaria declarada o solo contacto de la
                       atención). Si correspondía, quedó abierto un conflicto de propiedad o de identificación sin frenar la
                       atención.

 Módulo                Vehículos

 Iteración             1

 Nivel de detalle      Completo

 Vista del modelo de   MD-2 Personas, talleres y vehículos
 dominio

 Votos del equipo      Core 10 · PF 1 · Futuro 2 · No lo entiendo 2


Flujo principal

   1. El actor ingresa la patente.
   2. El sistema la normaliza y verifica que no exista (RF-VEH-02).
   3. El actor ingresa marca y modelo; el resto de los datos (VIN, año, versión, motorización, combustible) es
      opcional (RF-VEH-01).
   4. El sistema registra el vehículo con identidad pendiente, sin consultar la fuente externa (RF-VEH-03).
   5. El sistema registra la relación de la persona con el vehículo: si lo registra la persona desde su cuenta,
      queda como Propietaria declarada (RF-PRO-02); si lo registra el asesor en una atención, la persona queda
      como Propietaria declarada si así lo manifiesta, o solo como contacto de la atención (RF-VIN-02), y el
      vehículo se asocia a esa atención.


Flujos alternativos

      2a. La patente ya existe y los datos coinciden: es el mismo vehículo. El sistema lo muestra, el actor lo
      confirma y se usa ese registro sin crear otro. Continúa en el paso 5.
      2b. La patente ya existe y los datos no coinciden: se resuelve en CU-34 (extiende): el sistema informa si
      el registro existente está validado y pide revisar la patente; si era un error de tipeo se corrige y se sigue en
      el paso 2; si no, se registra el vehículo presente y se abre un conflicto de identificación sin bloquear la
      atención (RF-VEH-05).
      5a. La persona se declara Propietaria y el vehículo ya tiene otra Propietaria declarada: no se cambia
      la propietaria. En una atención, la persona queda como contacto y la atención continúa (RF-VIN-03). Se
      abre un conflicto de propiedad (extiende a CU-22) y, como puede ser la misma persona con otros datos, se
      marca como posible duplicado (RF-IDE-01, CU-33).
Reglas y notas

     Dos orígenes: el asesor en una atención o la persona desde su cuenta.
     CU-10 detecta y deriva; la resolución de cada conflicto está en CU-22 (¿de quién es?) y CU-34 (¿es el
     mismo auto?).
     La fuente externa solo se consulta al resolver un conflicto de identificación (CU-34) o antes de una
     transferencia (CU-31), para ahorrar consultas (DP-02).


Requisitos que cubre

     RF-VEH-01. Para registrar un vehículo serán obligatorios la patente, la marca y el modelo. El VIN, el año, la
     versión, la motorización, el combustible y el kilometraje podrán completarse después.
     RF-VEH-02. Antes de registrar un vehículo, TallTrack normalizará la patente y verificará si ya está
     registrada.
     RF-VEH-03. Al registrar un vehículo, TallTrack no consultará la fuente externa. Todo vehículo nuevo
     quedará con identidad pendiente, que no limitará su atención.


Diagrama




Fuente: CU-10_diagrama.puml .
