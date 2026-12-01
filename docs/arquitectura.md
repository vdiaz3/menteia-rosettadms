# RosettaDMS: visión y arquitectura

## Problema
Las marcas (por ejemplo, armadoras en México) operan redes de cientos de dealers con DMS distintos: web, escritorio, terminal, Citrix o desarrollos propios. Integrar cada uno por API es caro, lento y depende del proveedor del DMS. El resultado es una marca sin visibilidad, dealers que capturan dos veces y clientes que esperan.

## Solución
1. **Acceso por usuario y contraseña.** El dueño del DMS crea un usuario para el agente con los permisos que decida.
2. **Agentes con computer use.** Operan el DMS como un asesor. Leen reportes, órdenes, inventario, partes y citas, y **también escriben**: capturan citas, pruebas de manejo, órdenes de trabajo, órdenes de servicio, reservas y prospectos.
3. **Aprendizaje con el manual de cada empresa.** Se carga el manual de uso del DMS de esa empresa y sus procesos; el agente arma un playbook por acción, se valida y se reutiliza en todos los dealers con el mismo DMS. Se reentrena si cambian las pantallas.
4. **Dos formas de despliegue:** Rosetta Box (appliance dentro del dealer) y Rosetta Cloud (totalmente autónomo en la nube). Ver más abajo.
5. **Rosetta Schema.** Modelo canónico al que se traduce todo: `Dealer`, `Vehiculo(VIN)`, `OrdenReparacion`, `OrdenServicio`, `Falla(codigo, sintoma)`, `Parte(SKU, existencia, consumo)`, `Cita`, `PruebaManejo`, `Reserva`, `UnidadInventario`, `Lead`, `Llamada`, `Encuesta`.
6. **Entrega a la marca.** Diaria u horaria vía API REST, webhooks o directo al data lake (S3, BigQuery, Snowflake, Azure).
7. **Capa segura de MCP y API (bidireccional).** Expone lectura y escritura del DMS para que agentes de WhatsApp, telefonía, soporte y ventas trabajen con cualquier dealer sin saber qué DMS usa.
8. **Super cerebro.** Benchmark nacional de dealers, predicción de demanda de partes (orden JIT), alerta temprana de calidad y consultas en lenguaje natural.

## Modalidades de despliegue

| | Rosetta Box | Rosetta Cloud |
|---|---|---|
| Qué es | Mini appliance: una computadora pequeña tipo Raspberry Pi o mini PC conectada a la red del dealer | Agentes en escritorios virtuales aislados en la nube, totalmente autónomos |
| Cuándo conviene | DMS de escritorio, terminales o sistemas que solo funcionan en la red local | DMS web, Citrix, RDP o cualquier DMS con acceso remoto |
| Instalación | Se conecta a la corriente y a la red del dealer | Nada que instalar en el dealer |
| Red | Solo conexiones salientes cifradas hacia RosettaDMS; no se abren puertos en el dealer | Conexión remota al DMS con el usuario del agente |
| Escala | Un dispositivo por dealer (o por sucursal) | Elástica: varios agentes en paralelo en horas pico |
| Funciones | Lectura y escritura en el DMS, expuestas por MCP y API | Igual |

Ambas modalidades se pueden combinar con el **conector API** cuando el DMS tiene una (modo híbrido).

## Cómo aprende el DMS
1. **Usuario y contraseña:** el dealer crea el usuario del agente y define sus permisos y horarios.
2. **Manual de uso:** se carga el manual del DMS de esa empresa y sus procesos internos (cómo se agenda, cómo se abre una orden, campos obligatorios, catálogos).
3. **Práctica supervisada:** el agente recorre las pantallas en modo lectura, genera el playbook de cada acción y una persona lo valida antes de habilitar la escritura.
4. **Operación:** lectura y escritura con reglas, límites por acción, validaciones y registro de auditoría. Si una pantalla cambia, el agente se adapta por visión y el playbook se actualiza.

## Acciones de lectura y escritura en el DMS

| Acción | Lee | Escribe |
|---|---|---|
| Citas de servicio | Agenda real del taller | Registra la cita y devuelve el folio |
| Pruebas de manejo | Disponibilidad de unidades y asesores | Agenda unidad, horario y asesor |
| Órdenes de trabajo | Estatus y trabajos | Abre la orden con VIN, síntoma y trabajos |
| Órdenes de servicio | Avance y etapa | Registra avances y trabajos adicionales aprobados |
| Reservas | Inventario de unidades y partes | Aparta unidades o partes para una cita |
| Prospectos | Leads y su seguimiento | Registra leads y actividades en el CRM del DMS |

## Capa MCP y API
Herramientas MCP (y sus equivalentes en la API REST): `buscar_disponibilidad`, `agendar_cita`, `estatus_orden`, `existencia_parte`, `inventario_unidades`, `historial_vin`, `agendar_prueba_manejo`, `crear_orden_trabajo`, `crear_reserva`.

Controles: autenticación por agente, permisos por acción, límites de escritura, validaciones previas, registro de auditoría por llamada y una persona en el ciclo cuando una regla lo pide.

Agentes que se conectan:
- **WhatsApp:** agendan servicio y pruebas de manejo, y dan el estatus del auto.
- **Telefonía:** contestan y llaman con la agenda y las órdenes reales (por ejemplo, la recepcionista IA de Allo).
- **Soporte:** garantías, recalls y estatus con el historial completo del VIN.
- **Ventas:** seguimiento a prospectos, apartado de unidades y pruebas de manejo.

## Componentes
| Componente | Responsabilidad |
|---|---|
| Rosetta Box | Agente de computer use en el dealer, con túnel saliente cifrado hacia el orquestador |
| Workers de Rosetta Cloud | Escritorio virtual aislado por sesión, grabación de pantalla y registro de acciones |
| Orquestador de sesiones | Cola de trabajos por dealer, horarios, reintentos, asignación a Box o Cloud |
| Biblioteca de manuales y playbooks | Manuales de uso por DMS y empresa, playbooks validados por acción |
| Bóveda de credenciales | Cifrado y rotación, sin acceso humano |
| Normalizador | Extracción → Rosetta Schema, validación y deduplicación |
| Gateway API / MCP | Lectura y escritura con reglas, permisos y límites |
| Motor predictivo | Pronóstico de partes JIT, anomalías, patrones de falla |
| Consola de marca | Tablero nacional, alertas, consultas en lenguaje natural |

## Funciones derivadas de quejas comunes
Agenda 24/7 con disponibilidad real · balanceo de capacidad de taller · pieza lista antes de la cita (pre-picking por VIN y síntoma) · estatus del auto en vivo · aprobación digital de trabajos adicionales · recalls proactivos por VIN · vigilancia del tiempo de respuesta a leads · inventario de unidades verificado · historial unificado del cliente · pre-validación de garantías · NPS con cierre de ciclo.

## Modelo de negocio
SaaS pagado por la marca, por dealer conectado al mes. Gratis para el dealer. Planes: Piloto (30 días, 4 dealers con 4 DMS distintos), Red Nacional y Enterprise. La modalidad (Box o Cloud) se elige por dealer según su DMS.

## Riesgos a gestionar
- Términos de licencia de cada DMS respecto a usuarios adicionales o automatizados: el dealer debe revisarlos.
- Escritura en el DMS: errores de captura; se mitigan con validación del playbook, límites por acción y revisión humana configurable.
- Rosetta Box: seguridad física del dispositivo y credenciales locales cifradas; se puede desconectar o revocar en cualquier momento.
- Privacidad (LFPDPPP): minimización y seudonimización de datos personales hacia la marca.
- Carga operativa en el DMS: extracciones pesadas fuera de horario.
