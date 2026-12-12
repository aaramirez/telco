---
titulo: "Transporte: TCP, UDP y puertos"
curso: "Cómo funciona un telco"
posicion: "Capítulo 07 de 49"
url: https://aaramirez.github.io/telco/07-transporte.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transporte: TCP, UDP y puertos

*Una vez que el paquete llega a la máquina correcta, el puerto dice a qué programa va, y el protocolo de transporte decide si se garantiza la entrega (TCP) o se prioriza la rapidez (UDP).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/07-transporte.html.

En los capítulos anteriores vimos cómo un **paquete** (*packet*), cada pedacito en que se divide la información, encuentra el camino hasta la máquina correcta: la **dirección IP** (*IP address*, de *Internet Protocol*, protocolo de Internet) lo lleva de una red a otra y los **routers** (enrutadores) deciden por dónde. Pero llegar a la máquina no basta. En tu celular conviven a la vez el navegador, el WhatsApp, el correo, una llamada y la actualización de una app. Cuando llega un paquete, ¿a cuál de todos le toca?

Y hay una segunda pregunta. La red de paquetes no promete nada: un paquete se puede perder en un router congestionado, llegar dos veces o llegar después que otro que salió más tarde. ¿Quién se ocupa de eso? Las dos respuestas viven en la **capa de transporte** (*transport layer*), el tema de este capítulo.

> **Imagínalo así.** La dirección IP es la dirección del edificio; el **puerto** es el número de apartamento. El cartero solo necesita la dirección para llegar, pero sin el apartamento la carta no encuentra a su dueño. Y una vez en el edificio hay dos formas de mandar: la **carta certificada con acuse de recibo**, que tarda un poco más pero te avisa si se perdió y la vuelve a mandar, y la **postal**, que sale de inmediato, sin trámites, y si se pierde nadie se entera.

*Diagrama: **Dónde estamos.** El transporte es la capa que solo miran los extremos: el celular y el **servidor** (*server*). Los routers del operador no la necesitan para mover paquetes. La única excepción en el camino es el router de la casa, que lee y cambia los puertos para hacer **NAT** (*Network Address Translation*, traducción de direcciones de red).* ([ver el diagrama](https://aaramirez.github.io/telco/07-transporte.html#07-diagrama-1))

## Puertos: muchas conversaciones en una sola máquina

Un **puerto** (*port*) es un número entre 0 y 65.535 que identifica a un programa dentro de una máquina. Cada paquete de transporte lleva dos: el **puerto de origen** (*source port*: quién manda) y el **puerto de destino** (*destination port*: a quién va).

Los servidores esperan en números conocidos por todos, como una oficina pública que siempre atiende en la misma ventanilla. Un **servidor web** (*web server*) espera en el 443 (o en el 80, si no usa candado); un **servidor de nombres** (*name server*), en el 53. El lado del cliente, en cambio, usa un número cualquiera que el sistema elige en el momento, un **puerto efímero** (*ephemeral port*), de un rango alto (en Windows, del 49.152 en adelante; en Linux y Android, del 32.768 en adelante), y que dura lo que dura la conversación. Por eso tu celular puede tener diez pestañas abiertas con el mismo sitio: cada una usa un puerto de origen distinto y las respuestas no se mezclan.

Una conversación queda identificada por cinco datos: IP de origen, puerto de origen, IP de destino, puerto de destino y protocolo: **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) o **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario). A eso se le llama la **quíntupla** (*5-tuple*), y es lo que miran el router de la casa, los **cortafuegos** (*firewalls*), que filtran el tráfico según reglas, y los equipos que miden el tráfico.

| Puerto | Protocolo | Para qué | Capítulo |
|---|---|---|---|
| 53 | UDP y TCP | **DNS** (*Domain Name System*, sistema de nombres de dominio), la guía de nombres | 8 |
| 67 y 68 | UDP | **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), pedir dirección al conectarse | 8 |
| 123 | UDP | **NTP** (*Network Time Protocol*, protocolo de tiempo de red), la hora | 8 |
| 80 y 443 | TCP (443 también UDP) | La web, sin y con candado | 9 |
| 25, 587, 993 | TCP | Correo: envío y lectura | 10 |
| 22 | TCP | **SSH** (*Secure Shell*, intérprete seguro), administrar equipos a distancia | 10 |
| 5060 | UDP y TCP | **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión), la **señalización** (*signaling*) de la telefonía: los mensajes que arman y cortan las llamadas | 22 |

### Práctica (en la terminal): Mira las conversaciones abiertas en tu computadora

Con el navegador abierto en dos o tres sitios, lista las conexiones TCP de tu computadora.

```
# Windows
netstat -n

# macOS
netstat -n -p tcp

# Linux
ss -tn
```

1. Busca filas en estado `ESTABLISHED` (en Linux, `ESTAB`): cada una es una conversación, con su quíntupla.
2. Mira la columna de la dirección remota («Dirección remota», *Foreign Address* o *Peer*): casi todas terminan en `:443`, el puerto de la web con candado.
3. Mira la columna local: los puertos de tu lado son altos y distintos en cada fila.

**Qué observar:** del lado del servidor el puerto se repite, 443; del tuyo, cada conversación tiene su propio puerto efímero, del rango que dice esta sección. Por eso diez pestañas con el mismo sitio no se mezclan. También verás otros estados, como `TIME_WAIT`: conversaciones que ya se cerraron y esperan un rato antes de liberar el puerto.

### El router de la casa y los puertos

Hay un detalle que explica muchas cosas. Dentro de la casa, todos los equipos tienen **direcciones privadas** (*private addresses*) (`192.168.1.10`, `192.168.1.11`…), pero hacia Internet sale una sola dirección: la del router. Para que eso funcione, el router hace **NAT**: cambia la dirección y el **puerto de origen** de cada paquete que sale, y anota el cambio en una tabla para saber a quién devolverle la respuesta. El flujo completo, de ida y de vuelta, está en el capítulo 5 (figura «El flujo del NAT, de ida y de vuelta»); aquí nos importa el papel de los puertos.

*Diagrama: **Puertos y NAT en el router de la casa.** A la izquierda, tres programas de dos equipos de la casa, cada uno con su puerto. En el centro, la tabla del router: cada conversación que sale recibe un puerto propio en la dirección pública `198.51.100.7`. A la derecha, los servidores solo ven esa dirección pública. Cuando llega una respuesta al puerto 40001, el router busca en la tabla y sabe que es para el navegador del celular.* ([ver el diagrama](https://aaramirez.github.io/telco/07-transporte.html#07-diagrama-7))

De ahí sale la famosa frase «**abrir un puerto**» (*port forwarding*, reenvío de puertos). La tabla del router solo tiene entradas para conversaciones que empezaron desde adentro. Si alguien de afuera intenta iniciar una conversación, por ejemplo para ver una cámara de seguridad de la casa, el router no sabe a quién entregársela y la descarta. Abrir (o «redirigir») un puerto es escribir a mano una entrada fija: «todo lo que llegue al puerto 8080 mándalo a la cámara en `192.168.1.50`». Funciona, pero también deja esa puerta abierta para cualquiera, por eso conviene hacerlo con cuidado.

*Diagrama: **El flujo de «abrir un puerto».** Desde afuera, un celular intenta ver la cámara de la casa y le escribe al puerto 8080 de la dirección pública del router (①). Como en la tabla no hay ninguna conversación que haya empezado adentro, el router descarta el paquete. Arriba de la segunda parte, la regla escrita a mano: «lo que llegue al 8080 va a la cámara». Con ella, el mismo intento (②) entra: el router cambia el destino por la dirección privada de la cámara (③). La respuesta hace el camino inverso: el router vuelve a poner su dirección pública como origen (④ y ⑤).* ([ver el diagrama](https://aaramirez.github.io/telco/07-transporte.html#07-diagrama-8))

## TCP: el saludo de tres pasos, el acuse y el reenvío

**TCP** es la carta certificada de Internet. Promete tres cosas: que todo lo que mandes **llega**, que llega **en orden** y que llega **sin errores**. Si un pedazo se pierde, TCP lo vuelve a mandar sin que el programa se entere. La web, el correo, las apps de banco y las descargas usan TCP, porque una página o un archivo con un pedazo faltante no sirven.

Para cumplir esa promesa, TCP hace tres cosas que la red no hace.

**1. Saluda antes de hablar.** Antes de mandar datos, los dos extremos se ponen de acuerdo con el **saludo de tres pasos** (*three-way handshake*):

1. El cliente manda un **SYN** (de *synchronize*, sincronizar: «¿hablamos?, yo empiezo a contar desde este número»).
2. El servidor responde **SYN-ACK** («sí, recibí tu número, yo empiezo a contar desde este otro»).
3. El cliente confirma con un **ACK** (de *acknowledgment*, acuse de recibo: «recibido, empecemos»).

Ese saludo cuesta una **ida y vuelta** (*round trip*) completa antes del primer **byte** (*byte*, un grupo de ocho **bits**, los unos y ceros con que viaja la información) útil. El tiempo de esa ida y vuelta se llama **RTT** (*Round-Trip Time*, tiempo de ida y vuelta). Desde un celular a un servidor en el mismo país eso son unos 20 milisegundos; a otro continente, más de 150.

**2. Numera y acusa recibo.** TCP numera cada byte que manda (el **número de secuencia**, *sequence number*). El que recibe contesta con un **acuse** (ACK) que dice «ya tengo todo hasta el byte tal, mándame el siguiente». Si el que envía no recibe el acuse a tiempo, supone que algo se perdió y lo **reenvía** (*retransmission*, retransmisión). Si al que recibe le llegan pedazos desordenados, los guarda y los acomoda antes de pasárselos al programa.

**3. Cierra con cortesía.** Al terminar, cada lado manda un **FIN** (de *finish*, terminar) y espera el ACK del otro. Así ninguno cuelga dejando datos en el aire.

*Diagrama: **Una conversación TCP completa.** Arriba, el saludo de tres pasos. En el medio, el celular pide y el servidor manda la respuesta en tres **segmentos** (*segments*), los bloques en que TCP parte los datos, de 1.000 bytes; el segundo se pierde (la cruz). El celular sigue acusando «tengo hasta el 1.001», y esos acuses repetidos le avisan al servidor que algo falta. El servidor reenvía solo ese segmento y el celular confirma todo. Abajo, el cierre con FIN y ACK en cada sentido.* ([ver el diagrama](https://aaramirez.github.io/telco/07-transporte.html#07-diagrama-4))

Una pérdida se puede descubrir de dos formas. La rápida: el que recibe repite el mismo acuse cada vez que le llega algo posterior al hueco, y al tercer acuse repetido el que envía reenvía sin esperar (se llama **retransmisión rápida**, *fast retransmit*). La lenta: si no llegan más datos que provoquen acuses, el que envía espera a que venza un **temporizador** (*retransmission timeout*, RTO), que suele durar varias veces la ida y vuelta, y recién entonces reenvía. Esa espera es la que se nota como un «trabón».

> **Laboratorio interactivo: El saludo de tres pasos, con pérdidas**
>
> Elige qué mensaje se pierde y mira cómo responde TCP: a veces reenvía en una ida y vuelta, a veces espera un temporizador largo y a veces la pérdida ni se nota. Con «pérdida al azar» puedes subir el porcentaje y repetir el envío.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/07-transporte.html#07-lab-2

TCP hace una cosa más, y muy importante para un operador: **controla la congestión** (*congestion control*), es decir, el exceso de tráfico en la red. No manda todo de golpe; empieza con poco, y si los acuses llegan bien, acelera. Si detecta pérdidas, lo interpreta como «la red está llena» y frena. Gracias a eso, millones de conexiones comparten los mismos enlaces sin derrumbarlos. La consecuencia práctica es que una conexión nueva tarda unas cuantas idas y vueltas en alcanzar su velocidad máxima, y que una red con pérdidas se siente lenta aunque tenga muchos **megas** (megabits por segundo, *megabits per second*: millones de bits por segundo, la velocidad que dice el plan).

## UDP: rápido y sin garantías

**UDP** es la postal: manda **datagramas** (*datagrams*), mensajes sueltos e independientes. No saluda, no numera, no acusa recibo y no reenvía. Toma lo que el programa le da, le pone los dos puertos, una longitud y una **suma de control** (*checksum*) para detectar si se dañó, y lo manda. Si se pierde, nadie se entera; si llegan desordenados, se entregan desordenados.

Parece peor, pero para muchas cosas es mejor. Mira la diferencia en la **cabecera** (*header*), el pequeño sobre que cada protocolo le pone a los datos.

*Diagrama: **El segmento TCP y el datagrama UDP, campo por campo.** Cada fila son 4 bytes. La cabecera de TCP ocupa al menos 20 bytes, porque carga los números de secuencia y de acuse, las banderas del saludo (SYN, ACK, FIN) y la ventana, que dice cuánto más puede recibir el otro lado. La de UDP ocupa 8: puertos, longitud y suma de control, nada más. Los dos llevan los puertos al principio, que es lo primero que hay que saber. En la fila de las banderas, «LONG.» es la longitud de la cabecera (dice dónde empiezan los datos) y «RES.» son unos bits reservados para el futuro. El «puntero urgente» marca datos que deben atenderse antes que el resto; casi no se usa. «Longitud», en UDP, es el tamaño total del datagrama.* ([ver el diagrama](https://aaramirez.github.io/telco/07-transporte.html#07-diagrama-5))

Algunos campos de TCP merecen una palabra:

- **Banderas** (*flags*). Unos pocos bits que dicen qué tipo de segmento es: SYN abre, ACK confirma, FIN cierra, RST (de *reset*, reiniciar) corta de golpe («no conozco esa conversación»).
- **Ventana** (*window*). Cuántos bytes más puede aceptar el que recibe antes de que se le llene la memoria. Es el freno que pone el receptor.
- **Suma de control.** Un número calculado con el contenido; si al llegar no coincide, el segmento se descarta como dañado.

## Cuándo se usa cada uno (web, voz, video, juegos)

La pregunta no es cuál es mejor, sino **qué le duele más a la aplicación: perder un pedazo o esperar**.

| Aplicación | Transporte | Por qué |
|---|---|---|
| Páginas web, apps, **APIs** (*Application Programming Interfaces*, interfaces de programación de aplicaciones) | TCP (o QUIC, que se explica más abajo) | Una página incompleta no sirve; mejor esperar el pedazo que falta |
| Descargas y correo | TCP | Un archivo con un byte malo está dañado |
| Llamadas de voz y videollamadas | UDP | Un pedacito de 20 milisegundos perdido apenas se nota; una pausa de medio segundo arruina la conversación |
| Juegos en línea | UDP | La posición del jugador de hace un segundo ya no le importa a nadie |
| **Video bajo demanda** (*video on demand*, VoD: películas, series) | TCP o QUIC | El reproductor guarda varios segundos de adelanto y puede esperar un reenvío |
| Televisión en vivo del operador | UDP | Se manda a miles de televisores a la vez y no hay tiempo de reenviar |
| DNS, DHCP, NTP | UDP | Preguntas y respuestas cortas; si se pierden, el programa simplemente vuelve a preguntar |

Fíjate en la llamada. Si una llamada usara TCP y se perdiera un paquete, TCP retendría todo lo que viene detrás hasta recuperar el que falta, porque prometió entregar en orden. Tu interlocutor se quedaría congelado y después hablaría «atrasado». Con UDP, en cambio, ese pedacito se pierde, el programa lo disimula y la conversación sigue a tiempo. A ese efecto de TCP, en el que un paquete perdido bloquea a todos los que vienen detrás, se le llama **bloqueo de cabeza de fila** (*head-of-line blocking*).

> **Laboratorio interactivo: La misma llamada por TCP y por UDP**
>
> Mueve la pérdida de paquetes y la distancia al otro lado. Arriba, la llamada por TCP: no pierde nada, pero se congela cada vez que espera un reenvío y se va atrasando. Abajo, por UDP: siempre a tiempo, con huecos pequeños donde se perdió algo.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/07-transporte.html#07-lab-3

## QUIC: lo nuevo

TCP tiene más de cuarenta años y dos problemas que hoy pesan. El primero: para abrir una página segura hay que hacer el saludo de TCP y **después** el saludo de **cifrado** (*encryption*) de **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), el candado del capítulo 9, uno detrás del otro. El segundo: el bloqueo de cabeza de fila. Una página moderna baja decenas de archivos por la misma conexión, y un solo paquete perdido detiene a todos.

**QUIC** (un nombre propio, no una sigla) es la respuesta. Lo diseñó Google, lo estandarizó la **IETF** (*Internet Engineering Task Force*, Grupo de Trabajo de Ingeniería de Internet) en 2021 y hoy lo usan los navegadores, YouTube, Google, Meta y muchas **CDN** (*Content Delivery Networks*, redes de entrega de contenido); **HTTP/3**, la versión 3 del protocolo de la web (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), viaja sobre él. La idea es ingeniosa: en lugar de cambiar TCP, que está grabado en el **sistema operativo** (*operating system*) de miles de millones de equipos y en los routers del camino, QUIC viaja **dentro de UDP** y hace por su cuenta todo lo que hacía TCP: numera, acusa, reenvía y controla la congestión. Y además:

- **Junta los dos saludos en uno.** El primer mensaje ya lleva la propuesta de cifrado, así que la conexión queda abierta y segura en una sola ida y vuelta. Si el celular ya había visitado ese servidor, puede mandar el pedido en el primer paquete (lo que se llama **0-RTT**, *zero round-trip time*: cero idas y vueltas de espera).
- **Maneja varias corrientes independientes** (*streams*). Cada archivo de la página va por su propio carril; si se pierde un paquete de la foto, el texto sigue llegando.
- **Sobrevive al cambio de red.** Una conexión TCP se rompe si cambia tu dirección IP, por ejemplo al pasar del **Wi-Fi** (el nombre comercial de las redes locales inalámbricas IEEE 802.11) a los datos móviles. QUIC identifica la conexión con un número propio y sigue como si nada.
- **Cifra casi todo, incluso la cabecera.** Los equipos del camino ya no pueden leer los números de secuencia ni los acuses, como sí pueden con TCP.

*Diagrama: **TCP más TLS frente a QUIC.** A la izquierda, la forma clásica: una ida y vuelta para el saludo TCP y otra para el saludo TLS antes de poder pedir la página, que llega al final de la tercera. Los mensajes del saludo TLS tienen nombre propio: *ClientHello* («hola del cliente», la propuesta de cómo cifrar), *ServerHello* («hola del servidor»: acepta la propuesta y manda su **certificado**, *certificate*, el documento que prueba quién es) y *Finished* («terminado», el candado ya puesto). A la derecha, QUIC: su primer paquete, el *Initial* (inicial), ya lleva el ClientHello, así que el saludo de transporte y el de cifrado van juntos, el pedido sale después de una sola ida y vuelta y la página llega al final de la segunda. Con un servidor a 150 milisegundos, son 150 milisegundos menos en cada visita.* ([ver el diagrama](https://aaramirez.github.io/telco/07-transporte.html#07-diagrama-6))

Ese último punto tiene un costo para los operadores. Con TCP, las herramientas de **monitoreo** (*monitoring*) podían medir la ida y vuelta y las pérdidas de cada conexión mirando los acuses. Con QUIC eso queda oculto, y los operadores tienen que medir la calidad de otras formas.

### Práctica (en el navegador): Descubre qué sitios usan HTTP/3 y QUIC

Usa la pestaña **Red** (*Network*) de las herramientas de desarrollador del navegador (*DevTools*): presiona F12, o Cmd + Opción + I en Mac.

1. Haz clic derecho sobre los títulos de las columnas y activa **Protocolo** (*Protocol*).
2. Entra a [cloudflare-quic.com](https://cloudflare-quic.com/) y mira la columna: `h3` es HTTP/3 sobre QUIC, `h2` es HTTP/2 sobre TCP y `http/1.1`, la versión anterior.
3. Recarga la página y compara. Prueba después con otros sitios que uses todos los días.

**Qué observar:** es común que la primera visita salga en `h2` y la recarga en `h3`: en su primera respuesta, el servidor le avisa al navegador que también atiende por QUIC, y el navegador lo usa desde la siguiente. Si nunca ves `h3`, puede que tu red bloquee UDP 443, algo que pasa en algunas redes de empresa: el navegador vuelve a TCP sin que lo notes.

## Latencia y por qué importa más que los megas

Hay dos números que describen una conexión y que suelen confundirse:

- El **ancho de banda** (*bandwidth*; los «megas» del plan) dice **cuánto** cabe por segundo: el ancho de la carretera.
- La **latencia** (*latency*) dice **cuánto tarda** un paquete en ir y volver: el largo de la carretera. Se mide en milisegundos y se suele llamar RTT o, en el mundo de los juegos, *ping*.

Abrir una página es, sobre todo, una cadena de idas y vueltas: el DNS, el saludo TCP, el saludo TLS, el pedido, y después varios pedidos más por cada archivo. Y TCP, recién abierta la conexión, manda poco y acelera de a poco, ida y vuelta tras ida y vuelta. Para una página típica, de unos pocos megabytes, el tiempo lo decide la latencia, no los megas: pasar de 300 a 900 megas apenas cambia nada, pero acercar el servidor de 150 a 15 milisegundos cambia todo. Eso ya lo viste en el cronómetro del capítulo 1.

Los megas sí mandan cuando se mueve mucho volumen de una vez: descargar un juego de 50 gigabytes, subir un respaldo a la nube, ver varias películas en 4K al mismo tiempo. Para casi todo lo demás, una conexión que responde rápido se siente mejor que una que tiene muchos megas y responde lento. Y hay una tercera variable que el capítulo 26 trata a fondo: el **jitter** (fluctuación), cuánto varía la latencia de un paquete a otro, que es lo que más daña una llamada.

### Práctica (en la terminal): Mide cuánto cuesta cada saludo

`curl`, el programa que pide páginas desde la terminal, puede decir en qué momento terminó cada paso. En PowerShell escribe `curl.exe`, no `curl`.

```
# Windows (PowerShell)
ping example.com
curl.exe -so NUL -w "%{time_connect} %{time_appconnect}\n" https://example.com

# macOS y Linux
ping -c 4 example.com
curl -so /dev/null -w "%{time_connect} %{time_appconnect}\n" https://example.com
```

1. Anota el promedio del `ping`: es la latencia, en milisegundos.
2. `curl` muestra dos números, en segundos: cuándo terminó el saludo TCP y cuándo terminó el saludo TLS, contados desde el principio del pedido.
3. Resta el primero al segundo: es lo que tardó el saludo TLS. Compáralo con el `ping` y repite dos o tres veces.

**Qué observar:** el saludo TLS cuesta más o menos una ida y vuelta, casi lo mismo que el `ping`: por ejemplo, `0.110` y `0.201` dan 91 ms de TLS con un `ping` de 80 ms. Si da cerca del doble, el servidor usa una versión antigua de TLS, que necesita dos idas y vueltas. El primer número también incluye la consulta al DNS y el saludo TCP. Cada saludo es una espera fija que ningún plan de más megas acorta: por eso la latencia pesa tanto.

> **Así lo hace un operador.** Un operador de fibra de la región trata los puertos como las puertas de un edificio: por defecto, todas cerradas, y cada una se abre solo para quien tiene que pasar. Sus equipos de red se administran únicamente por canales cifrados, como SSH (TCP 22), y nunca por **Telnet** (TCP 23), el acceso remoto antiguo que viaja sin cifrar. Los routers de los clientes también tienen una puerta de gestión, por donde el operador los configura a distancia, pero esa puerta solo responde a la red interna del operador, nunca a Internet. Y cuando un cliente llama porque no ve su cámara desde afuera, el soporte repasa este capítulo en orden: si el router tiene la regla de reenvío, si el cliente tiene una dirección pública o una compartida (**CGNAT**, *Carrier-Grade NAT*, NAT de grado operador, del capítulo 5) y si eligió un puerto que el propio operador filtra, como el TCP 25 del correo, que muchos operadores cierran en las líneas de hogar.

> **En la práctica.** Cuando una videollamada se congela pero una descarga termina perfecta, no es casualidad: la descarga va por TCP y puede darse el lujo de esperar los reenvíos; la llamada va por UDP y simplemente pierde esos pedacitos. Las dos sufren la misma red con pérdidas, pero cada una a su manera. Y cuando un cliente pide «abrir un puerto» para su cámara o su consola de juegos, está pidiendo una entrada fija en la tabla NAT de su router; si además el operador le da una dirección compartida (CGNAT), esa entrada no alcanza, porque hay un segundo NAT en la red del operador que el cliente no controla.

### Pruébate

- **¿Para qué sirve el puerto si ya existe la dirección IP?**
  Respuesta: La IP lleva el paquete a la máquina; el puerto dice a qué programa de esa máquina le toca, como el número de apartamento dentro del edificio.
- **¿Cuáles son los tres mensajes del saludo de TCP y cuánto cuesta en tiempo?**
  Respuesta: SYN, SYN-ACK y ACK. Cuesta una ida y vuelta completa antes del primer dato útil.
- **Si se pierde un segmento TCP en medio de una descarga, ¿qué pasa con el archivo?**
  Respuesta: Nada malo: el receptor repite el acuse del último byte que tiene, el emisor reenvía el pedazo que falta y el programa recibe el archivo completo y en orden, solo un poco más tarde.
- **¿Por qué las llamadas de voz usan UDP y no TCP?**
  Respuesta: Porque en una llamada importa más llegar a tiempo que llegar completo. Con TCP un paquete perdido congela todo lo que viene detrás hasta que se reenvía; con UDP ese pedacito se pierde y la conversación sigue.
- **¿Qué gana QUIC frente a TCP más TLS al abrir una página segura?**
  Respuesta: Junta el saludo de transporte y el de cifrado en una sola ida y vuelta, evita que un paquete perdido bloquee a los demás archivos y sobrevive a un cambio de red.
- **Un cliente pasa de 300 a 900 megas y dice que las páginas abren igual. ¿Por qué?**
  Respuesta: Porque abrir una página depende sobre todo de la latencia y de cuántas idas y vueltas hacen falta; los megas extra solo se notan al mover mucho volumen.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué algoritmos de control de congestión usan hoy los sistemas, como CUBIC o BBR, y en qué se diferencian?
   Pista: busca «TCP BBR frente a CUBIC».
2. ¿Por qué un segmento TCP casi nunca lleva más de 1.460 bytes de datos? ¿Qué es el MSS?
   Pista: relaciónalo con los 1.500 bytes de datos de una trama Ethernet del capítulo 4.
3. ¿Qué otros estados tiene una conexión TCP, como `LISTEN`, `SYN_SENT` o `CLOSE_WAIT`, y por qué `TIME_WAIT` puede durar hasta unos minutos?
   Pista: busca «diagrama de estados de TCP».
4. ¿Qué riesgo tiene el 0-RTT de QUIC y qué es un ataque de repetición (*replay attack*)?
5. ¿Por qué muchos operadores cierran el puerto TCP 25 en las líneas de hogar, y qué tiene que ver con el correo basura (*spam*) y con el puerto 587?
   Pista: busca «bloqueo del puerto 25 en proveedores de Internet».

### Para saber más

- [TCP en el glosario de MDN](https://developer.mozilla.org/es/docs/Glossary/TCP) · lectura
- [Protocolo de datagramas de usuario (Wikipedia)](https://es.wikipedia.org/wiki/Protocolo_de_datagramas_de_usuario) · lectura
- [QUIC (Wikipedia)](https://es.wikipedia.org/wiki/QUIC) · lectura
- [RFC 9293: el estándar de TCP (IETF)](https://www.rfc-editor.org/rfc/rfc9293) · lectura técnica
