---
titulo: "Televisión por IP: multicast e IGMP"
curso: "Cómo funciona un telco"
posicion: "Capítulo 23 de 49"
url: https://aaramirez.github.io/telco/23-television-por-ip.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Televisión por IP: multicast e IGMP

*Para mandar el mismo canal de TV a miles de casas a la vez, la red no envía una copia por cliente: envía una sola copia que los equipos de la red duplican solo hacia donde alguien lo está viendo (multicast), y cada decodificador avisa qué canal quiere con IGMP.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/23-television-por-ip.html.

> **Imagínalo así.** Una emisora de radio frente a una llamada telefónica: la radio emite una vez y escucha quien sintoniza; pedir un canal es levantar la mano para decir «en mi cuadra queremos este canal».

*Diagrama: **Dónde estamos.** La televisión por IP, **IPTV** (*Internet Protocol Television*, televisión por protocolo de Internet), se juega en las capas de red (*network layer*), donde se decide hacia qué casas se copia cada canal, y de enlace (*data link layer*), donde los equipos de la red reparten esas copias. Recorre todo el camino del operador: desde el centro donde nacen los canales, por el corazón de la red y los equipos de fibra de la central, hasta el equipo de fibra de la casa y el aparato que se conecta al televisor.* ([ver el diagrama](https://aaramirez.github.io/telco/23-television-por-ip.html#23-diagrama-1))

## Unicast, broadcast y multicast

Casi todo lo que vimos hasta ahora es una conversación entre dos: tu celular y un **servidor** (*server*). Cada **paquete** (*packet*), cada bloque de datos que viaja por la red, lleva una dirección de destino y llega a una sola máquina. Eso se llama **unicast** (unidifusión), y es como una llamada telefónica.

Ahora imagina la final del campeonato. Treinta mil casas quieren ver el mismo canal al mismo tiempo. Con unicast, la red tendría que mandar treinta mil copias idénticas del partido, una por casa. A 8 megabits por segundo (Mbps) cada una, son 240 gigabits por segundo saliendo del mismo lugar: más de lo que cabe en casi cualquier enlace de un operador mediano.

Hay otras dos formas de enviar. **Broadcast** (difusión) es gritar a todos: el paquete llega a cada equipo de la red, lo quiera o no. Sirve dentro de una red pequeña (lo usa **DHCP**, *Dynamic Host Configuration Protocol* o protocolo de configuración dinámica, para encontrar al servidor que reparte direcciones), pero mandar todos los canales a todas las casas saturaría cada fibra. **Multicast** (multidifusión) es el punto medio, como una emisora de radio: el canal se emite una sola vez, y la red hace copias solo en los puntos donde el camino se divide y solo hacia donde alguien sintonizó.

*Diagrama: **Tres formas de enviar.** Con unicast, la fuente manda una copia por cada casa y el enlace de salida carga con todas. Con broadcast, una copia llega a todas las casas, incluso a las que no la pidieron (en gris). Con multicast, sale una sola copia y los equipos de la red la duplican solo en las ramas donde alguien la está viendo.* ([ver el diagrama](https://aaramirez.github.io/telco/23-television-por-ip.html#23-diagrama-6))

## Grupos multicast: un canal, una dirección

En multicast, el destino de un paquete no es una máquina sino un **grupo** (*group*): «todos los que están viendo este canal». Cada grupo tiene su propia **dirección IP** (*IP address*, el número que identifica un destino en la red), tomada de un rango reservado para eso, el que va de `224.0.0.0` a `239.255.255.255`. Los operadores suelen usar las direcciones que empiezan con `239`, reservadas para uso privado dentro de una red.

Así, cada canal de la grilla es una dirección: el canal de noticias puede ser `239.1.1.10`, el de deportes `239.1.1.11`, y así sucesivamente. El **decodificador** (*set-top box*) de la casa, el equipo que se conecta al televisor, tiene esa lista guardada. Cuando cambias al canal 11, no le pide nada a ningún servidor: le avisa a la red que quiere unirse al grupo `239.1.1.11`.

La **cabecera** (*headend*), el centro donde el operador recibe y prepara los canales, emite cada canal sin descanso hacia su grupo, haya o no alguien mirando. Cada paquete lleva siete pedacitos de 188 bytes de video en el formato de la televisión digital (**MPEG-TS**, *MPEG Transport Stream*, flujo de transporte MPEG) sobre **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario), un transporte que manda sin confirmar. Igual que la voz del capítulo anterior, la TV en vivo no puede esperar retransmisiones: si un paquete se pierde, se ve un cuadrito o un salto en la imagen.

Prueba en el laboratorio cuánto tráfico ahorra el multicast cuando muchas casas ven lo mismo.

> **Laboratorio interactivo: Mil casas viendo el partido**
>
> Mueve cuántas casas están viendo TV, cuántos canales distintos se están mirando y la calidad. Compara el tráfico que sale de la cabecera con unicast (una copia por casa) y con multicast (una copia por canal).
>

>
> Se usa en la página: https://aaramirez.github.io/telco/23-television-por-ip.html#23-lab-3

### Práctica (en la terminal): Mira a qué grupos multicast está unida tu computadora

Tu computadora no ve TV por IP, pero igual se une a grupos multicast para descubrir otros equipos de la casa. Abre una terminal y escribe el comando de tu sistema:

```
# Windows (PowerShell o Símbolo del sistema)
netsh interface ipv4 show joins

# macOS
netstat -g

# Linux
ip maddr show
```

1. Busca la interfaz por la que te conectas: **Wi-Fi**, el nombre comercial de las redes locales inalámbricas IEEE 802.11, o **Ethernet**, la norma de las redes locales por cable (IEEE 802.3). Anota las direcciones que están entre `224.0.0.0` y `239.255.255.255`.
2. Fíjate si aparecen `224.0.0.1`, `224.0.0.251` o `239.255.255.250`.
3. En Windows, mira la columna «Referencias»: cuántos programas de tu computadora pidieron cada grupo.

**Qué observar:** todas esas direcciones son grupos multicast del rango de este capítulo. `224.0.0.1` es el grupo de «todos los equipos» de la red local; `224.0.0.251` lo usa el **mDNS** (*multicast DNS*, DNS por multidifusión) para encontrar impresoras y parlantes; y `239.255.255.250`, del mismo rango privado que usan los operadores para sus canales, lo usa el **SSDP** (*Simple Service Discovery Protocol*, protocolo simple de descubrimiento de servicios) para encontrar televisores y consolas. Para unirse a un grupo como ese, tu computadora avisa con un IGMP Report, igual que el decodificador cuando eliges un canal. La lista exacta cambia según el sistema y los programas abiertos.

## IGMP: unirse y salir de un canal

¿Cómo se entera la red de que alguien quiere un canal? Con **IGMP** (*Internet Group Management Protocol*, protocolo de gestión de grupos de Internet), el idioma con que el decodificador «levanta la mano». Sus mensajes son pocos y cortos:

- **Report** («informe») o *join* («unirse»): «quiero recibir el grupo `239.1.1.11`».
- **Leave** («salir»): «ya no quiero ese grupo».
- **Query** («consulta»): la pregunta que el equipo de la red hace cada tanto, «¿alguien sigue mirando algo?». Los decodificadores que siguen mirando responden con un nuevo Report.

El decodificador no le habla a la cabecera, que está lejos: le habla al primer equipo de la red que entiende multicast, que en una red de fibra suele ser la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de fibra de la central. Si en esa zona ya había alguien viendo el canal, la OLT simplemente agrega una copia hacia la nueva casa y listo. Si es el primero, la OLT pide el canal hacia arriba, y la red del operador lo trae desde la cabecera.

La salida es igual de importante. Cuando cambias de canal, el decodificador manda un Leave del canal viejo. La OLT pregunta en ese **puerto** (*port*) si queda alguien mirando y, si nadie responde, deja de mandar el canal. Si los Leave no funcionaran, cada vez que alguien hace *zapping* (cambiar de canal una y otra vez) se acumularían canales encendidos en la fibra hasta saturarla.

*Diagrama: **IGMP: pedir un canal y dejarlo.** El decodificador pide unirse al grupo del canal; como nadie más en la zona lo estaba viendo, la OLT lo pide hacia el router del core, que lo trae desde la cabecera con PIM. El canal baja hasta la casa. Cada tanto la red pregunta quién sigue mirando. Al cambiar de canal, el decodificador avisa que se va, la OLT confirma que no queda nadie y corta ese canal. Las flechas azules son mensajes de la capa de red y las moradas, el video sobre UDP.* ([ver el diagrama](https://aaramirez.github.io/telco/23-television-por-ip.html#23-diagrama-2))

## Cambiar de canal rápido: el «zapping»

Con la televisión de antena, cambiar de canal era casi instantáneo. Con la TV por IP, la espera puede llegar a dos o tres segundos si la red no está bien pensada, y es una de las cosas que más molestan a los clientes. Se suman varios tiempos:

1. **Salir y entrar.** El decodificador manda el Leave y el Report. Si el canal ya está en la OLT, la respuesta tarda milisegundos; si hay que traerlo desde la cabecera, algo más.
2. **Esperar una imagen completa.** El video comprimido no manda cada cuadro entero. Manda de vez en cuando una imagen completa, llamada **cuadro I** (*I-frame*, de *intra-coded frame*), y entre medio solo las diferencias. El decodificador que acaba de llegar no puede mostrar nada hasta recibir el próximo cuadro I, que puede tardar entre medio segundo y varios segundos según cómo se codificó el canal.
3. **Llenar el depósito.** Igual que el teléfono con la voz, el decodificador guarda un poco de video antes de mostrarlo, para absorber el **jitter** (variación del retardo), las diferencias en el tiempo de llegada de los paquetes.
4. **Descifrar.** Si el canal está protegido, necesita la clave del momento.

Los operadores usan trucos para acortar la espera: codificar con cuadros I más frecuentes (a costa de algo más de **ancho de banda**, *bandwidth*, la capacidad que se ocupa), y un servidor de **cambio rápido de canal** (*fast channel change*) que, en el instante del cambio, le manda al decodificador una **ráfaga** (*burst*) individual del canal empezando justo en un cuadro I, mientras la copia multicast llega. Mídelo.

> **Laboratorio interactivo: Cronómetro del zapping**
>
> Elige cada cuánto manda el canal una imagen completa, si alguien de tu zona ya lo está viendo, cuánto guarda el decodificador y si el operador tiene cambio rápido de canal. La barra muestra de dónde sale cada milisegundo de espera.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/23-television-por-ip.html#23-lab-4

## Cómo se reparte el canal por la red (PIM y snooping)

Entre la cabecera y la OLT hay varios **routers** (enrutadores), los equipos que deciden por dónde va cada paquete. Para que cada uno sepa a quién copiarle cada canal, hablan entre ellos otro protocolo: **PIM** (*Protocol Independent Multicast*, multicast independiente del protocolo). Cuando un router recibe el primer pedido de un canal desde abajo, manda un mensaje *Join* de PIM hacia el router que está más cerca de la cabecera, y así **salto** (*hop*) por salto hasta la fuente. Se arma un **árbol** (*tree*): el tronco en la cabecera y las ramas solo hacia donde hay televidentes. Cuando una rama se queda sin nadie, el router manda un *Prune* («podar») y esa rama se corta.

Más abajo, en los **switches** (conmutadores) y en la OLT, trabaja el **IGMP snooping** («espiar IGMP»). Un switch común trata al multicast como broadcast y lo copia por todos sus puertos. Con snooping, el switch escucha los Report y los Leave que pasan por él, anota en una tabla qué puerto pidió qué grupo y manda cada canal solo por esos puertos. La OLT hace lo mismo con sus puertos **PON** (*Passive Optical Network*, red óptica pasiva) y con cada **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de la casa), a menudo actuando como **proxy IGMP** (intermediario IGMP): responde ella las preguntas de los decodificadores y hacia arriba pide en nombre de todos.

Hay un detalle que no se ve pero importa: en la PON, la luz que baja por la fibra llega a todas las ONT del **splitter** (divisor óptico). Por eso, cuando dos vecinos del mismo puerto PON ven el mismo canal, la OLT lo manda **una sola vez** por esa fibra, y cada ONT lo deja pasar solo si su decodificador lo pidió.

Para ordenar todo esto, los operadores separan el tráfico de TV en una **VLAN de multicast** (*Virtual Local Area Network*, red de área local virtual: una red separada por software) propia, compartida por todos los clientes, distinta de la VLAN de Internet de cada uno. Así el canal se replica una vez por puerto y no una vez por cliente.

*Diagrama: **La red de televisión de un operador.** En la cabecera, los canales llegan por satélite o por fibra, se codifican, se cifran y salen cada uno hacia su grupo multicast. El core los reparte con PIM hasta las OLT, que los entregan con IGMP por la VLAN de multicast. En la casa, la ONT los pasa al decodificador. Abajo, en línea punteada, el camino de una plataforma **OTT** (*over the top*, «por encima»: video que llega por Internet en una aplicación): viaja por Internet desde una **CDN** (*Content Delivery Network*, red de distribución de contenido, servidores repartidos cerca de los clientes), como cualquier otra página.* ([ver el diagrama](https://aaramirez.github.io/telco/23-television-por-ip.html#23-diagrama-5))

## TV en vivo frente a video bajo demanda

El multicast funciona porque en la TV en vivo todos miran **lo mismo al mismo tiempo**. Con el video bajo demanda (**VOD**, *Video on Demand*), cada cliente elige qué ver y cuándo: uno empieza la película, otro la pausa en el minuto 40, otro la retrocede. Ya no hay nada que compartir, así que el VOD viaja en **unicast**, una copia por cliente, desde servidores de video que el operador pone lo más cerca posible de sus clientes.

Entre los dos están los servicios de «TV en diferido» o «volver a ver»: el operador graba los canales en vivo durante unos días y el cliente puede ver un programa que ya pasó. Técnicamente es VOD: unicast desde un servidor de grabación.

Esa diferencia cambia la forma de planificar la red. Para la TV en vivo, lo que importa es cuántos canales distintos se emiten: con 200 canales en **HD** (*high definition*, alta definición), el tráfico de la cabecera es el mismo con mil clientes que con cien mil. Para el VOD, lo que importa es cuántos clientes miran a la vez en la **hora pico** (*peak hour*), porque cada uno suma su propia copia. Por eso los operadores siguen de cerca ese pico de concurrencia y acercan los servidores de video a las OLT, para que esas copias no tengan que cruzar todo el **core** (núcleo), la parte central de la red del operador.

## OTT: cuando la TV llega por Internet como cualquier app

El **OTT** es el video que llega por Internet en una aplicación, sin que el operador de red intervenga: las plataformas de series, los canales que transmiten por **streaming** (transmisión continua), los videos en redes sociales. Para la red, una plataforma OTT es tráfico web: el celular o el televisor inteligente pide el video por **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), en pedacitos de unos segundos, a una CDN, la red de distribución de contenido.

El OTT tiene ventajas: llega a cualquier pantalla y a cualquier red, y se adapta solo a la velocidad disponible, bajando la calidad si la conexión se pone lenta en vez de congelarse. Su costo es que cada televidente es una copia unicast, y por eso los grandes generadores de contenido instalan servidores de **caché** (*cache*), que guardan copias del contenido, dentro de las redes de los operadores. Además, el en vivo por OTT suele ir varios segundos atrasado respecto de la señal de TV, porque el reproductor (*player*) guarda varios pedacitos antes de empezar.

Muchos operadores hoy combinan las dos cosas: TV en vivo por multicast para sus decodificadores y una aplicación OTT propia para ver los mismos canales en el celular, fuera de casa.

### Práctica (en el navegador): Mira cómo llega un video OTT en pedacitos

Abre en la computadora la [página de demostración de hls.js](https://hlsjs.video-dev.org/demo/), un reproductor de video de código abierto, y las herramientas de desarrollador del navegador (*DevTools*: F12 en Windows y Linux, Cmd+Opción+I en macOS), en la pestaña Red (*Network*).

1. Reproduce el video de ejemplo que trae cargado (si no empezó solo) y mira la lista de pedidos en la pestaña Red.
2. Fíjate que el reproductor pide primero un archivo `.m3u8`, la lista de pedacitos, y después muchos archivos chicos, uno cada pocos segundos.
3. En la misma pestaña, cambia la limitación de velocidad (*throttling*) de «Sin limitación» a una opción lenta, como «3G», y espera unos segundos.

**Qué observar:** el video no llega como una transmisión continua sino como pedidos HTTP sueltos, igual que cualquier página web. Ese formato se llama **HLS** (*HTTP Live Streaming*, transmisión en vivo por HTTP), y cada pedacito es una copia unicast solo para ti. Con la velocidad limitada, el reproductor pasa a pedir pedacitos de menor calidad, más livianos, en vez de congelarse, como dice el texto. Los nombres de los archivos dependen del video de prueba.

*Diagrama: **Un video OTT por HLS.** El reproductor pide primero la lista `.m3u8`, que dice qué calidades hay y cómo se llaman los pedacitos. Después pide los pedacitos uno por uno a la CDN, siempre unos segundos por delante de lo que se está viendo. Cuando un pedacito tarda más de lo que dura, el reproductor entiende que la conexión se puso lenta y pide el siguiente en una calidad más baja, en vez de congelarse. Todas las flechas son pedidos y respuestas HTTP (capa de aplicación), y el tiempo corre hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/telco/23-television-por-ip.html#23-diagrama-8))

*Diagrama: **Tres maneras de ver TV.** La TV por IP en vivo usa multicast: una copia por canal, con poco retardo y dependiente de la red del operador. El video bajo demanda y el OTT usan unicast: una copia por televidente. El OTT llega por Internet a cualquier pantalla y ajusta la calidad a la conexión, a cambio de más retardo en vivo.* ([ver el diagrama](https://aaramirez.github.io/telco/23-television-por-ip.html#23-diagrama-7))

## Derechos, cifrado y decodificadores

Los canales no son del operador: los compra a programadoras que exigen protegerlos. Por eso el video sale de la cabecera **cifrado** (*encrypted*), es decir, codificado con una clave, y solo los decodificadores autorizados tienen las claves para verlo. En la TV por IP tradicional esto lo hace un **sistema de acceso condicional** (CAS, *Conditional Access System*); en las aplicaciones OTT, un sistema de **gestión de derechos digitales** (DRM, *Digital Rights Management*). Ambos hacen lo mismo con distinta técnica: entregan claves que cambian cada pocos segundos solo a quien pagó por el paquete de canales, y el sistema de negocio del operador le dice al de cifrado qué cliente tiene qué paquete.

La protección no termina en la red. El cable **HDMI** (*High-Definition Multimedia Interface*, interfaz multimedia de alta definición) que va del decodificador al televisor también viaja cifrado, con un sistema llamado **HDCP** (*High-bandwidth Digital Content Protection*, protección de contenido digital de gran ancho de banda), para que nadie pueda grabar la señal en ese último tramo. Cuando un televisor viejo o un adaptador no lo soporta, el cliente ve una pantalla negra con un aviso, aunque la red funcione perfecto.

El **decodificador** (también llamado *set-top box*) es una computadora pequeña: recibe el multicast, descifra, decodifica el video, muestra la guía de programación y la interfaz del operador, y se gestiona a distancia como la ONT. Cada vez más, su función la cumple una aplicación dentro del televisor inteligente o un dispositivo de streaming.

> **Así lo hace un operador.** Un operador **FTTH** (*fiber to the home*, fibra hasta el hogar) de la región que ofrece TV por IP configura en sus OLT una VLAN de multicast única para todos los clientes de TV, con IGMP snooping o proxy activado, y deja el Internet de cada cliente en su propia VLAN. Las fallas típicas cuando esa configuración está mal son reconocibles. Si el snooping está apagado, todos los canales se copian a todas las ONT y la fibra se satura: el Internet de la zona se pone lento y la TV se pixela. Si en la red falta el equipo que hace las preguntas periódicas de IGMP, las tablas de los switches vencen y el canal se **congela a los pocos minutos** de haberlo elegido. Y si los Leave no se procesan, cada cambio de canal deja el anterior encendido: el zapping se vuelve cada vez más lento hasta que el cliente reinicia el decodificador.

> **En la práctica.** «Se congela la TV pero el Internet anda bien» tiene sentido: la TV en vivo viaja por otra VLAN, en multicast, con otros protocolos. Un problema de IGMP, de la VLAN de multicast o de la cabecera afecta a la TV sin tocar el Internet. Si le pasa a toda una zona o a un solo canal, es de la red o de la cabecera (va al **NOC**, *Network Operations Center*, centro de operaciones de red); si le pasa a un solo cliente en todos los canales, suele ser el decodificador, su cable o el Wi-Fi, si está conectado de forma inalámbrica. En cambio, una plataforma de streaming que se pone borrosa es tráfico de Internet: depende de la velocidad y del Wi-Fi del cliente, y su comportamiento es bajar la calidad, no congelarse.

### Pruébate

- **¿Por qué la TV en vivo usa multicast y no unicast?**
  Respuesta: Porque miles de casas ven el mismo canal al mismo tiempo; con multicast sale una sola copia y la red la duplica solo donde hace falta, en vez de mandar una copia por casa.
- **¿Qué le manda el decodificador a la red cuando eliges un canal?**
  Respuesta: Un mensaje IGMP Report (*join*) para unirse a la dirección multicast de ese canal, y un Leave para dejar el anterior.
- **¿Qué hace el IGMP snooping en un switch o en una OLT?**
  Respuesta: Escucha los mensajes IGMP y anota qué puerto pidió qué canal, para mandar cada canal solo por esos puertos en vez de copiarlo a todos.
- **¿Por qué tarda un cambio de canal aunque la red sea rápida?**
  Respuesta: Porque el decodificador tiene que esperar la próxima imagen completa (cuadro I) del canal y llenar su depósito antes de mostrar algo.
- **¿Por qué una película bajo demanda no puede ir por multicast?**
  Respuesta: Porque cada cliente la mira en un momento distinto; no hay una sola copia que compartir.
- **Un cliente dice que su TV se congela pero navega bien. ¿Por qué puede pasar?**
  Respuesta: Porque la TV en vivo usa otra VLAN y otros protocolos (multicast e IGMP); un problema ahí no afecta al Internet.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué cada paquete de TV lleva justo siete pedacitos de 188 bytes, y no diez o veinte?
   Pista: haz la cuenta y compárala con la MTU de Ethernet, 1.500 bytes.
2. ¿Qué cambió entre IGMP versión 2 y versión 3, y qué es el multicast de fuente específica (SSM)?
   Pista: busca «IGMPv3 SSM» y el [RFC 3376](https://www.rfc-editor.org/rfc/rfc3376).
3. ¿Por qué al rango de `224.0.0.0` a `239.255.255.255` se le llamaba «clase D», y qué tienen de especial las direcciones `224.0.0.x`, que nunca salen de la red local?
4. Además de los cuadros I, el video comprimido usa cuadros P y B. ¿Qué son, y qué es un GOP?
   Pista: busca «grupo de imágenes, compresión de video».
5. PIM tiene varios modos. ¿Qué diferencia hay entre PIM-SM y PIM-SSM, y qué hace el punto de encuentro (RP, *rendezvous point*)?
6. ¿Cómo decide un reproductor OTT qué calidad pedir en cada pedacito, y qué diferencia hay entre HLS y DASH?
   Pista: busca «streaming adaptativo» o *adaptive bitrate*.

### Para saber más

- [Multidifusión (Wikipedia)](https://es.wikipedia.org/wiki/Multidifusi%C3%B3n) · lectura
- [Internet Group Management Protocol (Wikipedia)](https://es.wikipedia.org/wiki/Internet_Group_Management_Protocol) · lectura
- [IPTV (Wikipedia)](https://es.wikipedia.org/wiki/IPTV) · lectura
- [RFC 4541: IGMP snooping (IETF, en inglés)](https://www.rfc-editor.org/rfc/rfc4541) · lectura
