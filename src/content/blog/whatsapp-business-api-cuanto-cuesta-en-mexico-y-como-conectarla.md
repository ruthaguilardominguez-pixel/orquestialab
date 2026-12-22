---
title: "WhatsApp Business API: cuánto cuesta en México y cómo conectarla"
description: "Lee en el blog de OrquestiaLab: WhatsApp Business API: cuánto cuesta en México y cómo conectarla"
pubDate: 2026-12-22
image: "/images/blog/whatsapp-business-api-cuanto-cuesta-en-mexico-y-como-conectarla-1.webp"
imageAlt: "Teléfono con una conversación de mensajería rodeado de paneles de costos y tarifas por tipo de mensaje"
cajaWord: "conectarla"
---
![Teléfono con una conversación de mensajería rodeado de paneles de costos y tarifas por tipo de mensaje](/images/blog/whatsapp-business-api-cuanto-cuesta-en-mexico-y-como-conectarla-1.webp)

La respuesta corta: en México, la tarifa de Meta es de **0,0085 USD (0,1565 MXN) por mensaje de utilidad, autenticación o servicio** y **0,0397 USD (0,7298 MXN) por mensaje de marketing**, vigente desde el 1 de octubre de 2026. Se cobra por mensaje entregado, no por conversación.

La respuesta completa: esa tarifa es solo una parte de la factura. El costo total de la WhatsApp Business API tiene tres componentes, y quien solo mira el primero suele llevarse una sorpresa al segundo mes.

Aquí están los tres, con números oficiales, y después el paso a paso real para conectarla.

## El costo tiene tres partes, no una

**1. La tarifa por mensaje de Meta.** Es pública y la fija Meta. Desde el 1 de julio de 2025 el modelo dejó de ser por conversación y pasó a ser por mensaje entregado. Si un mensaje no se entrega, no se cobra. Puedes consultar el detalle en la [documentación oficial de precios de Meta](https://developers.facebook.com/docs/whatsapp/pricing/).

CategoríaTarifa por mensaje entregado en México (USD)Tarifa por mensaje entregado en México (MXN)Marketing0,03970,7298Utilidad0,00850,1565Autenticación0,00850,1565Servicio0,00850,1565Meta Business Agent (respuestas con IA)2,00 USD por millón de tokensNo aplica (se factura en USD)

**2. La cuota de tu proveedor de servicio.** Los proveedores de servicio de WhatsApp (BSP, por sus siglas en inglés) cobran su propia cuota por la plataforma, el soporte y la integración. Esa cuota la define cada proveedor y no la publica Meta. Algunos la estructuran por mensaje, otros por mes y otros por usuario. Comparar solo la tarifa de Meta sin mirar esta parte deja la comparación a medias.

**3. El desarrollo y la integración.** Si eliges el camino directo por la Cloud API, necesitas construir la conexión: envío de mensajes, plantillas, webhooks, control de errores, panel de control. Si eliges un BSP, esta parte viene resuelta, pero sigue existiendo el trabajo de conectar el chat con tus pedidos, tu inventario o tu cobranza. Ese es el punto donde la mayoría de los proyectos se quedan a medio camino.

La tarifa de Meta es la misma sin importar por dónde entres. Lo que cambia es cuánto pagas por encima de ella.

## Los dos tipos de mensaje que más vas a usar

![Tableta con una tabla comparativa de tipos de mensaje y su tarifa por categoría](/images/blog/whatsapp-business-api-cuanto-cuesta-en-mexico-y-como-conectarla-2.webp)

**Mensajes de utilidad.** Son los transaccionales: confirmación de pedido, aviso de envío, recordatorio de cita, estado de una factura. Se envían como plantilla aprobada y cuestan 0,0085 USD por mensaje en México.

**Mensajes de servicio.** Son las respuestas libres dentro de la conversación: cuando el cliente te escribe y tu equipo o tu sistema contesta. También cuestan 0,0085 USD, pero aquí aplica el tramo gratuito que veremos más abajo.

La diferencia entre estos dos y un mensaje de marketing es de casi cinco veces. No es un detalle menor: define tu factura.

## Una calculadora conceptual con números reales

Supongamos que tu operación envía **1.000 mensajes de utilidad al mes**: confirmaciones y avisos a clientes en México.

1.000 × 0,0085 USD = **8,50 USD al mes** de tarifa de Meta.

Si esos mismos 1.000 mensajes fueran de marketing promocional:

1.000 × 0,0397 USD = **39,70 USD al mes**.

Es una estimación aritmética con la tarifa publicada, no un precio cerrado. Falta sumar la cuota de tu proveedor y el desarrollo inicial. Pero te da la proporción, que es lo que necesitas para decidir: el volumen de mensajes pesa mucho más que la tarifa unitaria cuando hablas de marketing, y casi no pesa cuando hablas de utilidad.

Para comparar magnitudes: en España, la misma fuente publica 0,0707 USD por mensaje de marketing y 0,02 USD por mensaje de utilidad o servicio. Son tarifas de referencia por mercado, no un caso de cliente ni una proyección de tu operación.

Cuando ya estás enviando, medir el costo por mensaje y por conversación evita que la factura crezca sin explicación. Ese control vive en un [dashboard de seguimiento](https://orquestialab.com/dashboards), no en la hoja de cálculo que se actualiza a mano.

## Qué puedes bajar de la factura sin recortar servicio

Cuatro decisiones de operación reducen la factura sin quitarle nada al cliente.

**Aprovecha la ventana de entrada gratuita.** Si el cliente llega desde un anuncio que hace clic a WhatsApp y respondes dentro de la ventana de atención, esa respuesta no se cobra. Y tampoco los mensajes de los días siguientes mientras esa ventana siga abierta, hasta 7 días. Los mensajes del Meta Business Agent sí se cobran aparte.

**Usa el tramo gratuito de servicio.** Cada número de teléfono de empresa tiene 1.000 mensajes de servicio gratuitos al mes. No se acumulan de un mes a otro y solo empiezas a pagar desde el mensaje 1.001.

**No pagues por lo que escribe el cliente.** Los mensajes que el usuario te envía no se cobran. Nunca.

**Prefiere plantillas de utilidad antes que marketing masivo.** Un aviso de "tu pedido salió" cuesta 0,0085. Una promoción cuesta 0,0397. Si la conversación no necesita promoción, no la uses.

![Panel con una barra de consumo mensual: el tramo gratuito de servicio iluminado y el tramo ya facturable bloqueado](/images/blog/whatsapp-business-api-cuanto-cuesta-en-mexico-y-como-conectarla-3.webp)

## Cómo conectarla: dos caminos posibles

![Diagrama del flujo de conexión a la WhatsApp Business API con sus piezas y el webhook de eventos](/images/blog/whatsapp-business-api-cuanto-cuesta-en-mexico-y-como-conectarla-4.webp)

**Camino A: contratar un proveedor de servicio (BSP).** El proveedor ya tiene la integración hecha, el panel, las plantillas y el soporte. Tú configuras la cuenta, conectas tu número y empiezas a enviar en cuestión de días. Pagas su cuota y la tarifa de Meta pasa por él.

**Camino B: ir directo por la Cloud API de Meta con tu propio desarrollo.** No hay intermediario: Meta te factura directo y tú construyes la integración. Es más barato en cuota mensual y más exigente en trabajo técnico, porque el mantenimiento también es tuyo.

Ninguno de los dos es "el correcto". El primero encaja cuando necesitas operar ya. El segundo, cuando tu operación tiene reglas propias que un panel genérico no resuelve.

Ese es justamente el punto que define un [bot de WhatsApp bien implementado](https://orquestialab.com/bots-de-whatsapp): la conversación funciona y además se conecta con pedidos, clientes y cobros. Y si la conversación va a terminar alimentando pedidos, cobros o inventario, la decisión técnica pesa menos que la de diseño: eso se resuelve con [automatización de procesos](https://orquestialab.com/automatizacion-de-procesos), no con más mensajes.

## Las piezas que necesitas tener listas

Sin esto no arranca ninguno de los dos caminos:

- **Portafolio de negocio de Meta.** El contenedor donde viven tus activos.
- **Cuenta de WhatsApp de empresa.** La cuenta comercial, asociada al portafolio.
- **Cuenta de mensajería.** Maneja las plantillas y la facturación.
- **App de Meta.** La aplicación técnica desde la que envías mensajes.
- **Token de acceso con permisos.** La credencial que autoriza los envíos.
- **Número de teléfono de empresa.** Un número que puedas dedicar, no compartido con uso personal.
- **Verificación del negocio confirmada.** Influye en la capacidad de envío y en el estatus de cuenta oficial.

Para la puesta en marcha tienes dos opciones: **Embedded Signup**, que es el registro asistido dentro de otra aplicación, o la creación manual de la app en el panel de Meta.

## Requisitos que suelen frenar el arranque

- **Las plantillas deben aprobarse antes de enviarse.** Y son el único tipo de mensaje que puedes mandar fuera de la ventana de atención de 24 horas.
- **Necesitas opt-in del usuario** antes de enviar plantillas. Sin consentimiento, no hay envío válido.
- **Necesitas un endpoint que reciba webhooks.** Los mensajes entrantes y los estados de entrega llegan por ahí. Sin webhook no ves lo que pasa.
- **Respetar los límites por defecto:** 80 mensajes por segundo por número y 1 mensaje cada 6 segundos al mismo usuario.

## Errores típicos al conectar

**Usar un número que ya está en la app normal de WhatsApp.** Un número de la app personal no se puede conectar tal cual: hay que dedicar un número al negocio. Con la app de WhatsApp Business existe un registro de coexistencia que permite conectar el número que ya usas, pero no todas las configuraciones lo admiten y conviene confirmarlo antes de migrar.

**Enviar sin plantillas aprobadas.** El mensaje se rechaza y el caso se vuelve un bucle de soporte innecesario.

**Olvidar el webhook.** Envías bien y no recibes nada. Sin endpoint no hay respuestas ni estado de entrega, y te quedas operando a ciegas.

**No tener opt-in.** Es la causa más común de bloqueos de cuenta. El consentimiento se registra, no se asume.

**Esperar que todo funcione sin verificación.** Si el negocio no está verificado, la capacidad de envío queda limitada. Es un trámite que conviene resolver antes de la primera campaña, no después.

Conectar el chat es la mitad del trabajo. La otra mitad es que cada conversación actualice el pedido, el pago y el inventario sin que nadie lo copie a mano.

## Un criterio rápido antes de decidir

La app gratuita de WhatsApp Business sirve mientras una persona pueda responder todo, y no tiene tarifa por mensaje. La API empieza a tener sentido cuando el volumen supera a las personas, cuando necesitas avisar automáticamente o cuando la conversación debe quedar registrada en tu operación. Ahí ya no estás pagando por chatear: estás pagando por operar.

## Preguntas frecuentes

**¿La API de WhatsApp Business tiene un precio fijo mensual?** No. Meta no cobra una mensualidad: cobra por mensaje entregado. La cuota mensual, si existe, la define tu proveedor de servicio.

**¿Los mensajes que envío yo desde la app de WhatsApp Business se cobran?** No. La app gratuita no tiene tarifa por mensaje. La facturación empieza cuando usas la plataforma empresarial con la API.

**¿Cuánto cuesta el primer mensaje?** Nada, si es un mensaje de servicio dentro de los primeros 1.000 del mes en ese número. A partir del 1.001 se cobra 0,0085 USD en México.

**¿Los precios están en pesos o en dólares?** Meta publica la tarjeta en dólares y también en pesos mexicanos, con la misma fecha de vigencia. Para México, el mensaje de marketing cuesta 0,7298 MXN y el de utilidad, autenticación o servicio, 0,1565 MXN. Antes de presupuestar, revisa la tarjeta vigente en la [página de precios de Meta](https://developers.facebook.com/docs/whatsapp/pricing/).

**¿Puedo cambiar de proveedor sin perder el número?** El número y la cuenta de WhatsApp de empresa se mantienen; lo que cambia es quién opera la integración. Conviene planear la migración con cuidado para no perder historial ni plantillas.

**¿Vale la pena la API si envío pocos mensajes?** Si envías menos de 1.000 mensajes de servicio al mes y una persona puede atenderlos, la app gratuita suele bastar. La API se justifica cuando necesitas automatizar, integrar o medir.

## Siguiente paso

Ya tienes los números oficiales y la lista de piezas. Lo que falta es saber cuál de las dos rutas conviene en tu caso concreto, con tu volumen real y tu operación real.

En OrquestIAlab analizamos cómo funciona tu negocio, definimos qué mensajes necesitas enviar y calculamos el costo con tus propios datos antes de escribir una línea de código. Si tu operación ya vive en WhatsApp y quieres que ese canal deje de ser un pendiente, revisa cómo trabajamos los [bots de WhatsApp](https://orquestialab.com/bots-de-whatsapp).

[Diagnóstico sin costo](https://orquestialab.com/contacto)
