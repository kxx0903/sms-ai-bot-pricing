# Bot de mensajes SMS con IA: qué responde solo, cuánto cuesta al mes y cómo montarlo sin código (planes, límite de 160 caracteres y cuándo pasa a un humano)

Un bot de mensajes SMS con IA se conecta al número de tu empresa y contesta cada texto que llega: resuelve preguntas frecuentes, pide el dato que falta, manda el enlace de reserva y pasa la conversación a una persona cuando el caso se sale de lo previsto. El gasto mensual no es una sola cifra. Se compone de la cuota de la plataforma, el coste por mensaje, el número de teléfono y la tarifa de envío de cada SMS.

En CloseBot el plan gratuito cubre 100 mensajes al mes y el plan Agency se factura a $0.012 por mensaje, revendible con tu margen. Debajo tienes los tres planes con lo que incluye cada uno, los límites técnicos que condicionan el guion, el desglose del coste real y los cinco pasos para publicarlo sin escribir código.

> **Resumen rápido.** Para probar o para un negocio de una persona con poco volumen, el plan Free de CloseBot cuesta $0 y cubre 100 mensajes al mes. Si el volumen sube, el excedente a $0.08 por mensaje se vuelve caro y conviene pasar a Business, donde las respuestas van incluidas en la cuota. Si eres agencia y vas a revender agentes, Agency añade portal white label y facturación por mensaje a $0.012. Cualquier plan de pago tiene 7 días de prueba antes del cobro y no hay reembolsos.
>
> 👉 [Empezar con la cuenta gratuita de CloseBot](https://app.closebot.com/a?fpr=li87)

## Planes de CloseBot: qué incluye cada uno y cuánto pagas

CloseBot organiza su oferta en tres planes. El gratuito sirve para validar el flujo con tráfico real, Business está pensado para negocios que ya reciben mensajes todos los días y Agency para quien construye agentes para clientes y los revende.

| Plan | Para quién es | Qué incluye | Precio | Entrada |
| --- | --- | --- | --- | --- |
| **Free** | Pruebas y negocios de una persona con poco volumen | 100 mensajes al mes incluidos, biblioteca de conocimiento de 1 MB, plantillas base | $0; cada mensaje por encima de 100 cuesta $0.08 | [Crear la cuenta gratuita](https://app.closebot.com/a?fpr=li87) |
| **Business** | Negocios con volumen y equipo | Respuestas incluidas en la cuota (hasta 100.000 respuestas de IA), sin coste extra por mensaje dentro del límite, asientos de equipo ilimitados, cargas de entrenamiento ilimitadas, acciones avanzadas del agente | Cuota mensual; el importe se confirma al seleccionar el plan en la app. El excedente se cubre con un monedero de protección | [Ver el plan Business](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencias que revenden agentes a sus clientes | Portal de cliente con white label, reventa de todos los costes con tu margen, más de 50 plantillas extra, soporte humano 24/7 | Cuota del plan + $0.012 por mensaje, revendible al precio que fijes | [Probar Agency durante 7 días](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Tres condiciones que cambian la cuenta y que están en la letra pequeña:

- **Tus propias claves de API.** CloseBot V2 funciona con claves de OpenAI o Anthropic que aportas tú. El consumo de tokens del modelo se paga aparte y no está incluido en la cuota del plan.
- **Un mensaje no siempre es un segmento.** La regla general es 1 mensaje = 1 segmento, pero si usas el Agent Node con herramientas desbloqueadas e instrucciones largas, la facturación pasa a tokens y un mensaje puede equivaler a varios segmentos.
- **La prueba y el reembolso.** Hay 7 días de prueba en cualquier plan de pago y no se emiten reembolsos. El plan gratuito es gratis de forma indefinida mientras no pases de 100 mensajes al mes.

CloseBot responde por SMS a través de su canal de texto y también cubre chat web, Facebook e Instagram, con integración nativa con HubSpot y HighLevel. Si tu negocio atiende sobre todo por Instagram y quiere añadir SMS, todo entra en el mismo agente.

## Qué es un bot de SMS con IA y qué tareas asume de verdad

Es un chatbot que lee los mensajes de texto que los clientes envían al número de la empresa y responde por la misma vía, desde el mismo número. No requiere que el cliente instale nada: escribe desde la app de mensajes que ya tiene en el teléfono. Un bot de WhatsApp, en cambio, vive dentro de WhatsApp y usa la WhatsApp Business Platform. Muchas empresas mantienen los dos canales en paralelo.

Lo que un bot de SMS resuelve bien, con ejemplos concretos:

- **Preguntas frecuentes.** Horarios, precios, formas de pago, política de devoluciones, cobertura.
- **Captura de datos.** Pide nombre, email y necesidad, y los deja en el CRM sin que nadie copie nada a mano.
- **Reservas y recordatorios.** Envía el enlace de reserva, confirma, reprograma o cancela una cita.
- **Estado de un pedido o una entrega.** Responde con el dato que ya está en tu sistema.
- **Llamadas perdidas.** El cliente llama y nadie contesta. El bot le escribe por SMS en segundos desde el mismo número, pregunta qué necesita, da un precio y ofrece dos huecos. La consulta termina en una cita agendada y no en un buzón de voz sin escuchar.
- **Cobros y reseñas.** Recordatorio de pago con enlace, invitación a valorar el servicio y encuesta de satisfacción respondida con una sola palabra.

La estructura que funciona tiene tres capas: un flujo de respuestas predefinidas para lo estándar, un agente de IA para las preguntas más abiertas y un humano que puede entrar en cualquier momento. Las herramientas del mercado lo plantean igual, y esa coincidencia es una buena señal de que el diseño aguanta.

## El límite que ningún proveedor puede saltarse: 160 caracteres y nada de botones

Un SMS admite 160 caracteres latinos o 70 caracteres Unicode, espacios incluidos. Si el texto es más largo, se parte en varios mensajes y cada uno se cobra por separado. El canal solo lleva texto y enlaces: no hay imágenes ni botones que pulsar, así que la conversación avanza con una pausa o cuando el cliente contesta.

Esto tiene tres consecuencias prácticas que casi ninguna página de ventas menciona:

1. **Tus respuestas tienen que caber en un segmento.** Una respuesta de 300 caracteres se convierte en dos o tres SMS y multiplica la factura. La solución es una idea por mensaje y una pregunta por turno.
2. **El flujo se diseña con palabras, no con menús.** Si el cliente tiene que responder "1", "2" o "3", conviene decírselo de forma explícita y corta.
3. **Los datos variables ocupan espacio.** Un nombre largo, una dirección o un importe con decimales consumen caracteres del mismo presupuesto.

En Estados Unidos, enviar SMS comerciales desde un número de 10 dígitos exige el registro A2P 10DLC, que se completa en la cuenta de Twilio. Otros países tienen sus propias reglas y conviene consultarlas antes de lanzar la campaña.

Las palabras de baja también son obligatorias. Un cliente que responde STOP deja de recibir mensajes al instante y HELP devuelve la información de ayuda; en los montajes sobre Twilio, esas palabras clave se gestionan en el propio número. Si algún día quiere volver, START lo reactiva. Guardar el consentimiento de cada contacto no es burocracia: es lo que te deja seguir enviando.

## El coste mensual real: cuatro capas que hay que sumar

La cuota del plan es solo la primera línea de la factura. Para estimar lo que vas a pagar de verdad hay que sumar cuatro cosas, y una quinta si subes mucho contenido:

1. **Cuota del plan.** $0 en Free; cuota mensual en Business y Agency.
2. **Coste por mensaje.** $0.08 por encima de los 100 mensajes en Free, incluido dentro del límite en Business, $0.012 en Agency.
3. **Tokens del modelo.** Al usar tus propias claves de OpenAI o Anthropic, el consumo de IA se factura aparte. Es el gasto que más se olvida al comparar precios.
4. **Número y envío.** El número lo cobra tu proveedor de telefonía y cada SMS se paga por segmento según el país de destino. La recepción de mensajes suele ser gratuita en la mayoría de países.
5. **Almacenamiento de conocimiento.** La biblioteca incluye 1 MB, que equivale a unas 1.000 páginas de texto. Cada MB adicional cuesta entre $0.10 y $3.00 al mes según el volumen que contrates.

Con esas piezas la estimación ya es honesta. Un negocio que manda 1.000 mensajes al mes pagaría en Free $0 por los primeros 100 y $0.08 por los 900 restantes, es decir $72 solo en mensajes, antes de tokens y de su número. En ese punto Business sale mejor, porque las respuestas van dentro de la cuota y el excedente se cubre con el monedero.

👉 [Ver todos los planes y precios de CloseBot](https://closebot.com/plans?fpr=li87)

## Cómo montarlo sin código, en cinco pasos

El orden importa menos que la revisión final. La mayoría de los montajes que fallan no fallan por la IA, sino porque nadie leyó las respuestas como las lee un cliente.

1. **Describe el agente con tus palabras.** Qué hace el negocio, qué debe responder, qué datos tiene que recoger y en qué momento pasa la conversación a una persona. El creador hace preguntas de seguimiento y devuelve un flujo en forma de lienzo para que lo confirmes.
2. **Conecta el número.** En CloseBot el SMS entra por un canal webhook, así que el número y el envío corren por cuenta de tu proveedor de telefonía. Si eliges Twilio, en Estados Unidos toca completar el registro A2P 10DLC en tu cuenta antes de enviar nada comercial.
3. **Carga el conocimiento.** FAQ, precios, horarios, políticas de devolución y cualquier documento con respuestas oficiales. Los precios y horarios del bot tienen que coincidir con los reales; un dato desactualizado se convierte en una queja.
4. **Revisa cada respuesta.** Pasa por la vista previa y mándate los mensajes al móvil. Mira cuántos caracteres ocupa cada respuesta y si cabe en un segmento. Comprueba que el enlace de reserva abre bien y que el flujo no deja al cliente esperando.
5. **Publica y vigila el enrutado.** En CloseBot el canal SMS se llama "SMS - text" y puedes forzar que el bot responda por ahí aunque la conversación haya entrado por otro sitio. Útil cuando pides el teléfono en el chat web y quieres seguir por texto.

👉 [Crear tu agente de SMS en CloseBot](https://app.closebot.com/a?fpr=li87)

## Cuándo tiene que entrar una persona

Tres situaciones justifican el traspaso inmediato: una queja, un caso que se sale del guion y un cliente que pide hablar con alguien. En las tres, el bot debe enviar el hilo completo con el contexto, no un aviso de "tienes un mensaje pendiente". Un agente que adivina la respuesta en un tema sensible cuesta más caro que uno que se detiene.

La forma de entregar la conversación varía según la herramienta. Hay plataformas que mandan el hilo completo a Slack o al correo del equipo, otras permiten responder desde Microsoft Teams, Slack o Google Chat sin abrir un panel nuevo, y las hay que dejan intervenir en la conversación en cualquier momento desde una bandeja compartida. Elige la que encaje con la herramienta que tu equipo ya tiene abierta todo el día, porque un traspaso que nadie ve es un traspaso perdido.

## Cómo se comparan las alternativas del mercado

Estas son las opciones que más aparecen cuando se busca un bot de SMS con IA, con lo que cada una publica sobre su funcionamiento y sus condiciones.

| Herramienta | Cómo entra el SMS | Traspaso a humano | Prueba y precio publicado | Detalle útil |
| --- | --- | --- | --- | --- |
| **Crisp** | Se conecta con Twilio o Aircall y se gestiona desde una bandeja única que también cubre email, Instagram, Messenger, Telegram, Viber y WhatsApp | El equipo puede intervenir en cualquier momento y quedarse con la conversación | 14 días de prueba, sin compromiso; tarifa no publicada en la página del producto | Permite elegir modelo: ChatGPT, Claude, Mistral, Gemini o los self-hosted de Crisp |
| **SendPulse** | Flujo propio para lo estándar, agente de IA para lo complejo y humano cuando hace falta | El humano entra en cualquier punto del flujo | Tres componentes de coste: alta del número, cuota mensual y envío por país; recepción gratuita en la mayoría de países | 160 caracteres latinos o 70 Unicode por segmento; anuncia hasta 500 SMS por segundo y 99% de entrega, datos del propio proveedor |
| **MessageMind** | Número local, móvil o gratuito, o el número que ya tienes | Bandeja compartida con SMS, llamadas, WhatsApp, Instagram, email y chat web | Precio no publicado en su página de SMS | Escribe a quien llamó y no fue atendido en segundos y manda enlaces de pago de Stripe dentro de la conversación; servidores en la UE bajo RGPD |
| **Social Intents** | Se conecta con Twilio | El equipo responde desde Microsoft Teams, Slack o Google Chat | 14 días de prueba sin tarjeta y sin cuota de instalación; el SMS se factura en tu cuenta de Twilio a tarifa estándar | Publica 98% de apertura, 90 segundos de respuesta media y menos de 60 segundos de resolución por IA |

Las cifras de apertura y de tiempos son datos que publican los propios proveedores, no mediciones independientes. Sirven para entender el orden de magnitud del canal, no para comparar herramientas entre sí.

## Preguntas frecuentes

**¿Necesito saber programar?**
No. Los flujos se montan con un editor visual o describiendo el agente en lenguaje natural y respondiendo a las preguntas del creador. Lo que sí requiere atención es el contenido: precios, horarios y políticas tienen que estar escritos y actualizados.

**¿Tengo que abrir una cuenta en Twilio?**
Depende de la herramienta. CloseBot resuelve el SMS por canal webhook, así que el número lo aporta el proveedor de telefonía que uses; Twilio es el más habitual en este tipo de montajes y es el que usan Flozic, Crisp y Social Intents. Si eliges Twilio, la cuenta, el número y el registro A2P 10DLC van por tu lado.

**¿Cuánto puede medir un mensaje?**
160 caracteres latinos o 70 Unicode, con espacios. Lo que pase de ahí se divide en varios SMS y se cobra por separado.

**¿Cómo se da de baja un cliente?**
Con la palabra STOP deja de recibir mensajes al momento, HELP devuelve la información de ayuda y START reactiva la suscripción. En Twilio estas palabras se gestionan en el número, sin que tengas que programarlas.

**¿Qué diferencia hay con un bot de WhatsApp?**
El de SMS funciona en la app de mensajes del teléfono y no exige instalar nada. El de WhatsApp vive dentro de WhatsApp y usa la WhatsApp Business Platform. El SMS llega a cualquier teléfono, incluidos los de clientes que no usan apps de mensajería.

**¿Cuánto tarda el montaje?**
No hay un plazo oficial. La parte que más tiempo consume es cargar el conocimiento y revisar respuesta por respuesta en un móvil real; el flujo inicial se genera en una sesión de trabajo.

## Cómo decidir antes de pagar

La regla es sencilla si miras tu volumen y lo que quieres automatizar:

- **Solo preguntas frecuentes y menos de 100 mensajes al mes.** Plan Free de CloseBot, $0, sin compromiso. Pruebas el flujo con clientes reales y ves si el guion aguanta.
- **Volumen constante, equipo y CRM.** Business, con las respuestas dentro de la cuota, asientos ilimitados y el excedente cubierto por el monedero. Si trabajas con HubSpot o HighLevel, la integración nativa ahorra la parte más frágil del montaje.
- **Vas a vender agentes a clientes.** Agency, con portal white label y $0.012 por mensaje revendible a tu margen.

Dos comprobaciones antes de dar la tarjeta: el precio de tu número y la tarifa por segmento en tu proveedor de telefonía, porque no aparecen en la cuota de ninguna plataforma; y el plazo de prueba y la política de reembolso, que en CloseBot son 7 días y ningún reembolso. Haz las pruebas dentro de esa ventana, con mensajes reales a tu propio móvil.

👉 [Abrir CloseBot y montar tu primer flujo de SMS](https://app.closebot.com/a?fpr=li87)
