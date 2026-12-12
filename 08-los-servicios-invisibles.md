---
titulo: "Los servicios invisibles: DNS, DHCP y NTP"
curso: "Cómo funciona un telco"
posicion: "Capítulo 08 de 49"
url: https://aaramirez.github.io/telco/08-los-servicios-invisibles.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los servicios invisibles: DNS, DHCP y NTP

*Sin que nadie los vea, tres servicios hacen usable la red: DHCP le da a cada equipo su dirección al conectarse, DNS traduce nombres a direcciones y NTP mantiene a todos en la misma hora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/08-los-servicios-invisibles.html.

Cuando llegas a casa, tu celular se conecta solo al **Wi-Fi**, el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11. No le escribiste ninguna **dirección IP** (*IP address*, de *Internet Protocol*, protocolo de Internet), el número que identifica a cada equipo en la red, no le dijiste cuál es el **router** (*router*, enrutador) ni a quién preguntarle los nombres de los sitios, y aun así a los dos segundos ya funciona. Cuando escribes `ejemplo.com`, el celular sabe a qué número llamar. Y la hora de la pantalla está bien al segundo, aunque nunca la ajustaste.

Detrás de esas tres comodidades hay tres servicios que casi nadie conoce por su nombre y que todo el mundo usa cientos de veces al día: **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), **DNS** (*Domain Name System*, sistema de nombres de dominio) y **NTP** (*Network Time Protocol*, protocolo de tiempo de red). Son invisibles mientras funcionan. Cuando fallan, el cliente dice lo de siempre: «no tengo Internet».

> **Imagínalo así.** Piensa en un hotel. Al llegar, la **recepción** te asigna una habitación por unos días y te da un papel con lo que necesitas saber: dónde está el comedor y a qué número llamar (eso es DHCP). Para encontrar a alguien de afuera usas la **guía telefónica**, que traduce nombres a números (DNS). Y para no perder el tren, todos miran el mismo **reloj de la estación** (NTP).

*Diagrama: **Dónde estamos.** Los tres servicios de este capítulo son programas de la **capa de aplicación** (*application layer*) que viajan sobre **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario). Trabajan en la casa (el router reparte direcciones), en el operador (el **BNG**, *Broadband Network Gateway*, pasarela de red de banda ancha, reparte direcciones a los routers, y el operador tiene sus propios **servidores** (*servers*) DNS y de hora) y en Internet (la jerarquía mundial de DNS).* ([ver el diagrama](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-diagrama-1))

## DHCP: pedir dirección al llegar

Para hablar en una red IP, un equipo necesita cuatro datos: **su propia dirección IP**, la **máscara** (*subnet mask*: qué direcciones son vecinas, capítulo 5), la **puerta de enlace** (*default gateway*: a quién mandarle lo que va afuera, normalmente el router) y **a qué servidor DNS preguntar**. En los años ochenta esos datos se escribían a mano en cada computador. Hoy los reparte **DHCP**.

El problema de fondo es curioso: el equipo que llega todavía no tiene dirección, así que no puede mandarle un mensaje normal a nadie. Lo resuelve gritando en la red: manda un mensaje de **difusión** (*broadcast*), dirigido a «todos» (`255.255.255.255`), desde «nadie» (`0.0.0.0`). El servidor DHCP lo escucha y la conversación sigue en cuatro pasos, que en inglés forman la palabra **DORA**:

1. **Descubrir** (*Discover*). El equipo nuevo grita: «¿hay algún servidor DHCP por aquí?». Incluye su dirección física (**MAC**, *Media Access Control*, control de acceso al medio; capítulo 4) para que lo reconozcan.
2. **Ofrecer** (*Offer*). El servidor responde: «te ofrezco la `192.168.1.23`, con esta máscara, este router y este DNS, por 24 horas».
3. **Pedir** (*Request*). El equipo contesta: «acepto la `192.168.1.23`». Lo dice también en difusión, para que si había otros servidores que le ofrecieron algo, sepan que eligió otro.
4. **Confirmar** (*Ack*, de *acknowledgment*, acuse de recibo). El servidor anota el préstamo y responde: «es tuya por 24 horas».

*Diagrama: **Pedir dirección con DHCP.** El celular llega a la casa sin dirección y conversa con el servidor DHCP, que vive dentro del router Wi-Fi. Los mensajes ① y ③ son difusiones a toda la red; ② y ④ son las respuestas del servidor. Abajo, a mitad del préstamo, el celular renueva en silencio con un pedido directo, sin gritar.* ([ver el diagrama](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-diagrama-4))

Fíjate en una palabra: **préstamo** (*lease*). DHCP no regala direcciones, las presta por un tiempo. Cuando va por la mitad, el equipo pide renovar, y si sigue conectado el servidor le extiende el plazo. Si el equipo se fue, la dirección vuelve al grupo disponible (el *pool*) cuando vence. Así un router con espacio para 200 direcciones atiende a todos los celulares que pasan por la casa en un año.

Este mismo protocolo funciona en dos lugares de la red de un telco. **Dentro de la casa**, el router Wi-Fi le presta **direcciones privadas** (*private addresses*), que solo valen dentro de la casa, a los celulares, televisores y computadores. **Del lado del operador**, el router de la casa es a su vez un cliente: cuando enciende, pide su **dirección pública** (*public address*) (o su dirección de **CGNAT**, *Carrier-Grade NAT*, la traducción de direcciones que hace el operador para compartir direcciones públicas entre clientes) al **BNG** o a un servidor DHCP del operador, con los mismos cuatro pasos. En el camino, la **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central que atiende a las casas por fibra) o el BNG pueden agregar al mensaje una etiqueta que dice por qué **puerto** (*port*) y qué **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra en la casa) llegó el pedido (la llamada **opción 82**, *option 82* o *Relay Agent Information*, información del agente de retransmisión), para que el operador sepa qué cliente es y qué plan tiene.

> **Laboratorio interactivo: DHCP: descubrir, ofrecer, pedir, confirmar**
>
> Conecta equipos a la red de la casa paso a paso y mira la tabla de préstamos del router. Prueba también qué pasa si el servidor DHCP está apagado o si ya no quedan direcciones libres.
>
> 1. Elige un equipo para conectarlo a la red de la casa:
>
> 2. Avanza la conversación mensaje por mensaje:
>
> Se usa en la página: https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-lab-2

### Práctica (en la terminal): Mira el préstamo que te dio el router

Tu computadora guarda los datos que recibió por DHCP: la dirección, quién se la prestó y hasta cuándo.

```
# Windows
ipconfig /all

# macOS (en0 suele ser el Wi-Fi)
ipconfig getpacket en0

# Linux
nmcli device show
```

1. En Windows, busca en tu tarjeta Wi-Fi o **Ethernet** (*Ethernet*, la red local por cable del capítulo 4) las líneas «Concesión obtenida» y «La concesión expira» (*Lease Obtained* y *Lease Expires*), «Servidor DHCP» y «Servidores DNS». Concesión es el préstamo.
2. En macOS, busca `lease_time` (la duración del préstamo en segundos, escrita en **hexadecimal** (*hexadecimal*, en base 16, con los dígitos del 0 al 9 y las letras de la a a la f), `server_identifier` (el servidor DHCP), `router` y `domain_name_server`. En Linux, las líneas `IP4.GATEWAY`, `IP4.DNS` y `DHCP4.OPTION`.
3. Calcula cuánto dura el préstamo y comprueba si el servidor DHCP es el router, es decir, la misma dirección que la puerta de enlace.

**Qué observar:** ahí están los cuatro datos del texto: dirección, máscara, puerta de enlace y DNS, y casi siempre los entregó el router de la casa. El préstamo suele durar desde horas hasta unos pocos días. Si «DHCP habilitado» dice «no», alguien escribió la dirección a mano. Si te desconectas y vuelves, lo normal es recibir la misma dirección: el router recuerda tu MAC.

## DNS: la guía telefónica de Internet

Las máquinas se encuentran por número; las personas, por nombre. El DNS es la guía que los conecta: le das `www.ejemplo.com` y te devuelve `203.0.113.10`.

Lo interesante es que **no existe una guía única**. Ningún servidor del mundo conoce todos los nombres. El DNS es una jerarquía repartida, y se lee de derecha a izquierda:

- Arriba de todo está la **raíz** (*root*), representada por un punto que normalmente no se escribe (`www.ejemplo.com.`). Hay 13 nombres de servidores raíz, cada uno copiado en cientos de lugares del mundo.
- Debajo están los **dominios de primer nivel** (*Top-Level Domains*, TLD): los genéricos como `.com`, `.org` o `.net`, y los de cada país como `.mx`, `.co` o `.pe`. La raíz no sabe dónde está `ejemplo.com`, pero sabe quién administra `.com`.
- Debajo, cada **dominio** (*domain*) tiene sus **servidores autoritativos** (*authoritative servers*): los que tienen la última palabra sobre los nombres de ese dominio. Los de `ejemplo.com` saben cuál es la dirección de `www.ejemplo.com`, de `correo.ejemplo.com` y de cualquier otro nombre que el dueño haya creado.

*Diagrama: **La jerarquía del DNS.** Es un árbol invertido: la raíz arriba, los dominios de primer nivel en el medio y los dominios de cada organización abajo, con sus nombres propios. Cada nivel solo sabe quién está a cargo del nivel siguiente. Un nombre completo se lee de abajo hacia arriba: `www`, dentro de `ejemplo`, dentro de `com`, dentro de la raíz.* ([ver el diagrama](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-diagrama-6))

### Una resolución de punta a punta

Tu celular no recorre ese árbol por su cuenta. Le pregunta a un **resolutor** (*resolver*; casi siempre el DNS del operador, que le llegó por DHCP) y espera la respuesta final. El resolutor sí hace el recorrido, preguntando nivel por nivel. A la pregunta del celular se le llama **recursiva** (*recursive*: «dame la respuesta final») y a las del resolutor, **iterativas** (*iterative*: «dime a quién sigo preguntando»).

*Diagrama: **La resolución DNS recursiva.** El celular hace una sola pregunta al resolutor del operador ①. El resolutor, que no tiene la respuesta guardada, pregunta a un servidor raíz ②, que lo manda a los servidores de `.com` ③. Estos lo mandan a los autoritativos de `ejemplo.com` ④ ⑤, que dan la respuesta definitiva con su tiempo de vida ⑥ ⑦. El resolutor la guarda y se la entrega al celular ⑧. La próxima vez que alguien pregunte lo mismo, contestará en el acto.* ([ver el diagrama](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-diagrama-5))

Las preguntas y respuestas DNS son cortitas y viajan por **UDP al puerto 53**: no hace falta saludo **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) para una pregunta de una línea. Si la respuesta es muy grande, o para copiar **zonas** (*zones*, el conjunto de nombres de un dominio) enteras entre servidores, se usa TCP en el mismo puerto.

Además de traducir nombres a direcciones **IPv4** (IP versión 4), con los **registros** (*records*) de tipo **A** (*Address*, dirección), el DNS guarda otros tipos de datos. Los más comunes son **AAAA** (direcciones **IPv6**, IP versión 6), **CNAME** (*Canonical Name*, nombre canónico: un alias, «`www` es otro nombre de `servidor1`»), **MX** (*Mail Exchanger*, intercambiador de correo: a qué servidor se entrega el correo de un dominio, capítulo 10), **TXT** (*text*, texto libre, muy usado para verificar dominios y para las reglas contra el correo falso) y **NS** (*Name Server*, servidor de nombres: quiénes son los autoritativos de un dominio).

> **Laboratorio interactivo: DNS: de la raíz al servidor del sitio**
>
> Elige un nombre y lo que el resolutor ya tiene guardado, y avanza paso a paso. Mira a quién le pregunta, qué le contestan y cuánto tarda cada salto. Prueba también con un nombre que no existe.
>
> Se usa en la página: https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-lab-3

### Práctica (en la terminal): Pide distintos tipos de registro y pregúntale a otro resolutor

`nslookup` funciona igual en Windows, macOS y Linux. Con `-type=` eliges el tipo de registro.

```
# Windows, macOS y Linux
nslookup -type=aaaa wikipedia.org
nslookup -type=mx wikipedia.org
nslookup -type=ns wikipedia.org
nslookup wikipedia.org 9.9.9.9
```

1. El registro AAAA trae la dirección IPv6 del sitio. Si la respuesta dice que no hay registros AAAA, puede que tu red o tu **VPN** (*Virtual Private Network*, red privada virtual: un túnel cifrado que lleva tu tráfico a otro punto de Internet) los filtre: Wikipedia sí los tiene.
2. El MX dice a qué servidores se entrega el correo de `wikipedia.org`; el número (*preference*) indica cuál se prueba primero, el más bajo.
3. El NS enumera sus servidores autoritativos.
4. La última línea le pregunta a Quad9 (`9.9.9.9`), un resolutor público y gratuito, en lugar del resolutor que te dio DHCP. Compara las direcciones con las de tu resolutor.

**Qué observar:** un mismo dominio guarda varios tipos de dato, y cada servicio pide el que necesita. Dos resolutores pueden dar direcciones distintas para el mismo sitio: los grandes contestan según desde dónde llega la pregunta, para mandarte a la copia más cercana. Si la última línea da error de tiempo agotado (*timed out*), tu red (por ejemplo, la de una empresa o una VPN) no deja preguntarle a resolutores externos. Si prefieres el navegador, la herramienta [Dig de Google](https://toolbox.googleapps.com/apps/dig/) hace las mismas consultas.

## Caché, tiempos de vida y por qué un cambio tarda en verse

Si cada búsqueda recorriera el árbol entero, los servidores raíz no darían abasto y cada página tardaría bastante más. La solución es la **caché** (*cache*): el resolutor guarda cada respuesta durante un tiempo. Ese tiempo lo decide el dueño del dominio y viaja en la propia respuesta: es el **TTL** (*Time To Live*, tiempo de vida), en segundos.

Si `www.ejemplo.com` tiene un TTL de 3.600, el resolutor del operador guarda la respuesta una hora. Durante esa hora, los miles de clientes que la pidan recibirán la respuesta en uno o dos milisegundos, sin que nadie salga a preguntar. Lo mismo hacen el **sistema operativo** (*operating system*) del celular y el navegador, cada uno con su propia caché más pequeña.

Esa comodidad tiene una consecuencia que sorprende a muchos: **los cambios no se ven en el acto**. Si una empresa muda su sitio a un servidor nuevo y cambia la dirección en su DNS, los resolutores que tenían guardada la dirección vieja la seguirán entregando hasta que venza su TTL. Durante ese rato, unos clientes ven el sitio nuevo y otros el viejo. A eso se le suele llamar, con poca precisión, «esperar que el DNS se propague». En realidad nada se propaga: cada caché espera a que su copia caduque. Por eso, antes de una mudanza, los administradores bajan el TTL a unos minutos con un día de anticipación.

La caché también guarda las respuestas negativas («ese nombre no existe»), por un tiempo que fija el dominio. Si alguien consulta un nombre antes de crearlo, puede tener que esperar a que caduque ese «no existe».

### Práctica (en la terminal): Mira cómo se agota el TTL de una respuesta guardada

Pide dos veces el mismo nombre, con unos segundos de diferencia, y mira el TTL.

```
# Windows (PowerShell)
Resolve-DnsName wikipedia.org

# macOS y Linux
dig wikipedia.org
```

1. Busca el TTL: en Windows es la columna `TTL`; en `dig`, el número que va después del nombre en la sección de respuestas (*ANSWER SECTION*).
2. Espera unos diez segundos y repite el comando. Compara.
3. Prueba con el sitio de una empresa pequeña o de un comercio de tu ciudad, menos visitado.

**Qué observar:** el número baja: tu resolutor te entrega su copia guardada y te dice cuántos segundos le quedan antes de caducar. Cuando llegue a cero preguntará de nuevo y el TTL volverá al valor que fijó el dueño del dominio. Si no baja o salta, puede que te contestaran servidores distintos del operador, cada uno con su copia. En algunos Linux, `dig` viene en un paquete aparte (`dnsutils` o `bind-utils`).

## DNS del operador y DNS con filtro

Cuando el router de la casa se conecta, el operador le entrega por DHCP (o por **PPPoE**, *Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet; capítulo 19) las direcciones de **sus propios resolutores DNS**, y el router se las pasa a los equipos de la casa. Para el operador tener resolutores propios tiene varias ventajas: están cerca del cliente (responden en pocos milisegundos), su caché la comparten cientos de miles de clientes (casi todo lo popular ya está guardado) y permiten que las grandes plataformas de video entreguen el contenido desde la copia más cercana al cliente, porque deciden qué dirección contestar según de dónde viene la pregunta.

El cliente puede cambiar esos resolutores por otros públicos, como los de Google (`8.8.8.8`), Cloudflare (`1.1.1.1`) o Quad9 (`9.9.9.9`), configurándolos en el router o en cada equipo. Algunos navegadores y sistemas, además, ya consultan el DNS **cifrado** (*encrypted*) dentro de **HTTPS** (*HTTP Secure*, la web con candado; **DoH**, *DNS over HTTPS*) o de **TLS** (*Transport Layer Security*, seguridad de la capa de transporte; **DoT**, *DNS over TLS*), y así esquivan al resolutor del operador sin que el cliente lo sepa.

Un resolutor también puede **filtrar**: si le preguntan por un dominio de una lista, en lugar de la dirección real contesta con la de una página de aviso o responde «no existe». Así funcionan los **filtros de control parental** (*parental control*) que ofrecen algunos operadores, los servicios que bloquean sitios de engaño (*phishing*) y **software malicioso** (*malware*), y los bloqueos que ordenan algunas autoridades. Es un filtro sencillo y barato, pero tiene un límite claro: solo funciona si el equipo pregunta a ese resolutor. Si el cliente cambia su DNS o usa DNS cifrado, el filtro deja de aplicar.

*Diagrama: **El flujo de un filtro por DNS.** La tablet usa el resolutor que le dio el router, que tiene filtro. Pregunta por un sitio de apuestas (①); el resolutor lo encuentra en su lista y, en lugar de la dirección real, contesta con la de una página de aviso (②). Por un sitio que no está en la lista (③) recibe la dirección real (④). Abajo, un computador de la misma casa con un DNS público escrito a mano pregunta por el mismo sitio de apuestas (⑤) y recibe la dirección real (⑥): el resolutor con filtro nunca vio la pregunta.* ([ver el diagrama](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-diagrama-8))

## NTP: por qué la hora importa (registros, certificados, facturación)

Cada computador, celular, router y servidor tiene un reloj interno, y todos se adelantan o atrasan unos segundos por día. Parece poco, pero en una red muchas cosas dependen de que todos estén de acuerdo en la hora:

- **Certificados** (*certificates*). Cada certificado, el documento digital que prueba la identidad de un sitio seguro, tiene fecha de inicio y de vencimiento (capítulo 9). Un equipo con la fecha mal cree que todos los certificados están vencidos o que todavía no valen, y ninguna página segura abre.
- **Registros** (*logs*). Cuando algo falla, el **NOC** (*Network Operations Center*, centro de operaciones de red) reconstruye qué pasó juntando los registros de decenas de equipos. Si cada uno tiene una hora distinta, es imposible saber qué ocurrió primero.
- **Facturación** (*billing*) **y consumos.** Las sesiones de los clientes, las llamadas y los consumos se registran con hora de inicio y fin. Un reloj corrido cobra minutos de más o de menos y hace que dos sistemas no cuadren.
- **Seguridad.** Muchos sistemas de acceso rechazan una clave o un código si la hora del equipo difiere demasiado de la del servidor.

El NTP mantiene a todos en hora. Funciona como una pirámide de relojes. Arriba, en el **estrato 0** (*stratum 0*), están los relojes de referencia: atómicos, o receptores **GPS** (*Global Positioning System*, sistema de posicionamiento global) que toman la hora de los satélites. Los servidores conectados directo a ellos son de **estrato 1**. Los que toman la hora de un estrato 1 son de estrato 2, y así hacia abajo. Un operador suele tener sus propios servidores de estrato 1 o 2, y todos sus equipos toman la hora de ellos.

Lo ingenioso de NTP es cómo corrige el tiempo que tarda el mensaje en viajar. El cliente anota cuándo mandó la pregunta, el servidor anota cuándo la recibió y cuándo respondió, y el cliente anota cuándo le llegó la respuesta. Con esas cuatro marcas calcula cuánto tardó el viaje y cuánto está corrido su reloj, suponiendo que la ida y la vuelta tardan lo mismo.

*Diagrama: **Poner la hora con NTP.** El router de la casa pregunta la hora al servidor NTP del operador por UDP 123. Las cuatro marcas de tiempo (T1 a T4) permiten calcular la demora del viaje y la diferencia entre los relojes. En el ejemplo, el router estaba 2 segundos atrasado y se corrige. A la derecha, la pirámide de estratos de la que sale esa hora.* ([ver el diagrama](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-diagrama-7))

Con NTP, los equipos de una red bien configurada quedan dentro de unos pocos milisegundos de la hora oficial. Para la telefonía móvil y algunas redes que necesitan sincronía aún más fina se usa otro protocolo, **PTP** (*Precision Time Protocol*, protocolo de tiempo de precisión), que logra microsegundos.

## Cuando falla uno de ellos

Lo que hace engañosos a estos tres servicios es que, cuando fallan, el síntoma casi nunca dice su nombre.

| Falla | Lo que ve el cliente | Cómo se reconoce |
|---|---|---|
| DHCP no responde en la casa | El celular dice «conectado, sin Internet» | El equipo tiene una dirección `169.254.x.x`, que se pone a sí mismo cuando nadie le responde |
| Se acabaron las direcciones del router | Los primeros equipos andan, el nuevo no | Muchos equipos conectados o préstamos muy largos |
| El router no obtiene dirección del operador | Todo sin Internet, la luz de la fibra en verde | El router muestra su conexión **WAN** (*Wide Area Network*, red de área amplia: el lado que mira al operador) sin dirección |
| El DNS no responde | «No tengo Internet», pero las llamadas de WhatsApp andan | Hacer *ping* (la prueba de eco que pregunta «¿estás ahí?») a una dirección numérica funciona; a un nombre, no |
| El DNS responde mal o el cambio no se ve | Un sitio abre para unos y no para otros | Distintos resolutores devuelven direcciones distintas |
| La hora del equipo está mal | Ninguna página segura abre: «su conexión no es privada» | Fecha del equipo en el pasado (típico tras quedarse sin batería) |

La regla práctica: si **algunas** cosas andan y otras no, sospecha del DNS; si **nada** anda pero el equipo dice estar conectado, mira qué dirección tiene; y si solo fallan los sitios seguros, mira la fecha.

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región aprovecha DHCP para algo más que repartir direcciones. Cuando un router nuevo se enciende y pide su dirección, la respuesta puede traer una opción adicional con la dirección del **servidor de gestión** remota (el **ACS**, *Auto Configuration Server*, servidor de autoconfiguración, del capítulo 28). Así el router, recién sacado de la caja, sabe solo a quién presentarse y descarga su configuración sin que el técnico teclee nada. Otra práctica extendida en el mercado es el **control parental** basado en DNS, que venden muchos operadores y también ofrecen gratis varios resolutores públicos: el cliente elige qué categorías de sitios bloquear y los equipos de la casa pasan a preguntarle a un resolutor que filtra. No hay que instalar nada en cada celular, pero los proveedores serios lo aclaran: un equipo configurado con otro DNS, o con DNS cifrado, queda fuera del filtro.

> **En la práctica.** Muchos reclamos de «no tengo Internet» son en realidad «no resuelve DNS». La señal es clara: el cliente dice que no abre nada, pero WhatsApp manda mensajes o un juego sigue conectado. Esas aplicaciones ya tenían su conexión abierta o usan direcciones guardadas. Antes de agendar una visita técnica conviene revisar si el problema es del resolutor, de un DNS que el cliente cambió a mano o de un sitio puntual. Y si el cliente dice que «ninguna página segura abre», la primera pregunta es la fecha del equipo.

### Pruébate

- **¿Cuáles son los cuatro mensajes de DHCP y por qué el primero se manda a «todos»?**
  Respuesta: Descubrir, ofrecer, pedir y confirmar. El primero va en difusión porque el equipo todavía no tiene dirección ni sabe quién es el servidor DHCP.
- **Un celular tiene la dirección `169.254.12.7`. ¿Qué te dice eso?**
  Respuesta: Que nadie le respondió por DHCP y se puso una dirección a sí mismo; no puede salir a Internet. Hay que revisar el servidor DHCP (normalmente el router).
- **¿Por qué un servidor raíz no sabe la dirección de `www.ejemplo.com`?**
  Respuesta: Porque el DNS está repartido: la raíz solo sabe quién administra `.com`, y esos solo saben quiénes son los autoritativos de `ejemplo.com`, que son los que tienen la respuesta.
- **Una empresa cambió la dirección de su sitio y algunos clientes todavía ven el viejo. ¿Por qué?**
  Respuesta: Porque sus resolutores tienen guardada la respuesta anterior hasta que venza su TTL; cuando caduque, preguntarán de nuevo y obtendrán la dirección nueva.
- **¿Por qué un filtro de control parental por DNS no es infalible?**
  Respuesta: Porque solo aplica si el equipo pregunta a ese resolutor; si se configura otro DNS o se usa DNS cifrado, el filtro no se entera.
- **Un computador que estuvo años guardado no abre ningún sitio con candado. ¿Qué revisarías primero?**
  Respuesta: La fecha y la hora: si están en el pasado, el equipo cree que los certificados no son válidos todavía. NTP la corrige si puede consultar un servidor de hora.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué hay justo 13 nombres de servidores raíz, y cómo puede uno solo de esos nombres estar copiado en cientos de lugares a la vez?
   Pista: busca «anycast» y el sitio root-servers.org.
2. ¿Quién administra la raíz y los dominios de primer nivel, y quién administra el dominio de tu país, como `.mx`, `.co` o `.pe`?
   Pista: busca «ICANN» y la base de datos de la zona raíz de la IANA.
3. ¿Por qué las respuestas DNS por UDP tenían un límite de 512 bytes y qué es EDNS?
   Pista: busca «EDNS0».
4. ¿Qué es UTC y quién define la hora oficial de tu país?
   Pista: busca el instituto de metrología de tu país.
5. ¿Por qué las redes móviles necesitan una sincronía de microsegundos con PTP y no les basta NTP?
   Pista: busca «sincronización de fase en 5G TDD».
6. ¿Qué otras opciones puede entregar DHCP además de dirección, máscara, puerta de enlace y DNS, como la 43 o la 66?
   Pista: busca la lista de opciones de DHCP de la IANA.

### Para saber más

- [Sistema de nombres de dominio (Wikipedia)](https://es.wikipedia.org/wiki/Sistema_de_nombres_de_dominio) · lectura
- [Qué es DHCP (IBM)](https://www.ibm.com/es-es/think/topics/dhcp) · lectura
- [El proyecto NTP Pool: servidores de hora públicos](https://www.ntppool.org/es/) · lectura
- [Network Time Protocol (Wikipedia)](https://es.wikipedia.org/wiki/Network_Time_Protocol) · lectura
