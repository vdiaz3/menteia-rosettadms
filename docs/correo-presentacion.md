**Asunto:** RosettaDMS: toda su red de dealers conectada, sin cambiar un solo DMS. Propuesta de piloto

Hola [Nombre]:

Le escribo para presentarle **RosettaDMS** y proponerle un piloto de 30 días con cuatro dealers de su red.

---

**El problema**

Hoy cada grupo distribuidor opera con un DMS distinto: algunos en la nube, otros de escritorio, terminales legadas o desarrollos propios. Como consecuencia:

- **La marca ve tarde y a medias.** La información de servicio, fallas, partes, inventario y citas llega días o semanas después, en reportes manuales o en Excel.
- **El dealer captura dos veces.** Su personal pasa a los portales de la marca lo que ya está en el DMS, y los teléfonos de servicio se saturan.
- **El cliente final paga la fragmentación.** No le contestan para agendar, llega a la cita y la pieza no está, nadie le avisa cuándo está listo su auto y la cotización cambia al pagar.

**El reto**

Resolver esto con el enfoque tradicional, es decir integrar cada DMS por API, toma meses por dealer, depende de que cada proveedor de DMS colabore y cobre, y obliga a modificar software que el dealer no quiere tocar. Con cientos de dealers y una decena de DMS distintos, ese camino no escala.

**La solución: RosettaDMS**

Así como la piedra Rosetta permitió leer tres escrituras distintas, RosettaDMS traduce todos los DMS de su red a un solo idioma:

1. **Conexión sin modificar el DMS.** Si el DMS tiene API, la usamos. Si no la tiene, un agente de IA con *computer use* entra con el usuario y contraseña que crea el propio dealer, aprende a usar el sistema con el manual de uso del DMS de esa empresa y lo opera como un asesor. Muchos dealers quedan en modo híbrido.
2. **Lee y escribe en el DMS.** El agente no solo descarga reportes y consulta existencias: también captura dentro del DMS citas de servicio, pruebas de manejo, órdenes de trabajo, órdenes de servicio, reservas de unidades y partes, y prospectos. Cada escritura tiene reglas, límites y registro de auditoría.
3. **Rosetta Box o Rosetta Cloud.** El agente se instala de dos formas, según el DMS de cada dealer:
   - **Rosetta Box:** un mini appliance, una computadora pequeña tipo Raspberry Pi o mini PC, que se conecta a la red del dealer y opera el DMS desde adentro. Es ideal para DMS de escritorio o que solo funcionan en la red local. Solo hace conexiones salientes cifradas, así que no hay que abrir puertos, y queda listo al conectarlo a la corriente y a la red.
   - **Rosetta Cloud:** totalmente autónomo, en escritorios virtuales aislados en la nube, sin hardware. Es ideal para DMS web, Citrix o con acceso remoto.
4. **Cerebro central.** Todo se normaliza a un modelo de datos común (órdenes, fallas, partes, citas, unidades, leads y llamadas) con el historial por VIN, y se entrega diario o cada hora a su data lake o por API.
5. **Capa segura de MCP y API.** Todo lo anterior queda expuesto para que sus agentes de WhatsApp, de telefonía, de soporte y de ventas trabajen de forma automatizada con cualquier dealer, sin saber qué DMS usa: consultan disponibilidad, agendan citas y pruebas de manejo, abren órdenes, apartan unidades y dan el estatus de un auto. Cada agente tiene su propia autenticación y permisos por acción.
6. **Capa de voz con Allo.** Integramos Allo, un proveedor de telefonía con agentes de IA, para que cada dealer tenga una recepcionista virtual que contesta al segundo tono 24/7, agenda con la disponibilidad real del taller, envía un SMS cuando una llamada no se contesta, hace llamadas de seguimiento y resume cada conversación. La licencia de Allo se contrata aparte y la marca puede patrocinarla para su red.

**Funciones principales**

- Integración de un dealer en minutos cuando su DMS ya está mapeado.
- **Sin costo para el dealer.** Con Rosetta Cloud no instala nada; con Rosetta Box solo conecta el equipo.
- Captura bidireccional en el DMS: citas, pruebas de manejo, órdenes de trabajo y de servicio, reservas y prospectos.
- Pedidos de partes *Just-in-Time* predictivos, cruzando fallas, citas futuras y existencias.
- Alerta temprana de calidad: patrones de falla detectados entre dealers, incluidos los que los clientes reportan por teléfono.
- Agenda 24/7 por voz, WhatsApp y agentes de IA con disponibilidad real.
- Estatus del auto en vivo para el cliente.
- Vigilancia del tiempo de respuesta a leads, con escalamiento automático.
- Inventario de unidades verificado desde el DMS.
- Consola nacional con desempeño comparable de todos los dealers y consultas en lenguaje natural.
- Seguridad: usuario revocable por el dealer, credenciales en bóveda, sesiones grabadas, escritura con reglas y auditoría, y cumplimiento de la LFPDPPP.

**Propuesta de piloto (30 días)**

Le proponemos seleccionar **4 dealers con DMS distintos**, idealmente uno en la nube o con API, uno de escritorio, uno con sistema legado y uno con desarrollo propio. Los de escritorio y legado normalmente usan Rosetta Box y los demás Rosetta Cloud; nosotros enviamos e instalamos los equipos.

| Semana | Entregable |
|---|---|
| 1 | Usuarios dados de alta, manuales de uso del DMS cargados, Rosetta Box instalados donde aplique y primer dealer sincronizando |
| 2 | Los 4 dealers conectados con datos diarios de servicio, partes e inventario |
| 3 | Consola de red con indicadores comparables y primeras alertas de partes |
| 4 | Escritura en el DMS activa (citas y pruebas de manejo) desde un agente de la marca y, opcionalmente, recepcionista de voz en un dealer |

**Lo que necesitamos de su lado:** un responsable del piloto, la presentación con los 4 dealers (cada uno crea un usuario en su DMS en unos 10 minutos y nos comparte su manual de uso del DMS), un punto de red y corriente donde se use Rosetta Box, y el destino de los datos (API, data lake o archivo).

**Cómo mediremos el éxito:** los 4 dealers sincronizando a diario sin intervención manual, los datos de 4 DMS consolidados en un solo formato, al menos una cita y una prueba de manejo capturadas en el DMS desde un agente de la marca, y autos detenidos por partes detectados con su recomendación de pedido.

Le comparto un video de 30 segundos y la página con la demo de la consola:

- Video: https://cdn.jsdelivr.net/gh/vdiaz3/menteia-rosettadms@main/media/rosettadms-intro-30s.mp4
- Sitio: **https://rosettadms.menteia.com**

¿Le parece si agendamos 30 minutos la próxima semana para revisarlo y definir los dealers participantes?

Saludos,

[Su nombre]
[Cargo] · MenteIA
[Teléfono / WhatsApp]
[Correo]
