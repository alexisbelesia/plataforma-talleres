<!-- Convertido desde PDF: CU-33 Resolver identidades duplicadas.pdf -->

CU-33 Resolver identidades duplicadas

 Actor principal                           Sistema / Administrador

 Objetivo                                  Unificar los registros que corresponden a la misma persona.

 Módulo                                    Identidades

 Iteración                                 3

 Nivel de detalle                          Breve

 Vista del modelo de dominio               MD-2 Personas, talleres y vehículos

 Votos del equipo                          Core 15 · PF 4 · No lo entiendo 1


Descripción breve

Casi todos los duplicados se evitan al registrar (CU-09) y al buscar en el directorio (CU-23). CU-33 cubre los que
igual se crean. Detección: el sistema compara teléfono, correo y DNI al registrar una persona, al agregar o
cambiar alguno de esos datos y al activar una cuenta, y también marca como posible duplicado a quien se
declara Propietaria de un vehículo que ya tiene otra Propietaria. Los registros quedan marcados, sin que el taller
vea los datos del otro. Resolución, en este orden: (1) automática, si coinciden en un medio verificado y no hay
datos contradictorios; (2) por la propia persona: cuando confirma su identidad con un código, el sistema le
muestra enmascarados los registros que podrían ser suyos y ella indica cuáles unificar; si un registro tiene datos
contradictorios, además debe dar un segundo dato que figure en él (DNI o patente de uno de sus vehículos),
porque el código solo prueba que hoy tiene ese teléfono, no que el registro viejo sea suyo (RF-IDE-05); (3) por el
Administrador, lo que quede trabado. Toda fusión conserva vehículos, relaciones, roles, operaciones y
trazabilidad.

Situaciones que generan duplicados (ejemplos). Juan está registrado en el taller A con el teléfono 111 (registro
1).

      1. No puede confirmar su identidad. En el taller B cargan "Juan, 111"; el sistema detecta el 111 pero Juan no
         tiene el celular para recibir el código. Se crea el registro 2, marcado en el momento. Se resuelve cuando
         Juan confirme un código en cualquier lado.
      2. Dio otro teléfono. Juan cambió de número y en el taller B da el 222, sin DNI ni correo. No coincide nada: el
         registro 2 se crea sin marca. Queda dormido hasta que aparezca un dato en común (casos 5 y 6) o lleve el
         mismo auto (caso 7).
      3. Se cargó sin estar presente. Pide turno por WhatsApp y lo cargan con el 111 sin confirmar. Se marca en el
         momento; se resuelve cuando llega al taller y confirma con el código.
      4. Taller sin acceso al directorio. Se lo suspendieron por uso anómalo (RF-TAL-05) y no puede buscar, pero al
         guardar el sistema detecta el 111 y lo marca, sin mostrarle datos. Se resuelve como el 1.
      5. Se descubre al actualizar. Sigue el caso 2: meses después el taller B le agrega el DNI, que ya estaba en el
        registro 1. Al cambiar el dato el sistema vuelve a comparar y marca ambos. Ojo con el caso inverso: un
        número reasignado a otra persona (Pedro) también coincide; por eso nunca se fusiona solo con datos no
        verificados: Pedro no recibe los códigos de Juan y la marca se descarta.
   6. Se descubre al crear la cuenta. Juan crea su cuenta con el 111; el sistema encuentra el registro 1 y el 2
      (con su DNI) y, como acaba de confirmar el código, le pregunta cuáles son suyos y los unifica. Si alguno
      tiene datos contradictorios (por ejemplo, el 111 ahora es de Pedro y el registro dice Juan), pide la patente o
      el DNI de ese registro; los ejemplos completos están en CU-11.
   7. Mismo vehículo, otra persona dueña. Sigue el caso 2: Juan lleva el mismo auto al taller B y se declara
      Propietaria, pero el auto ya tiene Propietaria (registro 1). Puede ser otra persona (lo vendió: conflicto de
      propiedad, CU-22) o él mismo con otro teléfono: además del conflicto, se marca como posible duplicado. Si
      Juan confirma un código, se resuelven las dos cosas juntas.

Riesgo aceptado. Si Juan tiene otro teléfono, no da documento, no tiene cuenta y lleva otro auto, los dos
registros no comparten nada y no pueden detectarse. El daño es bajo (dos fichas separadas, cada una con su
vehículo e historial correctos) y se corrige cuando aparezca un dato en común o cuando Juan, desde su cuenta,
pida unificar demostrando que el otro registro es suyo. Se puede eliminar haciendo obligatorio el documento (DP-
16).


Reglas y notas

      Reglas de fusión: RF-IDE-02 a RF-IDE-05, RN-03.
      La iteración 3 decide DP-16 (documento obligatorio) y DP-03 (quién resuelve lo que queda trabado).


Pendiente de decisión

      DP-16 — ¿Documento (DNI o pasaporte) obligatorio para todas las personas o solo para quien se declara
      Propietaria? Hoy no lo es y queda el riesgo aceptado descrito arriba. Propuesta: obligatorio para todas, con
      la regla de documento único.


Requisitos que cubre

      RF-IDE-01. TallTrack detectará posibles identidades duplicadas comparando teléfono, correo y DNI al
      registrar una persona, al agregar o cambiar alguno de esos datos y al activar una cuenta. También
      considerará posible duplicado a quien se declare Propietaria de un vehículo que ya tiene otra Propietaria
      declarada. Los registros detectados quedarán marcados, sin mostrar al taller los datos del otro registro.
      RF-IDE-02. TallTrack fusionará automáticamente registros solo cuando coincidan en un medio verificado, a
      lo sumo uno de ellos tenga cuenta y no existan datos contradictorios.
      RF-IDE-03. Las coincidencias basadas en datos no verificados quedarán pendientes de revisión, y los
      registros permanecerán separados hasta que se resuelvan.
      RF-IDE-04. Toda fusión conservará los vehículos, relaciones, roles, operaciones y la trazabilidad de los
      registros unificados.
      RF-IDE-05. Cuando una persona confirme su identidad con un código, TallTrack le mostrará, con datos
      enmascarados, los registros marcados como posibles duplicados suyos para que indique cuáles le
      pertenecen. Si el registro no tiene datos contradictorios, lo unificará; si los tiene, pedirá además un segundo
      dato que figure en ese registro (DNI o patente de uno de sus vehículos), como en RF-CUE-05.


Diagrama
Fuente: CU-33_diagrama.puml .
