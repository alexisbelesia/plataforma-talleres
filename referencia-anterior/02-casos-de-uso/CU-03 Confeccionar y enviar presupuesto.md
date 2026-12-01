<!-- Convertido desde PDF: CU-03 Confeccionar y enviar presupuesto.pdf -->

CU-03 Confeccionar y enviar presupuesto

 Actor principal          Asesor de servicios

 Actores secundarios      Persona (recibe el presupuesto)

 Objetivo                 Armar el presupuesto de diagnóstico o de reparación y hacerlo llegar a la persona para que lo
                          apruebe.

 Precondiciones           El asesor tiene permiso para presupuestar (RF-PRE-20). Existen la persona y el vehículo
                          (normalmente desde una orden abierta en CU-01).

 Postcondiciones          Existe un presupuesto Enviado, con su versión, plazo de validez y registro de cada envío
                          (fecha y medio).

 Módulo                   Presupuestos

 Iteración                1

 Nivel de detalle         Completo

 Vista del modelo de      MD-1 Atención
 dominio

 Votos del equipo         Core 56 · PF 11 · Futuro 1 · Descartar 1 · No lo entiendo 2


Flujo principal

   1. El asesor crea un presupuesto para la persona y el vehículo (o desde la orden de trabajo).
   2. El asesor agrega servicios del catálogo (plantillas genéricas); el sistema los expande en ítems de mano de
      obra (duración estimada × valor hora) y de repuestos: cada tipo de repuesto sugerido se resuelve en el
      artículo que corresponde al vehículo, según su aplicación y lo usado antes en el mismo modelo (RF-PRE-
      03, RF-INV-09). También puede agregar ítems sueltos.
   3. El asesor ajusta cantidades, horas y precios, agrega repuestos o insumos sueltos y elige mano de obra por
      horas o monto fijo. La mano de obra que no viene de un servicio se clasifica en una categoría del catálogo
      global (RF-PRE-04).
   4. El sistema guarda una copia de cada servicio aplicado y del costo y precio de cada artículo (RF-SER-08,
      RF-INV-13).
   5. El sistema calcula subtotales de mano de obra y de repuestos e insumos, y el total.
   6. El asesor agrega observaciones para la persona y notas internas, y confirma el plazo de validez.
   7. El asesor envía el presupuesto por la aplicación, correo o WhatsApp.
   8. El sistema pasa el presupuesto a Enviado, registra fecha y medio y, si es externo, incluye un enlace para
      responder.


Flujos alternativos

      1a. Primero hay que diagnosticar: el presupuesto es de diagnóstico, con la cantidad de horas que define
      el taller (RF-PRE-08).
      3a. El repuesto no existe en el catálogo: el asesor lo crea indicando solo tipo y descripción (RF-INV-08).
    7a. La persona lo quiere en papel: el sistema genera un documento imprimible (RF-PRE-19).
    8a. Se modifica un presupuesto ya enviado: se genera una nueva versión y la anterior queda sin efecto y
    conservada (RF-PRE-10).
    8b. El presupuesto venció: puede reactivarse como nueva versión en Borrador (RF-PRE-12).
    8c. El taller lo cancela antes de la aprobación: indica el motivo (RF-PRE-13).


Reglas y notas

    La persona ve precios, nunca costos ni rentabilidad (RN-19).
    Todo trabajo se presupuesta, incluido el diagnóstico (RN-16).


Requisitos que cubre

    RF-PRE-01. El taller podrá confeccionar presupuestos para una persona y un vehículo, con ítems de mano
    de obra y de repuestos e insumos, cargados de forma individual o a partir de servicios de su catálogo.
    RF-PRE-02. El taller configurará un valor hora general para la mano de obra, que podrá ajustar por servicio.
    RF-PRE-03. Al incorporar un servicio, TallTrack agregará su mano de obra, calculada con su duración
    estimada y el valor hora correspondiente, y sus repuestos sugeridos (RF-SER-07). El personal podrá
    modificar cantidades, horas y precios de cada ítem.
    RF-PRE-04. La mano de obra podrá presupuestarse por horas o como monto fijo. La mano de obra que no
    provenga de un servicio indicará una categoría del catálogo global de servicios.
    RF-PRE-05. El presupuesto mostrará los subtotales de mano de obra y de repuestos e insumos, y el total.
    La persona verá los precios, nunca los costos ni la rentabilidad del taller.
    RF-PRE-06. El presupuesto podrá incluir observaciones visibles para la persona y notas internas visibles
    solo para el taller.
    RF-PRE-07. El taller configurará un plazo de validez general para sus presupuestos, que podrá modificarse
    en cada presupuesto.
    RF-PRE-08. Cuando primero sea necesario diagnosticar, el taller confeccionará un presupuesto de
    diagnóstico con la cantidad de horas que defina. Si el diagnóstico requiere más tiempo, esas horas podrán
    ampliarse.
    RF-PRE-10. Modificar un presupuesto enviado generará una nueva versión. La versión anterior quedará sin
    efecto y se conservará.
    RF-PRE-12. Un presupuesto vencido podrá reactivarse como una nueva versión en Borrador, que el taller
    podrá modificar y volver a enviar.
    RF-PRE-13. El taller podrá cancelar un presupuesto no aprobado indicando el motivo.
    RF-PRE-15. El taller podrá enviar un presupuesto por la aplicación, por correo o por WhatsApp. TallTrack
    registrará la fecha y el medio de cada envío.
    RF-PRE-16. Cuando se envíe por un medio externo, el presupuesto incluirá un enlace para consultarlo y
    responderlo. Antes de aprobar o rechazar, la persona deberá confirmar su identidad con un código enviado
    a su medio de contacto.
    RF-PRE-19. El taller podrá generar un documento imprimible del presupuesto.
    RF-PRE-20. Podrán confeccionar y enviar presupuestos el Responsable del Taller, el Asesor de Servicios y
    quienes tengan ese permiso.
    RF-SER-08. Al incorporar un servicio a un turno, presupuesto u orden de trabajo, TallTrack conservará una
    copia de sus datos como servicio aplicado.
     RF-INV-08. Al presupuestar o registrar un repuesto, el personal podrá elegir un artículo existente o crearlo
     en el momento indicando solo su tipo y una descripción.
     RF-INV-09. TallTrack sugerirá artículos a partir del servicio aplicado (RF-SER-07), de los usados antes en
     vehículos del mismo modelo y de los más usados por el taller.
     RF-INV-13. Al incorporar un artículo a un presupuesto u orden de trabajo, TallTrack conservará una copia de
     su costo y precio en ese momento. Los cambios posteriores del artículo no modificarán presupuestos ni
     órdenes existentes.


Diagrama




Fuente: CU-03_diagrama.puml .
