---
titulo: "Atención al cliente: canales, tickets y mesa de ayuda"
curso: "Cómo funciona un telco"
posicion: "Capítulo 35 de 49"
url: https://aaramirez.github.io/telco/35-atencion-al-cliente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Atención al cliente: canales, tickets y mesa de ayuda

*Cada contacto de un cliente (una llamada, un WhatsApp, un mensaje en la app) se convierte en un ticket que viaja por niveles de soporte, se cruza con los sistemas de red y termina en una solución, una visita o un escalamiento, y medir ese viaje es medir la experiencia del cliente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/35-atencion-al-cliente.html.

Para la mayoría de los clientes, el operador tiene una sola cara: la persona o el **bot** (programa que conversa de forma automática) que le contesta cuando algo no funciona. Ahí no se ve la fibra, ni la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las casas de una zona, ni el sistema de facturación. Se ve si alguien entendió el problema, si lo resolvió rápido y si tuvo que repetir la historia tres veces.

Detrás de esa cara hay una maquinaria bastante ordenada: canales por donde entran los contactos, un registro único de cada caso (el **ticket**, que en español también se llama caso), niveles de soporte que se reparten el trabajo, reglas para escalar y un tablero de métricas que dice si todo eso funciona. Este capítulo la recorre de la puerta de entrada a la encuesta final.

> **Imagínalo así.** La sala de emergencias de un hospital: los pacientes entran por varias puertas (la ambulancia, la recepción, un traslado), una enfermera hace el **triaje** (*triage*) y decide quién es urgente, los médicos de guardia resuelven lo común y llaman al especialista solo cuando hace falta. Y todo, sin excepción, queda anotado en la misma historia clínica, para que el que atiende después sepa lo que ya se hizo.

*Diagrama: **Dónde estamos.** En el mapa de sistemas, este capítulo vive en los canales, por donde entra el cliente, y en el **BSS** (*Business Support Systems*, sistemas de soporte al negocio), donde están el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el sistema que guarda todo lo que se sabe de cada cliente, y la mesa de ayuda. En la cadena de valor ocupa los eslabones de soporte y retención: atender bien es la forma más barata de no perder clientes.* ([ver el diagrama](https://aaramirez.github.io/telco/35-atencion-al-cliente.html#35-diagrama-1))

## Los canales: teléfono, IVR, WhatsApp, chat, app, redes sociales y oficinas

Un **canal** (*channel*) es cualquier puerta por la que un cliente puede contactar al operador. Hace veinte años eran dos: el teléfono y la oficina. Hoy son muchos más, y cada uno tiene su carácter:

- **Teléfono.** Sigue siendo el canal de los problemas urgentes y de los clientes enojados. Es el más caro por contacto, porque ocupa a un agente todo el tiempo que dura la llamada.
- **IVR** (*Interactive Voice Response*, respuesta de voz interactiva). Es el menú grabado: «marque 1 para facturación, 2 para soporte técnico». Bien diseñado, ordena las llamadas y resuelve lo simple (consultar el saldo, reportar una falla masiva ya conocida); mal diseñado, es la principal fuente de frustración.
- **WhatsApp y otros mensajeros.** En América Latina es el canal preferido. Es **asincrónico** (*asynchronous*): el cliente escribe, sigue con su vida y vuelve cuando le responden. Un agente puede llevar varias conversaciones a la vez.
- **Chat web y app.** Parecidos a WhatsApp, pero dentro de un entorno donde el cliente ya inició sesión, así que el operador sabe quién es sin preguntarle.
- **Redes sociales.** Públicas. Un reclamo en una red social lo leen miles de personas, y eso cambia la prioridad.
- **Oficinas y tiendas.** Para trámites que piden presencia: firmar un contrato, devolver un equipo, pagar en efectivo.

Ninguno reemplaza a los otros. Cada cliente elige el que le queda cómodo, y el mismo cliente usa varios: escribe por WhatsApp, no le contestan rápido y llama.

## Omnicanalidad: una sola historia del cliente en todos los canales

El problema aparece cuando cada canal tiene su propio sistema. El cliente escribe por WhatsApp, explica todo, le piden que llame; llama, y el agente del teléfono no ve nada de lo que escribió. Tiene que contar la historia otra vez. Eso es **multicanal** (*multichannel*): muchas puertas, cada una con su cuaderno.

La **omnicanalidad** (*omnichannel*) es lo contrario: muchas puertas, pero una sola historia clínica. Todos los contactos, entren por donde entren, caen en una **bandeja única** (*unified inbox*) y se asocian a la misma ficha del cliente en el CRM. El agente que atiende ve la conversación de WhatsApp de ayer, la llamada de la mañana y el estado del servicio, en una sola pantalla.

*Diagrama: **La arquitectura omnicanal.** Arriba, los canales por donde entra el cliente. En el centro, la bandeja única reparte cada conversación al agente disponible (N1 y N2 son el primer y el segundo nivel de soporte, que se explican más adelante) y la amarra a un ticket; el ticket vive junto a la ficha del cliente en el CRM. Abajo, los sistemas de red que el agente consulta sin salir de la pantalla: el gestor de la OLT; el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), que configura a distancia el equipo de la casa, incluido su **Wi-Fi** (el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11); el monitoreo del **NOC** (*Network Operations Center*, centro de operaciones de red), el equipo que vigila la red, y las órdenes de trabajo.* ([ver el diagrama](https://aaramirez.github.io/telco/35-atencion-al-cliente.html#35-diagrama-4))

Lograrlo es más un trabajo de integración que de tecnología: identificar al cliente igual en todos los canales (por número de teléfono, documento o código de cliente), guardar todas las conversaciones en un mismo lugar y conectar ese lugar con el CRM y con la red.

## El ticket: qué es, qué datos lleva y sus estados

Un **ticket** (también llamado caso, reclamo o incidente, según la empresa) es el registro de un pedido o un problema de un cliente, desde que entra hasta que se cierra. Es la historia clínica de ese caso: cada persona que lo toca agrega lo que hizo.

Un buen ticket lleva, como mínimo:

- **Quién**: el cliente y el servicio afectado (no solo el nombre: la dirección, el plan, el número de serie de la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de la casa).
- **Qué**: la categoría (sin servicio, lentitud, facturación, cambio de plan…) y la descripción en palabras del cliente.
- **Cuán urgente**: la prioridad (*priority*), que combina el impacto (*impact*: ¿cuántos clientes?, ¿una empresa con contrato especial?) y la urgencia (*urgency*: ¿no tiene servicio o le anda lento?).
- **Por dónde entró**: el canal, para medir y para responder por el mismo medio.
- **Qué se hizo**: cada diagnóstico, cada llamada, cada escalamiento, con fecha, hora y responsable.
- **Cómo terminó**: la causa y la solución, que después alimentan las estadísticas.

A lo largo de su vida, el ticket pasa por **estados** (*status*). Los nombres cambian de una herramienta a otra, pero la idea es la misma: saber en todo momento si alguien está trabajando en él, si se espera algo del cliente o de otra área, y si ya terminó.

*Diagrama: **Los estados de un ticket.** Cada caja es un estado y cada flecha, un evento que lo cambia. El camino feliz va por arriba: abierto, en curso, resuelto y cerrado. Desde «en curso» el ticket puede pasar a «en espera» (falta algo del cliente o de un tercero) o a «escalado» (lo toma otro nivel o área), y volver. Si el cliente dice que no quedó resuelto, el ticket se reabre. El reloj del acuerdo de nivel de servicio (**SLA**, *Service Level Agreement*), el plazo prometido para atender el caso, se detiene mientras el ticket está en espera.* ([ver el diagrama](https://aaramirez.github.io/telco/35-atencion-al-cliente.html#35-diagrama-3))

Fíjate en la diferencia entre **resuelto** (*resolved*) y **cerrado** (*closed*). Resuelto quiere decir que el operador cree que el problema terminó; cerrado quiere decir que el cliente lo confirmó o que pasó un plazo sin que reclamara. Ese margen evita cerrar casos que en realidad siguen abiertos para el cliente.

### Práctica (en el navegador): Compara estos estados con los de un ticket estándar

El TM Forum, la asociación que escribe los mapas comunes de la industria (capítulo 33), define una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) estándar para tickets de falla, es decir, una forma acordada de pedir y pasar los datos de un ticket entre dos sistemas, la **TMF621** (*Trouble Ticket*, ticket de falla), y la publica gratis en GitHub. Abre el archivo [TMF621-Trouble_Ticket-v5.0.1.oas.yaml](https://github.com/tmforum-apis/TMF621_TroubleTicket/blob/master/TMF621-Trouble_Ticket-v5.0.1.oas.yaml). Es largo y está en inglés, pero solo vas a buscar palabras con Ctrl+F (Cmd+F en Mac).

1. Busca `TroubleTicketStatusType` y anota la lista de estados que aparece debajo de `enum`.
2. Ponla al lado de los estados de la figura de esta sección (abierto, en curso, en espera, escalado, resuelto y cerrado): ¿cuál corresponde a cuál?, ¿cuáles sobran o faltan?
3. Busca `severity`, `priority`, `channel` y `statusChangeHistory`: ¿qué datos del «buen ticket» de esta sección reconoces?

**Qué observar:** el estándar tiene *acknowledged* (recibido), *inProgress* (en curso), *pending* y *held* (dos tipos de espera), y separa *resolved* de *closed*, igual que este capítulo; además suma *rejected* y *cancelled* para los casos que no proceden. Que cada empresa use nombres propios no importa si todos se pueden traducir a esta lista: así un ticket pasa de un sistema a otro sin perder su historia.

## Niveles de soporte: primer nivel, segundo nivel y especialistas

Igual que en la sala de emergencias, no todos los casos los atiende la misma persona. La **mesa de ayuda** (*help desk* o *service desk*), el equipo que recibe y atiende los casos, se organiza en **niveles** (*support tiers*):

- **Primer nivel (N1)** (*Tier 1*). Recibe todos los contactos. Identifica al cliente, entiende el problema y resuelve lo frecuente con guiones (*scripts*) y herramientas: reiniciar la ONT a distancia, cambiar la clave del Wi-Fi, explicar una factura, reconectar un servicio pagado. Un buen primer nivel resuelve la mayoría de los casos.
- **Segundo nivel (N2)** (*Tier 2*). Soporte técnico con más conocimiento y más permisos. Recibe lo que el primer nivel no pudo resolver: una ONT que no sincroniza, una configuración rara, un cliente empresa con su propia red.
- **Tercer nivel o especialistas (N3)** (*Tier 3*). Ingenieros de red, de sistemas o del fabricante. No atienden clientes; reciben problemas que requieren tocar la red, corregir un sistema o investigar una falla nueva.

La regla de oro es **resolver en el nivel más bajo posible**: cada salto de nivel suma tiempo, costo y una persona más que tiene que entender el caso. Por eso las empresas invierten en darle al primer nivel mejores herramientas, como se verá al final del capítulo.

> **Laboratorio interactivo: Triaje**
>
> Llegan ocho reclamos, uno tras otro. Para cada uno, decide su prioridad y a dónde lo mandas. El laboratorio te dice qué haría una mesa de ayuda bien organizada y por qué.
>
> Se usa en la página: https://aaramirez.github.io/telco/35-atencion-al-cliente.html#35-lab-5

## Escalar a NOC, a campo o a otras áreas

**Escalar** (*escalate*) es pasarle el ticket a quien puede resolverlo. En un operador de fibra hay cuatro destinos frecuentes:

- **Al NOC** (capítulo 31), cuando el problema no es de un cliente sino de la red: muchos clientes de la misma zona sin servicio, una OLT caída, una fibra cortada.
- **A campo** (*field*), cuando hace falta un técnico en la casa o en la calle: la **potencia óptica** (*optical power*), la cantidad de luz que llega a la ONT es muy baja, el cable está dañado, el equipo no enciende.
- **A otras áreas**, cuando el problema es administrativo: facturación (un cobro mal hecho), cobranza (un pago que no aparece), ventas (un cambio de plan que no se aplicó).
- **Al fabricante**, a través del tercer nivel, cuando el equipo hace algo que no debería.

Escalar no es «pasarle la pelota» a otro. El ticket sigue siendo del cliente, y alguien tiene que seguir mirándolo hasta que vuelva resuelto. Escalar mal (sin diagnóstico, sin datos, al área equivocada) es la forma más segura de que el caso rebote durante días.

*Diagrama: **El viaje de un ticket.** El tiempo corre hacia abajo. El cliente escribe por WhatsApp; el bot lo identifica y hace preguntas de triaje; el agente de primer nivel consulta el estado de la ONT y, como la luz que llega es muy baja, escala a campo; el técnico repara la acometida (*drop*, el cable de fibra que entra a la casa) y lo registra; el ticket se marca como resuelto y el cliente responde la encuesta de satisfacción. A la derecha, las fases: entrada, triaje, diagnóstico, escalamiento, solución y encuesta.* ([ver el diagrama](https://aaramirez.github.io/telco/35-atencion-al-cliente.html#35-diagrama-2))

## Incidente, problema y cambio (ITIL) explicados simple

**ITIL** (*Information Technology Infrastructure Library*, biblioteca de infraestructura de tecnologías de la información) es un conjunto de buenas prácticas para gestionar servicios de tecnología, muy usado en mesas de ayuda y en operaciones de red. Tiene muchos libros, pero tres palabras alcanzan para empezar, y conviene usarlas bien porque en el día a día se confunden:

- **Incidente** (*incident*): algo dejó de funcionar y hay que **restablecerlo lo antes posible**. «La señora Pérez no tiene Internet». El objetivo es que vuelva a navegar, aunque sea con un arreglo provisional.
- **Problema** (*problem*): la **causa** de uno o varios incidentes. «Las ONT de cierto modelo se cuelgan cada quince días». No se resuelve reiniciando: hay que investigar y encontrar la raíz.
- **Cambio** (*change*): una **modificación planificada** de algo que funciona, con su evaluación de riesgo y su **ventana** (*maintenance window*, el horario acordado para hacerlo): «actualizar el **firmware** (el software interno del equipo) de ese modelo de ONT el martes de madrugada».

*Diagrama: **Incidente, problema y cambio.** Varios incidentes parecidos (izquierda) hacen sospechar un problema común (centro). Cuando se encuentra la causa, la solución definitiva llega como un cambio planificado (derecha), que evita que los incidentes se repitan. Debajo de cada caja, la pregunta que responde y quién suele ocuparse.* ([ver el diagrama](https://aaramirez.github.io/telco/35-atencion-al-cliente.html#35-diagrama-7))

La mesa de ayuda vive en los incidentes. Pero si solo apaga incendios y nadie mira por qué se repiten, los mismos incendios vuelven cada semana. Por eso alguien tiene que juntar los incidentes parecidos y abrir un problema.

## Chatbots y autoservicio: qué resolver sin un agente

Muchos contactos no necesitan a una persona. Consultar el saldo, descargar la factura, saber si hay una falla en la zona, reiniciar el equipo o cambiar la clave del Wi-Fi son tareas que el cliente puede hacer solo, a cualquier hora, si el operador le da la herramienta. Eso es el **autoservicio** (*self-service*): la app, la web de clientes o un **chatbot** (*chatbot*, bot de conversación) en WhatsApp.

Un buen chatbot no intenta conversar de todo. Hace tres cosas bien: identifica al cliente, resuelve lo que se puede resolver con datos (saldo, fallas masivas, reinicio remoto) y, cuando no puede, pasa la conversación a un agente **con todo lo que ya averiguó**, para que el cliente no repita nada. Los asistentes con **inteligencia artificial generativa** (*generative AI*), la que redacta respuestas nuevas en lugar de elegir entre respuestas fijas, amplían lo que el bot entiende, pero la regla no cambia: saber cuándo hacerse a un lado.

*Diagrama: **La escalera de la atención.** De izquierda a derecha, cada escalón cuesta más tiempo y más dinero que el anterior: autoservicio en la app, chatbot, agente de primer nivel, segundo nivel y visita técnica. Dentro de cada escalón, ejemplos de lo que conviene resolver ahí. La meta es que cada caso suba solo hasta donde hace falta.* ([ver el diagrama](https://aaramirez.github.io/telco/35-atencion-al-cliente.html#35-diagrama-8))

## Base de conocimiento y guiones de atención

Para que cien agentes respondan lo mismo a la misma pregunta hace falta una **base de conocimiento** (*knowledge base*): artículos cortos, buscables y actualizados con la solución a cada situación conocida. «La luz **LOS** (*Loss of Signal*, pérdida de señal) de la ONT está en rojo: qué significa y qué hacer». «Cómo leer la factura después de un cambio de plan». La misma base alimenta al chatbot y a la sección de ayuda de la web.

Los **guiones** van un paso más allá: son el camino de preguntas que el agente sigue para diagnosticar. ¿Hay luces encendidas en el equipo? ¿Cuál está en rojo? ¿Le pasa solo por Wi-Fi o también por cable? Un guion bien hecho es un **árbol de decisión** (*decision tree*) que lleva al agente hacia la causa más probable, y que lo hace escalar con los datos correctos.

Un guion no debe convertir al agente en un robot. Sirve para no olvidar nada, no para leerle al cliente un texto de memoria. Y una base de conocimiento solo es buena si alguien la mantiene: cada vez que aparece un caso nuevo, se escribe el artículo.

## Tiempos de respuesta y acuerdos de servicio (SLA)

Un SLA es una promesa medible de tiempo. Puede ser un compromiso con un cliente empresa, que figura en su contrato con penalidades, o un objetivo interno de la mesa de ayuda. En los tickets se miden sobre todo dos relojes:

- **Tiempo de primera respuesta** (*first response time*): cuánto tarda alguien en contestarle al cliente.
- **Tiempo de resolución** (*resolution time*): cuánto tarda el caso en quedar resuelto.

Los objetivos dependen de la prioridad. Un enlace de empresa caído no puede esperar lo mismo que una consulta sobre la factura.

*Diagrama: **Prioridades y relojes, con valores de ejemplo.** Cada fila es una prioridad, de crítica a baja, con un caso típico. Las barras muestran el tiempo objetivo de primera respuesta y de resolución. Los números son ilustrativos: cada operador fija los suyos, y los contratos de empresa suelen ser más exigentes que los residenciales.* ([ver el diagrama](https://aaramirez.github.io/telco/35-atencion-al-cliente.html#35-diagrama-9))

El reloj del SLA se detiene cuando el ticket está «en espera» de algo que no depende del operador (el cliente no está en casa para recibir al técnico). Es justo, pero también es tentador: un ticket que pasa a «en espera» sin motivo mejora las métricas y empeora la experiencia. Por eso conviene auditar el uso de ese estado.

## Métricas: resolución al primer contacto, tiempo de atención, satisfacción y NPS

Medir la atención es medir la experiencia del cliente. Estas son las métricas que más se usan:

| Métrica | Qué mide | Cómo se calcula |
|---|---|---|
| **FCR** (*First Contact Resolution*, resolución al primer contacto) | Si el cliente se fue con su problema resuelto sin tener que volver | Casos resueltos en el primer contacto ÷ total de casos |
| **AHT** (*Average Handle Time*, tiempo medio de atención) | Cuánto ocupa a un agente cada contacto | (Tiempo hablando + en espera + trabajo posterior) ÷ contactos |
| **CSAT** (*Customer Satisfaction*, satisfacción del cliente) | Qué tan conforme quedó el cliente con esta atención | Porcentaje de respuestas 4 o 5 en una escala de 1 a 5 |
| **NPS** (*Net Promoter Score*, índice de promotores neto) | Si el cliente recomendaría al operador | Porcentaje que da 9 o 10 menos porcentaje que da 0 a 6, en una escala de 0 a 10 |

Las métricas tiran en direcciones distintas, y eso es lo interesante. Si se premia solo un AHT bajo, los agentes cortan rápido y el FCR cae, porque el cliente vuelve a llamar. Si se premia solo el FCR, nadie escala a tiempo. Un tablero sano mira varias a la vez. Y el CSAT mide esta atención, mientras que el NPS mide la relación completa: puede bajar por un corte de fibra aunque la mesa de ayuda haya sido impecable.

> **Laboratorio interactivo: Métricas de un día**
>
> Esta es la lista de tickets de un día en una mesa de ayuda pequeña. Calcula la resolución al primer contacto y el tiempo medio de atención, compruébalos y después activa la mejora: ¿qué pasa cuando el primer nivel puede ver el estado de la ONT desde el ticket?
>
> «Contactos» es cuántas veces tuvo que comunicarse el cliente por ese caso; «Minutos», el tiempo de agente sumando todos sus contactos. Un caso con 1 contacto se resolvió al primer contacto.
>
> Se usa en la página: https://aaramirez.github.io/telco/35-atencion-al-cliente.html#35-lab-6

### Práctica (en el navegador): Calcula el NPS de veinte encuestas

En una hoja de cálculo en blanco (Google Sheets, Excel en la web o LibreOffice Calc) escribe en la columna A, de A1 a A20, estas veinte respuestas inventadas a la pregunta «¿Qué tan probable es que nos recomiendes, de 0 a 10?»:

```
10  9  9  8  7  10  6  3  9  10
8   5  9  0  10  7  9  4  10  8
```

1. Cuenta los promotores: `=CONTAR.SI(A1:A20;">=9")` (en una hoja en inglés, `=COUNTIF(A1:A20,">=9")`).
2. Cuenta los detractores: `=CONTAR.SI(A1:A20;"<=6")` (en inglés, `=COUNTIF(A1:A20,"<=6")`).
3. Calcula el NPS: porcentaje de promotores menos porcentaje de detractores. Después cambia dos de los 7 u 8 por un 10 y mira cuánto se mueve.

**Qué observar:** hay 10 promotores (50 %) y 5 detractores (25 %), así que el NPS es 25. Los que dan 7 u 8, los **pasivos** (*passives*), no suman ni restan, aunque estén conformes. Con solo dos respuestas distintas el NPS sube a 35: con pocas encuestas se mueve mucho, y por eso conviene mirarlo junto con cuántas respuestas lo respaldan.

## Ejemplos de herramientas: Zendesk, Freshdesk, Jira Service Management, GLPI, osTicket y bandejas de WhatsApp como Chatwoot

El mercado ofrece muchas herramientas de mesa de ayuda, y casi todas manejan tickets, estados, niveles, SLA, base de conocimiento y métricas. Se diferencian en el modelo (servicio en la **nube** —*cloud*, en servidores del proveedor a los que se llega por Internet— o instalación propia), en el precio y en qué tan fácil es integrarlas. Algunos ejemplos conocidos:

- **Zendesk** y **Freshdesk**: plataformas comerciales en la nube, pensadas para atención al cliente, con muchos canales integrados (correo, chat, WhatsApp, redes sociales) y bots.
- **Jira Service Management**: nacida en el mundo de la tecnología, muy alineada con ITIL; se usa tanto para la mesa de ayuda interna como para la de clientes, y se cruza bien con los equipos de ingeniería.
- **GLPI** y **osTicket**: de **código abierto** (*open source*, con el código publicado y libre de usar), que se instalan en servidores propios. GLPI suma inventario de equipos; osTicket es más simple y liviano.
- **Chatwoot**: bandeja de entrada de código abierto que junta WhatsApp, chat web, redes sociales y correo para que varios agentes atiendan desde un mismo lugar.

Además, muchos CRM y muchas plataformas de gestión para **ISP** (*Internet Service Provider*, proveedor de servicios de Internet; capítulo 34) traen su propio módulo de tickets. La pregunta importante no es cuál herramienta es mejor, sino dónde vive la historia del cliente y cómo se conecta con todo lo demás.

## Integración con CRM, gestor de OLT, ACS y órdenes de trabajo

Un ticket aislado obliga al agente a abrir cinco sistemas: el CRM para ver el plan y los pagos, el gestor de la OLT para ver si la ONT está en línea y cuánta luz le llega, el ACS para ver el Wi-Fi, el monitoreo del NOC para saber si hay una falla masiva y el sistema de **órdenes de trabajo** (*work orders*) para agendar al técnico. Cada cambio de pantalla suma segundos y errores.

Integrar es traer lo esencial de cada sistema a la pantalla del ticket, y permitir algunas acciones sin salir de ella: reiniciar la ONT, cambiar el canal del Wi-Fi, reconectar un servicio pagado o crear la orden de visita con los datos ya cargados.

*Diagrama: **La pantalla del ticket integrada.** Un ticket de ejemplo con cuatro paneles alimentados por sistemas distintos: la ficha del cliente desde el CRM, el estado óptico de la ONT desde el gestor de la OLT, el Wi-Fi desde el ACS y las alertas de la zona desde el NOC. Abajo, las acciones que el agente puede disparar sin cambiar de sistema. Tres datos técnicos de la pantalla: la luz recibida se mide en **dBm** (decibelios referidos a un milivatio), una unidad de potencia en la que un número más negativo quiere decir menos luz; el Wi-Fi usa canales en la banda de 2,4 **GHz** (gigahercios, mil millones de ciclos por segundo), y el **puerto PON** (*Passive Optical Network*, red óptica pasiva) es la salida de la OLT cuya fibra se reparte entre decenas de casas.* ([ver el diagrama](https://aaramirez.github.io/telco/35-atencion-al-cliente.html#35-diagrama-10))

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región notó que buena parte de las visitas técnicas terminaban sin que el técnico cambiara nada: la ONT funcionaba, la luz llegaba bien y el problema era el Wi-Fi de la casa o un equipo del cliente. El primer nivel mandaba la visita porque no tenía cómo saberlo. La solución fue llevar a la pantalla del ticket el estado de la ONT (en línea o no, potencia óptica recibida, último reinicio) y los datos del Wi-Fi (canal, cantidad de dispositivos, intensidad de señal de cada uno), más un par de botones para actuar a distancia. Con esa información, el agente distingue en un minuto un problema de fibra, que sí necesita técnico, de uno de Wi-Fi, que se resuelve por teléfono. Las visitas innecesarias bajaron, el tiempo de resolución también, y los técnicos quedaron libres para las instalaciones.

> **En la práctica.** Cuando un agente le pide al cliente el número de documento, que mire las luces del equipo o que pruebe por cable, no es burocracia: está llenando el ticket y siguiendo un guion para no escalar a ciegas. Cualquier área que toca un servicio (ventas, facturación, red, campo) mueve las métricas de atención: un cambio de plan mal cargado se convierte en un reclamo, y una zona sin aviso de corte se convierte en cien llamadas. Saber cómo viaja un ticket ayuda a entender por qué un reclamo tarda y a quién preguntarle.

### Pruébate

- **¿Qué diferencia hay entre multicanal y omnicanal?**
  Respuesta: Multicanal es tener muchos canales, cada uno con su propio registro; omnicanal es que todos los contactos, entren por donde entren, queden en una sola historia del cliente.
- **¿Por qué existe el estado «resuelto» antes de «cerrado»?**
  Respuesta: Porque resuelto es lo que cree el operador y cerrado es la confirmación del cliente (o el paso de un plazo sin reclamos). Ese margen evita cerrar casos que siguen abiertos para el cliente.
- **Veinte clientes de la misma calle llaman sin servicio. ¿A dónde se escala?**
  Respuesta: Al NOC: varios clientes de una misma zona apuntan a una falla de red (una fibra o una OLT), no a un problema de cada casa.
- **¿Qué diferencia hay entre un incidente y un problema en ITIL?**
  Respuesta: El incidente es la interrupción que hay que restablecer cuanto antes; el problema es la causa de fondo de uno o varios incidentes, que hay que investigar para que no se repitan.
- **¿Por qué no conviene medir solo el tiempo medio de atención?**
  Respuesta: Porque premia cortar rápido, y eso baja la resolución al primer contacto: el cliente vuelve a llamar y el costo total sube.
- **¿Qué mide el NPS que no mide el CSAT?**
  Respuesta: El NPS mide si el cliente recomendaría al operador, es decir, la relación completa; el CSAT mide la satisfacción con una atención puntual.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Con el volumen de llamadas y el AHT, ¿cómo calcula una mesa de ayuda cuántos agentes necesita en cada hora?
   Pista: busca «Erlang C» y «nivel de servicio 80/20».
2. ¿Quién inventó el NPS, en qué año, y qué críticas ha recibido?
3. ¿Qué es el **CES** (*Customer Effort Score*, índice de esfuerzo del cliente) y qué mide que no miden el CSAT ni el NPS?
4. ¿Qué es la **distribución automática de llamadas** (*Automatic Call Distribution*, ACD) y con qué reglas decide a qué agente va cada llamada o conversación?
5. ¿Por qué una empresa necesita plantillas aprobadas para escribirle primero a un cliente por WhatsApp y qué es la «ventana de 24 horas»?
   Pista: busca la documentación de la plataforma de WhatsApp Business.
6. ¿Qué cambió entre ITIL v3 e ITIL 4, y quién es hoy el dueño de ITIL?

### Para saber más

- [Cómo funciona un call center, el curso que lo lleva a fondo](https://aaramirez.github.io/call-center/temario.html) · curso
- [ITIL (Wikipedia)](https://es.wikipedia.org/wiki/ITIL) · lectura
- [Qué es la gestión de servicios de TI, ITSM (Atlassian)](https://www.atlassian.com/es/itsm) · lectura
- [First call resolution, en inglés (Wikipedia)](https://en.wikipedia.org/wiki/First_call_resolution) · lectura
- [Net Promoter Score (Wikipedia)](https://es.wikipedia.org/wiki/Net_Promoter_Score) · lectura
