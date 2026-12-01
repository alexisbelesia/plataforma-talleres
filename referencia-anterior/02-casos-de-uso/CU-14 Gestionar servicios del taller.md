# CU-14 Gestionar servicios del taller

| | |
|---|---|
| **Actor principal** | Responsable del taller |
| **Objetivo** | Definir los servicios que ofrece el taller. |
| **Módulo** | Servicios |
| **Iteración** | 1 |
| **Nivel de detalle** | Breve |
| **Vista del modelo de dominio** | MD-3 Agenda y servicios |
| **Votos del equipo** | Core 31 · PF 3 · Futuro 4 · No lo entiendo 1 |

## Descripción breve
1. El Responsable puede partir de un servicio del catálogo global (categoría > servicio, por ejemplo Motor > Cambio de aceite y filtros) seleccionarlo y agregarle los datos propios del servicio en su taller (codigo, descripcion, precio base, etc.)
2. De esta forma, el taller puede crear su propio catalogo de servicios especificos.
3. Si su servicio no corresponde con ninguna categoría global, crea un servicio propio en la categoria "Otros".
4. Puede definir : Precio indicativo, modalidad de planificación, duración estimada de mano de obra, compatibilidad con vehículos, recursos y especialidades, y tareas y tipos de repuesto sugeridos.

## Flujo principal
1. El responsable ingresa a la gestión de servicios.
2. Selecciona "Crear servicio".
3. Selecciona una categoria y un servicio del catálogo global.
4. Define los datos propios del servicio en su taller.
5. Guarda el servicio.

## Flujos alternativos
- **2a. El servicio no se encuentra en el catálogo global:** El usuario crea un servicio propio en la categoría "Otros".


## Reglas y notas
- Cambios en el catálogo no modifican operaciones históricas (RN-11).



## Requisitos que cubre
- **RF-SER-01.** TallTrack mantendrá un catálogo global de servicios, organizado en categorías, como referencia común para los talleres; por ejemplo, Motor > Cambio de aceite y filtros o Frenos > Cambio de pastillas delanteras.
- **RF-SER-02.** Cada servicio del taller se basará en un servicio del catálogo global, al que el taller agregará sus propios datos. Si ningún servicio global corresponde, el taller creará un servicio propio dentro de "Otros" de la categoría correspondiente, que será privado por defecto.
- **RF-SER-04.** Para cada servicio del taller se podrán definir nombre, descripción, categoría, estado, visibilidad y precio indicativo. El precio indicativo no constituirá un presupuesto; el importe definitivo se establecerá en el presupuesto.
- **RF-SER-05.** Cada servicio del taller tendrá una modalidad de planificación: duración fija, duración estimada, requiere diagnóstico o trabajo abierto.
- **RF-SER-06.** Un servicio será compatible con cualquier vehículo, salvo que el taller lo limite por tipo, marca, modelo, motorización u otra condición.
- **RF-SER-07.** El taller podrá asociar a cada servicio los recursos y las especialidades técnicas que requiere, y sugerencias editables de tareas y de tipos de repuesto del catálogo común (RF-INV-01). Al aplicar el servicio a un vehículo, cada tipo sugerido se resolverá en un artículo según RF-INV-09.
- **RF-SER-09.** Un servicio desactivado no podrá usarse en nuevas operaciones, pero seguirá figurando en los registros históricos.
- **RF-SER-10.** Cada servicio del taller podrá registrar la duración estimada de su mano de obra, que se usará para presupuestarlo.

## Diagrama
![Diagrama de casos de uso](CU-14_diagrama.png)

Fuente: `CU-14_diagrama.puml`.
