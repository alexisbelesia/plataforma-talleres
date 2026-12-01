<!-- Convertido desde PDF: 00 Cómo leer los casos de uso y el modelo de dominio.pdf -->

Cómo leer los casos de uso y el modelo de dominio

        Artefacto                        Pregunta que responde                                Dónde está

 Requisitos (RF/RN)       ¿Qué debe hacer el sistema?                              Doc de requisitos

 Diagrama de casos de     ¿Quién usa el sistema y para qué?                        el diagrama de cada carpeta
 uso

 Especificación           ¿Cómo es la interacción paso a paso y qué pasa si algo   .md de cada carpeta CU-xx
                          cambia?

 Modelo de dominio        ¿Qué conceptos del negocio existen y cómo se             Carpeta Modelo de dominio , 5
                          relacionan?                                              vistas


Orden en el Proceso Unificado: requisitos → casos de uso → modelo de dominio → clases de análisis → diseño
(DER, API) → código. El modelo de dominio no es el DER: el DER se deriva de él.


Niveles de detalle

      Completo: actores, pre y poscondiciones, flujo principal y alternativos. Son los que definen el núcleo (11).
      Breve: objetivo y un párrafo. Se completan cuando llegue su iteración (25).


Sintaxis de los diagramas

      <<include>> : el caso de uso base siempre ejecuta al incluido. La flecha sale del base.
      <<extend>> : el otro caso de uso se agrega solo si se da la condición indicada. La flecha apunta al base.
      Caso de uso gris <<otro CU>> : está especificado en su propia carpeta.
      Multiplicidades del modelo de dominio: parado en una clase, el número del otro extremo dice cuántos
      objetos de esa otra clase le corresponden ( 1 , 0..1 , * , 1..* ).
      Clases grises <<otra vista>> : se definen en otra vista del modelo de dominio y aparecen solo para
      mostrar la relación.


De la especificación al modelo de dominio

Se subrayan los sustantivos del flujo (vehículo, recepción, orden, presupuesto…): cada uno es un concepto o un
atributo. Los verbos que unen dos sustantivos son asociaciones ("la recepción abre una orden"). Las
multiplicidades salen de las reglas ("una recepción originará una orden o se vinculará con una abierta" →
Recepción 1..* — 1 Orden ).
