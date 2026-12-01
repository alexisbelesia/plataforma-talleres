<!-- Convertido desde PDF: CU-13 Gestionar personal y roles.pdf -->

CU-13 Gestionar personal y roles

 Actor principal                              Responsable del taller

 Objetivo                                     Incorporar al personal y asignarle roles y permisos.

 Módulo                                       Roles

 Iteración                                    1

 Nivel de detalle                             Breve

 Vista del modelo de dominio                  MD-2 Personas, talleres y vehículos

 Votos del equipo                             Core 24 · PF 1 · Futuro 6 · No lo entiendo 3


Descripción breve

El Responsable invita o registra a una persona como personal del taller, le asigna uno o más roles (Responsable,
Asesor, Técnico) y permisos adicionales. Puede suspender o desvincular una relación sin borrar la cuenta ni sus
acciones. Siempre debe quedar al menos un Responsable activo.


Reglas y notas

      Los permisos pertenecen a la relación persona–taller (RN-04).
      Por qué los roles dependen de la relación y no de la persona. La Guía Back asigna un rol fijo a cada
      empleado y supone un solo taller. Funciona para el caso más simple, pero no para situaciones reales que
      nuestros requisitos contemplan. Ejemplo: Juan es Técnico en el Taller A y los sábados es Responsable en
      su propio Taller B. Con un rol por persona, Juan necesitaría dos cuentas o sería Responsable también en el
      Taller A; y si lo desvinculan del Taller A, perdería el acceso a todo. Con roles por relación persona–taller
      (RN-04), Juan tiene una sola identidad, un rol distinto en cada taller, y desvincularlo de uno no afecta al
      otro.
      Criterio: partimos del problema (cómo trabajan las personas en los talleres) y de ahí sale la solución; no
      adaptamos el problema a una solución ya armada.


Pendiente de decisión

      DP-14 — ¿La incorporación de personal requiere que la persona acepte? Hoy "invita o registra" permite
      vincular a alguien a un taller sin su consentimiento. Propuesta: si la persona ya tiene cuenta, el
      Responsable la invita y la relación queda Pendiente hasta que acepte; si no tiene cuenta, se la registra y
      queda vinculada cuando activa la cuenta.


Requisitos que cubre

      RF-ROL-01. Una persona conservará una única identidad aunque tenga vehículos, trabaje en uno o varios
      talleres o sea cliente de otros.
     RF-ROL-02. La participación de una persona en un taller se registrará como una relación persona–taller de
     personal o de cliente. Una persona podrá tener relaciones simultáneas o sucesivas con distintos talleres.
     RF-ROL-03. Los roles Responsable del Taller, Asesor de Servicios y Técnico de Taller se asignarán dentro
     de cada relación persona–taller de personal. Una relación podrá tener uno o más roles.
     RF-ROL-04. TallTrack definirá los permisos de cada rol:
     RF-ROL-05. El Responsable del Taller podrá conceder a otras personas del taller permisos específicos
     adicionales, como la administración del catálogo.
     RF-ROL-06. Cada taller deberá conservar al menos una relación persona–taller activa con el rol
     Responsable del Taller.
     RF-ROL-07. Una relación persona–taller podrá estar Activa, Suspendida o Desvinculada. La suspensión y
     la desvinculación quitarán el acceso al taller sin eliminar la cuenta ni las acciones realizadas.


Diagrama




Fuente: CU-13_diagrama.puml .
