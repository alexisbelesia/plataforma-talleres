<!-- Convertido desde PDF: CU-34 Resolver conflicto de patente.pdf -->

CU-34 Resolver conflicto de patente

 Actor principal        Asesor de servicios

 Actores secundarios    Fuente externa de datos vehiculares; Propietaria declarada del registro observado; Administrador
                        de TallTrack

 Objetivo               Resolver el caso de una patente ya registrada con datos que no corresponden al vehículo
                        presente, sin frenar la atención y sin mezclar historiales.

 Precondiciones         Desde CU-10: se ingresó una patente que ya existe y los datos no coinciden (RF-VEH-05).

 Postcondiciones        Queda un registro con identidad validada y el otro observado y marcado "patente a corregir", o
                        se corrigieron los datos del mismo vehículo, o el conflicto queda para el Administrador. La
                        atención nunca se bloqueó.

 Módulo                 Vehículos

 Iteración              3

 Nivel de detalle       Completo

 Vista del modelo de    MD-2 Personas, talleres y vehículos
 dominio

 Votos del equipo       Core 22 · PF 2 · Futuro 7 · No lo entiendo 4


Flujo principal

   1. El sistema informa que la patente ya existe con otros datos e indica si ese registro tiene identidad validada o
      pendiente (RF-VEH-05).
   2. El sistema pide al asesor revisar la patente en el vehículo presente. Si el registro existente está validado,
      advierte que el error probablemente esté en la carga actual.
   3. El asesor confirma la patente. El sistema registra el vehículo presente y abre un conflicto de identificación:
      ambos registros quedan observados (RF-VEH-06). La atención continúa sin acceso al historial anterior (RF-
      VEH-07, RN-13).
   4. El sistema consulta la fuente externa con la patente (RF-VEH-04, RF-VEH-11).
   5. El registro que coincide con la fuente queda con identidad validada. El otro sigue observado y marcado
      "patente a corregir"; se notifica solo a su Propietaria declarada (RF-VEH-09).
   6. Quien use después el vehículo marcado (un taller, la Propietaria o una Persona autorizada) ve la marca y
      corrige la patente; la corrección pasa por la misma verificación de CU-10 y conserva las órdenes y el
      historial (RF-VEH-08). El conflicto se cierra y la resolución queda registrada (RF-VEH-10).


Flujos alternativos

      2a. Era un error de tipeo: el asesor corrige la patente y vuelve a CU-10, sin abrir conflicto.
      4a. La fuente no responde o no permite decidir (por ejemplo, una patente clonada en otro auto
      igual): ambos siguen observados y el Administrador de TallTrack resuelve con la cédula del automotor (DP-
      03, DP-04).
    5a. Ambos registros coinciden con la fuente: es el mismo vehículo cargado con datos distintos (por
    ejemplo, "Gol" y "Gol Trend"). Se corrigen los datos del registro existente, se usa ese y se descarta el
    nuevo; el conflicto se cierra.
    5b. El registro observado no tiene Propietaria declarada: no se notifica a nadie; la marca la ve el
    próximo taller que lo atienda.


Reglas y notas

    Esto no es un duplicado de persona (CU-33): son dos autos distintos con la misma patente, o el mismo auto
    con datos mal cargados.
    La fuente externa solo se consulta en este caso y antes de una transferencia, para ahorrar consultas (DP-
    02).
    Un conflicto de identificación nunca bloquea la atención del vehículo presente (RN-13).


Requisitos que cubre

    RF-VEH-04. La fuente externa de datos vehiculares solo se consultará para resolver un conflicto de
    identificación o antes de una transferencia de propiedad.
    RF-VEH-05. Si la patente ya está registrada y los datos ingresados no coinciden con el registro existente,
    TallTrack informará si ese registro tiene identidad validada y pedirá revisar la patente del vehículo presente.
    Si se confirma, informará la diferencia sin bloquear la atención del vehículo presente.
    RF-VEH-06. Cuando el registro existente no corresponda al vehículo presente, TallTrack permitirá registrar
    el vehículo presente y abrirá un conflicto de identificación. Los registros involucrados quedarán observados
    hasta su resolución.
    RF-VEH-07. Mientras un conflicto de identificación esté abierto, la atención podrá continuar, pero TallTrack
    no dará acceso al historial anterior ni realizará fusiones o transferencias automáticas.
    RF-VEH-08. Un registro observado deberá corregir su patente antes de realizar operaciones sensibles. La
    corrección conservará las órdenes de trabajo y el historial técnico del vehículo físico atendido.
    RF-VEH-09. TallTrack notificará a la Propietaria declarada del registro que quede observado y lo marcará
    con "patente a corregir", de modo que quien use ese vehículo (un taller, la Propietaria o una Persona
    autorizada) lo vea y pueda corregirla (RF-VEH-08).
    RF-VEH-10. La resolución de un conflicto conservará los registros originales, las correcciones realizadas y
    la identidad de quienes intervinieron.
    RF-VEH-11. Para resolver un conflicto de identificación, TallTrack consultará la fuente externa por patente.
    El registro que coincida quedará con identidad validada y el otro seguirá observado, marcado para corregir
    su patente (RF-VEH-08, RF-VEH-09). Si ambos coinciden, se trata del mismo vehículo cargado con datos
    distintos: se corregirán los datos del registro existente y se usará ese, sin crear otro. Si la fuente no está
    disponible o no permite decidir (por ejemplo, una patente clonada), ambos seguirán observados y el
    Administrador de TallTrack resolverá con la cédula del automotor.


Diagrama
Fuente: CU-34_diagrama.puml .
