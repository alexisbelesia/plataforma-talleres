<!-- Convertido desde PDF: CU-31 Transferir propiedad.pdf -->

CU-31 Transferir propiedad

 Actor principal                          Propietaria declarada / Persona solicitante

 Objetivo                                 Pasar la propiedad declarada del vehículo a otra persona.

 Módulo                                   Propiedad

 Iteración                                3

 Nivel de detalle                         Breve

 Vista del modelo de dominio              MD-2 Personas, talleres y vehículos

 Votos del equipo                         Core 10 · PF 4 · Futuro 1


Descripción breve

La transferencia puede iniciarla la Propietaria declarada, ofreciéndola a una destinataria, o una persona que se la
solicita (por ejemplo, desde un reclamo de propiedad en CU-22). En ambos casos decide la Propietaria: si acepta,
la transferencia se completa cuando la destinataria la confirma desde una cuenta activa; si la rechaza, no hay
cambios (y si venía de un reclamo, el conflicto sigue abierto). El historial, el kilometraje, el intervalo, los
vencimientos del vehículo y los códigos diagnosticados siguen con el vehículo; el seguro, los datos privados y la
telemetría no, y el dispositivo se desvincula.


Reglas y notas

      Bloqueada si hay conflicto de propiedad (RF-PRO-04), salvo cuando la transferencia es justamente la que
      resuelve ese conflicto por acuerdo (RF-PRO-07).
      Quien decide es siempre la Propietaria declarada, aunque la inicie otra persona (RF-HIS-07).
      Si el vehículo tiene identidad pendiente, se valida antes con la fuente externa; si no coincide, se abre un
      conflicto (CU-34) y la transferencia espera (RF-VEH-12).


Requisitos que cubre

      RF-HIS-07. La transferencia de la propiedad declarada podrá iniciarla la Propietaria declarada, ofreciéndola
      a otra persona, o una persona que se la solicite. En ambos casos decide la Propietaria declarada, y la
      transferencia se completará cuando las dos partes la confirmen, la destinataria desde una cuenta activa.
      RF-HIS-08. Después de una transferencia, el historial técnico seguirá asociado al vehículo, sin información
      privada de las propietarias anteriores.
      RF-VTO-09. En una transferencia, los vencimientos de oblea, prueba hidráulica, VTV y patente seguirán
      asociados al vehículo; los datos del seguro no se transferirán.
      RF-TEL-17. En una transferencia, el dispositivo se desvinculará y las sesiones, recorridos, ubicaciones y
      eventos no se transferirán. El kilometraje, el intervalo de mantenimiento y los códigos de falla
      diagnosticados seguirán asociados al vehículo.
      RF-VEH-12. Antes de una transferencia de propiedad, si el vehículo tiene identidad pendiente, TallTrack lo
      validará con la fuente externa. Si los datos no coinciden, se abrirá un conflicto de identificación y la
     transferencia quedará en espera hasta su resolución.


Diagrama




Fuente: CU-31_diagrama.puml .
