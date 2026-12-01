<!-- Convertido desde PDF: CU-23 Buscar persona en el directorio compartido.pdf -->

CU-23 Buscar persona en el directorio compartido

 Actor principal           Asesor de servicios

 Actores secundarios       Persona presente en el taller

 Objetivo                  Encontrar a una persona que no es cliente del taller sin exponer sus datos, y vincularla con su
                           consentimiento.

 Precondiciones            El taller está activo y tiene acceso al directorio (RF-TAL-05). La persona está registrada en
                           TallTrack, con o sin cuenta (RF-PER-11).

 Postcondiciones           La persona queda registrada como cliente del taller y la búsqueda y la confirmación quedan
                           registradas.

 Módulo                    Personas

 Iteración                 2

 Nivel de detalle          Completo

 Vista del modelo de       MD-2 Personas, talleres y vehículos
 dominio

 Votos del equipo          Core 26 · PF 11 · No lo entiendo 3


Flujo principal

   1. El asesor ingresa en la búsqueda única un dato completo y exacto que le da la persona presente: teléfono,
      correo, DNI o patente de un vehículo del que es Propietaria (RF-PER-06). La persona no está en su cartera.
   2. El sistema registra la búsqueda y muestra datos enmascarados de la persona y de sus vehículos: iniciales
      del nombre y apellido, últimos dígitos del teléfono, marca, modelo y año, y cantidad de vehículos (RF-PER-
      07).
   3. La persona confirma su identidad indicando otro dato completo (teléfono, DNI o correo), distinto del usado
      en la búsqueda, que coincide con el registrado (RF-PER-08).
   4. El sistema la registra como cliente del taller (RF-PER-09, RF-PER-13).
   5. El taller ve los datos básicos de sus vehículos, sin intervenciones ni historial (RF-PER-12), y el asesor elige
      el vehículo a atender o registra uno nuevo (CU-10).


Flujos alternativos

      1a. Busca por nombre o dato parcial y la persona no está en su cartera: el sistema no busca en el
      directorio y le indica pedirle el teléfono o el DNI (ver nota).
      1b. Se superó el límite diario de búsquedas del taller o de la persona: el sistema bloquea nuevas
      búsquedas hasta el día siguiente; el asesor puede registrar a la persona como nueva (CU-09) (RF-TAL-05,
      RF-PER-13).
      3a. No hay otro dato registrado (por ejemplo, se la cargó solo con teléfono), la persona lo prefiere o
      falló tres veces: el sistema envía un código al teléfono o correo registrado, verificado o no, y la persona se
      lo dice al asesor. El medio queda verificado (RF-PER-08).
    3b. El código no le llega (por ejemplo, el teléfono se cargó mal): no se vincula; el taller la registra como
    persona nueva (CU-09) y queda como posible duplicado (CU-33).
    3c. La persona no es la Propietaria del vehículo buscado: se registra como Persona de contacto, sin ver
    los datos de la Propietaria (RF-PER-10).
    5a. El taller necesita ver el historial: solicita un permiso de consulta a la Propietaria (extiende a CU-21).


Reglas y notas

    Por qué no se busca por nombre: un nombre no es único y devolvería una lista de personas que no están
    presentes, exponiendo sus datos aunque estén enmascarados. Por eso se busca solo con un dato único
    que da la persona presente. Dentro de la cartera del taller sí se puede buscar por nombre (RF-PER-05).
    Incluye a personas sin cuenta cargadas por otro taller: su consentimiento es la confirmación que da estando
    presente. Esto evita crear duplicados entre talleres.
    Vincular a una persona no da acceso a su historial (RF-PER-12, RN-15).
    Se llega desde la búsqueda única o desde CU-09, cuando al registrar a alguien el sistema detecta que ya
    existe (RF-PER-14).


Requisitos que cubre

    RF-PER-06. Fuera de la cartera, el personal autorizado de un taller con acceso al directorio (RF-TAL-05)
    podrá buscar en el directorio compartido solo con un dato completo y exacto: patente, teléfono, DNI o
    correo. No se admitirán búsquedas parciales, por nombre ni listados. La búsqueda de personas será una
    sola: con un dato parcial o por nombre buscará en la cartera; con un dato completo y exacto buscará
    además en el directorio compartido.
    RF-PER-07. El resultado de una búsqueda en el directorio compartido mostrará datos enmascarados que
    permitan reconocer a la persona sin copiar sus datos: marca, modelo y año del vehículo, iniciales del
    nombre, últimos dígitos del teléfono y cantidad de vehículos asociados, sin identificarlos.
    RF-PER-08. Para ver los datos completos y vincular a la persona con el taller, la persona presente deberá
    confirmar su identidad de una de estas formas: indicando otro dato completo (teléfono, DNI o correo),
    distinto del usado en la búsqueda, que coincida con el registrado; o con un código enviado a un teléfono o
    correo registrado, esté verificado o no. Si no hay otro dato registrado, o tras tres intentos fallidos, se usará
    el código. El medio con el que se confirme el código quedará verificado. Si no puede confirmarla, el taller la
    registrará como persona nueva.
    RF-PER-09. Confirmada la identidad, TallTrack registrará a la persona como cliente del taller y mostrará sus
    vehículos para que el personal elija el que se atenderá o registre uno nuevo.
    RF-PER-10. Si la persona presente no es la Propietaria declarada del vehículo buscado, el taller podrá
    registrarla como Persona de contacto según RF-VIN-03, sin acceder a los datos de la Propietaria declarada.
    RF-PER-11. El directorio compartido incluirá a todas las personas registradas, con o sin cuenta. Fuera de la
    cartera de un taller, una persona solo podrá encontrarse con una búsqueda exacta y vincularse cuando la
    persona presente confirme su identidad, con o sin cuenta, de alguna de las formas de RF-PER-08.
    RF-PER-12. Encontrar o vincular a una persona no dará acceso a su historial técnico, documentos,
    ubicación ni información financiera; esa información requiere un permiso de consulta.
    RF-PER-13. TallTrack registrará cada búsqueda en el directorio compartido y cada confirmación de
    identidad, limitará la cantidad de búsquedas por persona y por taller (RF-TAL-05), y notificará a la persona
    con cuenta activa cuando un taller la vincule como cliente. Desde esa notificación, la persona podrá
    reclamar si no estuvo presente (RF-TAL-08).
Diagrama




Fuente: CU-23_diagrama.puml .
