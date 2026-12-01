# CU-18 Gestionar artículos y existencias

| | |
|---|---|
| **Actor principal** | Responsable del taller |
| **Objetivo** | Mantener el catálogo de artículos del taller y, si quiere, sus existencias. |
| **Módulo** | Inventario |
| **Iteración** | 2 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-4 Inventario |
| **Votos del equipo** | Core 45 · PF 8 · Futuro 4 · Descartar 1 · No lo entiendo 2 |

## Descripción breve
El Responsable da de alta artículos (tipo del catálogo común, marca y códigos opcionales), equivalencias y aplicación (autos, marcas, modelos, años), costos y rentabilidad, o los importa desde una planilla. Puede activar el control de existencias para todo o parte del catálogo y registrar entradas y salidas; la existencia resulta de los movimientos.

## Reglas y notas
- Registrar repuestos no exige control de existencias (RN-17).

## Requisitos que cubre
- **RF-INV-01.** TallTrack mantendrá un catálogo común de categorías y tipos de repuestos e insumos, igual para todos los talleres; por ejemplo, Frenos > Pastillas delanteras.
- **RF-INV-03.** Cada taller tendrá su propio catálogo de artículos. Cada artículo pertenecerá a un tipo del catálogo común y podrá registrar nombre, marca, código del fabricante o de la pieza original y unidad de medida.
- **RF-INV-04.** La marca, los códigos y los demás datos particulares de un artículo serán opcionales.
- **RF-INV-05.** El taller podrá registrar equivalencias entre artículos de su catálogo que cumplen la misma función con otra marca o código.
- **RF-INV-06.** El taller podrá registrar, de forma opcional, la aplicación de cada artículo: marcas, modelos y años de vehículo para los que sirve.
- **RF-INV-10.** El taller podrá incorporar artículos y existencias de forma masiva desde una planilla.
- **RF-INV-11.** Cada artículo podrá registrar su costo.
- **RF-INV-12.** El taller definirá un porcentaje de rentabilidad general, que podrá ajustar por categoría o por artículo. TallTrack calculará un precio de venta sugerido a partir del costo y esa rentabilidad, y el personal podrá modificarlo.
- **RF-INV-18.** El taller podrá registrar repuestos presupuestados y usados aunque no lleve control de existencias.
- **RF-INV-19.** El taller podrá activar el control de existencias para todo su catálogo o solo para algunos artículos.
- **RF-INV-20.** Para los artículos con control de existencias, TallTrack registrará entradas, salidas y ajustes con cantidad, fecha, motivo y quién los registró. La existencia resultará de esos movimientos.
- **RF-INV-28.** El Responsable del Taller podrá registrar entradas y ajustes de existencias, costos y rentabilidades, y delegar ese permiso en otros integrantes del personal. El personal asignado a una orden de trabajo podrá confirmar los repuestos usados en ella.

## Diagrama
![Diagrama de casos de uso](CU-18_diagrama.png)

Fuente: `CU-18_diagrama.puml`.
