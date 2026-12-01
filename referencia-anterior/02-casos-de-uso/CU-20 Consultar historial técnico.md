<!-- Convertido desde PDF: CU-20 Consultar historial técnico.pdf -->

CU-20 Consultar historial técnico

 Actor principal              Persona / Personal del taller

 Objetivo                     Ver las intervenciones documentadas de un vehículo, según lo que cada actor tiene
                              habilitado.

 Precondiciones               El actor inició sesión. El vehículo tiene intervenciones de órdenes de trabajo finalizadas
                              (RF-HIS-01).

 Postcondiciones              El actor vio solo lo que tiene habilitado, o quedó enviada una solicitud de permiso de
                              consulta.

 Módulo                       Historial

 Iteración                    2

 Nivel de detalle             Completo

 Vista del modelo de          MD-2 Personas, talleres y vehículos
 dominio

 Votos del equipo             Core 15 · PF 3 · Futuro 2


Flujo principal

   1. El actor elige el vehículo.
   2. El sistema determina qué puede ver: la Propietaria declarada, el historial completo (RF-PRO-05); una
      Persona autorizada, las órdenes en las que participó (RF-PRO-06); un taller, las órdenes que él generó; y
      cualquiera con un permiso de consulta, además lo que ese permiso habilite (RF-HIS-05).
   3. El sistema muestra la lista de intervenciones habilitadas, sin datos personales, precios ni información
      privada de otros talleres (RF-HIS-03).
   4. El actor abre el detalle de una intervención: fechas, kilometraje, motivo, diagnóstico, tareas, repuestos,
      códigos de falla y recomendaciones.


Flujos alternativos

      2a. El actor quiere ver más de lo que tiene habilitado (por ejemplo, el historial completo): solicita un
      permiso de consulta a la Propietaria declarada (extiende a CU-21). Hasta que ella responda, sigue viendo
      solo lo suyo.
      2b. El vehículo no tiene intervenciones visibles para el actor: el sistema lo informa y ofrece solicitar un
      permiso (como en 2a).


Reglas y notas

      El historial pertenece al vehículo y sigue con él en las transferencias (RN-07).
      Una Intervención es el resumen compartible de una orden finalizada (ver MD-2).


Requisitos que cubre
     RF-HIS-03. El historial técnico compartido excluirá la información personal, financiera y privada del taller.
     RF-HIS-05. Para consultar información de un vehículo que no sea pública ni haya sido generada por él o en
     la que no haya participado, un taller o una Persona autorizada necesitarán un permiso de consulta, que
     podrán solicitar a la Propietaria declarada.
     RF-PRO-05. La Propietaria declarada podrá consultar el historial técnico completo del vehículo, administrar
     las personas autorizadas y los permisos de consulta, y transferir la propiedad declarada.
     RF-PRO-06. La Persona autorizada podrá presentar el vehículo en un taller, consultar las órdenes de
     trabajo en las que participó y usar las demás funciones que la Propietaria declarada le habilite.


Diagrama




Fuente: CU-20_diagrama.puml .
