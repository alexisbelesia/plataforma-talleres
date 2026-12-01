<!-- Convertido desde PDF: Cómo trabajamos — el Proceso Unificado.pdf -->

Cómo trabajamos: el Proceso Unificado
El método del equipo de TallTrack, explicado en diez minutos · 16 de noviembre de 2026



1. Por qué un método común
Sin un método común, cada uno decide por su cuenta por dónde empezar, qué documentar y cómo llamar a las
cosas. El problema no se ve mientras cada uno trabaja en su parte: aparece al juntarlas.



                     Cada uno a su manera                                            Un método común

      Integrante A                                                                   Requisito acordado
      Turno siempre con presupuesto

                                                                                         Caso de uso
      Integrante B
      Recepción sin presupuesto
                                                                                       Modelo y diseño
      Integrante C
      Tabla "Orden" con otros campos                                                  Código y pruebas

                Al integrar, las piezas no encajan:                        La decisión se toma una vez, queda escrita
             discusiones repetidas y trabajo rehecho                              y todos programan lo mismo




Ejemplo. Si una persona programa el turno pensando que siempre tiene un presupuesto y otra programa la
recepción pensando que no, el error aparece recién al integrar, y hay que rehacer trabajo. Con un método común,
esa decisión se toma una vez, queda escrita en un requisito y en un caso de uso, y todos programan lo mismo.

Un método común nos da cuatro cosas: el mismo vocabulario, el mismo orden de trabajo, los mismos
documentos, en el mismo lugar, y decisiones que se pueden rastrear (por qué algo está hecho así).


2. El Proceso Unificado en una frase

  El sistema se construye de a partes. Cada parte se entiende, se diseña, se programa y se prueba antes de
  pasar a la siguiente, y lo más riesgoso va primero.


Tiene tres ideas clave:




     1    Guiado por casos de uso               2      Centrado en la arquitectura        3   Iterativo e incremental


    Todo parte de lo que el usuario            La estructura del sistema se             Se trabaja en ciclos cortos
    necesita hacer. Los casos de uso           define y se prueba temprano,             (iterativo) y en cada ciclo
    ordenan el análisis, el diseño,            con código, usando los casos             el sistema suma algo que
    las pruebas y el plan.                     de uso más importantes.                  funciona (incremental).
3. La vista general: fases, iteraciones e hitos

El proyecto se divide en cuatro fases. Cada fase tiene una o más iteraciones (ciclos cortos de 2 a 3 semanas) y
termina en un hito: una pregunta que tenemos que poder responder con hechos, no con un documento terminado.



  Fases                          Inicio           Elaboración                           Construcción                       Transición

  Iteraciones                      I1            E1           E2          C1           C2         C3               C4          T1


  Hitos
                                  ¿Qué hacemos?            ¿Podemos construirlo?                                   ¿Está completo?
                                                                                                                               ¿Lo usan?
  Disciplinas (cuánto se hace de cada tipo de trabajo)

  Requisitos


  Análisis y diseño


  Implementación


  Pruebas


  Despliegue



                            En todas las fases se hace un poco de todo: lo que cambia entre fases es cuánto.




 Fase                  Para qué sirve                                           Se cierra cuando…

 Inicio                Entender el problema y acordar qué se                    Hay acuerdo sobre la visión, el alcance y los riesgos
                       construye

 Elaboración           Probar la arquitectura con los casos de uso              Esos casos funcionan de punta a punta sobre la
                       más riesgosos                                            arquitectura real

 Construcción          Completar el resto, iteración por iteración              El sistema está completo y probado

 Transición            Entregarlo y ajustarlo con el uso real                   Los usuarios lo usan


Lo que más confunde: las fases no son una cascada. No se hace “todo el análisisˮ en Inicio y “todo el códigoˮ en
Construcción. En todas las fases se hace un poco de todo (requisitos, diseño, código, pruebas); lo que cambia es
cuánto de cada cosa. Por ejemplo, en Elaboración ya se programa, y en Construcción se siguen ajustando
requisitos.


4. Una iteración por dentro
Cada iteración toma un objetivo chico (uno o pocos casos de uso) y lo lleva de punta a punta:




    1     Planificar         2    Requisitos           3   Análisis         4      Código         5    Pruebas             6   Evaluar

   objetivo, casos          y casos de uso            y diseño: modelo,    solo lo que entra     flujo principal          ¿se cumplió?
   de uso y cierre          de esta iteración         secuencia y DER      en la iteración       y excepciones            ¿qué queda?




                                                la próxima iteración arranca con lo aprendido


                                        Resultado: un incremento, algo que funciona y está probado




Al final de cada iteración hay algo que funciona y está probado, no solo documentos. Antes de empezar la
siguiente se hace una evaluación corta: qué se cumplió, qué quedó pendiente y qué aprendimos.
5. Los dos planes
El método usa dos planes, uno general y otro de detalle:



    Plan de fases                                                     Plan de iteración (E1)
    El mapa: qué iteraciones hay y cuándo                             El detalle de las próximas semanas

                                                                       Objetivo            qué tiene que funcionar al final
       I1        E1         E2        C1         C2      T1
                                                                       Casos de uso        cuáles entran (pocos)

    • Se arma en Inicio y se ajusta al cerrar                          Riesgo              qué duda técnica despeja
     cada iteración
    • Una fila por iteración: fechas, objetivo                         Responsables quién hace cada parte
     y riesgo que ataca
                                                                       Cierre              cómo sabemos que terminó
    • Cambia poco
                                                                              Se detalla recién cuando la iteración va a empezar




                      Plan de fases                                              Plan de iteración

 Qué es               El mapa de todo el proyecto                                El detalle de una sola iteración

 Cuándo se            En Inicio; se ajusta al cerrar cada iteración              Cuando esa iteración va a empezar
 arma

 Qué tiene            Fases, iteraciones, fechas, objetivo y riesgo de cada      Objetivo, casos de uso, responsables y criterio
                      iteración                                                  de cierre


No hace falta detallar todo desde el principio: se detalla lo que viene, y el resto se ajusta con lo que vamos
aprendiendo.


6. Ejemplo completo: una app para reservar canchas de fútbol 5
Un ejemplo chico, fuera de TallTrack, para ver el método completo sin discutir nuestras decisiones.

Visión. Los jugadores reservan una cancha y pagan una seña desde el celular; el complejo administra sus
canchas y horarios.

Inicio: casos de uso y riesgos. Se listan todos los casos de uso, pero solo se detallan los importantes. Para cada
uno se pregunta: ¿qué tan riesgoso es?


 Caso de uso                                          Riesgo

 Reservar cancha                                      Alto: dos personas pueden reservar el mismo horario al mismo tiempo

 Pagar seña                                           Alto: depende de una pasarela de pagos externa

 Registrarse, administrar canchas y horarios          Bajo

 Cancelar reserva, recibir recordatorio               Bajo


Plan de fases. Los dos casos riesgosos van a Elaboración: si la arquitectura no los resuelve, mejor saberlo en la
semana 4 que en la 10.
        Inicio             I1     Visión, casos de uso y riesgos. Plan de fases.                               sem 1-2


     Elaboración           E1     Reservar cancha: dos reservas a la vez, sin duplicados       riesgo alto    sem 3-4


     Elaboración       E2         Pagar seña con la pasarela de pagos                          riesgo alto    sem 5-6


    Construcción       C1         Registrarse, administrar canchas y horarios                                 sem 7-8


    Construcción       C2         Cancelar reserva y recordatorios                                           sem 9-10


     Transición        T1         Uso real en un complejo y ajustes                                          sem 11-12

                       Lo más riesgoso va primero (Elaboración); lo conocido, después (Construcción).



Plan de la iteración E1:


 Campo                Contenido

 Objetivo             Probar que la arquitectura resuelve reservas simultáneas sin duplicados

 Casos de uso         Reservar cancha (con canchas y horarios cargados a mano)

 Riesgo que ataca     Dos reservas al mismo tiempo sobre el mismo horario

 Responsables         Uno el frontend, uno el backend, uno las pruebas

 Criterio de cierre   Dos reservas simultáneas: una se confirma y la otra recibe un aviso. Probado de punta a punta


Al cerrar E1. Se evalúa en 15 minutos. Si la reserva funciona, se pasa a E2. Si algo quedó pendiente, se agrega a
E2 y se ajusta el plan de fases. Si la arquitectura no sirve, se cambia ahora, cuando todavía es barato.
7. Dudas y objeciones frecuentes

 Lo que se escucha                         Lo que plantea el método

 “Es mucha documentación.ˮ                 Cada documento tiene que responder una pregunta; si no la responde, sobra.
                                           Y se detalla solo lo de la iteración actual.

 “Programemos ya, después                  En Elaboración ya se programa. Pero sobre casos de uso acordados, para no
 documentamos.ˮ                            programar cada uno su propia interpretación.

 “Primero hay que especificar todo el      No: se identifica todo, pero se detalla lo que entra en la próxima iteración.
 sistema.ˮ

 “Empecemos por lo fácil para              Al revés: lo riesgoso va primero, para que los problemas aparezcan cuando
 avanzar rápido.ˮ                          todavía son baratos de corregir.

 “¿Y si algo cambia?ˮ                      Es esperable. Se cambia el requisito o el caso de uso y se ajusta en la próxima
                                           iteración.

 “¿Cada uno puede tomar una parte y        Cada uno toma una parte de la iteración, pero sobre los mismos casos de uso,
 hacerla a su manera?ˮ                     el mismo diseño y el mismo vocabulario.



8. Nuestros acuerdos de trabajo
Seguir el método se traduce en siete acuerdos concretos:

  1. Toda funcionalidad nace de un requisito. Si algo no está escrito, primero se agrega y se acuerda; después
     se programa.
  2. No se programa un caso de uso sin su especificación revisada (y su parte del modelo de dominio).
  3. Trabajamos por iteraciones. Lo que no está en la iteración actual, espera a su turno.
  4. Cada iteración termina con algo que funciona y una evaluación corta: qué se cumplió y qué pasa a la
     siguiente.
  5. Si cambia una decisión, primero se actualiza el documento (requisito o caso de uso) y después el código;
     nunca solo el código.
  6. Usamos las palabras del glosario en documentos, pantallas y código.
  7. Las dudas se discuten sobre los documentos, no sobre opiniones sueltas.


9. Dónde está cada cosa
En la carpeta compartida 3 - Construccion del proyecto / Proceso unificado:


 Carpeta        Documento                                                   Pregunta que responde

 00 Método      Este documento                                              ¿Cómo trabajamos?
 de trabajo

 01 Planilla    Una sola planilla: votación de requisitos, catálogos,       ¿Qué entra, qué decidimos, cómo vamos y qué
 del proyecto   decisiones, plan de fases e iteraciones                     hay que hacer en cada iteración?

 02             Análisis (visión, glosario, requisitos)                     ¿Qué debe hacer el sistema?
 requisitos

 03 casos de    Especificación de cada caso de uso                          ¿Quién hace qué, paso a paso?
 uso

 04 modelo      Vistas MD-1 a MD-5                                          ¿Qué conceptos del negocio hay y cómo se
 de dominio                                                                 relacionan?

 05 a 07        Diagramas de secuencia, clases de diseño y DER              ¿Cómo lo resuelve el software y qué se
                                                                            guarda?

 08             Arquitectura y tecnologías                                  ¿Con qué piezas y tecnologías se construye?
 Arquitectura


En la planilla todo está conectado: votación de requisitos → casos de uso que entran → plan de fases →
iteraciones y tareas. Nada se copia a mano.
10. Glosario mínimo

 Término                           Significado

 Fase                              Etapa de madurez del proyecto: Inicio, Elaboración, Construcción, Transición

 Iteración                         Ciclo corto que recorre requisitos, diseño, código y pruebas, y termina en
                                   algo que funciona

 Incremento                        Lo que se suma al sistema en cada iteración

 Hito                              Pregunta que se responde al cerrar una fase

 Disciplina                        Tipo de trabajo: requisitos, análisis y diseño, implementación, pruebas,
                                   despliegue

 Caso de uso arquitectónicamente   Caso de uso riesgoso o central que, si funciona, prueba que la arquitectura
 significativo                     sirve
