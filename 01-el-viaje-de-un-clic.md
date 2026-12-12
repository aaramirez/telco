---
titulo: "El viaje de un clic"
curso: "Cómo funciona un telco"
posicion: "Capítulo 01 de 49"
url: https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El viaje de un clic

*Abrir una página web dispara en menos de un segundo una cadena de pasos entre decenas de máquinas y equipos, y entender esa cadena es entender casi todo lo que hace un telco.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html.

Este viaje empieza con un gesto que todos hacemos decenas de veces al día: tocar un enlace en el celular. Entre ese toque y la página que aparece pasa menos de un segundo; es lo que todos esperamos. En ese tiempo, la solicitud sale del teléfono, cruza la casa, viaja por una fibra, entra a la red del operador, sale a **Internet**, que muchos llaman **la Nube** (*the cloud*), llega a un **servidor** (*server*), la máquina que responde los pedidos, que puede estar en otro continente, y vuelve con la respuesta. Cada tramo lo resuelve un equipo distinto, con reglas propias, y casi todos esos equipos los instala, los opera o los cobra un **telco** (de *telecommunications company*, empresa de telecomunicaciones).

Seguir ese viaje es la mejor forma de entender de qué se trata el trabajo de un operador de telecomunicaciones. Por eso es el hilo de todo el libro.

> **Imagínalo así.** Mandar una carta a otro país: la escribes, le pones la dirección, la recoge el cartero, pasa por la oficina de correos, sube a un avión, cruza la aduana y otro cartero la entrega del otro lado. Nadie en esa cadena conoce el camino completo; cada uno solo sabe a quién pasársela después. Internet funciona igual.

*Diagrama: **Dónde estamos.** Este capítulo recorre todas las capas y todos los tramos del viaje de una vez, sin detenerse en ninguno. Los capítulos siguientes encienden uno o dos cuadros de este mapa y los explican a fondo.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-1))

## Tocas un enlace

Imagina que estás en la sala de tu casa y tocas un enlace a `www.ejemplo.com`. Para ti es un solo gesto. Para el teléfono es el comienzo de una lista de tareas:

1. Averiguar **dónde queda** ese sitio, porque las máquinas no se buscan por nombre sino por **dirección IP** (*IP address*, de *Internet Protocol*, protocolo de Internet), que es un número.
2. Mandar el pedido **por el aire** hasta el equipo **Wi-Fi** de la casa, el nombre comercial de las redes inalámbricas que llevan Internet por radio dentro de la casa.
3. Que ese equipo lo pase **a la fibra** que entra a la casa.
4. Que la red del operador lo lleve **hasta la salida a Internet**.
5. Que Internet lo entregue **al servidor** del sitio.
6. Que el servidor **responda** y la respuesta haga todo el camino de vuelta.

> **Imagínalo así.** Para que alguien llegue a tu casa necesita tu dirección. Con una página web pasa lo mismo: también se encuentra por una dirección, en este caso una que es válida en Internet: la dirección IP.

El diagrama de abajo muestra ese recorrido. Cada estación es un equipo distinto, y debajo de cada una está el capítulo donde se explica. Las tres franjas de colores son las tres «etapas» por las que pasa el pedido: la casa del cliente, la red del operador e Internet.

*Diagrama: **El viaje de un clic.** El punto naranja es tu pedido. Va del celular al router Wi-Fi, al equipo de fibra de la casa (la ONT), por la fibra hasta el equipo de la central (la OLT), al equipo que reconoce al cliente (el BNG) y a los routers centrales del operador (el core), sale a Internet y llega al servidor. Toca cualquier estación para ir al capítulo que la explica. Más abajo, cada tramo tiene su propio diagrama.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-2))

## La Nube: dos operadores y muchas redes en el medio

Cuando decimos que algo «está en la Nube», queremos decir que está en algún servidor al que llegamos por Internet, sin saber ni importarnos dónde queda. La palabra viene de los diagramas de los ingenieros, que dibujaban Internet como una nube para no tener que dibujar todo lo que hay dentro.

Lo que hay dentro es más ordenado de lo que parece. Tu celular no se conecta «a Internet» en abstracto: se conecta a **tu operador**, el proveedor de acceso a Internet o **ISP** (*Internet Service Provider*, proveedor de servicios de Internet), que es el telco al que le pagas el plan. El servidor del sitio hace lo mismo del otro lado: vive en un **centro de datos** (*data center*) y tiene **su propio operador**, que le da acceso a la Nube. Entre los dos operadores hay otras redes, de otros operadores, que se pasan el tráfico entre sí.

Normalmente no vemos esos detalles porque los damos por parte de la Nube. Pero un telco **es** uno de esos operadores: es la puerta de entrada a la Nube para sus clientes. Y del lado del servidor hay otro telco haciendo un trabajo muy parecido.

*Diagrama: **La Nube por dentro.** Arriba, cómo lo vemos: un cliente, la Nube y un servidor. Abajo, lo que hay dentro: la casa del cliente y su operador; varias redes de Internet que se pasan el tráfico; y, del otro lado, el operador del servidor y el data center donde vive. Las dos puntas son simétricas: cada extremo tiene su propio operador.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-12))

> **Imagínalo así.** El correo internacional: tú solo ves «el correo», pero tu carta pasa por la oficina de tu ciudad, por aerolíneas de otros países y por la oficina de correos del destinatario. Cada una cobra su parte y entrega a la siguiente. Tu operador es tu oficina de correos; el del servidor, la del destinatario.

## Cliente y servidor: la arquitectura que popularizó Internet

Con Internet se popularizó una forma de organizar las aplicaciones que hoy está en casi todas partes: la **arquitectura cliente-servidor** (*client-server architecture*). Tiene dos papeles:

- El **cliente** (*client*) es el programa que **pide**: el navegador de tu celular, la app del banco, la app de video del televisor. Arranca la conversación cuando tú haces algo.
- El **servidor** es el programa que **responde**: está siempre encendido, espera pedidos y atiende a miles de clientes a la vez. También se le dice servidor a la máquina donde corre ese programa.

> **Imagínalo así.** Un restaurante: el comensal (el cliente) mira la carta y pide; la cocina (el servidor) está siempre lista, prepara el plato y lo devuelve. La cocina no sale a ofrecer platos: espera que se los pidan, y atiende muchas mesas a la vez.

*Diagrama: **Arquitectura cliente-servidor.** Varios clientes (un celular, una computadora, un televisor y hasta la ONT de la casa) mandan pedidos a un mismo servidor (flecha llena), y el servidor responde a cada uno (flecha punteada). El cliente siempre empieza; el servidor espera.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-13))

Muchos de los desarrollos y aplicaciones de hoy siguen ese patrón, también los sistemas internos de un telco:

| Cliente (pide) | Servidor (responde) | Qué se piden |
|---|---|---|
| Navegador del celular | Servidor web de `www.ejemplo.com` | Páginas (HTTP) |
| App del banco o de la tienda | **API** (*Application Programming Interface*, interfaz de programación) del banco | Datos: saldo, compras, pagos |
| Programa de correo | Servidor de correo | Mensajes nuevos, envíos |
| Celular, al conectarse | Servidor **DNS** del operador | La dirección IP de un nombre |
| ONT de la casa | **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) | Su configuración y sus actualizaciones |
| BNG del operador | Servidor **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) | Si el cliente puede navegar y con qué plan |

La idea tiene variantes: a veces el servidor es un conjunto de servidores repartidos por el mundo, o un mismo programa es cliente de uno y servidor de otro. Y hay modelos distintos, como el **entre pares** (*peer-to-peer*), donde todos piden y responden a la vez. El capítulo 9 los compara y el capítulo 11 cuenta dónde viven los servidores.

## Qué es un protocolo

Para que un cliente y un servidor se entiendan, no basta con que el mensaje llegue: los dos tienen que hablar el mismo idioma y seguir las mismas reglas de turno. Ese acuerdo se llama **protocolo** (*protocol*): un conjunto de reglas escritas que dicen qué mensajes existen, en qué orden se mandan, qué forma tiene cada uno y qué hacer si algo sale mal.

> **Imagínalo así.** Una llamada telefónica tiene su protocolo, aunque nadie lo haya escrito: suena, alguien contesta «¿aló?», el otro se presenta, hablan por turnos y al final se despiden antes de colgar. Si uno de los dos no sigue esas reglas (no contesta, o habla sin parar), la conversación no funciona.

Los protocolos de Internet están publicados en documentos abiertos, los **RFC** (*Request for Comments*, solicitud de comentarios), para que cualquier fabricante los implemente y sus equipos se entiendan con los de otros. Los de las redes locales, como Wi-Fi y Ethernet, los publica el **IEEE** (*Institute of Electrical and Electronics Engineers*, Instituto de Ingenieros Eléctricos y Electrónicos). En la tabla, cada número de RFC lleva al documento oficial. Cada protocolo resuelve una sola parte del problema, y se apilan en capas, como se ve al final del capítulo. Estos son los que aparecen en un solo clic y los más comunes en general:

| Protocolo | En inglés | En español | Para qué sirve | Norma |
|---|---|---|---|---|
| **Wi-Fi** | *IEEE 802.11 wireless LAN* | Red local inalámbrica | Mover datos por radio dentro de la casa | IEEE 802.11 |
| **Ethernet** | *IEEE 802.3* | Red local cableada | Mover datos por cable o fibra entre equipos vecinos | IEEE 802.3 |
| **IP** | *Internet Protocol* | Protocolo de Internet | Poner dirección de origen y destino a cada paquete | [RFC 791](https://www.rfc-editor.org/rfc/rfc791) (IPv4, IP versión 4) y [8200](https://www.rfc-editor.org/rfc/rfc8200) (IPv6, IP versión 6) |
| **DHCP** | *Dynamic Host Configuration Protocol* | Protocolo de configuración dinámica | Darle una dirección IP a cada equipo que se conecta | [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) |
| **DNS** | *Domain Name System* | Sistema de nombres de dominio | Traducir nombres como `www.ejemplo.com` a direcciones IP | [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) y [1035](https://www.rfc-editor.org/rfc/rfc1035) |
| **TCP** | *Transmission Control Protocol* | Protocolo de control de transmisión | Que la conversación llegue completa y en orden | [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) |
| **UDP** | *User Datagram Protocol* | Protocolo de datagramas de usuario | Mandar rápido, sin confirmar (video en vivo, voz, DNS) | [RFC 768](https://www.rfc-editor.org/rfc/rfc768) |
| **TLS** | *Transport Layer Security* | Seguridad de la capa de transporte | Cifrar la conversación: el candado del navegador | [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) |
| **HTTP / HTTPS** | *Hypertext Transfer Protocol (Secure)* | Protocolo de transferencia de hipertexto (seguro) | Pedir y entregar páginas y datos de aplicaciones | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) |
| **SMTP, IMAP** | *Simple Mail Transfer / Internet Message Access Protocol* | Protocolos de envío y lectura de correo | Mandar y leer correo electrónico | [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321) y [9051](https://www.rfc-editor.org/rfc/rfc9051) |
| **SIP** | *Session Initiation Protocol* | Protocolo de inicio de sesión | Establecer llamadas de voz por Internet | [RFC 3261](https://www.rfc-editor.org/rfc/rfc3261) |
| **BGP** | *Border Gateway Protocol* | Protocolo de pasarela de frontera | Que los operadores se digan qué direcciones alcanza cada uno | [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271) |

No hace falta memorizarlos ahora. Los capítulos 4 al 10 los explican uno por uno, con sus flujos, y el apéndice B tiene una ficha de cada uno.

## Tu celular pregunta dónde queda el sitio (DNS)

En Internet cada máquina tiene una dirección IP, un número como `203.0.113.10`. Las personas recordamos nombres; las máquinas, números. Por eso, antes de pedir la página, el celular hace una pregunta: «¿cuál es la dirección de `www.ejemplo.com`?».

La respuesta la da el **DNS** (*Domain Name System*, sistema de nombres de dominio), un servicio que funciona como una guía telefónica gigante y repartida por todo el mundo. Normalmente el celular le pregunta al servidor DNS del operador, que ya conoce la respuesta de los sitios más visitados porque alguien más la pidió hace poco. Si no la conoce, la averigua preguntando a otros servidores DNS, de arriba hacia abajo, y la guarda un rato en su **caché** (*cache*, memoria de respuestas recientes) para la próxima vez.

Este paso es tan rápido que nadie lo nota, pero cuando falla el cliente dice «no tengo Internet» aunque la conexión esté perfecta: el teléfono tiene camino, pero no sabe a dónde ir. El capítulo 8 explica el DNS en detalle: la pregunta paso a paso por los servidores raíz, de dominio y del sitio, cuánto dura una respuesta guardada, por qué un cambio tarda en verse y cómo usa el operador su propio DNS. El apéndice B tiene su ficha resumida.

### Práctica (en la terminal): Pregúntale al DNS dónde queda un sitio

Abre una terminal (en Windows, PowerShell; en macOS y Linux, Terminal) y pregunta la dirección de un sitio, como hace tu celular antes de cada clic.

```
# Windows, macOS y Linux
nslookup wikipedia.org
nslookup example.com
```

1. Las primeras líneas dicen qué servidor DNS contestó: suele ser el router de la casa o el DNS del operador.
2. Debajo aparecen el nombre y una o varias direcciones (*Addresses*). Anótalas.
3. Repite el comando: la respuesta llega igual de rápido o más, porque ya estaba guardada en la caché.

**Qué observar:** detrás de cada nombre hay números, a veces varios para el mismo sitio, y quizás algunos largos, con dos puntos, que son direcciones de la versión nueva de IP. La frase «respuesta no autoritativa» (*non-authoritative answer*) quiere decir que contestó un servidor que tenía la respuesta en su caché, no el dueño del dominio. En la red de una empresa, o con un programa que protege la conexión, el servidor que contesta será otro.

## Tramos 1 y 2: el Wi-Fi y el equipo de la casa

Con la dirección en la mano, el celular arma el pedido y lo manda **por radio** al **router Wi-Fi** de la casa. Un **router** (*router*, enrutador) es el equipo que decide hacia dónde mandar cada mensaje; el de la casa además emite la red Wi-Fi, que sigue la norma IEEE 802.11.

El Wi-Fi es el tramo más corto del viaje, apenas unos metros, pero también el más frágil: las paredes, la distancia, el microondas y los Wi-Fi de los vecinos generan interferencia o ruido que le quitan velocidad. Muchas quejas de «Internet lento» se originan en estos pocos metros.

*Diagrama: **Tramo 1: del celular al router Wi-Fi.** El pedido viaja por ondas de radio (línea punteada) unos pocos metros. Abajo, en qué medio viaja, qué capas trabajan y qué lo afecta. Todo ocurre dentro de la casa, en la red del cliente.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-6))

El router Wi-Fi suele vivir dentro de la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo que el operador instala en la casa, o conectado a ella por un cable de red **Ethernet**. Antes de pasar el pedido, el router le da a cada equipo de la casa una dirección privada con **DHCP** y la cambia por la dirección pública de la casa con **NAT** (*Network Address Translation*, traducción de direcciones de red); el capítulo 5 lo explica.

La ONT es la frontera: de un lado la red de la casa, que es del cliente; del otro, la fibra, que es del operador. La ONT convierte el pedido, que hasta ahí eran señales eléctricas o de radio, en **pulsos de luz**.

*Diagrama: **Tramo 2: del router Wi-Fi a la ONT.** Un cable de red, o ninguno si el router viene dentro de la ONT. Aquí el router reparte direcciones y las traduce, y la ONT convierte el pedido en luz para mandarlo por la fibra del operador.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-7))

## Tramo 3: la fibra hasta la central del operador

La fibra que sale de la casa es un hilo de vidrio más delgado que un cabello. Por dentro viaja luz que se enciende y se apaga millones de veces por segundo: cada destello es un pedacito de información.

Esa fibra no va directo a la central. En una caja en el poste o en la acera se junta con las fibras de los vecinos mediante un **splitter** (divisor óptico), un divisor de luz que no usa electricidad. Así, una sola fibra que sale de la central llega a decenas de casas. A esa red de vidrio y divisores se le llama **PON** (*Passive Optical Network*, red óptica pasiva), y es la base de la **FTTH** (*Fiber To The Home*, fibra hasta el hogar).

En la central espera la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo que habla con todas las ONT de una zona. La OLT ordena quién transmite y cuándo, para que las luces de los vecinos no choquen. Los capítulos 17 y 18 cuentan cómo funciona este reparto.

*Diagrama: **Tramo 3: de la ONT a la OLT.** La luz sale de la ONT por la fibra de la casa, pasa por un splitter en el poste y otro en el armario de la zona, y llega por la fibra troncal a la OLT. Por ejemplo, con dos splitters de 1 a 8, una sola fibra de la OLT atiende 64 casas; cada operador elige su propia combinación.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-8))

## Tramo 4: dentro de la red del operador, de la OLT al BNG

Detrás de la OLT, unos **switches de agregación** (equipos que juntan el tráfico de muchas OLT) llevan el pedido a un equipo que reconoce al cliente: el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha). Es el portero de la red: sabe quién eres, qué plan pagaste y a qué velocidad puedes navegar, porque se lo dice otro sistema, el servidor RADIUS; el capítulo 20 muestra paso a paso esa conversación. El BNG también le da a la casa su dirección IP. Si la cuenta está suspendida, el BNG es el que te manda a la página de pago en vez de dejarte salir.

*Diagrama: **Tramo 4: de la OLT al BNG.** Dentro de la central, el tráfico de la OLT pasa por los switches de agregación y llega al BNG, separado por cliente o por servicio en **VLAN** (*Virtual LAN*, red local virtual). El BNG le pregunta a RADIUS quién es el cliente y qué plan tiene, y con eso lo deja navegar.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-9))

## Tramo 5: del operador a Internet

Superado el portero, el pedido entra al **core** (núcleo), el corazón de la red del operador: routers muy potentes que deciden por dónde mandar cada **paquete** (*packet*), que es cada pedacito en que se divide la información. Algunos destinos están dentro de la propia red, porque los grandes sitios de video y redes sociales dejan copias de su contenido muy cerca del cliente, en una **CDN** (*Content Delivery Network*, red de entrega de contenido).

El resto sale a Internet por los routers de **borde** (*edge*), por enlaces que el operador paga a otros operadores más grandes (**tránsito**, *transit*) o que intercambia con ellos sin cobrarse (**peering**, intercambio de tráfico). Para ponerse de acuerdo sobre qué direcciones alcanza cada uno, los operadores usan el protocolo **BGP** (*Border Gateway Protocol*, protocolo de pasarela de frontera).

*Diagrama: **Tramo 5: del BNG a Internet.** Los routers del core llevan el pedido hasta el router de borde, que lo entrega a otro operador por un enlace de tránsito o de peering. En cada router se decide el siguiente salto mirando solo la dirección IP de destino.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-10))

### Práctica (en la terminal): Cuenta los routers entre tu casa y un sitio

La herramienta **traceroute** (*trace route*, rastrear la ruta) lista los routers que cruza tu pedido hasta el destino. Tarda uno o dos minutos.

```
# Windows
tracert -d wikipedia.org

# macOS y Linux
traceroute -n wikipedia.org
```

1. La primera línea suele ser el router de tu casa, con una dirección como `192.168.1.1`.
2. Las siguientes son equipos de tu operador y, más adelante, de otras redes de Internet. Cuenta cuántas líneas hay hasta el destino.
3. Mira las columnas de milisegundos y busca dónde da un salto grande.

**Qué observar:** el pedido cruza diez routers o más, de varias redes distintas, como en el diagrama de este tramo. Un salto grande de milisegundos suele marcar un tramo largo, como un cable submarino. Las líneas con `* * *` son routers que no contestan esta prueba; no quiere decir que el camino esté roto. El capítulo 6 explica el truco con que funciona. En algunos Linux hay que instalar `traceroute` primero.

## Tramo 6: de Internet al servidor

Entre Internet y el servidor hay **otro operador**, muy parecido al tuyo: el que le da acceso a la Nube al data center donde vive el servidor. El pedido llega a la red de ese operador, entra al data center, pasa por un **firewall** (cortafuegos), que deja pasar solo el tráfico permitido, y por un **balanceador de carga** (*load balancer*), que reparte los pedidos entre varios servidores iguales, y por fin llega al **servidor** de `www.ejemplo.com`.

Desde el punto de vista del servidor, el viaje es el espejo del tuyo: su operador hace por él lo que el tuyo hace por ti. Por eso, cuando un sitio está caído, no importa qué tan buena sea tu conexión: el problema está del otro lado, y afecta a todos sus usuarios.

*Diagrama: **Tramo 6: de Internet al servidor.** Del otro lado de Internet está el operador del servidor y su data center. El pedido pasa por el firewall y el balanceador y llega al servidor del sitio. Es el mismo esquema que en la casa, visto desde la otra punta.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-11))

## El túnel lógico entre el cliente y el servidor

Si miras los tramos uno por uno, el pedido pasa por diez equipos o más. Pero el celular y el servidor no lo viven así: para ellos hay **una sola conversación**, directa, de punta a punta, como si existiera un tubo entre los dos. A ese tubo se le llama **conexión lógica** o, de forma coloquial, **túnel** (*tunnel*): lógico porque no existe un cable propio entre ellos, sino un acuerdo entre los dos extremos sobre cómo conversar.

El túnel se arma con protocolos, en tres pasos:

1. **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) abre la conexión con un saludo de tres pasos: «¿hablamos?», «sí, hablemos», «listo». Desde ahí, TCP numera cada pedacito, confirma lo que llega y reenvía lo que se pierde.
2. **TLS** (*Transport Layer Security*, seguridad de la capa de transporte) pone el candado: el celular comprueba que el servidor es quien dice ser y los dos acuerdan una clave secreta. Desde ahí, nadie en el camino puede leer lo que se dicen.
3. **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto) viaja por dentro del túnel: el celular pide la página y el servidor la manda. Cuando HTTP va protegido por TLS se le llama **HTTPS** (la «S» es de *secure*, seguro).

Los equipos del medio, la ONT, la OLT, el BNG y los routers, no forman parte de esa conversación. Solo leen las etiquetas de afuera de cada paquete (la dirección y el camino) y lo pasan al siguiente. No abren el contenido, y con TLS no podrían aunque quisieran.

> **Imagínalo así.** Cuando llamas por teléfono a alguien en otro país, hablas con esa persona, no con las centrales telefónicas que conectan la llamada. Las centrales llevan tu voz, pero la conversación es solo entre ustedes dos. Si además hablan en un idioma que solo ustedes conocen, nadie en el camino entiende lo que se dicen: eso hace TLS.

*Diagrama: **El túnel lógico.** Arriba, lo que ven el celular y el servidor: una sola conversación de extremo a extremo, una conexión TCP con HTTP cifrado por TLS adentro. Abajo, lo que pasa de verdad: el paquete (el punto naranja) cruza diez equipos que solo lo reenvían, sin abrirlo.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-14))

Esa palabra, «túnel», vuelve a aparecer más adelante con un sentido más estricto: las **VPN** (*Virtual Private Network*, red privada virtual) y otros túneles meten un paquete entero dentro de otro para cruzar una red ajena. El capítulo 21 los explica.

El diagrama de flujo muestra la conversación completa en orden, del DNS al pedido HTTP.

*Diagrama: **La conversación de un clic, paso a paso.** Cada flecha es un mensaje y el tiempo corre hacia abajo. Primero la pregunta al DNS; después el saludo de tres pasos de TCP; luego el saludo de TLS que pone el candado; y al final el pedido y la respuesta HTTP. Cada ida y vuelta suma tiempo: por eso un servidor lejano tarda más.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-5))

¿Cuánto tarda todo esto? Depende sobre todo de dos cosas: **cuántas idas y vueltas** hacen falta y **qué tan lejos** está el servidor. La luz en la fibra es rapidísima, pero cruzar un océano y volver toma su tiempo, y cada saludo exige una ida y vuelta completa. Pruébalo en el laboratorio.

> **Laboratorio interactivo: Cronómetro del clic**
>
> Elige cómo está conectado el celular, dónde está el servidor y si el DNS ya conocía la respuesta. La barra muestra cuánto tarda cada paso hasta que ves la página.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-lab-3

### Práctica (en el navegador): Cronometra un clic de verdad

Las **herramientas de desarrollador** (*DevTools*) de Chrome, Edge o Firefox muestran cuánto tardó cada paso de un clic. Necesitas una computadora.

1. Abre una pestaña nueva, presiona F12 (en Mac, Cmd + Opción + I) y elige la pestaña **Red** (*Network*).
2. Con las herramientas abiertas, entra a `https://es.wikipedia.org`.
3. Haz clic en la primera fila de la lista, el documento de la página, y abre la pestaña **Tiempos** (*Timing*).
4. Busca la búsqueda DNS (*DNS Lookup*), la conexión inicial (*Initial connection*), SSL (*Secure Sockets Layer*, capa de conexión segura) y la espera de la respuesta del servidor (*Waiting for server response*).

**Qué observar:** son los pasos del diagrama de flujo: DNS, saludo TCP, saludo TLS (el navegador todavía lo llama SSL, el nombre de su antecesor) y pedido HTTP. Si recargas la página, el DNS y la conexión casi desaparecen: el navegador reusa lo que ya tenía, como cuando en el laboratorio el DNS ya conocía la respuesta. Los nombres exactos de las pestañas cambian un poco según el navegador y su idioma.

## Quién cobra, quién vigila y quién arregla

El viaje que acabamos de seguir es solo la mitad de la historia. Para que ese clic funcione, mientras el cliente duerme y mientras navega, trabajan muchos otros sistemas y muchas personas que el cliente nunca ve:

- **Los que venden y cobran.** Alguien registró al cliente, le vendió un plan, emite su factura todos los meses y registra su pago. Son los sistemas del negocio, que la industria llama **BSS** (*Business Support Systems*, sistemas de soporte al negocio).
- **Los que instalan y configuran.** Un técnico llevó la fibra a la casa, y un conjunto de sistemas dio de alta la ONT, le cargó la configuración y le avisó al BNG a qué velocidad debía navegar ese cliente. Son los **OSS** (*Operations Support Systems*, sistemas de soporte a la operación).
- **Los que vigilan.** Un **NOC** (*Network Operations Center*, centro de operaciones de red) mira alarmas de miles de equipos a toda hora y detecta un corte de fibra antes de que lleguen las llamadas.
- **Los que arreglan y atienden.** El agente que contesta el teléfono, el técnico que sale a la calle y el ingeniero que cambia una configuración de madrugada.

> **Así lo hace un operador.** En un operador FTTH típico, un solo clic de un cliente residencial pasa por el router Wi-Fi y la ONT de la casa, uno o dos splitters en la calle, la OLT de la central, switches de agregación, el BNG, el DNS del operador, varios routers del core y, según el destino, una caché de contenido dentro de la red o los enlaces de salida a Internet. Son más de una docena de equipos del operador en menos de un segundo. Y detrás, sin participar en cada clic pero imprescindibles para que funcione, están RADIUS, el servidor que configura la ONT, el sistema de monitoreo, el de facturación y el de atención al cliente.

## Las capas: cómo viaja la información de un equipo a otro

Para no perderse en tantos equipos, los ingenieros dividen el problema en **capas** (*layers*). Cada capa se ocupa de una sola cosa y confía en que la de abajo hace bien su trabajo:

- La capa **física** (*physical*) mueve luz, radio o electricidad.
- La de **enlace** (*data link*) entrega mensajes entre dos equipos vecinos.
- La de **red** (*network*) encuentra el camino a través de muchos equipos.
- La de **transporte** (*transport*) cuida que la conversación llegue completa.
- La de **aplicación** (*application*) es la que entiende de páginas, correos o llamadas.

El capítulo 3 las presenta una por una.

Cuando el celular manda el pedido, cada capa le agrega su propia etiqueta por delante, como meter una carta en un sobre, ese sobre en otro y así sucesivamente. A eso se le llama **encapsular** (*encapsulation*). Aplicación escribe el pedido; transporte le pone los **puertos** (*ports*), números que dicen a qué programa va; red le pone la dirección IP de origen y de destino; enlace le pone la dirección del equipo vecino al que se lo entrega; y la capa física lo convierte en radio, electricidad o luz.

*Diagrama: **Encapsular: sobres dentro de sobres.** Cada fila es una capa. Al bajar, cada capa agrega su sobre por delante del anterior: los datos, luego TCP con los puertos, luego IP con las direcciones, luego Wi-Fi o Ethernet con el equipo vecino. Abajo, la capa física convierte todo en señales. Al recibir, los sobres se quitan en orden inverso.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-16))

En el camino, cada equipo abre solo los sobres que necesita. La ONT y la OLT miran el sobre de enlace, lo cambian por uno nuevo para el siguiente vecino y vuelven a mandar. El BNG y los routers abren hasta el sobre de red para leer la dirección IP y decidir el camino. Solo el servidor abre todos los sobres y lee el pedido. La respuesta hace el mismo recorrido al revés.

*Diagrama: **El recorrido por capas.** La línea naranja es el pedido. En el celular baja de aplicación a física (empaqueta). En cada equipo sube solo hasta la capa que necesita leer y vuelve a bajar: el router Wi-Fi hasta transporte (porque NAT cambia los puertos), la ONT y la OLT hasta enlace, el BNG y el core hasta red. En el servidor sube hasta aplicación (abre). La línea punteada es la respuesta: hace el mismo recorrido al revés, del servidor al celular.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-15))

La tabla de abajo resume lo mismo: los tramos del viaje cruzados con las capas. Muestra que no todos los equipos trabajan en todas las capas. La fibra y el splitter solo mueven luz; la ONT y la OLT llegan hasta la capa de enlace; los routers del operador deciden caminos en la capa de red; y solo los dos extremos, el celular y el servidor, entienden la página completa.

*Diagrama: **Qué capa trabaja en cada tramo.** Las columnas son las estaciones del viaje y las filas, las capas. Un cuadro lleno quiere decir que ese equipo lee y usa esa capa del mensaje; uno vacío, que la deja pasar sin mirarla.* ([ver el diagrama](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html#01-diagrama-4))

## El mapa del libro

El libro sigue ese viaje en seis partes:

1. **Las bases**: cómo se hablan las máquinas, capa por capa, y los protocolos de cada una.
2. **La red de un telco**: el acceso, la fibra, la PON, el core, la voz, la televisión y el Wi-Fi de la casa.
3. **Gestionar la red**: cómo se vigilan, configuran y protegen miles de equipos.
4. **Los sistemas del negocio**: OSS, BSS, la atención al cliente y el inventario.
5. **Todo junto**: los procesos de punta a punta, como instalar, diagnosticar, cobrar y reconectar.
6. **La cadena de valor**: cómo todo esto se convierte en un negocio.

> **En la práctica.** Cuando un cliente dice «no tengo Internet», el problema está en uno de estos tramos: el Wi-Fi, la ONT, la fibra, la sesión en el BNG, el DNS o el sitio al que quiere entrar. Saber en cuál cambia a quién se llama: al propio cliente para que acerque el router, a un técnico de calle, al NOC o a nadie, porque el sitio estaba caído para todo el mundo y el problema es del operador del otro lado.

### Pruébate

- **¿Por qué el celular consulta al DNS antes de pedir la página?**
  Respuesta: Porque las máquinas se encuentran por dirección IP, no por nombre. El DNS traduce el nombre del sitio a su dirección.
- **En la arquitectura cliente-servidor, ¿quién empieza la conversación?**
  Respuesta: El cliente: pide algo cuando el usuario hace una acción. El servidor está siempre encendido esperando pedidos y responde.
- **¿Qué es un protocolo?**
  Respuesta: Un conjunto de reglas escritas que dicen qué mensajes existen, en qué orden se mandan y qué forma tienen, para que dos equipos de fabricantes distintos se entiendan.
- **El servidor de un sitio, ¿se conecta directo a Internet?**
  Respuesta: No. Vive en un data center y tiene su propio operador que le da acceso, igual que el cliente tiene el suyo. Entre los dos operadores hay otras redes.
- **¿Qué equipo marca la frontera entre la red de la casa y la red del operador?**
  Respuesta: La ONT: convierte las señales de la casa en luz y la manda por la fibra del operador.
- **Un splitter reparte la luz entre varias casas. ¿Necesita electricidad?**
  Respuesta: No. Es un divisor pasivo de vidrio; por eso la red se llama «óptica pasiva» (PON).
- **¿Qué equipo del operador sabe qué plan pagó el cliente y lo suspende si no paga?**
  Respuesta: El BNG, que recibe esa información del servidor RADIUS.
- **¿Por qué se dice que entre el celular y el servidor hay un «túnel lógico»?**
  Respuesta: Porque los dos conversan de punta a punta con TCP y TLS como si hubiera un tubo directo, aunque el paquete cruce muchos equipos que solo lo reenvían sin abrirlo.
- **¿Hasta qué capa sube un paquete dentro de un router del core?**
  Respuesta: Hasta la capa de red: lee la dirección IP de destino para decidir el siguiente salto, y vuelve a bajar.
- **Si el servidor está en otro continente, ¿por qué la página tarda más aunque tengas mucha velocidad contratada?**
  Respuesta: Porque cada saludo (TCP y TLS) y el pedido necesitan una ida y vuelta completa, y la distancia alarga cada una; la velocidad contratada no acorta esa espera.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿A qué velocidad viaja la luz dentro de una fibra y cuántos milisegundos tarda, como mínimo, en ir y volver entre tu ciudad y Miami o Madrid?
   Pista: busca «índice de refracción de la fibra óptica».
2. ¿Cómo decide un balanceador de carga a cuál de sus servidores le manda cada pedido?
   Pista: busca «algoritmos de balanceo de carga» y *round robin*.
3. ¿Quién es dueño de la marca Wi-Fi y qué quieren decir nombres como Wi-Fi 6 o Wi-Fi 7?
   Pista: busca «Wi-Fi Alliance».
4. ¿Por qué los documentos de Internet se llaman «solicitud de comentarios» y cuál fue el primero?
   Pista: busca la historia del RFC 1, de 1969.
5. ¿Por qué se reemplazó SSL por TLS y por qué todavía se dice «certificado SSL»?

### Para saber más

- [Cómo funciona Internet (MDN)](https://developer.mozilla.org/es/docs/Learn_web_development/Howto/Web_mechanics/How_does_the_Internet_work) · lectura
- [Cliente-servidor (Wikipedia)](https://es.wikipedia.org/wiki/Cliente-servidor) · lectura
- [Protocolo de comunicaciones (Wikipedia)](https://es.wikipedia.org/wiki/Protocolo_de_comunicaciones) · lectura
- [Sistema de nombres de dominio (Wikipedia)](https://es.wikipedia.org/wiki/Sistema_de_nombres_de_dominio) · lectura
- [Generalidades del protocolo HTTP (MDN)](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Overview) · lectura
- [Seguridad de la capa de transporte (Wikipedia)](https://es.wikipedia.org/wiki/Seguridad_de_la_capa_de_transporte) · lectura
