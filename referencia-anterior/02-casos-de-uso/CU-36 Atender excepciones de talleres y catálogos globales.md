<!-- Convertido desde PDF: CU-36 Atender excepciones de talleres y catálogos globales.pdf -->

CU-36 Atender excepciones de talleres y catálogos globales

 Actor principal           Administrador de TallTrack

 Objetivo                  Mantener la plataforma sana sin frenar a los talleres: atender las excepciones de talleres y
                           cuidar los catálogos globales.

 Módulo                    Administración global

 Iteración                 3

 Nivel de detalle          Breve

 Vista del modelo de       MD-2 Personas, talleres y vehículos
 dominio

 Votos del equipo          Core 8 · PF 7 · Futuro 4 · No lo entiendo 1


Descripción breve

El Administrador de TallTrack no aprueba talleres ni revisa su operación diaria: interviene en dos frentes.

1. Excepciones de talleres. Atiende lo que el sistema le deriva, por ejemplo: un taller al que se le suspendió
automáticamente el acceso al directorio por buscar de más sin vinculaciones confirmadas (RF-TAL-05); el
reclamo de una persona que fue vinculada a un taller sin haber estado presente (RF-PER-13); u otra situación
puntual, como un taller que muestra información pública falsa. Revisa el caso y rehabilita el acceso, suspende o
cierra el taller (RF-TAL-08). Un taller suspendido o cerrado conserva su historial (RF-TAL-06).

2. Catálogos globales. Revisa lo que los talleres agregan por fuera de los catálogos comunes: el catálogo global
de servicios (que también clasifica la mano de obra suelta de los presupuestos, RF-PRE-04) y el catálogo común
de categorías y tipos de repuestos e insumos. Le llegan las propuestas explícitas de los talleres y, además, lo que
el sistema detecta que se repite en "Otros" en varios talleres (RF-SER-03, RF-INV-02). Para cada una puede
incorporarla, unificarla con una existente o rechazarla; si la incorpora, los servicios y artículos equivalentes de los
talleres pasan a basarse en ella. También valida códigos, equivalencias y aplicaciones de repuestos cargados por
los talleres para mejorar las sugerencias (RF-INV-07).

Ejemplo. Doce talleres cargaron en Frenos > Otros un artículo "Kit de pastillas con sensor". El sistema lo detecta
y se lo propone al Administrador, que crea el tipo Frenos > Pastillas con sensor; los artículos de esos talleres se
reclasifican y desde entonces aparecen en las estadísticas y sugerencias.


Reglas y notas

      Lo que el sistema resuelve solo (límite de búsquedas y suspensión automática del acceso al directorio) está
      en CU-12 y RF-TAL-05.
      Mientras una propuesta se evalúa, el taller sigue usando su servicio o artículo en "Otros" sin esperar.


Pendiente de decisión
     DP-17 — Valores del límite del directorio y de qué se considera uso anómalo (ver CU-12).
     DP-04 — Funciones exactas del Administrador global; por ejemplo, cuántas veces tiene que repetirse algo
     en "Otros" para que el sistema lo proponga.


Requisitos que cubre

     RF-TAL-06. Un taller suspendido o cerrado no podrá iniciar nuevas operaciones, pero conservará su
     historial y trazabilidad.
     RF-TAL-08. El Administrador de TallTrack intervendrá solo en las excepciones: revisará los talleres con el
     acceso al directorio suspendido y los reclamos de personas vinculadas sin haber estado presentes, y podrá
     rehabilitar el acceso, suspender o cerrar el taller.
     RF-SER-03. Un taller podrá proponer un servicio propio para su incorporación al catálogo global, sujeta a
     revisión. Además, TallTrack detectará los servicios propios que se repiten en "Otros" en varios talleres y los
     propondrá para revisión. Si se incorpora, los servicios propios equivalentes podrán pasar a basarse en el
     nuevo servicio global.
     RF-INV-02. Solo TallTrack administrará el catálogo común. Los talleres podrán proponer tipos nuevos;
     mientras se evalúan, el artículo quedará en el tipo "Otros" de la categoría correspondiente. Además,
     TallTrack detectará los artículos que se repiten en "Otros" en varios talleres y los propondrá como tipos
     nuevos. Si se incorpora un tipo, los artículos equivalentes podrán reclasificarse en él.
     RF-INV-07. TallTrack podrá validar los códigos, equivalencias y aplicaciones registrados por los talleres
     para mejorar el catálogo común y las sugerencias.


Diagrama




Fuente: CU-36_diagrama.puml .
