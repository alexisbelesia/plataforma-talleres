# Documentación del proyecto (Proceso Unificado)

Organizada por **disciplinas** del Proceso Unificado. Las fases (Inicio, Elaboración, Construcción, Transición) atraviesan todas las carpetas: cada artefacto nace en una fase y se refina en las siguientes.

| Carpeta | Disciplina | Qué contiene |
|---|---|---|
| `00-proyecto/` | Gestión del proyecto | `vision.md`, `riesgos.md`, `plan-iteraciones.md`, `guia-de-trabajo.md`, `iteraciones/` (evaluación de cada iteración), `notas/` (notas de sesión y entrevistas) |
| `01-negocio/` | Modelado del negocio | Cómo se trabaja hoy en el taller: procesos, roles y circuitos |
| `02-requisitos/` | Requisitos | `glosario.md`, `requisitos.md` (RF, RNF, RN), `especificacion-suplementaria.md` |
| `03-casos-de-uso/` | Requisitos (casos de uso) | `diagrama-general.md` y un archivo por caso de uso: `CU-01-<nombre>.md` |
| `04-analisis/` | Análisis | `modelo-dominio.md`, diagramas de secuencia del sistema |
| `05-diseno/` | Diseño | `arquitectura.md`, `modelo-datos.md` (DER), `despliegue.md`, `ui/` (bocetos) |
| `06-decisiones/` | Decisiones de arquitectura | Un ADR por decisión: `ADR-001-<tema>.md` |
| `07-pruebas/` | Pruebas | `plan-pruebas.md` |
| `08-transicion/` | Despliegue y transición | `trazabilidad.md`, `manual-usuario.md` |

## Convenciones
- Nombres en minúscula, con guiones, sin tildes, ñ ni espacios.
- Los artefactos con ID llevan el ID adelante: `CU-01-reservar-turno.md`, `ADR-001-base-de-datos.md`, `IT-01-evaluacion.md`.
- Las notas de sesión llevan la fecha adelante: `2026-11-30-entrevista-inicio.md`.
- Los diagramas van dentro del `.md` (Mermaid o PlantUML).
- Cada documento empieza con el encabezado estándar:

```markdown
# <Título>

- **Estado:** Borrador | En revisión | Aprobado (vN)
- **Fase:** Inicio | Elaboración | Construcción | Transición
- **Última actualización:** AAAA-MM-DD
- **Relacionados:** <rutas de otros documentos>
```

## Estado de los artefactos

| Artefacto | Estado |
|---|---|
| `00-proyecto/vision.md` | Aprobado (v1) |
