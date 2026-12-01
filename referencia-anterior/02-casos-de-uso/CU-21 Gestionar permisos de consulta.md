<!-- Convertido desde PDF: CU-21 Gestionar permisos de consulta.pdf -->

CU-21 Gestionar permisos de consulta

 Actor principal             Propietaria declarada

 Actores secundarios         Taller o Persona autorizada (que recibe o solicita el permiso)

 Objetivo                    Que la Propietaria decida quién más puede ver la información del vehículo y con qué
                             alcance.

 Precondiciones              La persona es Propietaria declarada del vehículo.

 Postcondiciones             El permiso queda otorgado, revocado o rechazado, con su alcance y fechas, y se notifica a
                             quien corresponda.

 Módulo                      Historial

 Iteración                   2

 Nivel de detalle            Completo

 Vista del modelo de         MD-2 Personas, talleres y vehículos
 dominio

 Votos del equipo            Core 7 · PF 2 · Futuro 1


Flujo principal

   1. La Propietaria abre los permisos de consulta del vehículo.
   2. El sistema muestra los permisos vigentes, con su alcance, y las solicitudes pendientes.
   3. La Propietaria otorga un permiso por iniciativa propia a un taller o a una Persona autorizada, eligiendo el
      alcance (RF-HIS-04; DP-10).
   4. El sistema registra el permiso con su fecha y lo notifica a quien lo recibe.


Flujos alternativos

      3a. Responde una solicitud llegada desde CU-20: la acepta, definiendo el alcance, o la rechaza. El
      sistema notifica la respuesta a quien la pidió.
      3b. Revoca un permiso vigente: el sistema registra la fecha de revocación y lo notifica. Quien lo tenía
      pierde el acceso adicional, pero conserva las órdenes que generó o en las que participó (RF-HIS-06).


Reglas y notas

      Revocar no quita a talleres ni a Personas autorizadas el acceso a sus propias órdenes (RF-HIS-06).
      Revocar un permiso no elimina operaciones históricas (RN-08).
      DP-10: alcances posibles de los permisos.


Requisitos que cubre
     RF-HIS-04. La Propietaria declarada podrá otorgar y revocar permisos de consulta a personas o talleres,
     indicando el alcance de cada permiso.
     RF-HIS-06. Revocar un permiso de consulta no quitará al taller ni a la Persona autorizada el acceso a las
     órdenes de trabajo que generó o en las que participó.


Diagrama




Fuente: CU-21_diagrama.puml .
