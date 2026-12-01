<!-- Convertido desde PDF: CU-09 Registrar persona.pdf -->

CU-09 Registrar persona

 Actor principal        Asesor de servicios

 Actores secundarios    Persona presente en el taller

 Objetivo               Identificar a la persona que se atiende, registrándola si es nueva o vinculándola si ya existe, sin
                        crear duplicados y aunque no tenga cuenta.

 Precondiciones         El asesor inició sesión en su taller.

 Postcondiciones        La persona queda como cliente del taller, con sus datos confirmados, asociada a la atención y
                        con su relación con el vehículo definida. No se creó un registro duplicado, o quedó marcado
                        como posible duplicado.

 Módulo                 Personas

 Iteración              1

 Nivel de detalle       Completo

 Vista del modelo de    MD-2 Personas, talleres y vehículos
 dominio

 Votos del equipo       Core 35 · PF 2 · Futuro 2 · Descartar 1


Flujo principal

   1. El asesor busca a la persona con la búsqueda única: por nombre o dato parcial busca en su cartera; con un
      dato completo (teléfono, correo, DNI o patente) busca además en el directorio compartido (RF-PER-05, RF-
      PER-06).
   2. La persona no aparece. El asesor ingresa nombre, apellido y teléfono (obligatorios) y, si los tiene, correo,
      DNI, dirección y localidad (RF-PER-02, RF-PER-03).
   3. Al guardar, el sistema verifica el teléfono, el correo y el DNI en el directorio compartido y no encuentra
      coincidencias (RF-PER-14).
   4. El sistema registra a la persona como cliente del taller, sin exigirle una cuenta (RF-PER-01, RF-PER-04,
      RF-VIN-01).
   5. El asesor la asocia a la atención: turno, recepción, presupuesto u orden de trabajo (RF-VIN-01).
   6. Si el vehículo no tiene Propietaria declarada, el asesor registra a la persona como Propietaria declarada, si
      así lo manifiesta, o solo como Persona de contacto de la atención (RF-VIN-02).


Flujos alternativos

      1a. La persona está en la cartera del taller: el asesor la selecciona, confirma o actualiza sus datos (RF-
      PER-15) y continúa en el paso 5.
      1b. Con un dato completo, la persona aparece en el directorio fuera de la cartera: se confirma su
      identidad y se vincula al taller (extiende a CU-23). Confirmada, el asesor ve sus datos completos, los
      confirma o actualiza (RF-PER-15) y continúa en el paso 5.
    3a. Al guardar, el teléfono, el correo o el DNI coinciden con una persona existente: el sistema no crea
    el registro y ofrece confirmar su identidad para vincularla (extiende a CU-23). Confirmada, el asesor
    confirma o actualiza sus datos (RF-PER-15) y continúa en el paso 5.
    3b. La persona no puede confirmar su identidad (por ejemplo, comparte el teléfono con un familiar):
    el asesor la registra como persona nueva, que queda marcada como posible duplicado para su revisión
    (CU-33). Continúa en el paso 4.
    6a. El vehículo ya tiene Propietaria declarada y la persona no está autorizada: queda solo como
    Persona de contacto de esa atención; la Propietaria es notificada y puede autorizarla (RF-VIN-03, CU-22).


Reglas y notas

    La persona puede no tener cuenta y ser atendida igual (RN-01).
    La Persona autorizada solo la designa la Propietaria declarada, aunque quien se presente diga estar
    autorizada.
    Al actualizar datos: si la persona tiene cuenta, sus medios de contacto verificados solo los cambia ella
    desde su cuenta; cada cambio queda registrado (RF-PER-15).
    La verificación del paso 3 ocurre siempre, aunque el asesor no haya buscado en el directorio: así no se
    crean duplicados por olvido.


Requisitos que cubre

    RF-PER-01. TallTrack permitirá que el personal autorizado de un taller registre a una persona aunque esta
    no tenga una cuenta.
    RF-PER-02. Para registrar una persona serán obligatorios el nombre, el apellido y un teléfono. El correo
    será opcional.
    RF-PER-03. TallTrack permitirá registrar datos personales adicionales de la persona, como DNI, dirección y
    localidad.
    RF-PER-04. La falta de una cuenta no impedirá asociar a una persona con turnos, recepciones,
    presupuestos u órdenes de trabajo.
    RF-PER-05. El personal autorizado de un taller podrá buscar libremente entre las personas y vehículos de
    la cartera del taller, por nombre, teléfono, correo, DNI, patente o VIN, y ver sus datos completos.
    RF-PER-14. Al registrar una persona, TallTrack verificará su teléfono, correo y DNI en el directorio
    compartido. Si coinciden con una persona existente, ofrecerá vincularla confirmando su identidad (RF-PER-
    08) en lugar de crear un registro nuevo.
    RF-PER-15. Confirmada la identidad de una persona, el personal autorizado podrá confirmar o actualizar
    sus datos. Si la persona tiene cuenta, sus medios de contacto verificados solo podrá cambiarlos ella desde
    su cuenta. Cada cambio registrará quién lo hizo y cuándo.
    RF-VIN-01. Cuando una persona solicite o reciba una atención, el taller podrá asociarla de inmediato con el
    turno, la recepción, el presupuesto o la orden de trabajo, sin esperar una aceptación digital, y la registrará
    como cliente del taller.
    RF-VIN-02. Si el vehículo no tiene Propietaria declarada, el taller registrará a la persona como Propietaria
    declarada, si así lo manifiesta, o solo como Persona de contacto de la atención. La Persona autorizada solo
    puede ser designada por la Propietaria declarada.
    RF-VIN-03. Si el vehículo tiene Propietaria declarada y la persona no está autorizada, el taller la registrará
    solo como Persona de contacto de esa atención, sin acceso permanente al vehículo.
Diagrama




Fuente: CU-09_diagrama.puml .
