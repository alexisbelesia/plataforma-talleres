# Plataforma para talleres automotrices
Plataforma para talleres medianos y propietarios de vehículos en Argentina.
El dolor #1 a resolver es turnos y agenda. Se valida primero en mi taller.

## Al empezar cada sesión
- Leé docs/00-proyecto/plan-iteraciones.md (si existe) para saber la fase y la iteración actual.
- Si no existe todavía, estamos en la fase de Inicio: leé docs/00-proyecto/vision.md.

## Metodología
- Proceso Unificado. La documentación vive en docs/ y es la fuente de verdad.
- Trazabilidad: RF-xx → CU-xx → código → tests.
- No implementar nada que no tenga su caso de uso o especificación.
- Marcá con [SUPUESTO] lo que infieras y con [PENDIENTE] lo que quede abierto.
- Las decisiones importantes se registran como ADR en docs/06-decisiones/.
- La guía del método está en docs/00-proyecto/guia-de-trabajo.md (consultarla solo si hace falta).

## Estructura y orden (obligatorio)
- docs/ → SOLO documentos del Proceso Unificado. El mapa de carpetas y las convenciones
  están en docs/README.md: respetalos siempre.
- Ningún archivo suelto en docs/ salvo README.md. Cada documento va en la carpeta de su disciplina.
- Nombres en minúscula, con guiones, sin tildes, ñ ni espacios.
- Artefactos con ID: el ID adelante (CU-01-<nombre>.md, ADR-001-<tema>.md, IT-01-evaluacion.md).
- Notas de sesión: docs/00-proyecto/notas/AAAA-MM-DD-<tema>.md.
- Diagramas dentro del .md, en Mermaid o PlantUML.
- Todo documento nuevo lleva el encabezado estándar (ver docs/README.md).
- Al crear o cambiar el estado de un documento, actualizá la tabla "Estado de los artefactos" de docs/README.md.
- Si un documento no encaja en ninguna carpeta, preguntame antes de crearlo. No inventes carpetas.
- Todo lo de Claude (skills, subagentes, configuración) va en .claude/:
  skills en .claude/skills/<nombre>/SKILL.md, subagentes en .claude/agents/<nombre>.md.
  Nada de Claude dentro de docs/.
- Código en src/, tests en tests/, scripts auxiliares en scripts/.

## Material de referencia (temporal)
- referencia-anterior/ contiene un análisis previo (proyecto académico,
  equipo de 5 personas, otro alcance). Solo sirve para debatir durante
  Inicio y Elaboración. Empezar por referencia-anterior/LEEME.md.
- NO es fuente de verdad. Nunca copies requisitos, casos de uso ni
  decisiones de ahí sin proponérmelo primero y que yo lo apruebe.
- Al proponer algo de ahí, citá el origen (por ejemplo: RF-TUR-11, CU-15).
- Al cerrar Elaboración, esta carpeta se elimina.

## Stack
- [PENDIENTE] Se define en Elaboración.

## Reglas
- No agregar dependencias sin preguntar.
- Si algo no está definido en docs/, preguntar en lugar de suponer.
