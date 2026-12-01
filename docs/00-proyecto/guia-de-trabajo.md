# Guía: desarrollar software con Claude usando el Proceso Unificado

> Cómo trabajar con Claude Code de forma metódica, paso a paso, para que el proyecto sea consistente y Claude no divague.

---

## 0. Principios (leer primero)

| # | Principio | Por qué |
|---|-----------|---------|
| 1 | **Claude solo sabe lo que tiene en contexto.** | No recuerda entre sesiones. Lo que no está escrito en el proyecto, no existe para él. |
| 2 | **Todo lo importante va a archivos `.md` en el repo.** | Los documentos son la memoria del proyecto. El chat se pierde; los archivos quedan. |
| 3 | **Una sesión = una tarea.** | Si se mezclan temas en el contexto, Claude empieza a confundirlos. Al terminar: `/clear`. |
| 4 | **Primero pensar, después hacer.** | Se acuerda un plan antes de escribir código. Para esto está el modo plan. |
| 5 | **Vos decidís, Claude redacta y ejecuta.** | Claude genera rápido y con buena pinta. La validación es tuya. |
| 6 | **Todo cambio se verifica.** | Leer el diff, correr los tests y recién ahí hacer commit. |
| 7 | **Cada corrección se escribe una sola vez.** | Si tuviste que corregir a Claude, convertilo en una regla (CLAUDE.md o skill) para no repetirlo. |

---

## 1. Conceptos clave

### 1.1 Las tres capas de un agente de IA

| Capa | Qué es | Ejemplos |
|------|--------|----------|
| **Modelo** | El "cerebro" que razona y escribe. Solo, no puede tocar archivos. | Claude, GPT, Gemini |
| **Agente** | El programa que conecta el modelo con tu PC: herramientas (leer, editar, ejecutar), sesiones y permisos. | Claude Code, Codex |
| **Configuración** | Tus instrucciones y conexiones. | CLAUDE.md, skills, subagentes, MCP, hooks |

Analogía: el modelo es el motor, el agente es el auto y la configuración es el ajuste más el manual del conductor.
- El **modelo** pone el techo de lo que se puede lograr.
- El **agente** define qué puede hacer y qué contexto le llega.
- La **configuración y el método** definen si trabaja como vos querés. **Es la capa que más podés mejorar vos.**

### 1.2 Dónde se trabaja

| Lugar | Para qué | A tener en cuenta |
|-------|----------|-------------------|
| **Chat de Claude (y Projects)** | Pensar, aprender conceptos, comparar alternativas, pedir una segunda opinión. | No ve tu código. Cada conversación nueva arranca sin el contexto de las anteriores (salvo las instrucciones, documentos y memoria del Project). |
| **Claude Code** | Todo lo que es del proyecto: documentos, diseño, código y tests. | Lee, edita y ejecuta comandos sobre una carpeta de tu PC. Se usa desde la terminal, desde la sección Code de la app de escritorio o desde VS Code. |

**Flujo típico:** pensar o decidir → dejarlo escrito en `docs/` → implementar siguiendo ese documento.

### 1.3 Sesiones y contexto
- Una **sesión** es una conversación con Claude Code.
- Si la sesión se hace muy larga, Claude **resume** lo anterior para hacer lugar, y en ese resumen se pierden detalles.
- **Cada sesión nueva arranca sin recordar nada.** Solo sabe lo que está en los archivos (y en la memoria, si la configurás).

### 1.4 Las piezas de configuración

**CLAUDE.md: se carga siempre**
- Se lee automáticamente al iniciar cada sesión.
- Contiene qué es el proyecto, el stack, cómo correrlo y testearlo, las convenciones y las reglas ("nunca X").
- Tiene tres niveles: **personal** (`C:\Users\<usuario>\.claude\CLAUDE.md`, vale para todos tus proyectos), **del proyecto** (raíz del repo) y **de una subcarpeta** (por ejemplo `backend/CLAUDE.md`).
- Tiene que ser **corto**, porque ocupa contexto en todas las sesiones. El detalle va en `docs/`.

**Skills: se cargan cuando hacen falta**
- Son una carpeta con un `SKILL.md` que explica **cómo hacer una tarea concreta**. Pueden incluir plantillas o scripts.
- Al inicio, Claude ve solo el **nombre y la descripción** de cada skill. Cuando la tarea coincide, lee la skill completa.
- También se invocan a mano: `/nombre-skill`.
- **La descripción es lo más importante:** tiene que decir *cuándo* usarla.

**Subagentes**
- Agentes con una tarea acotada y su propio contexto limpio: un explorador (solo lectura), un tester o un revisor.
- El agente principal les delega trabajo y sigue siendo responsable del resultado.

**MCP (Model Context Protocol)**
- Es un estándar abierto para conectar el agente con herramientas y datos externos. Funciona como el "USB" de los agentes.
- **No reemplaza a la API de un servicio, la envuelve:** `Claude ←MCP→ servidor MCP ←API→ servicio (GitHub, una base de datos, Drive…)`
- **Skill vs MCP:** la skill enseña **cómo** hacer algo; el MCP da **la capacidad** de hacerlo.
- Los conectores de la app de chat y los MCP de Claude Code pueden no compartirse, así que en Claude Code quizás haya que configurarlos de nuevo.
- Cuidado: instalá solo servidores MCP confiables y con permisos mínimos (base de desarrollo, solo lectura si se puede). Cada MCP ocupa algo de contexto, así que conectá solo los que uses.

**Hooks**
- Son acciones automáticas que se disparan ante eventos. Por ejemplo, correr el linter o los tests cada vez que Claude edita un archivo.
- Se configuran en `.claude/settings.json`.

**Memoria persistente (por ejemplo, Engram)**
- Es una memoria entre sesiones que se conecta por MCP. Claude guarda ahí lo que aprende trabajando (decisiones, bugs resueltos, resúmenes de sesión) y lo busca en la sesión siguiente.
- Es una herramienta de la comunidad, no de Anthropic. Como funciona con varios agentes, puede servir de memoria compartida entre ellos.

### 1.5 Dónde va cada cosa

| Si es… | Va en… |
|--------|--------|
| Algo que Claude debe saber **siempre** | `CLAUDE.md` |
| Un **procedimiento** que se usa en algunas tareas | Skill (`.claude/skills/`) |
| **Qué se construye y por qué** (requisitos, CU, diseño) | `docs/` |
| Una **decisión formal** de arquitectura | `docs/06-decisiones/ADR-xxx.md` |
| Algo **aprendido trabajando** (bugs, detalles, pendientes) | Memoria persistente o notas en `docs/00-proyecto/notas/` |
| Una **acción automática** (lint, tests) | Hook (`.claude/settings.json`) |
| Una **conexión** con una herramienta externa | MCP (`.mcp.json`) |

---

## 2. Preparación (una sola vez)

### 2.1 CLAUDE.md personal (vale para todos tus proyectos)
Archivo: `C:\Users\<usuario>\.claude\CLAUDE.md`
```markdown
# Preferencias generales
- Respondé siempre en español (Argentina).
- Documentación y comentarios en español; código (variables, funciones) en inglés.
- No agregues dependencias sin preguntarme.
- Si algo no está definido en docs/, preguntá en lugar de suponer.
- Solo lectura hasta que te pida un cambio.
```

### 2.2 Estructura del proyecto
```
mi-proyecto/
├── CLAUDE.md                  ← reglas del proyecto (Claude lo lee siempre)
├── README.md                  ← para personas: qué es y cómo levantarlo
├── .mcp.json                  ← servidores MCP del proyecto (cuando hagan falta)
├── .claude/                   ← configuración del agente
│   ├── skills/                ← una carpeta por skill, cada una con su SKILL.md
│   ├── agents/                ← subagentes (revisor.md, tester.md…)
│   └── settings.json          ← permisos y hooks
├── docs/                      ← Proceso Unificado (organizado por disciplinas)
│   ├── README.md              ← índice, convenciones y estado de los artefactos
│   ├── 00-proyecto/           ← gestión: vision.md, riesgos.md, plan-iteraciones.md,
│   │                            guia-de-trabajo.md, iteraciones/, notas/
│   ├── 01-negocio/            ← modelo del negocio (cómo se trabaja hoy)
│   ├── 02-requisitos/         ← glosario.md, requisitos.md (RF, RNF, RN), especificacion-suplementaria.md
│   ├── 03-casos-de-uso/       ← diagrama-general.md, CU-01-<nombre>.md, ...
│   ├── 04-analisis/           ← modelo-dominio.md, secuencias del sistema
│   ├── 05-diseno/             ← arquitectura.md, modelo-datos.md (DER), despliegue.md, ui/
│   ├── 06-decisiones/         ← ADR-001-<tema>.md, uno por decisión
│   ├── 07-pruebas/            ← plan-pruebas.md
│   └── 08-transicion/         ← trazabilidad.md, manual-usuario.md
├── src/
├── tests/
└── scripts/
```

**Tres zonas:**
- `CLAUDE.md` + `.claude/` → **cómo trabaja el agente**.
- `docs/` → **qué se construye y por qué**.
- `src/`, `tests/` y `scripts/` → **la construcción**.

**Reglas de orden** (van escritas en el CLAUDE.md para que Claude las cumpla):
- Las carpetas de `docs/` siguen las **disciplinas del PU** (no las fases: las fases atraviesan todas las carpetas). Se crean todas desde el inicio, aunque estén vacías.
- **Ningún archivo suelto en `docs/`** salvo `README.md`.
- **Nombres en minúscula, con guiones, sin tildes, ñ ni espacios.**
- **Diagramas dentro del `.md`** (Mermaid o PlantUML).
- **Encabezado estándar** en cada documento: título, estado, fase, última actualización y relacionados.
- Si un documento no encaja en ninguna carpeta, **Claude pregunta antes de crearlo**.
- Todo lo de Claude va en `.claude/` (y `CLAUDE.md` en la raíz). Nada de Claude dentro de `docs/`.

**Criterios:**
- **Un archivo por cosa**, con nombres claros: `CU-07-reservar-turno.md`, `ADR-003-base-de-datos.md`.
- **IDs cruzados** para la trazabilidad: `RF-12` → `CU-07` → iteración → código → tests.
- `00-proyecto/plan-iteraciones.md` es **lo primero que Claude lee** en cada sesión, porque dice en qué fase e iteración están.
- No hace falta crear todo el día 1: `.claude/`, `.mcp.json` y `scripts/` aparecen a medida que los necesites.

### 2.3 Git desde el día 1
```
git init
```
Git es la memoria real del código: si Claude rompe algo, se vuelve atrás.

### 2.4 Modos de Claude Code (se cambian con `Shift+Tab`)
| Modo | Qué hace | Cuándo usarlo |
|------|----------|---------------|
| **Plan** | Solo lee y propone. No toca nada. | Para analizar, debatir y planificar. |
| **Por defecto** | Pide permiso antes de cada cambio. | Mientras aprendés, para ejecutar viendo cada paso. |
| **Auto** | Decide solo, con un chequeo de seguridad. | Cuando ya tenés confianza y el plan es claro. |

---

## 3. El ciclo de cada sesión (siempre igual)

```
1. ABRIR      → claude (dentro de la carpeta del proyecto)
2. UBICAR     → "Leé CLAUDE.md y docs/00-proyecto/plan-iteraciones.md. Hoy vamos a hacer <tarea>."
3. PLANIFICAR → modo plan: debatir y acordar qué se va a hacer
4. EJECUTAR   → modo por defecto: que lo haga
5. VERIFICAR  → leer el diff, corregir, correr los tests
6. REGISTRAR  → actualizar docs/ (y crear un ADR si se decidió algo importante)
7. CERRAR     → git commit  +  /clear
```

> Regla de oro: si la sesión se hizo larga o Claude empieza a confundirse, se pide que anote lo avanzado en `docs/`, se hace `/clear` y se sigue limpio.

### 3.1 Interrumpir una sesión a la mitad (irse, apagar la PC)

**Antes de irte:** salí del modo plan y pedile que guarde lo avanzado:
```
Guardá en docs/00-proyecto/notas/AAAA-MM-DD-<tema>.md todo lo que hablamos hasta ahora:
lo que dije, lo que quedó claro y lo que falta. Solo lo que yo dije.
```

**Al volver**, tenés dos opciones (siempre desde la misma carpeta del proyecto):

| Opción | Cómo | Cuándo |
|--------|------|--------|
| Retomar la conversación | `claude --continue` (la última) o `claude --resume` (elegir de una lista). Adentro de Claude Code: `/resume` | La sesión era corta y estaba ordenada. |
| Arrancar limpio desde el archivo | `claude` y después: `Leé docs/00-proyecto/notas/AAAA-MM-DD-<tema>.md y seguí con lo que falta.` | La sesión era larga o ya habían pasado varios temas. **(Recomendado)** |

> La conversación queda guardada en tu PC, pero la memoria confiable del proyecto son los archivos de `docs/`.

---

## 4. Las fases del Proceso Unificado con Claude

### 4.0 Mapa de artefactos por fase

Qué se hace en cada fase, en orden. No todo es obligatorio: el PU se adapta al tamaño del proyecto. Lo marcado con *(opcional)* se hace solo si aporta.

> El PU es **iterativo**: los artefactos no se escriben una vez y listo, se refinan en las fases siguientes. Por ejemplo, la Visión nace en Inicio y se ajusta en Elaboración.

#### FASE 1: INICIO · *¿Qué se construye y vale la pena?*

| # | Artefacto / actividad | Qué es | Para qué sirve |
|---|------------------------|--------|----------------|
| 1 | **Relevamiento (entrevistas)** | Conversaciones con usuarios e interesados sobre cómo trabajan hoy y qué problemas tienen. | Obtener la información real de la que sale todo lo demás. |
| 2 | **Modelo del negocio** *(opcional)* | Descripción de cómo funciona hoy la organización: procesos, roles y circuitos (puede incluir diagramas de actividad). | Entender el contexto antes de proponer el sistema, y detectar dónde aporta valor. |
| 3 | **Documento de visión** | El problema, los interesados, los usuarios, los objetivos, el alcance (qué entra y qué no) y las restricciones. | Es la referencia de todo el proyecto. Fija los límites y evita que el alcance crezca sin control. |
| 4 | **Glosario** | Definición de los términos del dominio (por ejemplo "turno", "orden de trabajo"). | Que todos, incluido Claude, usen las mismas palabras con el mismo significado. |
| 5 | **Requisitos iniciales** | Lista de requisitos funcionales (RF: qué hace el sistema) y no funcionales (RNF: cómo debe ser: rendimiento, seguridad, usabilidad). | Traducir la visión en capacidades concretas y verificables. |
| 6 | **Actores y casos de uso candidatos** | Lista de quién usa el sistema y qué objetivos tiene cada uno (actor + una línea por CU), con un diagrama de CU inicial. | Dar un primer mapa funcional del sistema y una base para estimar. |
| 7 | **Lista de riesgos** | Lo que puede hacer fracasar el proyecto (técnico, de negocio, de adopción), con su probabilidad, impacto y mitigación. | Atacar primero lo más riesgoso. El PU se guía por los riesgos. |
| 8 | **Caso de negocio / factibilidad** *(opcional)* | Estimación gruesa de esfuerzo, costo, beneficio y modelo de ingresos. | Decidir si conviene seguir adelante. |
| 9 | **Plan de fases e iteraciones** | Cuántas iteraciones tendrá cada fase y qué se espera de cada una. | Organizar el trabajo y saber siempre en qué punto del proyecto estás. |

#### FASE 2: ELABORACIÓN · *¿Cómo se construye? Definir una arquitectura estable.*

| # | Artefacto / actividad | Qué es | Para qué sirve |
|---|------------------------|--------|----------------|
| 1 | **Especificación de casos de uso** | Detalle de cada CU: actor, precondiciones, flujo principal, flujos alternativos, excepciones, reglas de negocio y criterios de aceptación. Se busca tener especificado cerca del 80 % de los CU, empezando por los más riesgosos. | Definir con precisión qué debe hacer el sistema. Es la base de los tests y del código. |
| 2 | **Diagrama de casos de uso completo** | Vista gráfica de todos los actores, los CU y sus relaciones (include, extend). | Tener una visión global del sistema y comprobar que no falte nada. |
| 3 | **Especificación suplementaria** | Detalle de los RNF y las restricciones que no entran en ningún CU (seguridad, rendimiento, legales, plataformas). | Asegurar que la arquitectura los tenga en cuenta desde el principio. |
| 4 | **Modelo de dominio** | Diagrama de clases conceptual: entidades del negocio, sus atributos y relaciones, sin métodos ni tecnología. | Entender y fijar los conceptos del negocio. Es la base del modelo de datos y de las clases. |
| 5 | **Diagramas de secuencia del sistema** *(opcional)* | Para cada CU, los mensajes entre el actor y el sistema (tratado como caja negra). | Identificar las operaciones que el sistema debe ofrecer, por ejemplo los endpoints de una API. |
| 6 | **Arquitectura de software** | Descripción de la estructura del sistema: capas, componentes, tecnologías (stack) y cómo se comunican. Incluye un diagrama de componentes o paquetes. | Tomar las decisiones técnicas que después cuesta mucho cambiar. |
| 7 | **Decisiones de arquitectura (ADR)** | Un documento corto por cada decisión importante: contexto, opciones, decisión y motivo. | Saber más adelante *por qué* se hizo algo así, y no volver a discutirlo. |
| 8 | **Modelo de datos (DER)** | Diagrama entidad-relación: tablas, campos, claves y relaciones. Se deriva del modelo de dominio. | Diseñar la base de datos antes de programar. |
| 9 | **Diagrama de despliegue** | Dónde corre cada parte del sistema: servidores, nube, dispositivos, base de datos y cómo se conectan. | Planificar la infraestructura, los costos y la seguridad. |
| 10 | **Prototipos de interfaz** *(opcional)* | Bocetos o maquetas de las pantallas principales. | Validar con el usuario antes de programar. Es más barato corregir un boceto que una pantalla. |
| 11 | **Prototipo arquitectónico (esqueleto)** | Una versión mínima ejecutable que prueba la arquitectura de punta a punta (por ejemplo, un CU simple que atraviesa todas las capas). | Comprobar que la arquitectura funciona de verdad antes de construir encima. |
| 12 | **Plan de pruebas** | Qué se prueba (unitarias, integración, aceptación), cómo y con qué criterios. | Definir desde el principio qué significa "funciona". |
| 13 | **Riesgos actualizados** | La lista de riesgos revisada: cuáles se mitigaron y cuáles aparecieron. | Confirmar que los riesgos grandes ya están controlados antes de construir. |
| 14 | **Plan de iteraciones de construcción** | Qué CU se implementan en cada iteración, por prioridad y riesgo. | Ordenar la fase de construcción. |

#### FASE 3: CONSTRUCCIÓN · *Construir el sistema, iteración por iteración.*

En cada iteración se repiten estos pasos para cada CU:

| # | Artefacto / actividad | Qué es | Para qué sirve |
|---|------------------------|--------|----------------|
| 1 | **Especificar los CU restantes** | Completar la especificación de los CU que no se detallaron en Elaboración. | No implementar nada sin especificación. |
| 2 | **Diseño detallado del CU** | Diagramas de secuencia de diseño y de clases de diseño: qué objetos o funciones intervienen y cómo colaboran. | Pensar la solución antes de escribirla, y mantener coherente la arquitectura. |
| 3 | **Tests** | Pruebas automatizadas del flujo principal y de los alternativos del CU, escritas antes del código. | Son el contrato: definen objetivamente cuándo está terminado. |
| 4 | **Implementación** | El código que hace pasar los tests. | Construir la funcionalidad. |
| 5 | **Integración y pruebas** | Unir lo nuevo con lo existente y correr toda la batería de tests. | Verificar que lo nuevo no rompió lo anterior. |
| 6 | **Actualización de la documentación** | Ajustar los CU, el diseño, el DER y los ADR si algo cambió al implementar. | Que la documentación siga siendo la fuente de verdad. |
| 7 | **Evaluación de la iteración** | Revisar qué se logró, qué no, los problemas encontrados y los riesgos nuevos. Se replanifica la siguiente iteración. | Aprender y corregir el rumbo en cada iteración. |
| 8 | **Versión beta** *(al final de la fase)* | Una versión completa y estable para que la usen usuarios reales. | Llegar a Transición con algo probado. |

#### FASE 4: TRANSICIÓN · *Poner el sistema en manos de los usuarios.*

| # | Artefacto / actividad | Qué es | Para qué sirve |
|---|------------------------|--------|----------------|
| 1 | **Pruebas beta / de aceptación** | Usuarios reales usan el sistema en condiciones reales y se verifica que cumple los criterios de aceptación. | Confirmar que resuelve el problema de la Visión. |
| 2 | **Corrección de defectos** | Arreglar lo que aparezca en las pruebas, con el mismo ciclo de Construcción. | Estabilizar el sistema. |
| 3 | **Migración de datos** *(si aplica)* | Pasar los datos del sistema anterior (Excel, otro sistema) al nuevo. | Que el usuario no arranque de cero. |
| 4 | **Matriz de trazabilidad** | Tabla RF → CU → código → tests. | Demostrar que todos los requisitos están cubiertos y probados. |
| 5 | **Manual de usuario** | Guía de uso del sistema, basada en los CU. | Que el usuario sepa usarlo sin depender de vos. |
| 6 | **Capacitación** | Enseñar a usar el sistema a cada tipo de usuario. | Facilitar la adopción. |
| 7 | **Despliegue en producción** | Instalar el sistema en el entorno real según el diagrama de despliegue, con backups y monitoreo. | Ponerlo en funcionamiento. |
| 8 | **Cierre / lecciones aprendidas** | Repaso de qué funcionó y qué no, en el proyecto y en el método. | Mejorar el próximo ciclo o la próxima versión. Las lecciones sobre cómo trabajar con Claude van a CLAUDE.md o a skills. |

#### Diagramas en texto (para que Claude los lea y los escriba)

| Diagrama | Herramienta recomendada |
|----------|-------------------------|
| Casos de uso | Mermaid (`flowchart`) o PlantUML |
| Modelo de dominio / clases | Mermaid (`classDiagram`) |
| Secuencia | Mermaid (`sequenceDiagram`) |
| DER | Mermaid (`erDiagram`) |
| Actividad / procesos | Mermaid (`flowchart`) |
| Componentes y despliegue | PlantUML (Mermaid no tiene diagrama de despliegue) |

---

### FASE 1: INICIO
**Objetivo:** entender el problema y definir el alcance. ¿Vale la pena el proyecto?

**Paso 1.1 – Entrevista (modo plan)**
```
Quiero arrancar un proyecto desde cero usando el Proceso Unificado.
La idea es: <tu idea, con tus palabras>.
No propongas soluciones técnicas. Entrevistame como un analista:
hacé 3 o 4 preguntas por vez sobre usuarios, problema, alcance y
restricciones. Avisame cuando tengas suficiente información.
```

**Paso 1.2 – Documento de visión (modo por defecto)**
```
Con lo que hablamos, creá docs/00-proyecto/vision.md con: problema, interesados
y usuarios, objetivos, alcance (qué entra y qué NO), restricciones,
riesgos iniciales y preguntas pendientes. Solo lo que yo dije, sin inventar.
```

**Paso 1.3 – CLAUDE.md del proyecto y plan de iteraciones**
```
Creá CLAUDE.md usando la plantilla de la sección 5.1 de la guía.
Creá también docs/00-proyecto/plan-iteraciones.md indicando: fase actual = Inicio,
y los próximos pasos.
```

**Paso 1.4 – Lista de requisitos y casos de uso candidatos**
```
Leé docs/00-proyecto/vision.md. Proponé requisitos funcionales (RF-xx) y no
funcionales (RNF-xx), y una lista de casos de uso candidatos con
actor y una línea de descripción. Marcá lo que sea suposición tuya.
```
Revisalo, corregilo y guardalo en `docs/02-requisitos/requisitos.md`.

✅ **Salida de la fase:** visión aprobada, alcance claro, requisitos y lista de CU identificados.

---

### FASE 2: ELABORACIÓN
**Objetivo:** especificar los casos de uso clave y definir una arquitectura estable.

**Paso 2.1 – Diagrama de casos de uso**
```
Creá docs/03-casos-de-uso/diagrama-general.md con el diagrama de casos de
uso en Mermaid, a partir de docs/02-requisitos/requisitos.md.
```

**Paso 2.2 – Especificar cada CU (una sesión por CU o por grupo chico)**
```
Especificá el CU-01 en docs/03-casos-de-uso/CU-01-<nombre>.md usando
la plantilla de la sección 5.2. Indicá qué requisitos (RF-xx) cubre.
Después decime qué flujos alternativos o excepciones me pueden estar faltando.
```
> Cuando especifiques el segundo o tercer CU, ya conviene crear la skill `caso-de-uso` (ver sección 7).

**Paso 2.3 – Modelo de dominio**
```
A partir de los CU especificados, proponé el modelo de dominio
(clases conceptuales, atributos y relaciones) como diagrama de clases
en Mermaid en docs/04-analisis/modelo-dominio.md. Sin métodos, solo conceptos.
```

**Paso 2.4 – Arquitectura (modo plan primero)**
```
Proponé 2 o 3 opciones de arquitectura y stack para este proyecto,
con ventajas y desventajas según docs/00-proyecto/vision.md (restricciones y RNF).
No elijas vos.
```
Vos elegís. Después:
```
Documentá la arquitectura elegida en docs/05-diseno/arquitectura.md y
registrá la decisión en docs/06-decisiones/ADR-001-arquitectura.md
(plantilla 5.3). Actualizá CLAUDE.md con el stack, cómo correr el
proyecto y cómo correr los tests.
```

**Paso 2.5 – Plan de iteraciones**
```
Actualizá docs/00-proyecto/plan-iteraciones.md: fase actual = Elaboración, y
qué CU entran en cada iteración, priorizando los de mayor riesgo y
los más importantes para el usuario.
```

**Paso 2.6 – Prototipo de arquitectura (esqueleto)**
```
Creá el esqueleto del proyecto según docs/05-diseno/arquitectura.md:
estructura de carpetas, configuración y un test mínimo que pase.
Nada de funcionalidad todavía.
```

✅ **Salida de la fase:** CU clave especificados, modelo de dominio, arquitectura elegida y documentada, esqueleto funcionando y plan de iteraciones.

---

### FASE 3: CONSTRUCCIÓN
**Objetivo:** implementar los CU, iteración por iteración.
**Regla:** no se implementa nada que no tenga su caso de uso o su especificación.

**Para cada caso de uso (una sesión por CU):**

**Paso 3.1 – Plan (modo plan)**
```
Leé docs/03-casos-de-uso/CU-03-<nombre>.md y docs/05-diseno/arquitectura.md.
Proponé un plan de implementación: archivos a crear o modificar,
clases y funciones, y qué tests vas a escribir para el flujo
principal y cada flujo alternativo. No escribas código todavía.
```

**Paso 3.2 – Tests primero (modo por defecto)**
```
Escribí los tests del CU-03 según el plan. Todavía tienen que fallar.
```
> Los tests son el contrato: definen objetivamente cuándo está "terminado".

**Paso 3.3 – Implementación**
```
Implementá el CU-03 hasta que pasen todos los tests. Paso a paso.
```

**Paso 3.4 – Verificación**
- Leé el diff completo.
- Pedile: `Corré todos los tests y mostrame el resultado.`
- Probalo vos a mano.
- Cuando tengas el subagente revisor: `Usá el subagente revisor para revisar los cambios del CU-03 contra su especificación.`

**Paso 3.5 – Cierre**
```
Actualizá docs/00-proyecto/plan-iteraciones.md marcando el CU-03 como
implementado. Si cambió algo del diseño, actualizá docs/.
```
Después: `git commit` y `/clear`.

**Al terminar cada iteración:**
```
Revisá el código de esta iteración contra docs/: ¿hay CU o requisitos
no cubiertos, inconsistencias o código duplicado? Solo listalo.
```

✅ **Salida de la fase:** todos los CU del alcance implementados, con tests que pasan.

---

### FASE 4: TRANSICIÓN
**Objetivo:** dejar el sistema listo para el usuario.

```
Revisá docs/02-requisitos/requisitos.md contra el sistema implementado y armá
una matriz de trazabilidad RF → CU → tests en docs/08-transicion/trazabilidad.md.
```
```
Completá el README.md con: qué es, cómo instalarlo, cómo usarlo y cómo correr los tests.
```
```
Escribí un manual de usuario breve en docs/08-transicion/manual-usuario.md,
basado en los casos de uso.
```
Pruebas con el usuario real → los errores encontrados se corrigen con el ciclo de la Fase 3.

✅ **Salida de la fase:** sistema entregado, documentado y validado por el usuario.

---

## 5. Plantillas

### 5.1 CLAUDE.md del proyecto
```markdown
# <Nombre del proyecto>
<Qué es, para quién y qué problema resuelve: 3 líneas.>

## Al empezar cada sesión
- Leé docs/00-proyecto/plan-iteraciones.md para saber la fase y la iteración actual.

## Metodología
- Proceso Unificado. La documentación vive en docs/ y es la fuente de verdad.
- Trazabilidad: RF-xx → CU-xx → código → tests.
- No implementar nada que no tenga su caso de uso o especificación.
- En cambios de comportamiento, primero el test.

## Estructura y orden (obligatorio)
- docs/ → solo documentos del PU, según el mapa y las convenciones de docs/README.md.
- Ningún archivo suelto en docs/ salvo README.md. Nombres en minúscula, con guiones, sin tildes.
- Todo documento nuevo lleva el encabezado estándar y se registra en docs/README.md.
- Si un documento no encaja en ninguna carpeta, preguntar antes de crearlo.
- Todo lo de Claude va en .claude/. Nada de Claude dentro de docs/.

## Stack
- <lenguaje, framework, base de datos>

## Comandos
- Correr: `<comando>`
- Tests: `<comando>`

## Reglas
- No agregar dependencias sin preguntar.
- Si algo no está definido en docs/, preguntar en lugar de suponer.
- Las decisiones importantes se registran como ADR en docs/06-decisiones/.
```

### 5.2 Caso de uso
```markdown
# CU-XX: <Nombre>
- **Actor principal:**
- **Requisitos que cubre:** RF-xx, RF-yy
- **Precondiciones:**
- **Postcondiciones:**

## Flujo principal
1. El actor ...
2. El sistema ...

## Flujos alternativos
- **2a.** Si ..., el sistema ...

## Excepciones
- **E1.** ...

## Reglas de negocio
- ...

## Criterios de aceptación
- [ ] ...
```

### 5.3 Decisión de arquitectura (ADR)
Archivo: `docs/06-decisiones/ADR-XXX-<tema>.md`
```markdown
# ADR-XXX: <Título>
- **Fecha:**
- **Estado:** propuesta | aceptada | reemplazada por ADR-YYY

## Contexto
<Qué problema o necesidad obliga a decidir.>

## Opciones consideradas
1. ...
2. ...

## Decisión
<Qué se eligió.>

## Motivo y consecuencias
<Por qué, y qué implica.>
```

### 5.4 Skill
Archivo: `.claude/skills/<nombre>/SKILL.md`
```markdown
---
name: caso-de-uso
description: Usar cuando haya que especificar o modificar un caso de uso en docs/03-casos-de-uso/.
---
1. Leer docs/02-requisitos/requisitos.md y los CU relacionados.
2. Usar la plantilla de caso de uso (actor, precondiciones, flujos, excepciones, criterios de aceptación).
3. Indicar qué RF cubre.
4. Señalar flujos alternativos que puedan faltar.
5. No inventar reglas de negocio: marcar como pendiente lo que no esté definido.
```

---

## 6. Cómo lograr que divague poco

1. **Especificación antes que código:** qué hace, criterios de aceptación y qué queda fuera. Primero el plan; vos lo revisás; recién después implementa.
2. **Tareas chicas:** "implementá el CU-07 con sus tests", no "hacé el módulo completo".
3. **Tests como contrato:** definen objetivamente qué es "terminado".
4. **Corregir una vez y dejarlo escrito:** cada corrección se convierte en una regla del CLAUDE.md o de una skill.
5. **Contexto limpio:** una tarea por sesión, y `/clear` al terminar.

---

## 7. Evolución: qué incorporar y cuándo

No empieces por acá. Cada etapa se suma cuando la anterior ya te sale natural.

| Etapa | Qué incorporar | Señal de que es el momento |
|-------|----------------|----------------------------|
| **1. Base** | CLAUDE.md, `docs/`, git, el ciclo de sesión | Desde el día 1. |
| **2. Skills** | Para el Proceso Unificado: `caso-de-uso`, `modelo-de-dominio`, `decision-arquitectura` (ADR) e `implementar-caso-de-uso` (leer la especificación → planificar → tests primero → implementar → actualizar docs) | Le explicaste lo mismo a Claude dos o tres veces. |
| **3. Hooks** | Correr el linter o los tests automáticamente después de cada edición | Ya tenés tests y te olvidás de correrlos. |
| **4. Subagentes** | `revisor` (revisa contra la especificación, con ojos frescos) y `tester` | El proyecto creció y querés una verificación independiente. |
| **5. MCP** | Base de datos de desarrollo, GitHub, etc. | Le estás copiando datos a mano a Claude. |
| **6. Memoria persistente** | Por ejemplo Engram, con una regla en CLAUDE.md: "al empezar, buscá en la memoria; al terminar, guardá un resumen" | El proyecto es grande y perdés detalles entre sesiones, aunque `docs/` esté al día. |
| **7. Varios modelos** | Uno construye y otro revisa (por ejemplo, Claude Code implementa y Codex revisa) | Dominás un solo agente con buen método. |

**Delegar a subagentes o a otros modelos, solo con un motivo concreto.** Más agentes no significan mejor resultado, sino más coordinación.

---

## 8. Referencia rápida de Claude Code

| Acción | Cómo |
|--------|------|
| Iniciar | `claude` (dentro de la carpeta del proyecto) |
| Retomar la última conversación | `claude --continue` |
| Elegir una conversación anterior | `claude --resume` (o `/resume` estando adentro) |
| Cambiar de modo (plan / por defecto / auto) | `Shift+Tab` |
| Interrumpir a Claude mientras trabaja | `Esc` |
| Borrar el contexto y empezar limpio | `/clear` |
| Generar un CLAUDE.md inicial | `/init` |
| Invocar una skill a mano | `/nombre-skill` |
| Configuración | `/config` |
| Salir | `/exit` |
| Mencionar un archivo puntual | `@docs/02-requisitos/requisitos.md` |

---

## 9. Errores comunes

| Error | Solución |
|-------|----------|
| Pedir "haceme el sistema" | Pedir que te entreviste. Avanzar artefacto por artefacto. |
| Sesiones eternas con muchos temas | Una tarea por sesión, después `/clear`. |
| Decisiones que quedan solo en la conversación | Registrarlas como ADR o en CLAUDE.md. |
| Aceptar cambios sin leerlos | Leer siempre el diff. Modo por defecto mientras aprendés. |
| Documentos que "suenan bien" pero nadie validó | Pedir "solo lo que yo dije, marcá tus suposiciones". Revisar todo. |
| CLAUDE.md enorme | Que sea corto. El detalle va en `docs/` o en skills. |
| Corregir lo mismo varias veces | Convertir la corrección en una regla o una skill. |
| Instalar muchos MCP, skills o agentes "por las dudas" | Sumar cada pieza solo cuando haga falta (sección 7). |
| Ir al código demasiado rápido | No arrancar la construcción sin CU especificados y arquitectura definida. |

---

## 10. Checklist de cada sesión

- [ ] ¿Abrí Claude Code en la carpeta correcta?
- [ ] ¿Leyó el plan de iteraciones y sabe cuál es la tarea de hoy?
- [ ] ¿Acordamos un plan antes de ejecutar?
- [ ] ¿Leí el diff y corrí los tests?
- [ ] ¿Quedaron actualizados los documentos de `docs/` (y el ADR, si hubo una decisión)?
- [ ] ¿Tuve que corregir algo dos veces? → convertirlo en una regla.
- [ ] ¿Hice commit?
- [ ] ¿Hice `/clear`?
- [ ] Si dejé algo a medias: ¿quedó anotado en `docs/` lo avanzado y lo que falta?
