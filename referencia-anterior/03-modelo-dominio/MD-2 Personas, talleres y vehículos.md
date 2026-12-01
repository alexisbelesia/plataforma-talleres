<!-- Convertido desde PDF: MD-2 Personas, talleres y vehículos.pdf -->

MD-2 Personas, talleres y vehículos
Quién es quién: personas, cuentas, talleres, personal y roles, vehículos y las relaciones de propiedad,
autorización y consulta, y cómo se resuelven duplicados y conflictos.


Conceptos de esta vista

Persona, Cuenta, MedioDeContacto, PosibleDuplicado, Taller, RelacionPersonaTaller, Rol, PermisoAdicional,
BusquedaDirectorio, ReclamoDeVinculacion, Vehiculo, RelacionPersonaVehiculo, PermisoDeConsulta,
Intervencion, ConflictoDeIdentificacion, ConflictoDePropiedad, Transferencia, DatosDeFacturacion


Conceptos que vienen de otras vistas (en gris)

OrdenDeTrabajo


Casos de uso que la alimentan

      CU-09 Registrar persona
      CU-10 Registrar vehículo
      CU-12 Registrar taller
      CU-13 Gestionar personal y roles
      CU-11 Crear cuenta
      CU-22 Declarar propiedad y personas autorizadas
      CU-20 Consultar historial técnico
      CU-21 Gestionar permisos de consulta
      CU-23 Buscar persona en el directorio compartido
      CU-31 Transferir propiedad
      CU-33 Resolver identidades duplicadas
      CU-34 Resolver conflicto de patente
      CU-35 Registrar datos de facturación
      CU-36 Atender excepciones de talleres y catálogos globales


Cómo leerlo

      Cada caja es un concepto del negocio; los atributos son datos que el negocio nombra, sin tipos ni IDs.
      1 , 0..1 , * , 1..* : cuántos objetos del otro lado participan.
      El rombo negro (composición) indica que la parte no existe sin el todo; por ejemplo, un ítem sin su
      presupuesto.
      El triángulo blanco (generalización) indica subtipos: un ItemManoDeObra y un ItemRepuesto son ítems de
      presupuesto; el nombre en cursiva es una clase abstracta (no hay ítems "genéricos").
      No hay tecnología: el DER y las clases de Django se derivan de acá en diseño.


Concepto por concepto
    Persona: una única identidad para todo TallTrack, tenga o no cuenta. Teléfono y correo no son atributos:
    son MedioDeContacto, porque cada uno puede estar verificado o no. El DNI es opcional por ahora (DP-16).
    Ver CU-09 y CU-23.
    Cuenta: lo que permite a la persona entrar a TallTrack. Queda activa al verificar un medio con un código; al
    activarse se vincula con los registros previos de la persona (CU-11).
    MedioDeContacto: teléfono o correo de una persona o de un taller, nunca de los dos. El taller tiene un
    teléfono obligatorio y un correo opcional (CU-12); puede ser el mismo número que el de su Responsable,
    pero se registra por separado porque el taller puede cambiarlo sin tocar el de la persona. En el caso de una
    persona, Solo uno verificado sirve para recuperar el acceso u operaciones sensibles (RF-CUE-03). Al
    confirmar un código queda verificado (RF-PER-08).
    PosibleDuplicado: marca que une dos registros que podrían ser la misma persona, sin mostrarle al taller
    los datos del otro. El origen indica en qué momento lo detectó el sistema y el estado, cómo terminó. Ver el
    detalle con ejemplos más abajo (CU-33, CU-11).
    DatosDeFacturacion: datos fiscales opcionales de la persona para facturarle (CU-35).
    Taller: cada local es un taller. Siempre tiene al menos un Responsable: no es un atributo sino una
    RelacionPersonaTaller de tipo personal con el Rol Responsable, así puede haber más de uno y cambiar sin
    perder el historial (RF-ROL-06, CU-13). Queda activo al confirmar su teléfono y tiene acceso al directorio
    con un límite diario (CU-12). Si se suspende el acceso, sigue operando con su cartera (CU-36).
    RelacionPersonaTaller: une a una persona con un taller. Si el tipo es cliente, la persona forma parte de la
    cartera del taller (CU-09, CU-23); si es personal, trabaja ahí con uno o más Roles y PermisosAdicionales
    (CU-13). Una persona puede ser cliente de un taller y personal de otro.
    BusquedaDirectorio: cada búsqueda que hace el personal de un taller con un dato completo fuera de su
    cartera. Registra a quién encontró, si la persona confirmó su identidad y cómo (con un dato o con un
    código). Las confirmadas hacen crecer el límite del taller (CU-23, RF-TAL-05).
    ReclamoDeVinculacion: una persona avisa que un taller la vinculó sin que ella estuviera presente (RF-
    PER-13). Lo atiende el Administrador (CU-36).
    Vehiculo: identificado por patente. estadoIdentidad indica si sus datos se validaron con la fuente externa;
    observado significa que tiene un conflicto abierto (CU-10, CU-34).
    RelacionPersonaVehiculo: une a una persona con un vehículo como Propietaria declarada o como
    Autorizada. La Autorizada solo la designa la Propietaria; un vehículo sin Propietaria no tiene Autorizadas
    (CU-22). Quien solo trae el auto al taller no tiene esta relación: es contacto de la atención (MD-1).
    Intervencion: resumen técnico de una orden finalizada que forma el historial del vehículo. El taller que la
    hizo siempre la ve; el resto, solo con un PermisoDeConsulta (CU-20).
    PermisoDeConsulta: permiso para ver el historial completo de un vehículo. Lo puede pedir un taller o una
    Autorizada, y lo otorga o revoca la Propietaria. Revocarlo no le quita a nadie sus propias intervenciones
    (CU-20, CU-21).
    ConflictoDeIdentificacion: dos registros de vehículo con la misma patente y datos distintos. Se resuelve
    con la fuente externa o, si no alcanza, por el Administrador con la cédula; nunca bloquea la atención (CU-
    34).
    ConflictoDePropiedad: alguien reclama ser dueño de un vehículo que ya tiene Propietaria. Se resuelve por
    acuerdo (Transferencia) o con documentación ante el Administrador (CU-22, DP-12).
    Transferencia: cambio de Propietaria. La puede iniciar la Propietaria o quien la recibe; la otra parte acepta
    o rechaza. Queda en espera si antes hay que validar la patente (CU-31).


Ejemplo
Juan (con cuenta, teléfono verificado) es cliente del Taller Pérez y del Taller Gómez: tiene dos
RelacionPersonaTaller de tipo cliente. Además trabaja como Técnico en el Taller Gómez: una tercera
RelacionPersonaTaller, de tipo personal, con el Rol Técnico. Es Propietaria declarada de un Gol y designó a su
hijo Tomás como Autorizada (dos RelacionPersonaVehiculo). El Gol tiene tres Intervenciones del Taller Pérez; el
Taller Gómez solo las ve si Juan le otorga un PermisoDeConsulta. Si un día alguien carga a Juan en otro taller
con otro teléfono, pero con su DNI, queda un PosibleDuplicado que Juan resuelve confirmando un código.


PosibleDuplicado en detalle

Ejemplo base: Juan está registrado en el Taller A con el teléfono 111 y el DNI 30.123.456.

Origen: en qué momento se detecta

      Origen                                Cuándo                                                Ejemplo

 Al registrar         Un taller carga a alguien nuevo, coincide un dato con    En el Taller B cargan "Juan, 111", pero Juan
 persona              otro registro y la identidad no se pudo confirmar (CU-   no tiene el celular para recibir el código. Se
                      09; casos 1 y 3 de CU-33).                               crea otro registro, marcado.

 Al cambiar           Un taller agrega o cambia uno de esos datos y ahora      El Taller B tenía a Juan con el 222. Meses
 teléfono, correo o   coincide con otro registro (caso 5 de CU-33).            después le agrega el DNI 30.123.456, que ya
 DNI                                                                           estaba en el registro del Taller A.

 Al crear cuenta      Alguien crea su cuenta y aparece un registro con ese     Pedro crea su cuenta con el 111, que antes
                      medio, pero con datos que no coinciden (CU-11;           era de Juan.
                      caso 6 de CU-33).

 Al declararse        Alguien se declara dueño de un vehículo que ya           Juan lleva su Gol al Taller B con el 222 y se
 Propietaria          tiene otra Propietaria, y podría ser la misma persona    declara dueño, pero el Gol ya figura como de
                      con otros datos (CU-22; caso 7 de CU-33).                "Juan, 111".


Estado: cómo termina

      Pendiente: está marcado y nadie lo resolvió todavía. Los dos registros siguen separados y el taller no ve
      los datos del otro.
      Unificado: se confirmó que es la misma persona y los dos registros se fusionan, conservando vehículos,
      relaciones e historial. Pasa automáticamente si coinciden en un medio verificado sin contradicciones, o
      cuando la persona lo confirma con un código (y, si hay contradicciones, con el DNI o una patente) (RF-IDE-
      02, RF-IDE-05).
      Descartado: se confirmó que son personas distintas. La marca se cierra y los registros quedan separados
      para siempre. Por ejemplo: Pedro ve "J*** G***" y responde que no es él; Juan ve "M*** L***" (su esposa
      tenía cargado el mismo teléfono) y no lo reclama; o el Administrador revisa un caso trabado y determina que
      son dos personas.
Fuente: MD-2.puml .
