<!-- Convertido desde PDF: CU-11 Crear cuenta.pdf -->

CU-11 Crear cuenta

 Actor principal         Persona

 Actores secundarios     Servicio de mensajería (código al teléfono o correo)

 Objetivo                Que una persona tenga su propia cuenta y recupere lo que los talleres ya cargaron de ella, sin
                         quedarse con registros de otra persona.

 Precondiciones          La persona no tiene cuenta.

 Postcondiciones         La cuenta queda activa con al menos un medio verificado, vinculada a los registros que le
                         pertenecen; los dudosos quedan separados y marcados como posible duplicado.

 Módulo                  Cuentas

 Iteración               1

 Nivel de detalle        Completo

 Vista del modelo de     MD-2 Personas, talleres y vehículos
 dominio

 Votos del equipo        Core 22 · PF 3


Flujo principal

   1. La persona elige crear su cuenta e ingresa nombre, apellido y un teléfono o correo (RF-CUE-01).
   2. El sistema envía un código a ese medio; la persona lo ingresa y la cuenta queda activa con ese medio
      verificado (RF-CUE-02).
   3. El sistema busca personas registradas por talleres con ese mismo medio (RF-IDE-01).
   4. Hay una sola coincidencia y no hay datos contradictorios: el sistema vincula la cuenta con ese registro y los
      unifica (RF-CUE-04, RF-IDE-02).
   5. La persona ve sus vehículos y lo que los talleres le hicieron, según sus permisos.


Flujos alternativos

      2a. El código no llega o la persona no lo ingresa: la cuenta no se activa; puede pedir otro código o
      cambiar el medio.
      3a. No hay coincidencias: la cuenta queda activa sin registros previos.
      4a. La coincidencia no es única o hay datos contradictorios: la cuenta se usa igual. El sistema muestra
      los registros enmascarados y, para recuperar cada uno, pide un segundo dato que figure en él: DNI o
      patente de uno de sus vehículos (RF-CUE-05, RF-IDE-05). Si lo da, se unifica (extiende a CU-33).
      4b. No sabe el segundo dato: el registro queda separado y marcado como posible duplicado; se resuelve
      más adelante (CU-33).


Reglas y notas
     Ejemplo sin conflicto. El Taller Pérez registró a Juan Gómez, tel. 3329-555111, DNI 30.123.456 con su Gol
     AB123CD. Un mes después Juan crea su cuenta y verifica ese teléfono: el sistema lo vincula y Juan ya ve
     su Gol y el trabajo que le hicieron.
     Ejemplo con conflicto (número reasignado). Juan cambió de número y la empresa le dio el 3329-555111
     a Pedro. Pedro crea su cuenta con ese teléfono y confirma el código, porque el teléfono es suyo. El sistema
     encuentra el registro de Juan pero, como el nombre no coincide, no lo vincula solo: le muestra "J*** G***, 1
     vehículo" y le pide la patente o el DNI. Pedro no los sabe, así que no puede quedarse con el Gol de Juan.
     El código prueba que hoy tiene el teléfono, no que el registro viejo sea suyo.
     Ejemplo con conflicto (teléfono compartido). El taller tiene el teléfono cargado a nombre de María López
     (era el de la esposa). Juan crea su cuenta con ese teléfono: ve "M*** L***, 1 vehículo", se da cuenta de que
     no es él y no lo reclama. El registro de María queda separado y marcado, y se resuelve cuando ella
     confirme un código o cree su cuenta.
     Solo un medio verificado sirve para recuperar acceso u operaciones sensibles (RF-CUE-03).


Requisitos que cubre

     RF-CUE-01. TallTrack permitirá que una persona cree su propia cuenta.
     RF-CUE-02. La cuenta quedará activa cuando la persona verifique al menos un medio de contacto: un
     teléfono mediante un código o un correo mediante un código o enlace.
     RF-CUE-03. Solo un medio de contacto verificado podrá usarse para recuperar el acceso, confirmar la
     identidad o realizar operaciones sensibles.
     RF-CUE-04. Al activarse una cuenta, TallTrack la vinculará automáticamente con las personas registradas
     por talleres que tengan el mismo medio de contacto verificado y no presenten datos contradictorios, y
     unificará esos registros.
     RF-CUE-05. Si la coincidencia no es única o hay datos contradictorios, la cuenta podrá usarse igual. Para
     recuperar esos registros, la persona deberá indicar un segundo dato que figure en ellos, distinto del medio
     verificado: el DNI o la patente de uno de sus vehículos. Si no puede, los registros quedarán separados y
     marcados como posible duplicado (RF-IDE-01).


Diagrama




Fuente: CU-11_diagrama.puml .
