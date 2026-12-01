<!-- Convertido desde PDF: CU-22 Declarar propiedad y personas autorizadas.pdf -->

CU-22 Declarar propiedad y personas autorizadas

 Actor principal          Persona

 Actores secundarios      Propietaria declarada actual (si el vehículo ya tiene una); Personas autorizadas

 Objetivo                 Que una persona se declare dueña de un vehículo y administre quién puede usarlo,
                          resolviendo por acuerdo los reclamos sobre un vehículo que ya tiene dueña.

 Precondiciones           La persona tiene cuenta activa. El vehículo está registrado (CU-10).

 Postcondiciones          La persona queda como Propietaria declarada y con sus Personas autorizadas, o queda
                          abierto un conflicto de propiedad con una solicitud de transferencia enviada.

 Módulo                   Propiedad

 Iteración                2

 Nivel de detalle         Completo

 Vista del modelo de      MD-2 Personas, talleres y vehículos
 dominio

 Votos del equipo         Core 21 · PF 4 · Futuro 5


Flujo principal

   1. La persona selecciona el vehículo y lo declara como propio, sin presentar documentación (RF-PRO-02).
   2. El sistema verifica que el vehículo no tenga una Propietaria declarada vigente (RF-PRO-03).
   3. El sistema la registra como Propietaria declarada (RN-06: no es verificación legal).
   4. La Propietaria agrega o quita Personas autorizadas y elige qué funciones les habilita (RF-PRO-01, RF-
      PRO-06).
   5. El sistema registra los cambios y notifica a las personas agregadas o quitadas.


Flujos alternativos

      2a. El vehículo ya tiene una Propietaria declarada: el sistema se lo informa y le ofrece solicitar la
      transferencia a la Propietaria actual. Si la solicita, se abre un conflicto de propiedad que bloquea otros
      cambios sensibles (RF-PRO-03, RF-PRO-04) y se envía la solicitud (extiende a CU-31). Si la Propietaria
      acepta, la transferencia se completa y el conflicto se cierra; si la rechaza, el conflicto sigue abierto. En
      cualquier momento, cualquiera de las dos partes puede presentar el título o la cédula del automotor para
      que resuelva el Administrador (RF-PRO-07, DP-12).
      2a1. La persona no solicita la transferencia: no se abre conflicto y el vehículo sigue con su Propietaria.
      En cualquier momento. Aviso de una atención: si un taller atiende el vehículo y quien lo presenta no es
      Persona autorizada, el sistema le avisa a la Propietaria. Ella puede confirmar que estaba al tanto (y, si
      quiere, autorizar a esa persona para las próximas veces) o informar que no pidió esa atención, lo que queda
      registrado y le permite disputarla (CU-32) (RF-VIN-04, RF-VIN-05).


Reglas y notas
     La propiedad declarada no es verificación legal (RN-06).
     No se usa la fuente externa: las APIs vehiculares no informan el titular. A diferencia de CU-34 (¿es el mismo
     auto?), acá la pregunta es ¿de quién es?
     Puede iniciarse desde la cuenta de la persona o derivarse desde CU-10, cuando alguien presenta un
     vehículo que ya tiene Propietaria.
     Quien decide la transferencia es siempre la Propietaria actual; la persona que reclama solo la solicita (CU-
     31).


Pendiente de decisión

     DP-12 — Falta el caso de uso para que las partes presenten el título o la cédula y el Administrador resuelva
     el conflicto. Propuesta: un nuevo CU-37 Resolver conflicto de propiedad en la iteración 3.


Requisitos que cubre

     RF-PRO-01. Una persona podrá relacionarse con un vehículo como Propietaria declarada o como Persona
     autorizada.
     RF-PRO-02. Una persona podrá declarar un vehículo como propio sin presentar documentación.
     RF-PRO-03. Un vehículo tendrá como máximo una Propietaria declarada vigente. Un segundo reclamo de
     propiedad se tratará como un conflicto de propiedad.
     RF-PRO-04. Mientras exista un conflicto de propiedad, TallTrack impedirá transferencias a terceros y otros
     cambios sensibles sobre el vehículo; solo se permitirá la transferencia a quien reclama, que resuelve el
     conflicto por acuerdo (RF-PRO-07). La resolución conservará la evidencia presentada y su trazabilidad.
     RF-PRO-07. Un conflicto de propiedad se resolverá primero por acuerdo: quien reclama podrá solicitar la
     transferencia a la Propietaria declarada, que decidirá si la acepta. Además, en cualquier momento
     cualquiera de las partes podrá presentar el título o la cédula del automotor, y el Administrador de TallTrack
     asignará la propiedad a quien acredite la titularidad. Si ninguna lo acredita, se mantendrá la Propietaria
     declarada vigente.
     RF-VIN-04. En el caso anterior, si la Propietaria declarada tiene cuenta activa, TallTrack le notificará la
     atención y le permitirá reconocerla o informar que no la solicitó.
     RF-VIN-05. Cuando la Propietaria declarada reconozca la atención, TallTrack podrá sugerirle registrar a esa
     persona como Persona autorizada.


Diagrama




Fuente: CU-22_diagrama.puml .
