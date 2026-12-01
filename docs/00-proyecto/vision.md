# Documento de Visión

- **Estado:** Aprobado (v1)
- **Fase:** Inicio
- **Última actualización:** 2026-11-30
- **Relacionados:** `02-requisitos/glosario.md`, `02-requisitos/requisitos.md`, `00-proyecto/riesgos.md`

**Convenciones:**
- **[SUPUESTO]** es algo que el analista infirió y que el cliente no afirmó explícitamente.
- **[PENDIENTE]** es un tema que quedó abierto y requiere decisión o más detalle.

---

## 1. Propósito

Construir una aplicación para talleres automotrices que cumpla tres objetivos:
- Solucionar los dolores diarios de los mecánicos.
- Ayudar a gestionar el negocio.
- Generar dinero.

La aplicación también la usarán los propietarios de los vehículos y los empleados de los talleres. La intención es aportar tecnología que facilite las actividades de todos esos actores.

## 2. Contexto y situación actual

**Sobre el emprendedor:**
- Es dueño de un taller, que se usará para validar el producto.
- Está por recibirse de Ingeniero en Sistemas de Información.
- Este es su primer proyecto profesional como emprendedor.

**Cómo se trabaja hoy:**
- Los talleres gestionan turnos, presupuestos y trabajos con **papel y cuaderno**, **WhatsApp** y **Excel/planillas**.
- El taller del emprendedor usa un sistema hecho por un amigo hace más de 10 años. Sus problemas:
  - La carga de datos y la extracción de información llevan mucho tiempo, y eso no se refleja en ganancia.
  - Es un sistema viejo, hecho de forma poco profesional y sin relevar bien las necesidades del negocio.

## 3. Problema

En el taller, los cuatro dolores siguientes generan pérdida de tiempo o de dinero:

| Dolor | Prioridad |
|---|---|
| Turnos y agenda | **#1**: el primero a resolver |
| Presupuestos y cobros | Alta |
| Comunicación interna (técnicos ↔ ventas) y con el cliente | Alta |
| Repuestos y stock | Alta |

**Dolores puntuales mencionados:**
- No se sabe qué recursos del taller están ociosos y cuáles están ocupados.
- No se conoce qué trabajos son los más rentables.
- Hoy **no se estima la duración** de un trabajo al dar el turno.
- La mano de obra se cobra como "cantidad de horas × valor hora", ajustado por intuición. El emprendedor toma como referencia el valor hora de FAATRA, pero nunca logró cobrarlo.

## 4. Segmento objetivo y alcance geográfico

- **Talleres:** de tamaño mediano (4 a 15 personas) en un primer momento.
- **Geografía:** toda Argentina.
- **Estrategia de despliegue:** primero el taller propio, pero diseñado para que lo usen muchos talleres.

## 5. Actores

| Actor | Descripción | Permisos |
|---|---|---|
| Dueño / responsable del taller | Toma decisiones del negocio y mira números y rentabilidad. | Total. |
| Recepción / ventas | Atiende al cliente, da turnos y arma presupuestos. | Todo, excepto la configuración de parámetros de negocio (rentabilidades, etc.) y las decisiones reservadas al dueño. |
| Jefe de taller | Distribuye los trabajos entre los mecánicos. | [PENDIENTE] Se define en requisitos. |
| Mecánico / técnico | Ejecuta los trabajos. | [PENDIENTE] Se define en requisitos. |
| Propietario del vehículo | Ve sus autos, su historial y sus vencimientos, y reserva turnos. | [PENDIENTE] Se define en requisitos. |
| Tercero autorizado (persona u otro taller) | Ve el historial de un vehículo con permiso del propietario. | Solo lo que el propietario autorice. |

## 6. Necesidades por actor

### 6.1 Taller (dueño, recepción y jefe de taller)

**Turnos y recursos**
- Ordenar el proceso de turnos.
- Tomar decisiones según los recursos disponibles, ociosos u ocupados.
- Al asignar un turno, que el sistema recomiende disponibilidad y duración. Debe considerar dos cosas:
  - Encontrar el hueco adecuado (día, hora, mecánico y recurso).
  - Priorizar los trabajos más rentables.
- Recursos que limitan la capacidad:
  - Horas de mecánico.
  - Elevadores y fosas.
  - Equipos especiales.
  - Espacio para guardar autos.

**Presupuestos y rentabilidad**
- Presupuestar trabajos y redefinir presupuestos.
- Ver la rentabilidad.

**Trabajos y trazabilidad**
- Manejar el estado de cada trabajo.
- Asignar trabajos a los empleados.
- Registrar información al ingreso del vehículo, durante la reparación y en la entrega.
- Registrar cada trabajo para lograr la trazabilidad de cada vehículo.

**Repuestos**
- Manejar el stock de repuestos. El control de stock es **opcional** para cada taller.
- Cargar datos de forma masiva desde una planilla, para facilitar la adopción.

**Comunicación y comercial**
- Facilitar la comunicación entre los técnicos y ventas o atención al cliente.
- Agilizar la comunicación con el cliente.
- Notificar vencimientos pendientes y enviar promociones para generar más trabajo.

**Finanzas**
- Controlar los ingresos y egresos de dinero.
- Llevar una agenda de pagos.
- Facturar con **factura electrónica de ARCA**.
- Facturar con varias cuentas (por ejemplo, varios monotributistas). Esto incluye:
  - Control de lo facturado por cada cuenta.
  - Distribución de la facturación para no superar la categoría de cada una.

**Empleados**
- Gestionar los empleados por rol.

### 6.2 Mecánico / técnico
- Tener una **agenda diaria** con los trabajos asignados y sus horarios.
- Registrar el inicio y el fin de cada trabajo, para aprender duraciones reales.
- Cargar el **kilometraje** del vehículo.
- Informar el estado del vehículo: terminado, esperando repuesto, etc.
- Comunicar el **diagnóstico** y los repuestos necesarios.
- Solicitar repuestos no presupuestados.
- Hacer toda esa comunicación con ventas **por medio de la aplicación**.
- Ver el historial del vehículo para sacar conclusiones profesionales.

### 6.3 Propietario del vehículo
- Ver sus autos, el historial de mantenimiento y los próximos mantenimientos.
- Ver talleres cercanos.
- **Reservar turnos.**
- Compartir el permiso para que otra persona u otro taller vea el historial.
- Transferir el historial del vehículo.
- Recibir alertas de vencimientos: VTV, obleas de GNC y pagos frecuentes relacionados con el vehículo.
- Recibir los avisos por **notificaciones de la app propia**.
- Poder usarlo **sin registro al principio**.

**Valor principal para que el propietario adopte la app:**
- Historial y vencimientos.
- Reserva de turnos.

## 7. Reglas de negocio conocidas

**Historial y acceso**
- **Propiedad del historial:** el historial **sigue al vehículo (patente)**.
- **Acceso de terceros:** otro taller o persona ve el historial **solo si el propietario lo autoriza**.
- **Personas vinculadas al vehículo:** quien trae el vehículo no siempre es el propietario. Se distinguen tres figuras:
  - **Propietario declarado.**
  - **Persona autorizada.**
  - **Persona de contacto.**
- **Declaración de propiedad:** declarar la propiedad no constituye una verificación legal.

**Aprobaciones**
- **Presupuesto previo:** ningún trabajo ni repuesto se ejecuta sin presupuesto aprobado, **incluido el diagnóstico**.
- **Ampliaciones:** las ampliaciones del trabajo también requieren aprobación.

**Precios y costos**
- **Visibilidad para el cliente:** el cliente ve precios, **nunca costos ni rentabilidad**.
- **Repuestos:** se cobran con una rentabilidad de entre el 30 y el 40 % sobre el costo.
- **Mano de obra:** se cobra como horas × valor hora, ajustado por criterio. Es un esquema mixto.
- **Pago a mecánicos:** hoy es un porcentaje de la mano de obra, pero podría ser sueldo fijo o mixto.
  - [SUPUESTO] El sistema debería contemplar los tres esquemas.

**Planificación de turnos**
- **Modalidad por servicio:** cada servicio tiene una modalidad de planificación:
  - **Duración fija.**
  - **Duración estimada.**
  - **Requiere diagnóstico:** se reserva solo el diagnóstico.
  - **Trabajo abierto.**
- **Confirmación de turnos:** para cada servicio, el taller configura cómo se resuelven los turnos que solicita el cliente:
  - **Confirmación automática.**
  - **Asignación manual por el taller:** fecha, hora, mecánico y recurso.

**Datos**
- **Datos entre talleres:** solo se usan de forma **anónima y agregada**.
- **Migración:** se empieza de cero, sin migrar datos del sistema actual.

## 8. Restricciones

- **Equipo:** una sola persona, dedicada full-time.
- **Plazo deseado:** algo usable en el taller propio en **1 a 2 meses**.
- **Facturación:** factura electrónica de ARCA requerida.
- **Adopción:** los mecánicos tienen que usar la aplicación. El emprendedor reconoce que posiblemente haya resistencia.
- **Lado inicial del producto:** se lanzan **ambos a la vez**, taller y propietario.

## 9. Modelo de negocio

- **Monetización inicial:** [PENDIENTE] No está definida; se discutirá más adelante.
- **Ideas a futuro, mencionadas por el emprendedor:**
  - Conocer el uso de repuestos de cada taller y vender esa información.
  - Armar una distribuidora.
  - Crear un marketplace donde las repuesteras publiquen catálogos, cobrando por venta.
- **Uso y venta de datos:** los datos entre talleres solo se usan de forma anónima y agregada (ver la sección 7).
  - [PENDIENTE] Consentimiento y encuadre en la Ley 25.326.

## 10. Criterios de éxito

Metas iniciales para el primer incremento, medidas en el taller propio después de 8 semanas de uso. Se revisan al cerrar la Elaboración.

| Criterio | Meta |
|---|---|
| Turnos | El 80 % de los turnos se registra en la app (no por WhatsApp ni en el cuaderno). |
| Adopción de los mecánicos | El 90 % de los trabajos tiene registrado el inicio y el fin. |
| Duraciones reales | Se conoce la duración real de los 10 servicios más frecuentes, con al menos 5 registros cada uno. |
| Reemplazo | El sistema anterior deja de usarse para turnos. |

## 11. Temas abiertos

### Parcialmente resueltos

- **Modo de reserva y catálogo de duraciones:** cada servicio tiene una modalidad de planificación, y el taller configura por servicio si los turnos que solicita el cliente se confirman automáticamente o los asigna a mano (ver la sección 7).
  - [PENDIENTE] Cómo se definen y ajustan las duraciones fijas y estimadas de cada servicio.
  - [PENDIENTE] Si la confirmación automática se permite para cualquier modalidad o se limita a algunas (por ejemplo, duración fija).
- **Avisos sin registro:** el taller genera un **mensaje prearmado para enviar por WhatsApp**, y los presupuestos se envían con un **enlace**.

### Abiertos

**Producto y alcance**
- [PENDIENTE] **Alcance del primer incremento:**
  - [SUPUESTO] El plazo de 1 a 2 meses, con una sola persona y ambos lados del producto más la facturación de ARCA, probablemente no alcanza para todo.
- [PENDIENTE] **Módulo de finanzas:** definir si entra en el primer incremento.
- [PENDIENTE] **Mantenimiento preventivo:** cómo se calcula el próximo mantenimiento, por kilómetros o por tiempo.
- [PENDIENTE] **Telemetría OBD-II/GPS:** si entra en la visión como evolución futura.

**Datos y privacidad**
- [PENDIENTE] **Transferencia del historial:** cómo se transfiere el historial y los permisos cuando el vehículo cambia de dueño.
- [PENDIENTE] **Privacidad entre talleres:** qué ve un taller de los clientes cargados por otro taller (Ley 25.326).
- [PENDIENTE] **Catálogo común entre talleres:** un catálogo común de servicios y tipos de repuesto, necesario para vender información de uso de repuestos.

**Facturación**
- [PENDIENTE] **Facturación con varias cuentas:** validar el esquema con el contador antes de diseñarlo.

**Personas y adopción**
- [PENDIENTE] **Incentivos para los mecánicos:** qué los motivaría a adoptar la app.
  - [SUPUESTO] Una opción es que vean en la app la mano de obra registrada y su comisión acumulada.
- [PENDIENTE] **Permisos detallados:** permisos de jefe de taller, mecánico y propietario.
