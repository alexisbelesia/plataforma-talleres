<!-- Convertido desde PDF: CU-35 Registrar datos de facturación.pdf -->

CU-35 Registrar datos de facturación

 Actor principal                                Persona

 Objetivo                                       Guardar los datos para emitir comprobantes.

 Módulo                                         Facturación

 Iteración                                      3

 Nivel de detalle                               Breve

 Vista del modelo de dominio                    MD-2 Personas, talleres y vehículos

 Votos del equipo                               Core 6 · PF 6 · Futuro 3


Descripción breve

La persona registra nombre o razón social, DNI o CUIT, condición fiscal, domicilio fiscal y correo. Son opcionales,
privados y se copian en cada operación donde se usan.


Reglas y notas

      DP-09: facturación fiscal fuera de alcance por ahora.


Requisitos que cubre

      RF-FAC-01. Una persona podrá registrar datos personales o comerciales para la emisión de comprobantes:
      nombre o razón social, DNI o CUIT, condición fiscal, domicilio fiscal y correo de recepción.
      RF-FAC-02. Los datos de facturación serán opcionales, no formarán parte del directorio compartido y solo
      estarán disponibles en las operaciones en que se usen o autoricen.
      RF-FAC-03. Cuando se usen datos de facturación en una operación, TallTrack conservará una copia para
      que los cambios posteriores no alteren los registros anteriores.


Diagrama




Fuente: CU-35_diagrama.puml .
