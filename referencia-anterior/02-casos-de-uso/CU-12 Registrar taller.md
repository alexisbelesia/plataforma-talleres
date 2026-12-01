<!-- Convertido desde PDF: CU-12 Registrar taller.pdf -->

CU-12 Registrar taller

 Actor principal          Persona con cuenta

 Actores secundarios      Servicio de mensajería (código al teléfono y, opcionalmente, al correo del taller)

 Objetivo                 Que un taller empiece a usar TallTrack en minutos, sin esperar una aprobación, sin abrir la
                          puerta a que alguien cree un taller falso para sacar datos del directorio.

 Precondiciones           La persona tiene una cuenta activa (CU-11).

 Postcondiciones          El taller queda Activo, con la persona como Responsable del Taller y con acceso al directorio
                          con el límite diario inicial (RF-TAL-05).

 Módulo                   Talleres

 Iteración                1

 Nivel de detalle         Completo

 Vista del modelo de      MD-2 Personas, talleres y vehículos
 dominio

 Votos del equipo         Core 24 · PF 4 · Futuro 1 · No lo entiendo 1


Flujo principal

   1. La persona elige registrar un taller.
   2. Ingresa el nombre comercial, la ubicación física y el teléfono del taller, que puede ser el mismo de su
      cuenta; opcionalmente, el correo del taller (RF-TAL-02).
   3. El sistema envía un código a ese teléfono y la persona lo ingresa. Si cargó un correo, también se le envía
      un código.
   4. El sistema crea el taller en estado Activo y vincula a la persona como Responsable del Taller (RF-TAL-01,
      RF-TAL-04).
   5. El sistema le habilita el acceso al directorio con el límite diario inicial de búsquedas (RF-TAL-05) y le
      muestra qué datos puede completar después: descripción, CUIT, canales de atención e información pública
      (RF-TAL-07).


Flujos alternativos

      2a. Tiene otro local: lo registra como otro taller, con su propia agenda, personal y capacidad (RF-TAL-03).
      3a. El código no llega o la persona no lo ingresa: el taller queda en Borrador con los datos cargados;
      puede pedir otro código más tarde o corregir el teléfono.
      3b. El teléfono del taller es el mismo de su cuenta, ya verificado: no se pide otro código.
      3c. El código del correo no se confirma: el taller queda Activo igual y el correo queda sin verificar hasta
      que lo confirme.


Reglas y notas
    Por qué no hay verificación previa: un Administrador revisando cada alta sería una traba para que los
    talleres empiecen a usar TallTrack y un cuello de botella para el equipo. En su lugar, el directorio se protege
    por el uso: un taller nuevo tiene pocas búsquedas por día, el límite crece con cada vinculación que la
    persona confirma, y si muchas búsquedas no terminan en una confirmación el acceso se suspende solo
    (RF-TAL-05).
    Por qué alcanza: aun buscando, un taller falso solo ve datos enmascarados; para ver datos completos la
    persona presente tiene que confirmar su identidad (RF-PER-07, RF-PER-08). El límite evita que junte
    muchos datos enmascarados.
    Ejemplo: un taller nuevo puede hacer 10 búsquedas por día. Si atiende a 8 clientes que confirman, al mes
    puede buscar más. Si hace 10 búsquedas por día y nadie confirma, se le suspende el acceso al directorio,
    sigue operando con su cartera y el Administrador revisa el caso (CU-36). Los valores concretos están en
    DP-17.
    El alta del personal es CU-13.


Pendiente de decisión

    DP-17 — Faltan los valores concretos del límite: búsquedas diarias iniciales, cuánto crece con cada
    vinculación confirmada y qué se considera uso anómalo. Propuesta: 10 búsquedas diarias, +1 por
    vinculación confirmada hasta un máximo, y suspender si en 7 días menos de la mitad de las búsquedas
    terminó en confirmación; ajustar con datos de uso.


Requisitos que cubre

    RF-TAL-01. Una persona con cuenta activa podrá registrar un taller y quedará vinculada a él como
    Responsable del Taller.
    RF-TAL-02. Para registrar un taller serán obligatorios el nombre comercial, la ubicación física y un teléfono
    del taller, que se confirmará con un código y podrá ser el mismo teléfono verificado del Responsable. El
    correo del taller será opcional y, si se carga, también se confirmará con un código. La descripción, los datos
    fiscales (CUIT), los canales de atención y la información pública podrán completarse después.
    RF-TAL-03. Cada local físico se registrará como un taller independiente, con su propia agenda, personal,
    recursos y capacidad.
    RF-TAL-04. Un taller podrá estar en estado Borrador, Activo, Suspendido o Cerrado. Quedará Activo en el
    momento en que se confirme el teléfono del taller, sin esperar una verificación de TallTrack; hasta entonces
    quedará en Borrador.
    RF-TAL-05. Un taller activo tendrá acceso al directorio compartido desde el alta, con un límite diario de
    búsquedas. El límite aumentará automáticamente a medida que sus búsquedas terminen en vinculaciones
    confirmadas por la persona (RF-PER-08). Si muchas búsquedas no terminan en una confirmación, TallTrack
    le suspenderá automáticamente el acceso al directorio; el taller seguirá operando con su cartera.
    RF-TAL-07. TallTrack separará la información pública del taller de sus datos internos, fiscales y operativos.


Diagrama
Fuente: CU-12_diagrama.puml .
