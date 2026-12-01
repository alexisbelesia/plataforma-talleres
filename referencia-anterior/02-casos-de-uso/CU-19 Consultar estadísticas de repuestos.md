# CU-19 Consultar estadísticas de repuestos

| | |
|---|---|
| **Actor principal** | Responsable del taller |
| **Objetivo** | Ver qué repuestos usa el taller y cuánto gana con ellos. |
| **Módulo** | Inventario |
| **Iteración** | 3 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-4 Inventario |
| **Votos del equipo** | Core 7 · PF 11 · Futuro 5 · No lo entiendo 2 |

## Descripción breve
El Responsable consulta los artículos más usados por modelo, categoría y período, los que mas se agotan, la existencia recomendada (segun frecuencia de uso) y el resultado económico (costo, precio cobrado y ganancia) por orden y período.

## Reglas y notas
- Entre talleres solo datos anónimos y agregados (RN-18). DP-07.

## Requisitos que cubre
- **RF-INV-23.** TallTrack contabilizará cuántas veces y con qué frecuencia el taller usa cada artículo y cada tipo de repuesto, aunque no lleve control de existencias.
- **RF-INV-24.** TallTrack sugerirá a cada taller una existencia recomendada por artículo según su frecuencia de uso.
- **RF-INV-25.** Cada taller podrá consultar estadísticas de su consumo: artículos y tipos más usados, por modelo de vehículo y por período, y artículos que se agotan con frecuencia.
- **RF-INV-26.** Cada taller podrá consultar el resultado de sus operaciones con repuestos: costo, precio cobrado y ganancia, por orden de trabajo y por período.
- **RF-INV-27.** TallTrack podrá elaborar estadísticas de consumo entre talleres solo con datos anónimos y agregados, que no identifiquen talleres, personas ni vehículos.

## Diagrama
![Diagrama de casos de uso](CU-19_diagrama.png)

Fuente: `CU-19_diagrama.puml`.
