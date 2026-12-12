---
titulo: "Manos a la obra: la caja de herramientas del diagnóstico"
curso: "Cómo funciona un telco"
posicion: "Capítulo 13 de 49"
url: https://aaramirez.github.io/telco/13-manos-a-la-obra.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Manos a la obra: la caja de herramientas del diagnóstico

*Con unas pocas herramientas que ya están en cualquier computadora o celular (ping, traceroute, nslookup, la configuración de red, una prueba de velocidad y Wireshark) cualquier persona puede ver con sus propios ojos los mensajes que este libro dibuja y diagnosticar en qué capa está un problema.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/13-manos-a-la-obra.html.

Hasta aquí, este libro dibujó cientos de mensajes: la pregunta al **DNS** (*Domain Name System*, sistema de nombres de dominio, el que traduce nombres a direcciones), el saludo **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión), el candado de **TLS** (*Transport Layer Security*, seguridad de la capa de transporte, el cifrado de las páginas seguras). Este capítulo es distinto: es para que los veas de verdad, en tu propia computadora, con herramientas que ya vienen instaladas. No hace falta ser técnico. Hace falta abrir una **ventana de comandos** (*command prompt* o *terminal*) y saber qué mirar.

Además de satisfacer la curiosidad, estas herramientas sirven para algo muy práctico: decir **en qué capa** está un problema. «No tengo Internet» puede ser el **Wi-Fi** (el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11), la fibra, el DNS o el sitio que se cayó. Con cinco comandos se sabe cuál.

> **Imagínalo así.** El maletín de un médico: el termómetro, el estetoscopio y el tensiómetro no curan, pero dicen dónde mirar; cada herramienta de red mide una cosa y hay que saber cuál usar primero.

*Diagrama: **Dónde estamos.** Las herramientas de este capítulo miran todas las capas, desde tu equipo hasta el servidor del otro lado. Lo único que no se ve con ellas es la planta del operador por dentro (el **splitter**, divisor óptico, y la **OLT**, *Optical Line Terminal*, terminal de línea óptica, el equipo de la central que atiende la fibra de una zona), que se mira con las herramientas del propio operador.* ([ver el diagrama](https://aaramirez.github.io/telco/13-manos-a-la-obra.html#13-diagrama-1))

Para abrir la ventana de comandos: en Windows, escribe `cmd` en el menú de inicio; en Mac, abre la aplicación Terminal; en Linux, la terminal. Todo lo que sigue es de solo lectura: estos comandos miran, no cambian nada.

## Mi dirección y mi puerta de enlace: ipconfig, ip y la configuración del celular

El primer paso es preguntarle a tu equipo cómo está conectado. En Windows se escribe `ipconfig` (o `ipconfig /all` para ver más). En Linux, `ip addr` e `ip route` (o `ifconfig` en equipos más viejos); en Mac, `ifconfig` y `netstat -rn`. En el celular, la misma información está en los ajustes del Wi-Fi, tocando la red a la que estás conectado.

Lo que importa mirar son cuatro datos:

- **Dirección IPv4** (*IPv4 address*, dirección del protocolo de Internet versión 4), por ejemplo `192.168.1.34`: el número que el **router** (enrutador) de la casa le prestó a tu equipo (capítulo 5).
- **Máscara de subred** (*subnet mask*), casi siempre `255.255.255.0`: dice qué direcciones son «de la casa».
- **Puerta de enlace predeterminada** (*default gateway*), casi siempre `192.168.1.1`: el router, la salida hacia el resto del mundo.
- **Servidores DNS** (en `ipconfig /all`): a quién le pregunta tu equipo los nombres (capítulo 8).

Hay una señal de alarma que conviene memorizar: si la dirección empieza con **`169.254`**, tu equipo no recibió dirección del router y se inventó una. Es como un huésped que llega al hotel, no encuentra a nadie en la recepción y se asigna solo una habitación: no va a llegar lejos. El problema está en la casa, entre el equipo y el router.

### Práctica (en la terminal): Encuentra tus cuatro datos de conexión

Vas a sacar la dirección, la máscara, la puerta de enlace y los servidores DNS de tu equipo. En Mac, el comando `ip` no viene instalado: usa los de abajo.

```
# Windows (PowerShell o Símbolo del sistema)
ipconfig /all

# macOS (en0 suele ser el Wi-Fi)
ipconfig getifaddr en0
ipconfig getoption en0 subnet_mask
route -n get default
scutil --dns | grep nameserver

# Linux
ip addr
ip route
resolvectl status
```

1. Anota tu dirección IPv4 y tu máscara (en Linux la máscara sale como `/24` al final de la dirección).
2. Anota la puerta de enlace (`gateway` o `default via`). La vas a usar en la práctica siguiente.
3. Anota los servidores DNS.

**Qué observar:** si estás en casa, la dirección casi siempre empieza con `192.168.` o `10.`, y la puerta de enlace es el router. Si ves `169.254.`, tu equipo no recibió dirección. En una red de empresa o con una **VPN** (*Virtual Private Network*, red privada virtual) encendida, los números serán otros, y puede aparecer más de un adaptador: busca el que tiene puerta de enlace.

## ¿Llego? ping y cómo leer tiempos y pérdidas

`ping` es el termómetro de la red. Manda un mensaje corto a otro equipo, un «eco» (*echo*) del protocolo **ICMP** (*Internet Control Message Protocol*, protocolo de mensajes de control de Internet, el de los mensajes de control de la red, definido en el **RFC** 792; los RFC, *Request for Comments*, son los documentos que publican las normas de Internet), y espera que se lo devuelva. Mide dos cosas: si llega la respuesta y cuánto tarda la ida y vuelta.

Se usa así: `ping 192.168.1.1` (el router), `ping 203.0.113.10` (un servidor afuera, por su número) o `ping www.ejemplo.com` (por nombre). En Windows manda cuatro ecos y se detiene; en Mac y Linux sigue hasta que aprietas Control+C.

Cómo leer el resultado:

- **El tiempo**, en milisegundos. Hasta el router por cable, menos de 1 ms; por Wi-Fi, de 2 a 10 ms. Hasta un servidor del mismo país, entre 10 y 40 ms; a otro continente, entre 100 y 250 ms, por la distancia que recorre la luz.
- **Las pérdidas.** «Perdidos = 0 (0 % perdidos)» es lo normal. Unas pocas pérdidas ya se notan en una videollamada; muchas hacen que todo se sienta trabado.
- **La variación** (*jitter*). Si el mínimo es 18 ms y el máximo 180 ms, la conexión es inestable. Es lo típico de un Wi-Fi con mala señal o una red saturada.

Una advertencia: algunos servidores y routers no responden a ping a propósito, por seguridad. Que un sitio no conteste no siempre quiere decir que esté caído. Por eso siempre conviene comparar contra algo que sí suele responder.

### Práctica (en la terminal): Compara el ping al router con el ping hacia afuera

Vas a mandar veinte ecos a tu router y veinte a un servidor de Internet que suele responder, como el DNS público `1.1.1.1`. Cambia `192.168.1.1` por la puerta de enlace que anotaste en la práctica anterior.

```
# Windows (PowerShell o Símbolo del sistema)
ping -n 20 192.168.1.1
ping -n 20 1.1.1.1

# macOS y Linux
ping -c 20 192.168.1.1
ping -c 20 1.1.1.1
```

1. Anota de cada uno el mínimo, el máximo, la media y el porcentaje de pérdidas.
2. Si puedes, repítelo por Wi-Fi lejos del router y por cable o cerca del router.
3. Compara la diferencia entre el mínimo y el máximo en cada caso.

**Qué observar:** hasta el router deberías ver pocos milisegundos y cero pérdidas; hacia afuera, más tiempo, que depende de la distancia hasta el servidor. Si el ping al router ya varía mucho o pierde, el problema está dentro de la casa, casi siempre en el Wi-Fi. Algunas redes de empresa no dejan pasar el ping hacia Internet.

## ¿Por dónde paso? traceroute y tracert salto a salto

`ping` dice si llegas; **traceroute** dice **por dónde** pasas. En Windows se escribe `tracert www.ejemplo.com`; en Mac y Linux, `traceroute www.ejemplo.com`. La respuesta es una lista numerada: cada línea es un router del camino, un **salto** (*hop*), con tres medidas de tiempo.

Usa un truco ingenioso con el campo **TTL** (*Time To Live*, «tiempo de vida») de los **paquetes** (*packets*, cada pedacito en que viaja la información) **IP** (*Internet Protocol*, protocolo de Internet), que el capítulo 6 presentó. Cada router le resta uno al TTL y, si llega a cero, descarta el paquete y le avisa al remitente con un mensaje ICMP de «tiempo excedido». Traceroute manda primero paquetes con TTL 1 (el primer router los descarta y avisa), después con TTL 2 (el segundo avisa), y así hasta llegar al destino. Cada aviso revela quién está en ese salto y cuánto se tardó en llegar hasta él.

*Diagrama: **Cómo traceroute descubre el camino.** Tu computadora manda un paquete con TTL 1 ①: el router de la casa le resta uno, llega a cero, lo descarta y responde con un aviso ICMP de «tiempo excedido» ②. Ya sabes quién es el salto 1 y cuánto tardó. Después manda TTL 2 ③: el router de la casa lo deja pasar con TTL 1 y el router del operador lo baja a cero y avisa ④. Con TTL 3 ⑤ el paquete llega al destino, que contesta ⑥, y la lista termina. En la vida real cada salto se prueba tres veces, y por eso cada línea del traceroute trae tres tiempos.* ([ver el diagrama](https://aaramirez.github.io/telco/13-manos-a-la-obra.html#13-diagrama-8))

*Diagrama: **La salida de ping y traceroute, línea por línea.** Arriba, un ping a `www.ejemplo.com`, en el mismo país; abajo, un traceroute a `www.ejemplo.net`, en otro continente. Los números en círculo marcan los campos que importan y, a la derecha, qué significa cada uno. En el traceroute, el salto con asteriscos no es una falla: ese router simplemente no contesta.* ([ver el diagrama](https://aaramirez.github.io/telco/13-manos-a-la-obra.html#13-diagrama-4))

Tres cosas para leer un traceroute sin asustarse:

1. **Los asteriscos (`* * *`) en un salto del medio** no son un problema si los saltos siguientes responden: ese router está configurado para no contestar.
2. **Si desde un salto todo son asteriscos hasta el final**, el camino se corta ahí. El último salto que respondió dice hasta dónde llegas.
3. **Un salto donde el tiempo sube y se queda arriba** marca un tramo largo, como un cable submarino. Si el tiempo sube en un salto y vuelve a bajar en el siguiente, es solo un router ocupado que contesta sin apuro.

## ¿Resuelve el nombre? nslookup y dig

Muchas veces «no tengo Internet» en realidad es «no tengo DNS»: hay camino, pero el equipo no logra traducir los nombres a direcciones. Para comprobarlo existe `nslookup`, que está en Windows, Mac y Linux, y su primo más detallado `dig`, en Mac y Linux.

`nslookup www.ejemplo.com` muestra dos bloques: arriba, **qué servidor DNS respondió** (el del operador, normalmente); abajo, la respuesta, con el nombre y su dirección IP. Si dice «respuesta no autoritativa» (*non-authoritative answer*), no es un error: quiere decir que el servidor del operador lo tenía guardado de una consulta anterior y no tuvo que preguntar al dueño del dominio.

El truco más útil es preguntarle **a otro servidor DNS**, escribiendo su dirección al final: `nslookup www.ejemplo.com 192.0.2.53`. Si el DNS del operador no responde y otro sí, el problema está en el DNS, no en la conexión. Y si `ping 203.0.113.10` funciona pero `ping www.ejemplo.com` dice que no encuentra el **host** (el equipo con ese nombre), el diagnóstico es el mismo.

### Práctica (en la terminal): Pregunta el mismo nombre a dos servidores DNS

Vas a resolver un nombre con tu DNS de siempre y después con un DNS público, escribiendo su dirección al final.

```
# Windows
nslookup es.wikipedia.org
nslookup es.wikipedia.org 1.1.1.1

# macOS y Linux, con más detalle
nslookup es.wikipedia.org
nslookup es.wikipedia.org 1.1.1.1
dig es.wikipedia.org
dig es.wikipedia.org @1.1.1.1
```

1. En la primera consulta, anota qué servidor respondió (`Servidor` o `Server`) y la dirección que te dio.
2. En la segunda, comprueba que responde `1.1.1.1` y compara las direcciones.
3. Con `dig`, mira la línea `Query time`: cuántos milisegundos tardó cada servidor.

**Qué observar:** los dos servidores deberían darte una respuesta parecida, aunque no siempre la misma dirección: los sitios grandes responden con el nodo más cercano a quien pregunta. Si tu DNS no contesta y el público sí, el problema es del DNS. En muchas redes de empresa la segunda consulta se agota, porque solo se permite usar el DNS interno: eso también es un dato.

## ¿Qué conexiones tengo abiertas? netstat y ss

`netstat -n` (en Windows, Mac y Linux) o `ss -tun` (en Linux) muestran las conversaciones TCP y **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario) que tu equipo tiene abiertas en ese momento. Cada línea dice tu dirección y **puerto** (*port*, el número que identifica a qué servicio va una conexión), la dirección y puerto del otro lado y el **estado** (*state*) de la conexión, que vienen del capítulo 7:

- **ESTABLISHED**: la conversación está andando. Un puerto remoto `443` es una página o una app con candado (**HTTPS**, *HTTP Secure*, la versión cifrada de **HTTP**, *Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto, el de la web).
- **SYN_SENT**: tu equipo mandó el primer saludo y nadie contestó. Muchas líneas así indican que no llegas al otro lado.
- **TIME_WAIT**: una conversación que terminó hace poco.
- **LISTENING** (o LISTEN): tu equipo espera conexiones en ese puerto, como un servidor.

Para la mayoría de las personas es una herramienta de curiosidad: abre una página y mira cómo aparecen cinco o diez conexiones nuevas a distintos servidores. Para soporte, es una forma de confirmar si una aplicación está conectada o se quedó esperando.

> **Laboratorio interactivo: Consola guiada**
>
> Elige un caso, ejecuta los comandos con los botones (o escríbelos) y lee la salida como en una computadora de verdad. Debajo de cada resultado se explica qué mirar. Cuando creas que sabes qué le pasa a la conexión, responde la pregunta del final.
>
> Se usa en la página: https://aaramirez.github.io/telco/13-manos-a-la-obra.html#13-lab-5

## Pruebas de velocidad bien hechas: por cable, contra qué servidor y a qué hora

La prueba de velocidad es la herramienta más usada y la peor usada. Mide cuánto puedes bajar y subir en unos segundos contra un servidor de pruebas, y además la **latencia** (*latency*, el tiempo que tarda un mensaje en ir y volver). Pero el número que da depende de muchas cosas además del plan contratado. El Broadband Forum, que define las normas de la **banda ancha** (*broadband*), describe en su informe técnico TR-143 (*Technical Report*) cómo medir bien. En la práctica se resume en cinco reglas:

1. **Por cable, si se puede.** Por Wi-Fi mides el Wi-Fi, que suele ser el **cuello de botella** (*bottleneck*, la parte que frena a todas las demás; capítulo 25). Un plan de 900 **Mbps** (megabits por segundo, la unidad de velocidad de las pruebas) casi nunca llega completo a un celular a dos habitaciones del router.
2. **Con todo lo demás apagado.** Si alguien mira una película en 4K (ultra alta definición, que puede usar unos 25 Mbps) en la sala, la prueba comparte la conexión con esa película.
3. **Contra un servidor cercano.** Lo ideal es uno dentro de la red del operador o en la misma ciudad. Contra un servidor lejano, la distancia baja el resultado, como mostró el laboratorio del capítulo 1.
4. **Varias veces y a distintas horas.** Una sola prueba no dice nada; tres a la mañana y tres a la noche sí dicen si hay **congestión** (*congestion*, más tráfico del que la red puede llevar) en la **hora pico** (*peak hour*).
5. **Mirando las unidades.** Las pruebas miden en megabits por segundo (Mbps); los navegadores y las descargas suelen mostrar **megabytes** por segundo (MB/s). Un megabyte son ocho megabits: 100 Mbps son unos 12 MB/s.

Además de la velocidad, mira la **latencia con carga** (*latency under load*) que muestran muchas pruebas: si el ping sube muchísimo mientras se descarga, la conexión se llena y se atasca, y eso se siente en juegos y videollamadas aunque la velocidad sea buena.

## Wireshark: ver un paquete de verdad

**Wireshark** es un programa gratuito y de **código abierto** (*open source*) que **captura** (*capture*) todos los paquetes que pasan por la **tarjeta de red** (*network interface card*) de tu equipo y te los muestra uno por uno. Es el microscopio de este maletín: con él se ven, de verdad, las capas del capítulo 3.

La pantalla tiene tres partes:

- **La lista de paquetes**, con número, momento, origen, destino, protocolo y un resumen (`Info`). Los colores ayudan a distinguir los protocolos.
- **El detalle** del paquete elegido, capa por capa: la **trama** (*frame*) **Ethernet** (la norma IEEE 802.3 de las redes locales por cable) o Wi-Fi, el paquete IP, el **segmento** (*segment*) TCP o UDP y, arriba, la aplicación. Cada capa se despliega para ver sus campos.
- **Los bytes en crudo**, en hexadecimal, para los muy curiosos.

Como una captura de un minuto tiene miles de paquetes, el truco está en los **filtros** (*filters*). Se escriben en la barra de arriba: `dns` muestra solo las consultas de nombres; `tcp.flags.syn==1`, solo los primeros saludos TCP; `tls.handshake`, los saludos de TLS; `ip.addr==203.0.113.10`, todo lo que va o viene de esa dirección.

Una regla antes de empezar: Wireshark solo se usa en **tu propio equipo** o en redes donde tienes **autorización** para capturar. En una computadora de la empresa, pregunta antes a sistemas: capturar tráfico ajeno puede violar la privacidad de otras personas y las políticas internas.

## Leer en Wireshark los flujos del libro: DHCP, DNS, el saludo TCP y TLS

Si abres Wireshark, empiezas a capturar y luego desconectas y reconectas el Wi-Fi y abres una página, vas a ver, en orden, casi todos los flujos de la primera parte del libro:

- **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos): cuatro paquetes, `Discover`, `Offer`, `Request` y `ACK` (*acknowledgement*, acuse de recibo), en los que tu equipo pide y recibe su dirección (capítulo 8).
- **ARP** (*Address Resolution Protocol*, protocolo de resolución de direcciones): «¿quién tiene `192.168.1.1`?», para averiguar la dirección física del router, su dirección **MAC** (*Media Access Control*, control de acceso al medio; capítulo 5).
- **DNS**: una `Standard query` con el nombre del sitio y una `Standard query response` con su dirección IP.
- **El saludo TCP**: tres paquetes marcados `[SYN]` (*synchronize*, sincronizar), `[SYN, ACK]` y `[ACK]` (capítulo 7).
- **TLS**: un `Client Hello`, donde todavía se lee **a qué sitio** vas, y un `Server Hello`. Después, todo dice `Application Data`: el contenido viaja cifrado y Wireshark ya no puede leerlo.

Ese último punto es una lección en sí misma: quien espía la red ve con quién hablas, pero no qué dices.

> **Laboratorio interactivo: Una captura de Wireshark**
>
> Esta es una captura de ejemplo de un equipo que se conecta a la red y abre `www.ejemplo.com`. Escribe un filtro o usa los botones, toca un paquete para ver sus capas y completa los tres retos: la respuesta del DNS, el saludo de tres pasos y el saludo de TLS.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/13-manos-a-la-obra.html#13-lab-6

## Herramientas del lado del operador: la potencia óptica, el estado de la ONT y la sesión

El cliente ve su lado de la conexión; el operador ve el suyo, que es mucho más grande. Desde los sistemas de gestión, un agente de soporte o un técnico del **NOC** (*Network Operations Center*, centro de operaciones de red) mira tres cosas que ningún comando de la computadora muestra:

- **La potencia óptica** (*optical power*). Cuánta luz recibe la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo que el operador instala en la casa) desde la central, medida en **dBm** (decibelios referidos a un milivatio, una escala de potencia donde los números negativos más grandes son menos luz). Una fibra doblada, un conector sucio o un **empalme** (*splice*, la unión de dos fibras) malo bajan la potencia aunque el cliente no lo note todavía.
- **El estado de la ONT.** Si está en línea, desde cuándo, si perdió la luz (la alarma **LOS**, *Loss Of Signal*, pérdida de señal) o si avisó que se quedaba sin energía antes de apagarse (el famoso «último aliento», *dying gasp*), que distingue un corte de fibra de un corte de luz en la casa.
- **La sesión del cliente** (*session*). Si el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha, el equipo que autoriza y controla la conexión de cada cliente) lo reconoció, qué dirección IP le dio, desde cuándo está conectado y a qué velocidad lo autorizó **RADIUS** (*Remote Authentication Dial-In User Service*, el servicio que valida a cada cliente; capítulos 19 y 20).

*Diagrama: **La regla de la potencia óptica.** Los valores típicos que recibe una ONT en una red **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits), de más luz (izquierda) a menos luz (derecha). La franja central es la zona sana; hacia la derecha la señal se acerca al límite de lo que la ONT puede leer y aparecen cortes. Cada 3 **dB** (decibelios, la unidad que compara dos potencias) menos es la mitad de la luz. La «clase B+» que aparece en la figura es una clase de óptica GPON definida en la norma G.984.2 de la **UIT-T** (*ITU Telecommunication Standardization Sector*, sector de normalización de la Unión Internacional de Telecomunicaciones), que fija cuánta pérdida de luz admite el enlace. Cada tecnología y cada clase de equipo tiene su propio rango exacto.* ([ver el diagrama](https://aaramirez.github.io/telco/13-manos-a-la-obra.html#13-diagrama-7))

Esas herramientas viven en el gestor de las OLT, en el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) que administra los equipos de la casa (capítulo 28) y en el sistema de monitoreo. En el mercado hay muchas, como SmartOLT, GenieACS o Zabbix, junto a los gestores propios de cada fabricante. El ACS, además, puede pedirle a la ONT que haga ella misma un ping, un traceroute o una prueba de velocidad (las pruebas que describe el TR-143), sin depender del Wi-Fi ni de la computadora del cliente.

## El orden correcto: de la capa física a la aplicación

El médico no pide una resonancia antes de tomar la temperatura. En redes pasa lo mismo: se empieza por abajo, porque si una capa falla, todas las de arriba fallan también, y mirar arriba primero lleva a conclusiones equivocadas.

*Diagrama: **Qué herramienta mira cada capa.** Las filas son las capas y, en cada una, las herramientas que la examinan. Los recuadros punteados son herramientas del lado del operador, que el cliente no ve. Wireshark, a la derecha, cruza todas las capas porque muestra cada paquete entero.* ([ver el diagrama](https://aaramirez.github.io/telco/13-manos-a-la-obra.html#13-diagrama-2))

Con ese mapa en mente, el orden es este:

1. **Física y enlace** (*physical layer* y *data link layer*). ¿Las luces de la ONT están bien (sin la luz roja de LOS)? ¿El equipo está conectado al Wi-Fi o al cable?
2. **Mi dirección.** `ipconfig`: ¿tengo una dirección normal y una puerta de enlace, o una `169.254`?
3. **Hasta el router.** `ping 192.168.1.1`: si falla o pierde, el problema está dentro de la casa.
4. **Hacia afuera, por número.** `ping 203.0.113.10` (o cualquier dirección conocida): si falla y el router respondía, el problema está más allá de la casa.
5. **Los nombres.** `nslookup www.ejemplo.com`: si falla pero el ping por número funcionaba, es el DNS.
6. **El camino.** `tracert`: dónde se corta o dónde sube el tiempo.
7. **La aplicación y la velocidad.** Si todo lo anterior está bien, prueba de velocidad por cable y revisión del sitio o la app en particular.

*Diagrama: **El diagnóstico, paso a paso.** Cada flecha es una prueba que lanza tu computadora, en orden y de abajo hacia arriba en las capas: primero `ipconfig` sin salir del equipo, después `ping` al router y a un servidor de Internet, luego `nslookup` al DNS, `tracert` y la prueba de velocidad. A la derecha, qué quiere decir que falle cada paso. Lo primero que falla dice dónde buscar.* ([ver el diagrama](https://aaramirez.github.io/telco/13-manos-a-la-obra.html#13-diagrama-3))

> **Así lo hace un operador.** En la mesa de ayuda (*help desk*) de un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar), un cliente llama diciendo que «no tiene Internet». En vez de reiniciar todo, el agente le pide dos cosas, o las hace él mismo desde el ACS: un ping a una dirección IP conocida y un ping a un nombre. Si el ping por número responde con tiempos normales pero el ping por nombre dice que no encuentra el host, la conexión está bien y el problema es el DNS: lo confirma con un `nslookup` que se queda sin respuesta contra el servidor del operador pero funciona contra otro. Con esa evidencia **escala** (*escalate*, pasa el caso al nivel siguiente) al NOC en dos minutos, y el NOC ve que no es un cliente sino cientos. Si en cambio el ping por número tampoco responde, mira la potencia óptica y el estado de la ONT: si hay LOS en varios clientes de la misma zona, es un corte de fibra y ya hay un evento masivo abierto; si es solo él, se agenda una visita técnica.

## Qué no hacer: no compartir capturas con datos de clientes

Las herramientas de este capítulo muestran mucho, y no todo es para compartir:

- **Una captura de Wireshark puede tener datos personales**: direcciones IP, nombres de sitios visitados, a veces usuarios y contenido si algo viajaba sin cifrar. No se manda por chat ni por correo personal, y en un caso de soporte se comparte solo por los canales autorizados.
- **No captures donde no te corresponde.** Capturar el tráfico de otras personas sin autorización puede ser un delito, además de una falta a las políticas de la empresa.
- **Cuidado con las capturas de pantalla.** Una foto de un sistema de gestión con el nombre, la dirección o la potencia óptica de un cliente es un dato de cliente. Antes de pegarla en un grupo, tápalos.
- **No ejecutes comandos que no entiendes**, sobre todo si te los manda alguien por mensaje «para arreglar tu conexión»: es un engaño clásico (capítulo 12).

> **En la práctica.** Con `ipconfig`, `ping` y `nslookup`, cualquier empleado puede revisar su propia conexión antes de llamar a sistemas y describir el problema con precisión: «llego al router, no llego a ninguna dirección de afuera» es mucho más útil que «no anda Internet». Para quien atiende clientes, el mismo método en orden (física, dirección, router, afuera, nombres) separa en minutos lo que se resuelve en casa de lo que hay que escalar, y evita mandar un técnico a arreglar un DNS.

### Pruébate

- **Tu computadora tiene la dirección `169.254.77.12`. ¿Qué quiere decir?**
  Respuesta: Que no recibió dirección del router por DHCP y se asignó una sola. El problema está dentro de la casa, entre el equipo y el router.
- **El ping a `203.0.113.10` responde bien, pero el ping a `www.ejemplo.com` dice que no encuentra el host. ¿Dónde está el problema?**
  Respuesta: En el DNS: hay conexión, pero no se traducen los nombres.
- **En un traceroute, el salto 5 muestra `* * *` y los saltos 6 y 7 responden. ¿Hay una falla en el salto 5?**
  Respuesta: No. Ese router no contesta a los avisos de traceroute, pero deja pasar el tráfico, porque los saltos siguientes responden.
- **¿Por qué conviene hacer la prueba de velocidad por cable?**
  Respuesta: Porque por Wi-Fi se mide sobre todo el Wi-Fi, que suele ser el cuello de botella, y no la conexión que llega a la casa.
- **En Wireshark, ¿por qué se puede leer el nombre del sitio en el Client Hello pero no el contenido de la página?**
  Respuesta: Porque el nombre viaja antes de que se acuerde la llave del cifrado; después, todo viaja como Application Data cifrada.
- **¿Qué mira el operador que el cliente no puede ver desde su computadora?**
  Respuesta: La potencia óptica que recibe la ONT, su estado (en línea, LOS o falta de energía) y la sesión del cliente en el BNG.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el sistema hexadecimal y por qué los bytes y las direcciones MAC se escriben con números y letras de la A a la F?
   Pista: busca «sistema hexadecimal conversión a binario».
2. ¿Por qué `tracert` de Windows y `traceroute` de Mac y Linux no mandan el mismo tipo de paquete, y por qué a veces dan resultados distintos?
   Pista: busca «traceroute UDP frente a ICMP».
3. ¿Qué hacen `pathping` (Windows) y `mtr` (Mac y Linux) que no hacen ping ni traceroute por separado?
4. ¿Cómo se llama el campo del Client Hello que deja ver a qué sitio vas, y qué es la extensión que lo cifra?
   Pista: busca «SNI» y «Encrypted Client Hello».
5. ¿Qué es el *bufferbloat* y por qué hace que la latencia suba cuando la conexión está llena?
   Pista: busca una prueba de velocidad que lo mida.

### Para saber más

- [Guía del usuario de Wireshark](https://www.wireshark.org/docs/wsug_html_chunked/) · lectura
- [Comando tracert de Windows (Microsoft Learn)](https://learn.microsoft.com/es-es/windows-server/administration/windows-commands/tracert) · lectura
- [Comando ping de Windows (Microsoft Learn)](https://learn.microsoft.com/es-es/windows-server/administration/windows-commands/ping) · lectura
- [Comando nslookup de Windows (Microsoft Learn)](https://learn.microsoft.com/es-es/windows-server/administration/windows-commands/nslookup) · lectura
