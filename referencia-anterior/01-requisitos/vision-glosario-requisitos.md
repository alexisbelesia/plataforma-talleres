Análisis de TallTrack mediante el Proceso Unificado — versión saneada para aprobación

Visión, glosario del dominio y requisitos

# **1. Propósito del documento**

Este documento reúne la visión, el lenguaje del dominio y los requisitos de TallTrack para que el equipo los revise y apruebe. Corresponde a la etapa de análisis del Proceso Unificado: describe **qué** debe hacer TallTrack, no cómo se implementará.

Los requisitos funcionales se identifican como RF-XXX-nn y los no funcionales como RNF-nn. Los módulos que todavía no tienen información suficiente se describen brevemente y quedan asociados a una decisión pendiente (DP-nn). Al final se incluye una tabla de equivalencias con los identificadores de la versión anterior.

# **2. Visión y alcance**

## **2.1 Contexto**

TallTrack se desarrolla para el mantenimiento y la reparación de vehículos livianos, con foco inicial en talleres mecánicos independientes de pequeña y mediana escala.

En muchos talleres, los turnos, presupuestos, órdenes de trabajo, repuestos e inventario se administran con agendas en papel, planillas, mensajes y herramientas aisladas. La información técnica del vehículo queda repartida entre talleres, comprobantes que guardan sus propietarios y datos que genera el propio vehículo.

## **2.2 Problema**

La información del mantenimiento de los vehículos y de la operación de los talleres está fragmentada, se registra con criterios distintos y no puede aprovecharse en conjunto.

Para el taller, esto genera pérdida de tiempo, desorganización y dificultades para planificar turnos, asignar personal y recursos, controlar trabajos y anticipar necesidades de repuestos. Para las personas relacionadas con el vehículo, implica una visión limitada de su historial: la información se pierde al cambiar de taller, se repiten trabajos y se omiten servicios o vencimientos.

El problema central es la ausencia de un entorno integrado que permita registrar, relacionar y aprovechar la información operativa del taller y la información técnica del vehículo.

## **2.3 Visión del producto**

TallTrack será una plataforma digital que conectará la gestión de talleres mecánicos con el seguimiento técnico de vehículos livianos.

  - > **Para el taller:** organizar personas, vehículos, servicios, turnos, recursos, presupuestos, órdenes de trabajo, repuestos e inventario.

  - > **Para la persona propietaria:** consultar el historial técnico de su vehículo, sus próximas necesidades de mantenimiento y sus vencimientos.

  - > **En vehículos compatibles:** incorporar datos de OBD-II y GPS para registrar sesiones de conducción y detectar eventos técnicos.

  - > **A futuro:** usar la información agregada para planificar, detectar patrones, anticipar demanda y vincular necesidades de repuestos con proveedores.

## **2.4 Objetivo general**

Diseñar, desarrollar y validar una plataforma digital para talleres mecánicos independientes y propietarios de vehículos livianos, que centralice la gestión operativa del taller y la información técnica del vehículo, construya un historial técnico trazable y favorezca el mantenimiento preventivo.

## **2.5 Objetivos específicos del Proyecto Final**

1.  > Gestionar personas, cuentas, roles y permisos, identificando a los responsables de cada acción.

2.  > Construir el historial técnico del vehículo con su identificación, relaciones de propiedad y autorización, kilometraje e intervenciones.

3.  > Gestionar servicios, turnos, recepciones, presupuestos y órdenes de trabajo vinculados con el historial.

4.  > Organizar la agenda según horarios, capacidad, personal, recursos y duración estimada.

5.  > Administrar repuestos, insumos y movimientos de inventario relacionados con las órdenes de trabajo.

6.  > Permitir que la persona propietaria consulte intervenciones, mantenimientos y vencimientos.

7.  > Incorporar telemetría en vehículos compatibles para actualizar el kilometraje, anticipar mantenimientos y detectar eventos técnicos y códigos de falla.

8.  > Validar la solución mediante un caso piloto en un taller real.

Los objetivos relacionados con indicadores y análisis predictivo forman parte de la visión, pero su inclusión en el Proyecto Final depende de la definición de alcance (DP-01).

## **2.6 Alcance**

| **Situación**                                  | **Funcionalidades**                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Analizado en este documento**                | Personas y cuentas; identidades duplicadas; talleres, personal y roles; vehículos y relaciones persona–vehículo; vinculación de clientes; historial técnico, permisos de consulta y transferencias; disputas; catálogo de servicios; horarios, recursos y capacidad; turnos y agenda; recepción y autorización de trabajos; datos de facturación; notificaciones; repuestos e inventario; presupuestos; vencimientos; órdenes de trabajo; kilometraje y mantenimiento; telemetría. |
| **Previsto, pendiente de definición**          | Administración global, indicadores y análisis predictivo (sección 5.24).                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Evolución futura, fuera del alcance actual** | Red de talleres, integración con proveedores y distribuidores, cotización y compra de repuestos, inteligencia de mercado, modelos predictivos con volumen real de datos, planes de mantenimiento por modelo de vehículo y monetización.                                                                                                                                                                                                                                            |

# **3. Actores y públicos relacionados**

  - > **Persona:** individuo registrado en TallTrack, con o sin cuenta. Según la atención o el vehículo, puede ser Propietaria declarada, Persona autorizada o Persona de contacto; son relaciones, no roles globales.

  - > **Responsable del Taller, Asesor de Servicios y Técnico de Taller:** roles que una persona ejerce dentro de un taller determinado mediante su relación persona–taller.

  - > **Administrador global:** personal de TallTrack que administra la plataforma, no la operación de un taller. Sus funciones exactas están pendientes (DP-04).

  - > **Fuente externa de datos vehiculares:** servicio consultado por patente para identificar vehículos (DP-02).

  - > **Dispositivo de telemetría:** equipo instalado en el vehículo que lee sus datos por OBD-II y su ubicación por GPS, y los envía a TallTrack.

  - > **Proveedores y distribuidores:** públicos relacionados con la evolución futura.

# **4. Glosario del dominio**

## **4.1 Personas, cuentas y talleres**

  - > **Persona:** individuo registrado en TallTrack, tenga o no una cuenta.

  - > **Persona registrada por un taller:** persona creada por el personal de un taller, que todavía no tiene una cuenta activa.

  - > **Cuenta:** credenciales que permiten a una persona ingresar a TallTrack. Una persona tiene como máximo una cuenta.

  - > **Medio de contacto:** teléfono o correo de una persona.

  - > **Medio de contacto verificado:** medio cuyo control fue confirmado mediante un código o enlace.

  - > **Identidad duplicada:** existencia de más de un registro que podría corresponder a la misma persona.

  - > **Fusión de identidad:** unificación de registros de una misma persona, conservando sus relaciones e historial.

  - > **Cartera del taller:** personas y vehículos que un taller registró o atendió.

  - > **Directorio compartido:** todas las personas registradas en TallTrack, con o sin cuenta, que los talleres con acceso al directorio pueden encontrar mediante una búsqueda exacta. Muestra datos enmascarados hasta que la persona presente confirma su identidad.

  - > **Taller:** local físico que presta servicios de mantenimiento o reparación y usa TallTrack para su operación.

  - > **Acceso al directorio:** permiso de un taller activo para buscar en el directorio compartido. Tiene un límite diario de búsquedas que crece con las vinculaciones confirmadas por las personas y se suspende automáticamente ante un uso anómalo (RF-TAL-05).

  - > **Relación persona–taller:** vínculo de una persona con un taller, como integrante del personal o como cliente.

  - > **Cliente del taller:** persona con una relación de cliente con un taller. Puede coincidir o no con la Propietaria declarada del vehículo atendido.

  - > **Rol:** conjunto de permisos que una persona ejerce dentro de una relación persona–taller: Responsable del Taller, Asesor de Servicios o Técnico de Taller.

  - > **Permiso:** autorización para realizar una operación protegida.

  - > **Operación sensible:** operación que puede afectar la identidad, la propiedad o el acceso: transferir un vehículo, cambiar un medio verificado, fusionar identidades, otorgar o revocar permisos de consulta y autorizar trabajos.

## **4.2 Vehículos y relaciones**

  - > **Vehículo:** unidad identificada por su patente y datos técnicos como marca, modelo, año, versión y VIN.

  - > **Relación persona–vehículo:** vínculo de una persona con un vehículo como Propietaria declarada o como Persona autorizada.

  - > **Propietaria declarada:** persona que declaró un vehículo como propio. La declaración no constituye una verificación legal de titularidad.

  - > **Persona autorizada:** persona que la Propietaria declarada habilita para presentar el vehículo en un taller y acceder a las funciones que le permita.

  - > **Persona de contacto:** persona asociada a una atención concreta (turno, recepción, presupuesto u orden de trabajo) para solicitarla, presentar o retirar el vehículo. No implica propiedad ni acceso permanente.

  - > **Permiso de consulta:** autorización que la Propietaria declarada otorga a una persona o taller para consultar información de un vehículo.

  - > **Identidad pendiente:** estado inicial de todo vehículo: sus datos fueron cargados por un taller o una persona y no se validaron con la fuente externa. No limita su atención.

  - > **Identidad validada:** estado de un vehículo cuyos datos coincidieron con la fuente externa al resolver un conflicto de identificación.

  - > **Conflicto de identificación:** situación en la que una patente registrada no corresponde al vehículo presente. Los registros involucrados quedan **observados** hasta su resolución.

## **4.3 Servicios, agenda y atención**

  - > **Servicio global:** servicio normalizado del catálogo común de TallTrack.

  - > **Servicio del taller:** servicio que ofrece un taller, tomado del catálogo global o creado por el propio taller.

  - > **Servicio aplicado:** copia de los datos de un servicio incorporada a un turno, presupuesto u orden de trabajo.

  - > **Modalidad de planificación:** forma en que un servicio reserva agenda: duración fija, duración estimada, requiere diagnóstico o trabajo abierto.

  - > **Especialidad técnica:** competencia requerida por un servicio y que posee el personal técnico.

  - > **Recurso:** elemento limitado del taller necesario para un servicio, como un puesto, box, elevador o equipo.

  - > **Capacidad:** cantidad máxima de vehículos que el taller puede atender simultáneamente.

  - > **Disponibilidad:** capacidad libre del taller en una franja, calculada a partir de horarios, personal, recursos, capacidad y turnos comprometidos.

  - > **Agenda:** organización de los turnos y trabajos del taller en el tiempo.

  - > **Turno:** reserva o solicitud de atención de un vehículo en un taller para una fecha y franja horaria.

  - > **Advertencia:** aviso de que una operación excede la capacidad o la disponibilidad declarada.

  - > **Recepción:** registro del ingreso físico de un vehículo al taller, con o sin turno previo.

  - > **Autorización de trabajos:** aprobación, por una persona, de un presupuesto o de su ampliación, que habilita a ejecutar los trabajos y repuestos incluidos.

  - > **Presupuesto:** propuesta previa de trabajos, repuestos, mano de obra y costos estimados.

  - > **Presupuesto de diagnóstico:** presupuesto de las horas que el taller estima para diagnosticar una falla; puede ampliarse si el diagnóstico requiere más tiempo.

  - > **Versión de presupuesto:** cada modificación de un presupuesto ya enviado. La versión nueva deja sin efecto la anterior, que se conserva.

  - > **Ampliación:** presupuesto vinculado a otro ya aprobado, con trabajos o repuestos adicionales que requieren su propia aprobación.

  - > **Valor hora:** importe por hora de mano de obra que configura el taller, en general o por servicio.

  - > **Vencimiento:** fecha límite de un documento o control del vehículo (oblea de GNC, prueba hidráulica, VTV, seguro, patente) o de la persona (licencia de conducir).

  - > **Orden de trabajo:** registro formal con el que el taller planifica, ejecuta y documenta una intervención.

  - > **Orden preventiva / correctiva:** orden de trabajo de mantenimiento programado / orden de trabajo para resolver una falla. Solo las preventivas definen el próximo mantenimiento.

  - > **Tarea:** trabajo concreto realizado o por realizar dentro de una orden de trabajo.

  - > **Evidencia:** foto o archivo que documenta el estado del vehículo o un trabajo realizado.

  - > **Garantía:** compromiso del taller sobre la mano de obra y, si lo decide, sobre los repuestos de un trabajo, con un plazo y condiciones que define cada taller.

  - > **Disputa:** señalamiento de una operación que una persona no reconoce; la operación queda marcada para revisión.

  - > **Notificación:** comunicación de un evento de una operación a una persona o a un taller.

## **4.4 Historial e información**

  - > **Intervención:** diagnóstico, mantenimiento o reparación documentado en una orden de trabajo finalizada.

  - > **Historial técnico:** secuencia cronológica de las intervenciones y eventos técnicos de un vehículo.

  - > **Información pública:** datos visibles para cualquier taller, como la patente, marca, modelo y año del vehículo y la información pública del taller.

  - > **Información técnica:** datos del vehículo y de sus intervenciones que forman el historial técnico.

  - > **Información personal:** datos que identifican o permiten contactar a una persona.

  - > **Información financiera:** importes, costos, márgenes, pagos y datos de facturación.

  - > **Información privada del taller:** notas internas, conversaciones y datos operativos que el taller no comparte.

## **4.5 Conceptos de módulos pendientes**

  - > **Repuesto / Insumo:** componente que reemplaza una pieza del vehículo / material consumible usado en un trabajo.

  - > **Inventario:** repuestos e insumos que administra un taller, con sus movimientos de entrada, salida y ajuste.

  - > **Tipo de repuesto:** clasificación del catálogo común de TallTrack, organizada en categorías, que permite reconocer el mismo repuesto aunque cada taller lo registre con otro nombre o marca.

  - > **Artículo:** repuesto o insumo del catálogo de un taller, asociado a un tipo de repuesto, con sus datos particulares: nombre, marca, código, costo y precio.

  - > **Equivalencia:** relación entre artículos que cumplen la misma función con distinta marca o código.

  - > **Aplicación:** marcas, modelos y años de vehículo para los que sirve un artículo.

  - > **Control de existencias:** registro opcional de las cantidades disponibles de un artículo a partir de sus movimientos.

  - > **Reserva:** cantidad de un artículo comprometida por un presupuesto aprobado y todavía no usada.

  - > **Existencia recomendada:** cantidad sugerida de un artículo según la frecuencia con que el taller lo usa.

  - > **Repuesto previsto / usado:** repuesto incluido en el presupuesto aprobado / repuesto efectivamente empleado en la orden de trabajo.

  - > **Telemetría:** adquisición y almacenamiento de parámetros obtenidos del vehículo, por ejemplo mediante OBD-II y GPS.

  - > **Sesión de conducción:** conjunto de datos registrados durante un período de funcionamiento del vehículo, desde el encendido hasta el apagado del motor.

  - > **Lectura de kilometraje:** valor del odómetro registrado en una fecha por un taller, por la persona o por el dispositivo de telemetría.

  - > **Intervalo de mantenimiento:** distancia y tiempo entre mantenimientos de un vehículo, por defecto 10.000 km y 12 meses; el mantenimiento corresponde a lo que ocurra primero.

  - > **Próximo mantenimiento:** fecha y kilometraje del siguiente mantenimiento de un vehículo, calculados a partir de su última orden preventiva y de su intervalo de mantenimiento.

  - > **Valor de referencia:** comportamiento habitual de una señal en un vehículo, calculado a partir de sus sesiones sin anomalías.

  - > **Evento técnico:** situación en la que una señal del vehículo se aparta de su valor de referencia.

  - > **Código de falla (DTC):** código de diagnóstico que informa una condición de falla.

  - > **Alerta:** comunicación generada por un vencimiento, una necesidad de mantenimiento o un evento técnico del vehículo.

# **5. Requisitos funcionales**

## **5.1 Personas y directorio compartido**

RF-PER-01. TallTrack permitirá que el personal autorizado de un taller registre a una persona aunque esta no tenga una cuenta.

RF-PER-02. Para registrar una persona serán obligatorios el nombre, el apellido y un teléfono. El correo será opcional.

RF-PER-03. TallTrack permitirá registrar datos personales adicionales de la persona, como DNI, dirección y localidad.

RF-PER-04. La falta de una cuenta no impedirá asociar a una persona con turnos, recepciones, presupuestos u órdenes de trabajo.

RF-PER-05. El personal autorizado de un taller podrá buscar libremente entre las personas y vehículos de la cartera del taller, por nombre, teléfono, correo, DNI, patente o VIN, y ver sus datos completos.

RF-PER-06. Fuera de la cartera, el personal autorizado de un taller con acceso al directorio (RF-TAL-05) podrá buscar en el directorio compartido solo con un dato completo y exacto: patente, teléfono, DNI o correo. No se admitirán búsquedas parciales, por nombre ni listados. La búsqueda de personas será una sola: con un dato parcial o por nombre buscará en la cartera; con un dato completo y exacto buscará además en el directorio compartido.

RF-PER-07. El resultado de una búsqueda en el directorio compartido mostrará datos enmascarados que permitan reconocer a la persona sin copiar sus datos: marca, modelo y año del vehículo, iniciales del nombre, últimos dígitos del teléfono y cantidad de vehículos asociados, sin identificarlos.

RF-PER-08. Para ver los datos completos y vincular a la persona con el taller, la persona presente deberá confirmar su identidad de una de estas formas: indicando otro dato completo (teléfono, DNI o correo), distinto del usado en la búsqueda, que coincida con el registrado; o con un código enviado a un teléfono o correo registrado, esté verificado o no. Si no hay otro dato registrado, o tras tres intentos fallidos, se usará el código. El medio con el que se confirme el código quedará verificado. Si no puede confirmarla, el taller la registrará como persona nueva.

RF-PER-09. Confirmada la identidad, TallTrack registrará a la persona como cliente del taller y mostrará sus vehículos para que el personal elija el que se atenderá o registre uno nuevo.

RF-PER-10. Si la persona presente no es la Propietaria declarada del vehículo buscado, el taller podrá registrarla como Persona de contacto según RF-VIN-03, sin acceder a los datos de la Propietaria declarada.

RF-PER-11. El directorio compartido incluirá a todas las personas registradas, con o sin cuenta. Fuera de la cartera de un taller, una persona solo podrá encontrarse con una búsqueda exacta y vincularse cuando la persona presente confirme su identidad, con o sin cuenta, de alguna de las formas de RF-PER-08.

*Criterio adoptado: para las personas sin cuenta se prioriza la privacidad, a cambio de que puedan existir registros duplicados entre talleres. Esos registros se unifican cuando la persona crea su cuenta y verifica un medio de contacto (RF-CUE-04).*

RF-PER-12. Encontrar o vincular a una persona no dará acceso a su historial técnico, documentos, ubicación ni información financiera; esa información requiere un permiso de consulta.

RF-PER-13. TallTrack registrará cada búsqueda en el directorio compartido y cada confirmación de identidad, limitará la cantidad de búsquedas por persona y por taller (RF-TAL-05), y notificará a la persona con cuenta activa cuando un taller la vincule como cliente. Desde esa notificación, la persona podrá reclamar si no estuvo presente (RF-TAL-08).

RF-PER-14. Al registrar una persona, TallTrack verificará su teléfono, correo y DNI en el directorio compartido. Si coinciden con una persona existente, ofrecerá vincularla confirmando su identidad (RF-PER-08) en lugar de crear un registro nuevo.

RF-PER-15. Confirmada la identidad de una persona, el personal autorizado podrá confirmar o actualizar sus datos. Si la persona tiene cuenta, sus medios de contacto verificados solo podrá cambiarlos ella desde su cuenta. Cada cambio registrará quién lo hizo y cuándo.

## **5.2 Cuentas, acceso y verificación**

RF-CUE-01. TallTrack permitirá que una persona cree su propia cuenta.

RF-CUE-02. La cuenta quedará activa cuando la persona verifique al menos un medio de contacto: un teléfono mediante un código o un correo mediante un código o enlace.

RF-CUE-03. Solo un medio de contacto verificado podrá usarse para recuperar el acceso, confirmar la identidad o realizar operaciones sensibles.

RF-CUE-04. Al activarse una cuenta, TallTrack la vinculará automáticamente con las personas registradas por talleres que tengan el mismo medio de contacto verificado y no presenten datos contradictorios, y unificará esos registros.

RF-CUE-05. Si la coincidencia no es única o hay datos contradictorios, la cuenta podrá usarse igual. Para recuperar esos registros, la persona deberá indicar un segundo dato que figure en ellos, distinto del medio verificado: el DNI o la patente de uno de sus vehículos. Si no puede, los registros quedarán separados y marcados como posible duplicado (RF-IDE-01).

## **5.3 Identidades duplicadas**

RF-IDE-01. TallTrack detectará posibles identidades duplicadas comparando teléfono, correo y DNI al registrar una persona, al agregar o cambiar alguno de esos datos y al activar una cuenta. También considerará posible duplicado a quien se declare Propietaria de un vehículo que ya tiene otra Propietaria declarada. Los registros detectados quedarán marcados, sin mostrar al taller los datos del otro registro.

RF-IDE-02. TallTrack fusionará automáticamente registros solo cuando coincidan en un medio verificado, a lo sumo uno de ellos tenga cuenta y no existan datos contradictorios.

RF-IDE-03. Las coincidencias basadas en datos no verificados quedarán pendientes de revisión, y los registros permanecerán separados hasta que se resuelvan.

RF-IDE-04. Toda fusión conservará los vehículos, relaciones, roles, operaciones y la trazabilidad de los registros unificados.

RF-IDE-05. Cuando una persona confirme su identidad con un código, TallTrack le mostrará, con datos enmascarados, los registros marcados como posibles duplicados suyos para que indique cuáles le pertenecen. Si el registro no tiene datos contradictorios, lo unificará; si los tiene, pedirá además un segundo dato que figure en ese registro (DNI o patente de uno de sus vehículos), como en RF-CUE-05.

## **5.4 Talleres**

RF-TAL-01. Una persona con cuenta activa podrá registrar un taller y quedará vinculada a él como Responsable del Taller.

RF-TAL-02. Para registrar un taller serán obligatorios el nombre comercial, la ubicación física y un teléfono del taller, que se confirmará con un código y podrá ser el mismo teléfono verificado del Responsable. El correo del taller será opcional y, si se carga, también se confirmará con un código. La descripción, los datos fiscales (CUIT), los canales de atención y la información pública podrán completarse después.

RF-TAL-03. Cada local físico se registrará como un taller independiente, con su propia agenda, personal, recursos y capacidad.

RF-TAL-04. Un taller podrá estar en estado Borrador, Activo, Suspendido o Cerrado. Quedará Activo en el momento en que se confirme el teléfono del taller, sin esperar una verificación de TallTrack; hasta entonces quedará en Borrador.

RF-TAL-05. Un taller activo tendrá acceso al directorio compartido desde el alta, con un límite diario de búsquedas. El límite aumentará automáticamente a medida que sus búsquedas terminen en vinculaciones confirmadas por la persona (RF-PER-08). Si muchas búsquedas no terminan en una confirmación, TallTrack le suspenderá automáticamente el acceso al directorio; el taller seguirá operando con su cartera.

RF-TAL-06. Un taller suspendido o cerrado no podrá iniciar nuevas operaciones, pero conservará su historial y trazabilidad.

RF-TAL-07. TallTrack separará la información pública del taller de sus datos internos, fiscales y operativos.

RF-TAL-08. El Administrador de TallTrack intervendrá solo en las excepciones: revisará los talleres con el acceso al directorio suspendido y los reclamos de personas vinculadas sin haber estado presentes, y podrá rehabilitar el acceso, suspender o cerrar el taller.

## **5.5 Personal, roles y permisos**

RF-ROL-01. Una persona conservará una única identidad aunque tenga vehículos, trabaje en uno o varios talleres o sea cliente de otros.

RF-ROL-02. La participación de una persona en un taller se registrará como una relación persona–taller de personal o de cliente. Una persona podrá tener relaciones simultáneas o sucesivas con distintos talleres.

RF-ROL-03. Los roles Responsable del Taller, Asesor de Servicios y Técnico de Taller se asignarán dentro de cada relación persona–taller de personal. Una relación podrá tener uno o más roles.

RF-ROL-04. TallTrack definirá los permisos de cada rol:

  - > **Responsable del Taller:** todas las funciones del taller, incluidos la configuración, el personal, los roles, los horarios, los recursos y el catálogo.

  - > **Asesor de Servicios:** atención de personas y vehículos, turnos, recepciones, presupuestos, autorizaciones de trabajos y órdenes de trabajo.

  - > **Técnico de Taller:** consulta de su agenda y registro de diagnósticos y tareas en las órdenes de trabajo que tenga asignadas.

RF-ROL-05. El Responsable del Taller podrá conceder a otras personas del taller permisos específicos adicionales, como la administración del catálogo.

RF-ROL-06. Cada taller deberá conservar al menos una relación persona–taller activa con el rol Responsable del Taller.

RF-ROL-07. Una relación persona–taller podrá estar Activa, Suspendida o Desvinculada. La suspensión y la desvinculación quitarán el acceso al taller sin eliminar la cuenta ni las acciones realizadas.

RF-ROL-08. TallTrack verificará los permisos de la relación persona–taller antes de permitir una operación protegida.

## **5.6 Vehículos**

RF-VEH-01. Para registrar un vehículo serán obligatorios la patente, la marca y el modelo. El VIN, el año, la versión, la motorización, el combustible y el kilometraje podrán completarse después.

RF-VEH-02. Antes de registrar un vehículo, TallTrack normalizará la patente y verificará si ya está registrada.

RF-VEH-03. Al registrar un vehículo, TallTrack no consultará la fuente externa. Todo vehículo nuevo quedará con identidad pendiente, que no limitará su atención.

RF-VEH-04. La fuente externa de datos vehiculares solo se consultará para resolver un conflicto de identificación o antes de una transferencia de propiedad.

RF-VEH-05. Si la patente ya está registrada y los datos ingresados no coinciden con el registro existente, TallTrack informará si ese registro tiene identidad validada y pedirá revisar la patente del vehículo presente. Si se confirma, informará la diferencia sin bloquear la atención del vehículo presente.

RF-VEH-06. Cuando el registro existente no corresponda al vehículo presente, TallTrack permitirá registrar el vehículo presente y abrirá un conflicto de identificación. Los registros involucrados quedarán observados hasta su resolución.

RF-VEH-07. Mientras un conflicto de identificación esté abierto, la atención podrá continuar, pero TallTrack no dará acceso al historial anterior ni realizará fusiones o transferencias automáticas.

RF-VEH-08. Un registro observado deberá corregir su patente antes de realizar operaciones sensibles. La corrección conservará las órdenes de trabajo y el historial técnico del vehículo físico atendido.

RF-VEH-09. TallTrack notificará a la Propietaria declarada del registro que quede observado y lo marcará con "patente a corregir", de modo que quien use ese vehículo (un taller, la Propietaria o una Persona autorizada) lo vea y pueda corregirla (RF-VEH-08).

RF-VEH-10. La resolución de un conflicto conservará los registros originales, las correcciones realizadas y la identidad de quienes intervinieron.

RF-VEH-11. Para resolver un conflicto de identificación, TallTrack consultará la fuente externa por patente. El registro que coincida quedará con identidad validada y el otro seguirá observado, marcado para corregir su patente (RF-VEH-08, RF-VEH-09). Si ambos coinciden, se trata del mismo vehículo cargado con datos distintos: se corregirán los datos del registro existente y se usará ese, sin crear otro. Si la fuente no está disponible o no permite decidir (por ejemplo, una patente clonada), ambos seguirán observados y el Administrador de TallTrack resolverá con la cédula del automotor.

RF-VEH-12. Antes de una transferencia de propiedad, si el vehículo tiene identidad pendiente, TallTrack lo validará con la fuente externa. Si los datos no coinciden, se abrirá un conflicto de identificación y la transferencia quedará en espera hasta su resolución.

## **5.7 Relaciones persona–vehículo y propiedad**

RF-PRO-01. Una persona podrá relacionarse con un vehículo como Propietaria declarada o como Persona autorizada.

RF-PRO-02. Una persona podrá declarar un vehículo como propio sin presentar documentación.

RF-PRO-03. Un vehículo tendrá como máximo una Propietaria declarada vigente. Un segundo reclamo de propiedad se tratará como un conflicto de propiedad.

RF-PRO-04. Mientras exista un conflicto de propiedad, TallTrack impedirá transferencias a terceros y otros cambios sensibles sobre el vehículo; solo se permitirá la transferencia a quien reclama, que resuelve el conflicto por acuerdo (RF-PRO-07). La resolución conservará la evidencia presentada y su trazabilidad.

RF-PRO-05. La Propietaria declarada podrá consultar el historial técnico completo del vehículo, administrar las personas autorizadas y los permisos de consulta, y transferir la propiedad declarada.

RF-PRO-06. La Persona autorizada podrá presentar el vehículo en un taller, consultar las órdenes de trabajo en las que participó y usar las demás funciones que la Propietaria declarada le habilite.

RF-PRO-07. Un conflicto de propiedad se resolverá primero por acuerdo: quien reclama podrá solicitar la transferencia a la Propietaria declarada, que decidirá si la acepta. Además, en cualquier momento cualquiera de las partes podrá presentar el título o la cédula del automotor, y el Administrador de TallTrack asignará la propiedad a quien acredite la titularidad. Si ninguna lo acredita, se mantendrá la Propietaria declarada vigente.

## **5.8 Vinculación de clientes con talleres**

RF-VIN-01. Cuando una persona solicite o reciba una atención, el taller podrá asociarla de inmediato con el turno, la recepción, el presupuesto o la orden de trabajo, sin esperar una aceptación digital, y la registrará como cliente del taller.

RF-VIN-02. Si el vehículo no tiene Propietaria declarada, el taller registrará a la persona como Propietaria declarada, si así lo manifiesta, o solo como Persona de contacto de la atención. La Persona autorizada solo puede ser designada por la Propietaria declarada.

RF-VIN-03. Si el vehículo tiene Propietaria declarada y la persona no está autorizada, el taller la registrará solo como Persona de contacto de esa atención, sin acceso permanente al vehículo.

RF-VIN-04. En el caso anterior, si la Propietaria declarada tiene cuenta activa, TallTrack le notificará la atención y le permitirá reconocerla o informar que no la solicitó.

RF-VIN-05. Cuando la Propietaria declarada reconozca la atención, TallTrack podrá sugerirle registrar a esa persona como Persona autorizada.

## **5.9 Historial técnico, permisos de consulta y transferencias**

RF-HIS-01. El historial técnico pertenecerá al vehículo y se construirá a partir de las intervenciones documentadas en órdenes de trabajo finalizadas.

RF-HIS-02. Cada intervención podrá registrar las fechas de ingreso, inicio y entrega, el taller, el kilometraje, el motivo, el diagnóstico, las tareas, los repuestos, las evidencias, los códigos de falla, las recomendaciones y los próximos mantenimientos.

RF-HIS-03. El historial técnico compartido excluirá la información personal, financiera y privada del taller.

RF-HIS-04. La Propietaria declarada podrá otorgar y revocar permisos de consulta a personas o talleres, indicando el alcance de cada permiso.

RF-HIS-05. Para consultar información de un vehículo que no sea pública ni haya sido generada por él o en la que no haya participado, un taller o una Persona autorizada necesitarán un permiso de consulta, que podrán solicitar a la Propietaria declarada.

RF-HIS-06. Revocar un permiso de consulta no quitará al taller ni a la Persona autorizada el acceso a las órdenes de trabajo que generó o en las que participó.

RF-HIS-07. La transferencia de la propiedad declarada podrá iniciarla la Propietaria declarada, ofreciéndola a otra persona, o una persona que se la solicite. En ambos casos decide la Propietaria declarada, y la transferencia se completará cuando las dos partes la confirmen, la destinataria desde una cuenta activa.

RF-HIS-08. Después de una transferencia, el historial técnico seguirá asociado al vehículo, sin información privada de las propietarias anteriores.

## **5.10 Disputas**

RF-DIS-01. Una persona podrá disputar un turno, presupuesto, orden de trabajo o trabajo que no reconozca.

RF-DIS-02. Una disputa no eliminará la operación: TallTrack la marcará como disputada y conservará registros, autorizaciones, modificaciones y evidencias.

RF-DIS-03. Mientras una disputa esté abierta, no podrá alterarse la evidencia relacionada.

## **5.11 Catálogo de servicios**

RF-SER-01. TallTrack mantendrá un catálogo global de servicios, organizado en categorías, como referencia común para los talleres; por ejemplo, Motor \> Cambio de aceite y filtros o Frenos \> Cambio de pastillas delanteras.

RF-SER-02. Cada servicio del taller se basará en un servicio del catálogo global, al que el taller agregará sus propios datos. Si ningún servicio global corresponde, el taller creará un servicio propio dentro de "Otros" de la categoría correspondiente, que será privado por defecto.

RF-SER-03. Un taller podrá proponer un servicio propio para su incorporación al catálogo global, sujeta a revisión. Además, TallTrack detectará los servicios propios que se repiten en "Otros" en varios talleres y los propondrá para revisión. Si se incorpora, los servicios propios equivalentes podrán pasar a basarse en el nuevo servicio global.

RF-SER-04. Para cada servicio del taller se podrán definir nombre, descripción, categoría, estado, visibilidad y precio indicativo. El precio indicativo no constituirá un presupuesto; el importe definitivo se establecerá en el presupuesto.

RF-SER-05. Cada servicio del taller tendrá una modalidad de planificación: duración fija, duración estimada, requiere diagnóstico o trabajo abierto.

RF-SER-06. Un servicio será compatible con cualquier vehículo, salvo que el taller lo limite por tipo, marca, modelo, motorización u otra condición.

RF-SER-07. El taller podrá asociar a cada servicio los recursos y las especialidades técnicas que requiere, y sugerencias editables de tareas y de tipos de repuesto del catálogo común (RF-INV-01). Al aplicar el servicio a un vehículo, cada tipo sugerido se resolverá en un artículo según RF-INV-09.

RF-SER-08. Al incorporar un servicio a un turno, presupuesto u orden de trabajo, TallTrack conservará una copia de sus datos como servicio aplicado.

RF-SER-09. Un servicio desactivado no podrá usarse en nuevas operaciones, pero seguirá figurando en los registros históricos.

RF-SER-10. Cada servicio del taller podrá registrar la duración estimada de su mano de obra, que se usará para presupuestarlo.

## **5.12 Horarios, recursos y capacidad**

RF-HOR-01. El taller podrá configurar sus días y horarios habituales de atención, feriados, cierres excepcionales y cambios temporales de horario.

RF-HOR-02. El taller podrá registrar, para cada integrante del personal, su disponibilidad laboral habitual, sus ausencias y sus especialidades técnicas.

RF-HOR-03. El taller podrá bloquear franjas horarias para que no reciban nuevas solicitudes de turnos.

RF-RSC-01. El taller podrá registrar sus recursos y sus períodos de mantenimiento o indisponibilidad.

RF-RSC-02. El taller podrá definir su capacidad máxima simultánea de vehículos.

RF-RSC-03. TallTrack calculará la disponibilidad del taller considerando horarios y excepciones, personal y ausencias, especialidades técnicas, recursos, capacidad, turnos programados y vehículos que permanecen en el taller.

RF-RSC-04. Cuando una operación supere la capacidad o la disponibilidad declarada, TallTrack mostrará una advertencia sin bloquearla. Para continuar se requerirá la confirmación de personal autorizado, y TallTrack conservará quién la confirmó.

## **5.13 Turnos y agenda**

**Solicitud y datos del turno**

RF-TUR-01. Un turno podrá originarse por solicitud de una persona en TallTrack o por registro del personal del taller. TallTrack conservará el origen, el medio por el que se solicitó y quién lo registró.

RF-TUR-02. Para solicitar un turno en TallTrack, la persona deberá tener una cuenta activa. El personal del taller podrá registrar turnos para personas sin cuenta.

RF-TUR-03. Un turno requerirá taller, vehículo, Persona de contacto, al menos un servicio del taller o un motivo descripto libremente, y una fecha deseada o franja preferida.

RF-TUR-04. Un turno podrá incluir síntomas, kilometraje informado, observaciones de la persona, si esta esperará o dejará el vehículo, y notas internas del taller que no serán visibles para la persona.

RF-TUR-05. Si el vehículo no está registrado, podrá registrarse con los datos mínimos sin impedir la creación del turno.

**Estados**

RF-TUR-06. Un turno podrá estar en uno de estos estados:

  - > **Solicitado:** la persona pidió atención y el taller todavía no asignó fecha y hora. No ocupa agenda.

  - > **Pendiente de confirmación:** el taller asignó fecha y hora y espera la respuesta de la persona. Ocupa agenda.

  - > **Confirmado:** fecha y hora aceptadas por ambas partes.

  - > **Rechazado, Cancelado, Vencido, Ausente o Atendido:** estados finales.

RF-TUR-07. Los turnos no se eliminarán. Cada cambio de estado conservará la fecha, quién lo realizó y, cuando corresponda, el motivo. Un turno en estado final no podrá reabrirse; si hace falta, se registrará un turno nuevo.

**Programación**

RF-TUR-08. El taller asignará la fecha y hora definitivas a partir de la preferencia de la persona. Solo el personal con permiso podrá asignar, modificar o rechazar turnos.

RF-TUR-09. Al asignar fecha y hora, el turno pasará a Pendiente de confirmación. Si la fecha fue acordada con la persona por otro medio, el taller podrá registrar el turno directamente como Confirmado, indicando ese medio.

RF-TUR-10. Un turno programado indicará la hora de ingreso del vehículo, el inicio estimado del trabajo y la entrega estimada. El técnico y los recursos podrán asignarse después.

RF-TUR-11. TallTrack calculará una estimación inicial de la reserva según la modalidad de planificación de los servicios elegidos, y el taller podrá ajustarla al programar:

  - > **Duración fija o estimada:** se reserva la duración prevista.

  - > **Requiere diagnóstico:** se reserva solo el diagnóstico; la reparación se planifica después de autorizada, en el mismo turno o en otra fecha.

  - > **Trabajo abierto:** se reserva el ingreso y la capacidad hasta la entrega, que puede quedar a definir.

RF-TUR-12. TallTrack podrá mostrar a la persona franjas orientativas según la disponibilidad del taller, sin revelar datos internos del personal ni de los recursos. La persona no podrá aceptar advertencias.

RF-TUR-13. TallTrack impedirá crear turnos con fecha pasada o en talleres suspendidos o cerrados.

RF-TUR-14. TallTrack advertirá, según RF-RSC-04, cuando un turno quede fuera del horario de atención, supere la capacidad, requiera recursos o especialidades técnicas no disponibles, se asigne a personal ausente o se superponga con otro turno del mismo vehículo.

**Confirmación y vencimiento**

RF-TUR-15. La persona con cuenta activa podrá confirmar un turno Pendiente de confirmación, pedir otra fecha, cancelarlo o informar que no lo solicitó. Si pide otra fecha, el turno volverá a Solicitado; si informa que no lo solicitó, se registrará una disputa sin cambiar el estado del turno.

RF-TUR-16. El taller podrá definir un plazo de confirmación. Vencido ese plazo sin respuesta, el turno pasará a Vencido y liberará la agenda.

RF-TUR-17. Una solicitud que el taller no responda antes de la fecha deseada pasará a Vencido.

**Cancelaciones, reprogramaciones y ausencias**

RF-TUR-18. La persona podrá cancelar un turno que no esté en estado final antes de la hora programada. Si cancela después de la anticipación mínima definida por el taller, la cancelación quedará registrada como tardía.

RF-TUR-19. El taller podrá cancelar un turno indicando el motivo y ofreciendo reprogramarlo cuando corresponda.

RF-TUR-20. Reprogramar un turno conservará el historial de fechas. Si el taller reprograma un turno Confirmado, este volverá a Pendiente de confirmación, salvo que la nueva fecha se haya acordado con la persona y se registre el medio.

RF-TUR-21. Vencida la tolerancia de llegada definida por el taller, el personal podrá marcar el turno como Ausente. Un vehículo que llegue tarde podrá recibirse igualmente.

RF-TUR-22. La cancelación, el rechazo, el vencimiento o la ausencia liberarán la agenda reservada por el turno.

RF-TUR-23. TallTrack podrá contabilizar las ausencias y cancelaciones tardías de cada persona. Esa información solo será visible para el personal autorizado del taller donde ocurrieron y no generará sanciones automáticas.

**Agenda**

RF-TUR-24. El Responsable del Taller y el Asesor de Servicios podrán consultar la agenda general del taller; el Técnico de Taller, su agenda personal; y la persona, sus turnos y su estado. La agenda podrá visualizarse por día y por semana.

RF-TUR-25. Cuando un trabajo supere su duración estimada, o cuando una cancelación, demora, cierre excepcional, ausencia de personal o indisponibilidad de un recurso afecte la agenda, TallTrack señalará los turnos afectados para que el taller los reorganice, reprograme o cancele. TallTrack no modificará por sí mismo las horas de ingreso acordadas.

RF-TUR-26. Un turno podrá vincularse con un presupuesto aprobado. Al registrarse la recepción del vehículo, el turno pasará a Atendido.

## **5.14 Recepción y autorización de trabajos**

RF-REC-01. El taller registrará cada recepción con la fecha, el vehículo, la persona que lo presenta, el motivo y el integrante del personal que la registró.

RF-REC-02. La recepción podrá registrarse con o sin turno previo. Un ingreso sin turno no creará un turno y ocupará capacidad del taller igual que una recepción con turno.

RF-REC-03. Presentar un vehículo no convertirá a la persona en Propietaria declarada; quedará registrada como Persona de contacto de la atención.

RF-REC-04. Una recepción originará una orden de trabajo o se vinculará con una orden abierta del mismo vehículo.

RF-REC-05. La recepción podrá registrar el estado del vehículo al ingresar: daños visibles, nivel de combustible y objetos que quedan en el vehículo, con fotos.

RF-AUT-01. Los trabajos y repuestos solo podrán ejecutarse con una autorización de trabajos, otorgada mediante la aprobación de un presupuesto por la persona. La aprobación podrá darse en TallTrack o registrarla el personal cuando la persona la exprese por otro medio.

RF-AUT-02. Cada autorización de trabajos registrará quién la otorgó, la fecha, el medio utilizado y el alcance o importe aprobado.

RF-AUT-03. Los trabajos o repuestos adicionales y los aumentos de importe requerirán una ampliación del presupuesto aprobada por la persona.

RF-AUT-04. Cuando primero sea necesario diagnosticar, la orden de trabajo podrá iniciarse con un presupuesto de diagnóstico aprobado (RF-PRE-08). Antes de ejecutar la reparación, el taller deberá presupuestarla y la persona deberá aprobarla.

## **5.15 Datos de facturación**

RF-FAC-01. Una persona podrá registrar datos personales o comerciales para la emisión de comprobantes: nombre o razón social, DNI o CUIT, condición fiscal, domicilio fiscal y correo de recepción.

RF-FAC-02. Los datos de facturación serán opcionales, no formarán parte del directorio compartido y solo estarán disponibles en las operaciones en que se usen o autoricen.

RF-FAC-03. Cuando se usen datos de facturación en una operación, TallTrack conservará una copia para que los cambios posteriores no alteren los registros anteriores.

## **5.16 Notificaciones**

Los requisitos de cada módulo indican qué eventos se notifican. Esta sección define las reglas comunes.

RF-NOT-01. TallTrack notificará al taller las solicitudes de turno y las confirmaciones, cancelaciones y pedidos de cambio que realicen las personas. Las notificaciones dirigidas al taller estarán disponibles para su personal autorizado.

RF-NOT-02. TallTrack notificará a la persona con cuenta activa la creación, programación, rechazo, reprogramación, cancelación y vencimiento de sus turnos, con el motivo cuando corresponda, y los cambios en la fecha estimada de entrega.

RF-NOT-03. TallTrack enviará un recordatorio antes de cada turno Confirmado o Pendiente de confirmación, con la anticipación que defina el taller.

RF-NOT-04. La persona podrá elegir por qué canales recibe notificaciones: dentro de la aplicación, notificaciones en el dispositivo o correo.

RF-NOT-05. Para personas sin cuenta, el taller podrá generar un mensaje prearmado para enviarlo por un medio externo.

RF-NOT-06. Las notificaciones no expondrán información de un vehículo ni de terceros a quien no esté autorizado a consultarla.

RF-NOT-07. TallTrack registrará cada notificación enviada con su evento, destinatario (persona o taller), canal y fecha.

## **5.17 Repuestos e inventario**

**Tipos de repuesto y catálogo del taller**

RF-INV-01. TallTrack mantendrá un catálogo común de categorías y tipos de repuestos e insumos, igual para todos los talleres; por ejemplo, Frenos \> Pastillas delanteras.

RF-INV-02. Solo TallTrack administrará el catálogo común. Los talleres podrán proponer tipos nuevos; mientras se evalúan, el artículo quedará en el tipo "Otros" de la categoría correspondiente. Además, TallTrack detectará los artículos que se repiten en "Otros" en varios talleres y los propondrá como tipos nuevos. Si se incorpora un tipo, los artículos equivalentes podrán reclasificarse en él.

RF-INV-03. Cada taller tendrá su propio catálogo de artículos. Cada artículo pertenecerá a un tipo del catálogo común y podrá registrar nombre, marca, código del fabricante o de la pieza original y unidad de medida.

RF-INV-04. La marca, los códigos y los demás datos particulares de un artículo serán opcionales.

RF-INV-05. El taller podrá registrar equivalencias entre artículos de su catálogo que cumplen la misma función con otra marca o código.

RF-INV-06. El taller podrá registrar, de forma opcional, la aplicación de cada artículo: marcas, modelos y años de vehículo para los que sirve.

RF-INV-07. TallTrack podrá validar los códigos, equivalencias y aplicaciones registrados por los talleres para mejorar el catálogo común y las sugerencias.

**Carga rápida**

RF-INV-08. Al presupuestar o registrar un repuesto, el personal podrá elegir un artículo existente o crearlo en el momento indicando solo su tipo y una descripción.

RF-INV-09. TallTrack sugerirá artículos a partir del servicio aplicado (RF-SER-07), de los usados antes en vehículos del mismo modelo y de los más usados por el taller.

RF-INV-10. El taller podrá incorporar artículos y existencias de forma masiva desde una planilla.

**Costos y precios**

RF-INV-11. Cada artículo podrá registrar su costo.

RF-INV-12. El taller definirá un porcentaje de rentabilidad general, que podrá ajustar por categoría o por artículo. TallTrack calculará un precio de venta sugerido a partir del costo y esa rentabilidad, y el personal podrá modificarlo.

RF-INV-13. Al incorporar un artículo a un presupuesto u orden de trabajo, TallTrack conservará una copia de su costo y precio en ese momento. Los cambios posteriores del artículo no modificarán presupuestos ni órdenes existentes.

**Repuestos en presupuestos y órdenes de trabajo**

RF-INV-14. Los repuestos e insumos de un presupuesto aprobado se incorporarán a la orden de trabajo como previstos.

RF-INV-15. Al ejecutar la orden, el personal confirmará los repuestos e insumos usados. Podrá ajustar cantidades o reemplazar un artículo por uno equivalente cuando no se agreguen trabajos ni aumente el importe aprobado; si faltan repuestos o trabajos, deberá solicitar una ampliación del presupuesto (RF-AUT-03).

RF-INV-16. Cada repuesto usado registrará su origen: del taller o provisto por el cliente. Los repuestos provistos por el cliente no afectarán las existencias.

RF-INV-17. TallTrack conservará la diferencia entre los repuestos previstos y los usados en cada orden de trabajo.

**Existencias**

RF-INV-18. El taller podrá registrar repuestos presupuestados y usados aunque no lleve control de existencias.

RF-INV-19. El taller podrá activar el control de existencias para todo su catálogo o solo para algunos artículos.

RF-INV-20. Para los artículos con control de existencias, TallTrack registrará entradas, salidas y ajustes con cantidad, fecha, motivo y quién los registró. La existencia resultará de esos movimientos.

RF-INV-21. Confirmar el uso de un artículo con control de existencias en una orden de trabajo generará automáticamente su salida.

RF-INV-22. Al aprobarse un presupuesto, los artículos con control de existencias quedarán reservados. La reserva se liberará al confirmarse el uso o al cancelarse o vencer el presupuesto.

**Uso, sugerencias y estadísticas**

RF-INV-23. TallTrack contabilizará cuántas veces y con qué frecuencia el taller usa cada artículo y cada tipo de repuesto, aunque no lleve control de existencias.

RF-INV-24. TallTrack sugerirá a cada taller una existencia recomendada por artículo según su frecuencia de uso.

RF-INV-25. Cada taller podrá consultar estadísticas de su consumo: artículos y tipos más usados, por modelo de vehículo y por período, y artículos que se agotan con frecuencia.

RF-INV-26. Cada taller podrá consultar el resultado de sus operaciones con repuestos: costo, precio cobrado y ganancia, por orden de trabajo y por período.

RF-INV-27. TallTrack podrá elaborar estadísticas de consumo entre talleres solo con datos anónimos y agregados, que no identifiquen talleres, personas ni vehículos.

**Permisos**

RF-INV-28. El Responsable del Taller podrá registrar entradas y ajustes de existencias, costos y rentabilidades, y delegar ese permiso en otros integrantes del personal. El personal asignado a una orden de trabajo podrá confirmar los repuestos usados en ella.

## **5.18 Presupuestos**

**Contenido**

RF-PRE-01. El taller podrá confeccionar presupuestos para una persona y un vehículo, con ítems de mano de obra y de repuestos e insumos, cargados de forma individual o a partir de servicios de su catálogo.

RF-PRE-02. El taller configurará un valor hora general para la mano de obra, que podrá ajustar por servicio.

RF-PRE-03. Al incorporar un servicio, TallTrack agregará su mano de obra, calculada con su duración estimada y el valor hora correspondiente, y sus repuestos sugeridos (RF-SER-07). El personal podrá modificar cantidades, horas y precios de cada ítem.

RF-PRE-04. La mano de obra podrá presupuestarse por horas o como monto fijo. La mano de obra que no provenga de un servicio indicará una categoría del catálogo global de servicios.

RF-PRE-05. El presupuesto mostrará los subtotales de mano de obra y de repuestos e insumos, y el total. La persona verá los precios, nunca los costos ni la rentabilidad del taller.

RF-PRE-06. El presupuesto podrá incluir observaciones visibles para la persona y notas internas visibles solo para el taller.

RF-PRE-07. El taller configurará un plazo de validez general para sus presupuestos, que podrá modificarse en cada presupuesto.

RF-PRE-08. Cuando primero sea necesario diagnosticar, el taller confeccionará un presupuesto de diagnóstico con la cantidad de horas que defina. Si el diagnóstico requiere más tiempo, esas horas podrán ampliarse.

**Estados y versiones**

RF-PRE-09. Un presupuesto podrá estar en Borrador, Enviado, Aprobado, Aprobado parcialmente, Rechazado, Vencido o Cancelado. Solo los presupuestos enviados serán visibles para la persona.

RF-PRE-10. Modificar un presupuesto enviado generará una nueva versión. La versión anterior quedará sin efecto y se conservará.

RF-PRE-11. Un presupuesto enviado sin respuesta pasará a Vencido al terminar su plazo de validez. Antes de que venza, TallTrack enviará un recordatorio a la persona.

RF-PRE-12. Un presupuesto vencido podrá reactivarse como una nueva versión en Borrador, que el taller podrá modificar y volver a enviar.

RF-PRE-13. El taller podrá cancelar un presupuesto no aprobado indicando el motivo.

RF-PRE-14. TallTrack conservará cada cambio de estado de un presupuesto con la fecha, el motivo cuando corresponda y quién lo realizó.

**Envío y aprobación**

RF-PRE-15. El taller podrá enviar un presupuesto por la aplicación, por correo o por WhatsApp. TallTrack registrará la fecha y el medio de cada envío.

RF-PRE-16. Cuando se envíe por un medio externo, el presupuesto incluirá un enlace para consultarlo y responderlo. Antes de aprobar o rechazar, la persona deberá confirmar su identidad con un código enviado a su medio de contacto.

RF-PRE-17. La persona podrá aprobar el presupuesto completo, aprobar algunos ítems y rechazar otros, o rechazarlo, indicando opcionalmente el motivo.

RF-PRE-18. Cuando la persona exprese su respuesta por otro medio, el personal podrá registrarla según RF-AUT-02.

RF-PRE-19. El taller podrá generar un documento imprimible del presupuesto.

RF-PRE-20. Podrán confeccionar y enviar presupuestos el Responsable del Taller, el Asesor de Servicios y quienes tengan ese permiso.

**Ampliaciones y órdenes de trabajo**

RF-PRE-21. Una ampliación será un presupuesto vinculado al presupuesto original, con los ítems adicionales y su propia aprobación. No modificará lo ya aprobado.

RF-PRE-22. Una orden de trabajo se vinculará con su presupuesto aprobado y con sus ampliaciones, y distinguirá los ítems aprobados al inicio de los incorporados por ampliación.

## **5.19 Vencimientos**

RF-VTO-01. TallTrack permitirá registrar vencimientos del vehículo: oblea de GNC, prueba hidráulica de los cilindros de GNC, VTV, seguro y patente.

RF-VTO-02. Para el seguro se registrarán la aseguradora, el número de póliza y el vencimiento.

RF-VTO-03. Cada persona podrá registrar el vencimiento de su licencia de conducir.

RF-VTO-04. Cada vencimiento registrará el tipo, la fecha, el origen (cargado por la persona, registrado por un taller o consultado en una fuente externa), un comprobante opcional y quién lo registró. TallTrack indicará si está vigente, próximo a vencer o vencido.

RF-VTO-05. La Propietaria declarada y las Personas autorizadas podrán registrar y actualizar los vencimientos del vehículo. Solo su titular podrá registrar y consultar la licencia de conducir.

RF-VTO-06. Un taller podrá registrar el vencimiento que resulte de un trabajo que realizó, por ejemplo la renovación de la oblea o la prueba hidráulica. El vencimiento quedará marcado como registrado por ese taller.

RF-VTO-07. TallTrack notificará a la persona los vencimientos próximos con la anticipación y por los canales que ella elija.

RF-VTO-08. Un taller con permiso de consulta podrá ver las fechas de vencimiento del vehículo, sin los comprobantes ni los datos de la póliza, y podrá sugerir a la persona un turno relacionado.

RF-VTO-09. En una transferencia, los vencimientos de oblea, prueba hidráulica, VTV y patente seguirán asociados al vehículo; los datos del seguro no se transferirán.

## **5.20 Órdenes de trabajo**

**Apertura y vínculos**

RF-ORD-01. Cada orden de trabajo tendrá un número visible y se vinculará con la recepción del vehículo, con el turno cuando exista y con sus presupuestos de diagnóstico, de reparación y de ampliación.

RF-ORD-02. La orden registrará a la Persona de contacto que entrega y retira el vehículo, con sus datos de contacto, y a la persona que aprueba los presupuestos. La Propietaria declarada no se registra en la orden; se consulta desde el vehículo.

RF-ORD-03. Podrán abrir, planificar y entregar órdenes de trabajo el Responsable del Taller, el Asesor de Servicios y quienes tengan ese permiso. El Técnico de Taller registrará su trabajo en las tareas que tenga asignadas.

**Estados**

RF-ORD-04. Una orden de trabajo podrá estar Abierta, En diagnóstico, Esperando aprobación, Planificada, En ejecución, En espera, Finalizada, Entregada o Cancelada.

RF-ORD-05. Pasar a En espera o a Cancelada requerirá indicar el motivo; por ejemplo, falta de repuestos o una ampliación pendiente de aprobación.

RF-ORD-06. Cuando falten trabajos o repuestos, la orden pasará a En espera hasta que la persona apruebe la ampliación del presupuesto (RF-AUT-03).

RF-ORD-07. Si la persona rechaza el presupuesto de reparación después del diagnóstico, la orden se finalizará solo con el diagnóstico, que se cobrará según su presupuesto, y el vehículo se entregará.

RF-ORD-08. TallTrack conservará cada cambio de estado de una orden con la fecha, el motivo cuando corresponda y quién lo realizó.

**Planificación y tareas**

RF-ORD-09. La orden se compondrá de tareas que surgirán de los ítems aprobados del presupuesto y de sus ampliaciones.

RF-ORD-10. Cada tarea tendrá un técnico responsable, los recursos que utiliza, un inicio planificado y un fin estimado. La planificación ocupará la capacidad del taller y de sus recursos.

RF-ORD-11. TallTrack propondrá el inicio de cada tarea según la planificación. El técnico responsable podrá modificarlo.

RF-ORD-12. El técnico responsable registrará, como mínimo, el fin de cada tarea. TallTrack calculará la duración real.

RF-ORD-13. La orden mostrará la duración estimada, tomada de los presupuestos aprobados, y la duración real; las fechas planificadas y reales; y la fecha estimada de entrega, cuyos cambios se notificarán según RF-NOT-02.

RF-ORD-14. Al registrarse el fin de la última tarea, TallTrack avisará al personal que atiende la recepción que el vehículo está listo para entregar.

**Registro técnico**

RF-ORD-15. La orden registrará el diagnóstico, los códigos de falla, las evidencias y las pruebas realizadas antes de la entrega.

RF-ORD-16. La orden podrá incluir observaciones visibles para la persona y notas internas visibles solo para el taller.

**Cierre y entrega**

RF-ORD-17. Al finalizar la orden, el taller registrará las recomendaciones y los vencimientos que resulten del trabajo (RF-VTO-06). TallTrack notificará a la persona que el vehículo está listo para retirar.

RF-ORD-18. La entrega registrará quién retira el vehículo, la fecha y hora y, de forma opcional, su conformidad.

RF-ORD-19. Cada taller podrá definir la garantía que ofrece por la mano de obra de sus servicios y, si lo desea, por los repuestos, con su plazo y condiciones. La orden registrará la garantía aplicada a cada trabajo.

RF-ORD-20. Al finalizarse la orden, TallTrack generará la intervención correspondiente en el historial técnico del vehículo (RF-HIS-01).

RF-ORD-21. Una orden entregada no podrá modificarse. Las correcciones posteriores quedarán registradas como tales, con quién las realizó.

RF-ORD-22. Cada orden de trabajo se clasificará como preventiva o correctiva.

## **5.21 Kilometraje y mantenimiento**

RF-MAN-01. TallTrack registrará lecturas de kilometraje del vehículo con la fecha, el origen (taller, persona o dispositivo de telemetría) y quién la registró. Cada orden de trabajo generará una única lectura del taller, que registrará el técnico antes de finalizar la orden. La orden no podrá finalizarse sin esa lectura.

RF-MAN-02. El kilometraje actual será la última lectura registrada más la distancia recorrida que informe el dispositivo de telemetría desde esa lectura. Cada nueva lectura reemplazará el valor acumulado.

RF-MAN-03. Una lectura menor que la última registrada quedará señalada como observada.

RF-MAN-04. Cada vehículo tendrá un intervalo de mantenimiento por distancia y por tiempo, por defecto 10.000 km y 12 meses, que podrán modificar la Propietaria declarada o un taller.

RF-MAN-05. Al finalizar una orden preventiva, TallTrack calculará el próximo mantenimiento sumando el intervalo del vehículo a la fecha de inicio y al kilometraje registrado en esa orden. Las órdenes correctivas no modificarán el próximo mantenimiento.

RF-MAN-06. El técnico podrá ajustar la fecha y el kilometraje calculados y agregar, de forma opcional, una recomendación sobre el mantenimiento a realizar. Si el vehículo no tiene órdenes preventivas, la Propietaria declarada podrá registrar la fecha y el kilometraje de su último mantenimiento para calcular el próximo.

RF-MAN-07. TallTrack notificará a la persona el próximo mantenimiento cuando se acerque la fecha o el kilometraje, lo que ocurra primero, con la anticipación que ella elija. La notificación incluirá la recomendación del técnico, si la hay, y podrá sugerir un turno con el taller que realizó el último servicio.

RF-MAN-08. En vehículos sin dispositivo de telemetría, TallTrack estimará el uso promedio a partir de las lecturas de kilometraje y proyectará la fecha en que se alcanzará el kilometraje del próximo mantenimiento. La proyección se mostrará como estimación y se recalculará con cada lectura.

RF-MAN-09. Si pasa un plazo sin lecturas, TallTrack pedirá a la persona que actualice el kilometraje.

## **5.22 Telemetría**

**Dispositivo y datos**

RF-TEL-01. La Propietaria declarada podrá vincular y desvincular un dispositivo de telemetría con su vehículo. Un dispositivo estará vinculado a un solo vehículo a la vez.

RF-TEL-02. Mientras el motor esté en marcha, el dispositivo enviará una muestra por segundo con la velocidad, las RPM, el consumo de combustible, la carga y la temperatura del motor, y la ubicación.

RF-TEL-03. El dispositivo informará la distancia recorrida. Cuando el vehículo informe el kilometraje del odómetro, TallTrack lo registrará como lectura (RF-MAN-01).

RF-TEL-04. Si el dispositivo pierde la conexión, conservará las muestras y las enviará al recuperarla, sin pérdida de datos.

**Sesiones de conducción**

RF-TEL-05. TallTrack agrupará las muestras en sesiones de conducción, desde el encendido hasta el apagado del motor.

RF-TEL-06. Cada sesión tendrá un resumen con el inicio y el fin, la duración, la distancia, el recorrido, la velocidad media y máxima, las RPM máximas, la temperatura máxima, el consumo y la carga media del motor.

RF-TEL-07. La persona y los talleres autorizados podrán consultar los datos de cada sesión en gráficos por señal y el recorrido en un mapa.

RF-TEL-08. Los datos de cada muestra se conservarán durante un plazo definido, inicialmente 30 días. Los resúmenes de sesión y los eventos se conservarán sin límite.

**Eventos técnicos**

RF-TEL-09. TallTrack calculará valores de referencia de cada señal a partir de las sesiones del propio vehículo que no presenten anomalías. Mientras no haya datos suficientes, usará valores generales.

RF-TEL-10. TallTrack registrará un evento técnico cuando una señal se aparte de su referencia; por ejemplo, temperatura excesiva o RPM o carga del motor altas durante un tiempo prolongado. El evento registrará la fecha, la ubicación y los valores observados.

RF-TEL-11. TallTrack notificará a la persona los eventos técnicos y podrá sugerirle un turno.

**Códigos de falla**

RF-TEL-12. El dispositivo leerá los códigos de falla del vehículo. TallTrack registrará cada código con su descripción, la fecha en que apareció y la fecha en que dejó de estar activo.

RF-TEL-13. TallTrack notificará a la persona cada código de falla nuevo, con una descripción comprensible, y podrá sugerirle un turno.

RF-TEL-14. La aplicación solo leerá los códigos de falla; no permitirá borrarlos.

RF-TEL-15. Un código de falla pasará al historial técnico cuando un taller lo diagnostique en una orden de trabajo (RF-ORD-15).

**Acceso y transferencia**

RF-TEL-16. La Propietaria declarada y las Personas autorizadas podrán consultar las sesiones, los eventos y los códigos de falla del vehículo. Un taller podrá consultarlos, incluidos los datos de cada muestra, si tiene un permiso de consulta que lo incluya.

RF-TEL-17. En una transferencia, el dispositivo se desvinculará y las sesiones, recorridos, ubicaciones y eventos no se transferirán. El kilometraje, el intervalo de mantenimiento y los códigos de falla diagnosticados seguirán asociados al vehículo.

## **5.23 Resumen de requisitos**

| **Módulo**                                               | **Requisitos**                 |
| -------------------------------------------------------- | ------------------------------ |
| Personas y directorio compartido                         | RF-PER-01 a 15                 |
| Cuentas, acceso y verificación                           | RF-CUE-01 a 05                 |
| Identidades duplicadas                                   | RF-IDE-01 a 05                 |
| Talleres                                                 | RF-TAL-01 a 08                 |
| Personal, roles y permisos                               | RF-ROL-01 a 08                 |
| Vehículos                                                | RF-VEH-01 a 12                 |
| Relaciones persona–vehículo y propiedad                  | RF-PRO-01 a 07                 |
| Vinculación de clientes con talleres                     | RF-VIN-01 a 05                 |
| Historial técnico, permisos de consulta y transferencias | RF-HIS-01 a 08                 |
| Disputas                                                 | RF-DIS-01 a 03                 |
| Catálogo de servicios                                    | RF-SER-01 a 10                 |
| Horarios, recursos y capacidad                           | RF-HOR-01 a 03, RF-RSC-01 a 04 |
| Turnos y agenda                                          | RF-TUR-01 a 26                 |
| Recepción y autorización de trabajos                     | RF-REC-01 a 05, RF-AUT-01 a 04 |
| Datos de facturación                                     | RF-FAC-01 a 03                 |
| Notificaciones                                           | RF-NOT-01 a 07                 |
| Repuestos e inventario                                   | RF-INV-01 a 28                 |
| Presupuestos                                             | RF-PRE-01 a 22                 |
| Vencimientos                                             | RF-VTO-01 a 09                 |
| Órdenes de trabajo                                       | RF-ORD-01 a 22                 |
| Kilometraje y mantenimiento                              | RF-MAN-01 a 09                 |
| Telemetría                                               | RF-TEL-01 a 17                 |

## **5.24 Módulos pendientes de definición**

Estos módulos forman parte de la visión, pero todavía no tienen información suficiente para escribir requisitos verificables.

  - > **Administración global.** Comprenderá la revisión de las excepciones de talleres (acceso al directorio suspendido y reclamos), la administración del catálogo global, la revisión de identidades duplicadas, conflictos de identificación y propiedad, y disputas, y la suspensión de talleres (DP-03, DP-04).

  - > **Indicadores y análisis predictivo.** Indicadores sobre intervenciones, repuestos, vehículos, inventario y recursos, y un prototipo de análisis predictivo o detección de anomalías (DP-01).

# **6. Reglas de negocio consolidadas**

RN-01. Una persona puede existir sin cuenta y ser atendida sin ella.

RN-02. Una cuenta activa requiere al menos un medio de contacto verificado.

RN-03. Una persona tiene una única identidad. La fusión automática exige una coincidencia única en un medio verificado y la ausencia de datos contradictorios.

RN-04. Los roles y permisos pertenecen a una relación persona–taller, no a la persona.

RN-05. Propietaria declarada y Persona autorizada son relaciones con un vehículo. Persona de contacto es una relación con una atención concreta y no otorga acceso permanente.

RN-06. La propiedad declarada se considera válida mientras no exista un conflicto y no constituye una verificación legal de titularidad.

RN-07. El historial técnico pertenece al vehículo, se conserva en las transferencias y se mantiene separado de la información personal, financiera y privada del taller.

RN-08. Revocar un permiso, suspender o desvincular una relación no elimina operaciones históricas.

RN-09. Una disputa no elimina la operación ni su evidencia.

RN-10. Un turno no constituye un presupuesto ni una autorización de trabajos.

RN-11. Los cambios en el catálogo de servicios y en los datos de facturación no modifican operaciones históricas.

RN-12. Las advertencias de capacidad o disponibilidad no bloquean al personal autorizado, pero su decisión queda registrada. La persona que solicita un turno no puede aceptarlas.

RN-13. Un conflicto de identificación no bloquea la atención del vehículo presente.

RN-14. Los turnos, presupuestos y órdenes de trabajo no se eliminan: finalizan o se cancelan mediante su estado.

RN-15. Toda persona registrada forma parte del directorio compartido, con o sin cuenta. Fuera de la cartera de cada taller, sus datos se muestran enmascarados hasta que la persona presente confirma su identidad.

RN-16. Todo trabajo se presupuesta, incluido el diagnóstico. Ningún trabajo ni repuesto se ejecuta sin un presupuesto aprobado por la persona, y las ampliaciones también requieren su aprobación.

RN-17. Registrar repuestos presupuestados y usados no exige llevar control de existencias.

RN-18. El consumo de repuestos de un taller solo se analiza junto con el de otros talleres de forma anónima y agregada.

RN-19. La persona ve los precios de un presupuesto, nunca los costos ni la rentabilidad del taller.

RN-20. La licencia de conducir es información privada de su titular; ningún taller puede consultarla.

RN-21. Los datos de conducción (sesiones, recorridos, ubicaciones y eventos) pertenecen a quienes usan el vehículo y no se transfieren con él.

RN-22. Solo las órdenes preventivas definen el próximo mantenimiento; qué mantenimiento corresponde lo decide el taller, y TallTrack no mantiene planes de mantenimiento por modelo.

# **7. Requisitos no funcionales**

RNF-01. **Trazabilidad.** Toda operación relevante, corrección y operación sensible conservará quién la realizó, cuándo y, si corresponde, el motivo.

RNF-02. **Seguridad de credenciales.** Las credenciales y los códigos de verificación se almacenarán protegidos y TallTrack limitará los intentos fallidos de acceso y de verificación.

RNF-03. **Control de acceso.** Cada operación protegida verificará los permisos de la relación persona–taller o de la relación persona–vehículo que corresponda. El directorio compartido solo estará disponible para personal autorizado de talleres activos con acceso al directorio (RF-TAL-05).

RNF-04. **Privacidad.** TallTrack separará la información personal, técnica, financiera, privada del taller y pública, y cada consulta mostrará solo las categorías que el solicitante esté autorizado a ver.

RNF-05. **Atención presencial.** Los procesos presenciales del taller no dependerán de que la persona use TallTrack en ese momento.

RNF-06. **Consistencia.** Las reservas de agenda, capacidad y recursos realizadas al mismo tiempo deberán verificarse contra la misma disponibilidad, de modo que ninguna omita las advertencias que le correspondan.

RNF-07. **Hora local.** Las fechas, horas y plazos de turnos se presentarán en la hora local del taller.

RNF-08. **Ejecución oportuna.** Los recordatorios, vencimientos y plazos de confirmación se procesarán en el momento previsto, aunque ninguna persona esté usando TallTrack.

# **8. Decisiones pendientes**

DP-01. **Alcance.** Qué funcionalidades integran la primera versión y el Proyecto Final, y su prioridad.

DP-02. **Fuente externa de datos vehiculares.** Qué servicio se usará para consultar vehículos por patente. Para ahorrar consultas, solo se usa al resolver conflictos de identificación y antes de una transferencia de propiedad (RF-VEH-04).

DP-03. **Resolución de identidad y propiedad.** Qué evidencia se aceptará y quién resolverá identidades duplicadas. Los conflictos de identificación se resuelven con la fuente externa (RF-VEH-11) y los de propiedad, por acuerdo o con documentación revisada por el Administrador (RF-PRO-07).

DP-04. **Administración global.** Funciones exactas del Administrador global.

DP-05. **Presupuestos.** Si la aprobación parcial por ítem entra en el Proyecto Final y si se registran señas o anticipos (relación con DP-09).

DP-06. **Órdenes de trabajo.** Cómo automatizar el inicio de las tareas, cómo registrar la conformidad de entrega y si el registro del estado del vehículo al ingresar (RF-REC-05) entra en el Proyecto Final.

DP-07. **Inventario.** Método de cálculo de la existencia recomendada; avisos de repuestos faltantes para órdenes y turnos programados; si los costos y precios de cada taller pueden usarse en estadísticas entre talleres; y relación con proveedores. Las reservas dependen además de los estados del presupuesto (DP-05).

DP-08. **Telemetría.** Cómo se calculan los valores de referencia y cuándo se considera que una señal se aparta de ellos; plazo definitivo de conservación de los datos de cada muestra; y fuente de las descripciones de los códigos de falla.

DP-09. **Facturación fiscal.** Si TallTrack emitirá comprobantes fiscales o solo registrará los datos para que el taller facture por fuera.

DP-10. **Privacidad y aspectos legales.** Alcances posibles de los permisos de consulta, uso de la ubicación GPS y validación legal del tratamiento de datos personales, incluido el directorio compartido, que contiene también a personas sin cuenta cargadas por un taller; su consentimiento se da al confirmar su identidad en otro taller (RF-PER-11).

DP-11. **Fuentes externas de vencimientos.** Si se podrán consultar automáticamente la oblea y la prueba hidráulica de GNC, la VTV, la patente o la licencia de conducir. Hoy no hay servicios oficiales disponibles para terceros, por lo que los vencimientos se cargan manualmente.

DP-12. **Conflictos de propiedad con documentación.** Caso de uso para que las partes presenten el título o la cédula y el Administrador resuelva. Propuesta: un nuevo CU-37 Resolver conflicto de propiedad en la iteración 3.

DP-13. **Vinculación automática de una cuenta.** Resuelta (08/10). Cuando, al crear una cuenta, la coincidencia no es única o hay datos contradictorios, la persona recupera el registro indicando un segundo dato que figure en él (DNI o patente de uno de sus vehículos); si no puede, queda separado y marcado como posible duplicado (RF-CUE-05, RF-IDE-05).

DP-14. **Aceptación de la incorporación de personal.** Si la persona debe aceptar para quedar como personal de un taller. Propuesta: si ya tiene cuenta, se la invita y la relación queda Pendiente hasta que acepte; si no tiene cuenta, queda vinculada al activarla.

DP-15. **Quién puede aprobar un presupuesto.** RF-AUT-01 y RF-PRE-17 dicen "la persona" sin definir cuál. Propuesta: puede aprobar cualquier persona que se haga cargo del pago (Propietaria declarada, Persona autorizada o Persona de contacto de la atención), y la autorización registra quién aprobó (RF-AUT-02).

DP-16. **Documento obligatorio.** Si el DNI (o pasaporte) será obligatorio para todas las personas o solo para quien se declara Propietaria de un vehículo. Hoy no lo es, por lo que dos registros de la misma persona sin ningún dato en común (otro teléfono, sin documento y otro vehículo) no pueden detectarse: es un riesgo aceptado hasta que se decida. Propuesta: obligatorio para todas las personas, aceptando DNI o pasaporte, con la regla de que dos personas no pueden tener el mismo documento.

DP-17. **Límites del directorio.** Valores concretos del límite diario inicial de búsquedas, cuánto crece con cada vinculación confirmada y qué se considera uso anómalo (RF-TAL-05). Propuesta: empezar con 10 búsquedas diarias, sumar una por cada vinculación confirmada hasta un máximo, y suspender si en los últimos 7 días menos de la mitad de las búsquedas terminó en una confirmación; ajustar los valores con datos de uso.

# **9. Próximos pasos del análisis**

1.  > Revisar y aprobar este documento.

2.  > Resolver las decisiones pendientes que afectan el alcance del Proyecto Final, empezando por DP-01 y DP-06.

3.  > Priorizar los requisitos como Obligatorio, Deseable, Posible o Descartado.

4.  > Derivar los casos de uso, el modelo de dominio y las demás vistas del análisis. El documento “Borrador de análisis y diseño de TallTrack” puede usarse como insumo, ajustándolo a esta versión aprobada.

# **Anexo A. Equivalencias con la versión anterior**

RF-PER-08 a RF-PER-11 son requisitos nuevos, surgidos del rediseño del directorio compartido. RF-INV-01 a RF-INV-28, RF-AUT-04 y RN-16 a RN-18 son nuevos, surgidos de la definición de repuestos e inventario. RF-PRE-01 a RF-PRE-22, RF-VTO-01 a RF-VTO-09, RF-SER-10, RN-19, RN-20 y DP-11 son nuevos, surgidos de la definición de presupuestos y vencimientos. RF-ORD-01 a RF-ORD-21 y RF-REC-05 son nuevos, surgidos de la definición de órdenes de trabajo. RF-MAN-01 a RF-MAN-09, RF-TEL-01 a RF-TEL-17, RF-ORD-22, RN-21 y RN-22 son nuevos, surgidos de la definición de kilometraje, mantenimiento y telemetría. RF-VEH-11 y RF-VEH-12 son nuevos, surgidos de consultar la fuente externa solo ante conflictos. RF-PRO-07 es nuevo, surgido de definir la resolución de conflictos de propiedad. RF-PER-14 y RF-PER-15 son nuevos, surgidos de evitar duplicados al registrar personas y de la actualización de sus datos. RF-IDE-05 es nuevo, surgido de la resolución de duplicados por la propia persona. RF-TAL-08 es nuevo, surgido de quitar la verificación previa de talleres.

Acciones: **Conservado** (mismo contenido, posiblemente con otro número), **Reformulado** (cambia la redacción o se corrige), **Fusionado** (unido con otros requisitos), **Trasladado** (pasa a otro módulo o a una sección no funcional) y **Eliminado**.

| **Anterior**   | **Nuevo**            | **Acción**                                                  |
| -------------- | -------------------- | ----------------------------------------------------------- |
| RF-PER-01      | RF-PER-01            | Conservado                                                  |
| RF-PER-02      | RF-PER-02            | Reformulado                                                 |
| RF-PER-03      | RF-PER-02, RF-PER-03 | Reformulado                                                 |
| RF-PER-04      | RF-PER-04            | Reformulado                                                 |
| RF-PER-05      | RF-PER-05, RF-PER-06 | Reformulado (cartera propia y búsqueda exacta)              |
| RF-PER-06      | RF-PER-07            | Reformulado (datos enmascarados)                            |
| RF-PER-07      | RF-PER-12            | Reformulado                                                 |
| RF-PER-08      | RF-PER-13            | Reformulado (agrega aviso a la persona)                     |
| RF-CUE-01      | RF-CUE-01, RF-CUE-04 | Reformulado                                                 |
| RF-CUE-02      | RF-CUE-02            | Reformulado                                                 |
| RF-CUE-03      | RF-CUE-03            | Conservado                                                  |
| RF-CUE-04      | RF-CUE-04            | Fusionado                                                   |
| RF-CUE-05      | RF-CUE-05            | Conservado                                                  |
| RF-VIN-01 a 02 | RF-VIN-01            | Fusionado                                                   |
| RF-VIN-03      | RF-TUR-15            | Fusionado                                                   |
| RF-VIN-04      | RF-TUR-16, RN-10     | Reformulado                                                 |
| RF-VIN-05      | RF-HIS-05            | Trasladado                                                  |
| RF-VIN-06      | RF-HIS-04, RF-HIS-06 | Fusionado                                                   |
| RF-VIN-07      | RF-DIS-01            | Fusionado                                                   |
| RF-VIN-08      | RF-PER-01            | Fusionado                                                   |
| RF-VIN-09      | RF-VIN-02            | Reformulado                                                 |
| RF-VIN-10      | RF-PRO-02, RN-06     | Fusionado                                                   |
| RF-VIN-11      | RF-VIN-03            | Conservado                                                  |
| RF-VIN-12      | RF-VIN-04            | Reformulado                                                 |
| RF-VIN-13      | RF-VIN-05            | Conservado                                                  |
| RF-ROL-01      | RF-ROL-01            | Reformulado                                                 |
| RF-ROL-02      | RF-ROL-03            | Fusionado                                                   |
| RF-ROL-03      | RF-ROL-04            | Reformulado                                                 |
| RF-ROL-04      | RF-ROL-06            | Conservado                                                  |
| RF-ROL-05      | RF-ROL-02, RF-ROL-03 | Reformulado                                                 |
| RF-ROL-06 a 07 | RF-ROL-07            | Fusionado                                                   |
| RF-ROL-08      | RF-ROL-04            | Fusionado                                                   |
| RF-ROL-09      | RF-ROL-08            | Conservado                                                  |
| RF-ROL-10      | RNF-01               | Trasladado                                                  |
| RF-IDE-01      | RF-IDE-01            | Reformulado (CUIL reemplazado por DNI)                      |
| RF-IDE-02      | RF-IDE-02, RF-CUE-04 | Reformulado (sin “cuenta provisoria”)                       |
| RF-IDE-03 a 04 | RF-IDE-03            | Fusionado                                                   |
| RF-IDE-05      | RF-IDE-04            | Conservado                                                  |
| RF-VEH-01      | RF-VEH-01            | Fusionado                                                   |
| RF-VEH-02      | RF-VEH-02, RF-VEH-03 | Reformulado                                                 |
| RF-VEH-03      | RF-VEH-03            | Fusionado                                                   |
| RF-VEH-04      | RF-VEH-04            | Conservado                                                  |
| RF-VEH-05      | RF-VEH-01            | Fusionado                                                   |
| RF-VEH-06      | RF-VEH-02            | Reformulado                                                 |
| RF-VEH-07 a 08 | RF-VEH-05            | Fusionado                                                   |
| RF-VEH-09      | RF-VEH-06            | Reformulado                                                 |
| RF-VEH-10      | RF-VEH-08            | Conservado                                                  |
| RF-VEH-11      | RF-VEH-07            | Conservado                                                  |
| RF-VEH-12      | RF-VEH-09            | Conservado                                                  |
| RF-VEH-13      | RF-VEH-10            | Conservado                                                  |
| RF-PRO-01      | RF-PRO-02            | Conservado                                                  |
| RF-PRO-02 a 03 | RN-06                | Trasladado                                                  |
| RF-PRO-04      | RF-PRO-03, RF-PRO-04 | Reformulado                                                 |
| RF-PRO-05      | RF-PRO-04, DP-03     | Fusionado                                                   |
| RF-PRO-06      | RF-PRO-01            | Conservado                                                  |
| RF-PRO-07      | RF-PRO-05            | Fusionado                                                   |
| RF-PRO-08      | RF-PRO-06            | Fusionado                                                   |
| RF-HIS-01      | RF-HIS-01            | Reformulado                                                 |
| RF-HIS-02      | RF-HIS-02, DP-06     | Reformulado (pruebas y garantías pasan a DP-06)             |
| RF-HIS-03      | RF-HIS-03            | Reformulado                                                 |
| RF-ACC-01      | RF-PRO-05            | Fusionado                                                   |
| RF-ACC-02      | RF-PRO-06            | Fusionado                                                   |
| RF-ACC-03      | RF-HIS-04            | Reformulado                                                 |
| RF-ACC-04      | RF-HIS-06            | Conservado                                                  |
| RF-ACC-05 a 06 | RF-HIS-07            | Fusionado                                                   |
| RF-ACC-07      | RF-HIS-08            | Conservado                                                  |
| RF-REC-01      | RF-REC-01            | Reformulado                                                 |
| RF-REC-02      | RF-REC-03            | Reformulado                                                 |
| RF-AUT-01      | RF-AUT-01, RF-AUT-04 | Reformulado (todo trabajo requiere un presupuesto aprobado) |
| RF-AUT-02      | RF-AUT-02            | Conservado                                                  |
| RF-AUT-03      | RF-AUT-03, RF-INV-15 | Reformulado (ampliación del presupuesto)                    |
| RF-DIS-01      | RF-DIS-01            | Fusionado                                                   |
| RF-DIS-02      | RF-DIS-02            | Conservado                                                  |
| RF-DIS-03      | RF-DIS-03            | Conservado                                                  |
| RF-FAC-01 a 02 | RF-FAC-01            | Fusionado                                                   |
| RF-FAC-03      | RF-FAC-02            | Conservado                                                  |
| RF-FAC-04      | RF-FAC-03            | Reformulado                                                 |
| RF-TAL-01      | RF-TAL-01            | Conservado                                                  |
| RF-TAL-02 a 03 | RF-TAL-02            | Fusionado                                                   |
| RF-TAL-04      | RF-TAL-04            | Conservado                                                  |
| RF-TAL-05      | RF-TAL-05            | Reformulado                                                 |
| RF-TAL-06      | RF-TAL-03            | Conservado                                                  |
| RF-TAL-07      | RF-ROL-02            | Fusionado                                                   |
| RF-TAL-08      | RF-TAL-07            | Conservado                                                  |
| RF-TAL-09      | RF-ROL-04            | Fusionado                                                   |
| RF-TAL-10      | RF-TAL-06            | Conservado                                                  |
| RF-HOR-01 a 02 | RF-HOR-01            | Fusionado                                                   |
| RF-HOR-03      | RF-HOR-02            | Reformulado                                                 |
| RF-HOR-04      | RF-RSC-03            | Fusionado                                                   |
| RF-RSC-01 a 02 | RF-RSC-01            | Fusionado                                                   |
| RF-RSC-03      | RF-RSC-02            | Conservado                                                  |
| RF-RSC-04      | RF-RSC-03            | Fusionado                                                   |
| RF-RSC-05      | RF-SER-07            | Fusionado                                                   |
| RF-RSC-06 a 07 | RF-RSC-04            | Fusionado                                                   |
| RF-CAT-01 a 02 | RF-SER-01            | Fusionado                                                   |
| RF-SER-01 a 02 | RF-SER-02            | Fusionado                                                   |
| RF-SER-03      | RF-SER-03            | Conservado                                                  |
| RF-SER-04      | RF-ROL-05            | Trasladado                                                  |
| RF-SER-05 a 06 | RF-SER-04            | Fusionado                                                   |
| RF-SER-07      | RF-SER-05            | Conservado                                                  |
| RF-SER-08      | RF-SER-06            | Conservado                                                  |
| RF-SER-09 a 10 | RF-SER-07            | Fusionado                                                   |
| RF-SER-11      | RF-TUR-03            | Fusionado                                                   |
| RF-SER-12      | RF-SER-08            | Reformulado                                                 |
| RF-SER-13      | RN-11                | Trasladado                                                  |
| RF-SER-14      | RF-SER-09            | Conservado                                                  |
| RF-TUR-01      | RF-TUR-01            | Fusionado (origen por recomendación pasa a 5.24)            |
| RF-TUR-02      | RF-TUR-01            | Fusionado                                                   |
| RF-TUR-03 a 04 | RF-TUR-02            | Fusionado                                                   |
| RF-TUR-05      | RF-VIN-02, RF-VIN-03 | Eliminado (duplicado)                                       |
| RF-TUR-06 a 07 | 5.24, DP-08          | Trasladado                                                  |
| RF-TUR-08      | RF-TUR-03            | Fusionado                                                   |
| RF-TUR-09      | RF-TUR-04            | Fusionado                                                   |
| RF-TUR-10      | RF-TUR-05            | Conservado                                                  |
| RF-TUR-11      | RF-SER-08, RN-11     | Fusionado                                                   |
| RF-TUR-12      | RF-SER-04, RN-10     | Fusionado                                                   |
| RF-TUR-13      | RF-TUR-04            | Fusionado                                                   |
| RF-TUR-14      | RF-TUR-06            | Reformulado                                                 |
| RF-TUR-15      | —                    | Eliminado (transiciones expresadas en RF-TUR-06 a 22)       |
| RF-TUR-16 a 17 | RF-TUR-07            | Fusionado                                                   |
| RF-TUR-18      | RF-TUR-07, RN-14     | Fusionado                                                   |
| RF-TUR-19      | RF-TUR-15            | Fusionado                                                   |
| RF-TUR-20 a 21 | RF-TUR-08            | Fusionado                                                   |
| RF-TUR-22 a 23 | RF-TUR-09            | Fusionado                                                   |
| RF-TUR-24      | RF-TUR-15            | Fusionado                                                   |
| RF-TUR-25 a 26 | RF-TUR-10            | Fusionado                                                   |
| RF-TUR-27      | RF-TUR-12            | Fusionado                                                   |
| RF-TUR-28      | RF-TUR-11            | Fusionado                                                   |
| RF-TUR-29      | RF-TUR-11            | Reformulado (estimación inicial ajustable)                  |
| RF-TUR-30      | RF-TUR-11            | Fusionado                                                   |
| RF-TUR-31 a 32 | RF-TUR-25            | Fusionado                                                   |
| RF-TUR-33      | RF-TUR-14            | Reformulado (advertencia de stock pasa a DP-07)             |
| RF-TUR-34      | RF-RSC-04            | Fusionado                                                   |
| RF-TUR-35      | RF-TUR-12            | Fusionado                                                   |
| RF-TUR-36      | RF-TUR-13, RF-SER-09 | Reformulado                                                 |
| RF-TUR-37      | RF-REC-02            | Trasladado                                                  |
| RF-TUR-38 a 39 | RF-TUR-18            | Fusionado                                                   |
| RF-TUR-40      | RF-TUR-19            | Conservado                                                  |
| RF-TUR-41 a 42 | RF-TUR-20            | Fusionado                                                   |
| RF-TUR-43      | RF-TUR-15            | Fusionado                                                   |
| RF-TUR-44      | RF-TUR-21            | Reformulado                                                 |
| RF-TUR-45      | RF-TUR-22            | Conservado                                                  |
| RF-TUR-46      | RF-TUR-23            | Reformulado (visibilidad limitada, sin sanciones)           |
| RF-TUR-47      | RF-TUR-25            | Fusionado                                                   |
| RF-TUR-48      | RN-10                | Trasladado                                                  |
| RF-TUR-49      | RF-TUR-26            | Fusionado                                                   |
| RF-TUR-50      | RF-TUR-26, RF-REC-04 | Reformulado (sin creación automática de orden)              |
| RF-TUR-51      | RF-REC-04, DP-06     | Eliminado (depende de órdenes de trabajo)                   |
| RF-TUR-52      | RF-AUT-01, DP-06     | Eliminado (depende de órdenes de trabajo)                   |
| RF-TUR-53      | RF-REC-04, DP-06     | Eliminado (depende de órdenes de trabajo)                   |
| RF-TUR-54      | RN-10                | Trasladado                                                  |
| RF-AGE-01 a 02 | RF-RSC-03            | Fusionado                                                   |
| RF-AGE-03      | RF-HOR-03            | Trasladado                                                  |
| RF-AGE-04 a 07 | RF-TUR-24            | Fusionado                                                   |
| RF-NOT-01      | RF-NOT-01            | Reformulado                                                 |
| RF-NOT-02      | RF-NOT-02            | Fusionado                                                   |
| RF-NOT-03      | RF-VIN-04            | Fusionado                                                   |
| RF-NOT-04      | RF-NOT-03            | Conservado                                                  |
| RF-NOT-05 a 06 | RF-NOT-02            | Fusionado                                                   |
| RF-NOT-07      | RF-NOT-04            | Conservado                                                  |
| RF-NOT-08      | RF-NOT-05            | Conservado                                                  |
| RF-NOT-09      | RF-NOT-06            | Conservado                                                  |
| RF-NOT-10      | RF-NOT-07            | Reformulado (destinatario persona o taller)                 |
| RNF-01         | RNF-01               | Fusionado (con RF-ROL-10)                                   |
| RNF-02         | RNF-02               | Reformulado                                                 |
| RNF-03         | RNF-03               | Reformulado                                                 |
| RNF-04         | RNF-05               | Conservado                                                  |
| RNF-05         | RNF-04               | Reformulado                                                 |
| RNF-06         | RNF-06               | Reformulado                                                 |
| RNF-07         | RNF-07               | Conservado                                                  |
| RNF-08         | RNF-08               | Conservado                                                  |
