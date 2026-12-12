---
titulo: "Correo, archivos y acceso remoto: SMTP, POP, IMAP, FTP y SSH"
curso: "Cómo funciona un telco"
posicion: "Capítulo 10 de 49"
url: https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Correo, archivos y acceso remoto: SMTP, POP, IMAP, FTP y SSH

*El correo, la transferencia de archivos y la administración remota de equipos son servicios cliente-servidor más antiguos que la web, cada uno con su propio protocolo y su propio flujo, y entenderlos explica muchas fallas del día a día y muchos riesgos de seguridad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html.

Antes de que existiera la web, Internet ya servía para tres cosas: mandar mensajes, mover archivos y manejar computadores a distancia. Esas tres necesidades siguen ahí, con protocolos que nacieron en los años setenta y ochenta y que, con remiendos y candados agregados, todavía usamos todos los días.

Para un telco no son historia antigua. Las facturas y los avisos de corte salen por correo, y si caen en la carpeta de **spam** (correo basura no deseado) el cliente no paga a tiempo. Los respaldos de configuración de miles de equipos se mueven como archivos. Y cada **router** (enrutador, el equipo que dirige el tráfico entre redes), cada **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo del operador que atiende la fibra de toda una zona) y cada **servidor** (*server*) de la red se administra a distancia, por una conexión que, si está mal protegida, es la puerta de entrada perfecta para un atacante.

> **Imagínalo así.** El correo electrónico funciona como el **correo postal**: dejas la carta en tu oficina de correos, y las oficinas se la pasan entre sí hasta la del destinatario. Para leer, puedes tener un **apartado postal**, del que retiras las cartas y te las llevas, o un **buzón compartido** que ves igual desde cualquier lugar, con todo lo que ya abriste y archivaste. Para mover muchas cosas de una vez está el **camión de mudanzas**. Y para entrar a la sala de máquinas sin ir hasta allá, una **llave maestra** que solo abre a quien debe. Cada una de estas piezas tiene su protocolo, y el capítulo los presenta uno por uno.

*Diagrama: **Dónde estamos.** Todos los protocolos de este capítulo son de la **capa de aplicación** (*application layer*, la de los programas que usa la gente) y viajan sobre **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión), que entrega los datos completos y en orden. Funcionan entre programas en los extremos: tu programa de correo y los servidores de correo, un cliente de archivos y su servidor, la computadora de un técnico y el equipo de red que administra.* ([ver el diagrama](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-1))

## Cómo viaja un correo: de tu programa al servidor y de servidor a servidor (SMTP)

Cuando le escribes a alguien a `bea@ejemplo.org` desde tu cuenta `ana@ejemplo.com`, el mensaje no va directo a la computadora de Bea. Hace tres saltos:

1. **De tu programa a tu servidor.** Tu programa de correo (o la app, o el **correo web**, *webmail*) le entrega el mensaje al servidor de correo de `ejemplo.com`, identificándose con tu usuario y clave. A esto se le llama **envío** (*submission*) y usa el **puerto** (*port*, el número que identifica a qué servicio va dirigida una conexión) 587, con **cifrado** (*encryption*, los datos viajan codificados para que nadie más los lea).
2. **De servidor a servidor.** El servidor de `ejemplo.com` busca quién recibe el correo de `ejemplo.org` y le entrega el mensaje, por el puerto 25. Este salto es la parte central de **SMTP** (*Simple Mail Transfer Protocol*, protocolo simple de transferencia de correo), el protocolo con que los servidores se pasan los correos.
3. **Del servidor de Bea a su buzón**, donde queda guardado hasta que ella lo lea desde su programa de correo (las dos formas de hacerlo están más abajo).

SMTP es una conversación en texto, casi legible para una persona. El servidor que entrega dice quién es (`EHLO`), quién manda (`MAIL FROM`) y para quién es (`RCPT TO`); el que recibe contesta con códigos de tres cifras parecidos a los de **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto, el de la web), donde 2xx es «bien», 4xx es «ahora no, intenta más tarde» y 5xx es «no, y no insistas». Después viene el mensaje (`DATA`), que termina con una línea que tiene solo un punto.

*Diagrama: **Un correo de Ana a Bea, paso a paso.** El programa de Ana entrega el mensaje a su servidor ①. El servidor pregunta al **DNS** (*Domain Name System*, sistema de nombres de dominio, la guía que traduce nombres a direcciones) quién recibe el correo de `ejemplo.org` ② ③. Después conversa con ese servidor en SMTP: se presenta, dice quién manda y para quién es, y entrega el mensaje ④ a ⑫. El servidor de Bea revisa que el remitente sea legítimo y lo deja en el buzón. Bea lo leerá cuando abra su programa.* ([ver el diagrama](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-2))

Si el servidor de destino no responde o contesta con un 4xx («ahora no»), el servidor de Ana no se rinde: guarda el mensaje en una **cola** (*queue*), una fila de mensajes pendientes, y vuelve a intentar cada cierto tiempo, durante horas o días. Solo si se agota el plazo, o si la respuesta es un 5xx («ese buzón no existe»), devuelve a Ana un mensaje de error: el famoso correo de «no se pudo entregar». Por eso un correo puede tardar en llegar sin haberse perdido.

## El registro MX: cómo sabe un servidor a quién entregar

¿Cómo sabe el servidor de Ana a qué máquina entregarle el correo de `ejemplo.org`? Le pregunta al DNS (capítulo 8), pero no por una dirección común, sino por un registro especial: el **MX** (*Mail Exchanger*, intercambiador de correo). El registro MX de un dominio dice qué servidores reciben su correo, cada uno con una **prioridad**:

| Dominio | Prioridad | Servidor de correo |
|---|---|---|
| `ejemplo.org` | 10 | `mx1.ejemplo.org` |
| `ejemplo.org` | 20 | `mx2.ejemplo.org` |

El número más bajo va primero. Si `mx1` no responde, el servidor que entrega prueba con `mx2`. Así una empresa puede tener un servidor de respaldo para no perder correo cuando el principal está en mantenimiento.

Esto tiene una consecuencia práctica: el sitio web de una empresa y su correo pueden estar en lugares totalmente distintos. `www.ejemplo.org` puede apuntar a un servidor en una **CDN** (*Content Delivery Network*, red de distribución de contenidos, servidores repartidos por el mundo que guardan copias de un sitio) y el MX de `ejemplo.org` a un servicio de correo en la **nube** (*cloud*). Cuando una empresa cambia de proveedor de correo, lo que cambia es su registro MX, y como todo registro DNS, tarda lo que diga su **TTL** (*Time To Live*, tiempo de vida, cuánto puede guardarse una respuesta antes de volver a preguntar) en verse en todas partes.

### Práctica (en la terminal): Pregúntale al DNS quién recibe el correo de un dominio

Vas a hacer la misma consulta que hace un servidor de correo antes de entregar un mensaje.

```
# Windows (PowerShell o Símbolo del sistema)
nslookup -type=mx gmail.com
nslookup -type=mx wikipedia.org

# macOS y Linux
dig mx gmail.com +short
dig mx wikipedia.org +short
```

1. En cada línea, anota la prioridad (el número; en Windows aparece como `MX preference`) y el nombre del servidor.
2. Ordena los servidores de `gmail.com` del que se prueba primero al último.
3. Mira las prioridades de `wikipedia.org`: ¿qué pasa cuando dos servidores tienen el mismo número?

**Qué observar:** `gmail.com` tiene cinco servidores con prioridades distintas (5, 10, 20, 30, 40): el servidor que entrega prueba primero el de número más bajo. `wikipedia.org` tiene dos con la misma prioridad, y entonces el correo se reparte entre los dos. Fíjate también en que los servidores de correo tienen nombres distintos del sitio web.

## POP3 frente a IMAP: descargar o sincronizar

El correo ya está en el buzón de Bea, en el servidor. Para leerlo, el programa de Bea tiene dos formas de hacerlo, con dos protocolos distintos.

**POP3** (*Post Office Protocol version 3*, protocolo de oficina de correos, versión 3) es el apartado postal. El programa se conecta, **descarga** los mensajes a la computadora y, normalmente, los borra del servidor. Desde ese momento el correo vive en ese equipo. Fue pensado para una época en que la gente tenía una sola computadora y conexiones caras: bajar todo y desconectarse. Si Bea lee su correo con POP en la computadora de la oficina, cuando abra el celular ese mensaje no estará. Muchos programas ofrecen «dejar una copia en el servidor», pero aun así cada equipo tiene su propia versión: lo que leas, borres o archives en uno no se refleja en el otro.

**IMAP** (*Internet Message Access Protocol*, protocolo de acceso a mensajes de Internet) es el buzón compartido. Los mensajes **se quedan en el servidor**, y cada programa muestra lo que hay allá. Si Bea lee un mensaje en el celular, aparece como leído en la computadora. Si lo mueve a la carpeta «Facturas», se mueve en todos lados. Los programas guardan una copia para trabajar sin conexión, pero la versión que manda es la del servidor.

|  | POP3 | IMAP |
|---|---|---|
| Dónde viven los mensajes | En el equipo que los descargó | En el servidor |
| Varios equipos | Cada uno ve lo suyo | Todos ven lo mismo |
| Carpetas y marcas de leído | Solo locales | Sincronizadas |
| Si se pierde el equipo | Se pierde el correo descargado | El correo sigue en el servidor |
| Puertos con cifrado | 995 | 993 |

*Diagrama: **Leer el mismo correo con POP3 y con IMAP.** Arriba, POP3: el programa de Bea se conecta al puerto 995 y se identifica ① a ④, pide la lista de mensajes (`LIST`) ⑤ ⑥, descarga el primero (`RETR`) ⑦ ⑧, lo marca para borrar (`DELE`) ⑨ y se despide (`QUIT`) ⑩: el mensaje queda solo en esa computadora. Abajo, IMAP: se conecta al puerto 993 y se identifica ⑪ a ⑭, abre la bandeja de entrada (`SELECT`) ⑮ ⑯, pide el mensaje (`FETCH`) ⑰ ⑱ y lo marca como leído (`STORE`) ⑲ ⑳. El mensaje y su marca quedan en el servidor, y por eso el celular lo verá igual.* ([ver el diagrama](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-8))

Hoy casi todo el mundo usa IMAP o un sistema equivalente, como el de los servicios de correo web, que sincronizan igual. Pero en muchas pequeñas empresas y en cuentas antiguas todavía se encuentra POP, y explica muchos reclamos de «se me borraron los correos».

> **Laboratorio interactivo: El mismo correo en dos equipos**
>
> Elige POP3 o IMAP, haz llegar correos y léelos, bórralos o archívalos desde el celular o desde la computadora. Mira qué queda en el servidor y qué ve cada equipo.
>
> «Leer» abre el correo más reciente sin leer; «Archivar» lo mueve a la carpeta «Facturas»; «Borrar» elimina el primero de la lista.
>
> Se usa en la página: https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-lab-3

## Correo falso y cómo se detecta: SPF, DKIM y DMARC

SMTP nació en una Internet pequeña, de universidades que se conocían, y tiene un defecto de origen: **cualquiera puede escribir lo que quiera en el remitente**. Igual que en el correo postal, nada impide poner en el sobre una dirección de remitente que no es la tuya. Por eso existen los correos que parecen venir del banco o del operador pidiendo «actualiza tus datos». Para ponerle freno se agregaron, décadas después, tres mecanismos que se publican en el DNS del dominio que envía y que el servidor que recibe consulta antes de aceptar un mensaje:

- **SPF** (*Sender Policy Framework*, marco de política del remitente) es una **lista de quiénes pueden enviar**: «el correo de `ejemplo.com` solo sale de estos servidores». Si un mensaje que dice venir de `ejemplo.com` llega desde otra máquina, no pasa la prueba.
- **DKIM** (*DomainKeys Identified Mail*, correo identificado con llaves de dominio) es una **firma**: el servidor que envía firma cada mensaje con una **llave privada** (*private key*), que solo él conoce, y publica en el DNS la **llave pública** (*public key*) que sirve para verificarla. Si alguien cambia el mensaje por el camino o lo fabrica de cero, la firma no coincide.
- **DMARC** (*Domain-based Message Authentication, Reporting and Conformance*, autenticación, informes y conformidad de mensajes basada en el dominio) es la **instrucción final**: le dice al servidor que recibe qué hacer con los mensajes que no pasan SPF ni DKIM (dejarlos pasar, mandarlos a spam o rechazarlos) y a quién mandarle un informe de lo que vio. Además exige que el dominio que ve el lector en el remitente coincida con el verificado.

Ninguno de los tres es nuevo para la computadora; los tres son registros de texto (**TXT**, de *text*) en el DNS. Lo difícil es mantenerlos al día: cada vez que una empresa contrata un servicio nuevo que envía correos en su nombre (una plataforma de facturación, una herramienta de campañas), hay que agregarlo al SPF y configurar su firma DKIM. Si no, esos correos legítimos fallan las pruebas y terminan en spam.

*Diagrama: **Cómo el servidor que recibe revisa un correo.** El servidor de `ejemplo.com` entrega un mensaje firmado ①. Antes de aceptarlo, el servidor que recibe le hace tres preguntas al DNS de `ejemplo.com`. SPF: pide la lista de servidores autorizados ② ③ y comprueba que la dirección de origen está en ella. DKIM: pide la llave pública ④ ⑤ y comprueba la firma. DMARC: pide la política ⑥ ⑦ y comprueba que el remitente visible coincide. Con todo en orden acepta el mensaje ⑧ y lo deja en la bandeja de entrada; si algo fallara, la política (`p=reject`) le diría que lo rechace.* ([ver el diagrama](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-9))

### Práctica (en la terminal): Lee el SPF y el DMARC de un dominio real

SPF y DMARC son registros TXT públicos: cualquiera puede leerlos. El de DMARC vive en un nombre especial que empieza con `_dmarc`.

```
# Windows (PowerShell o Símbolo del sistema)
nslookup -type=txt wikipedia.org
nslookup -type=txt _dmarc.wikipedia.org

# macOS y Linux
dig txt wikipedia.org +short
dig txt _dmarc.wikipedia.org +short
```

1. Entre los registros TXT del dominio, busca el que empieza con `v=spf1` y mira cómo termina (`~all` o `-all`).
2. En el registro de `_dmarc`, busca `p=` (la política) y `rua=` (a dónde van los informes).
3. Repite con un dominio de tu interés, por ejemplo el de tu banco o el de tu servicio de correo personal.

**Qué observar:** el SPF de `wikipedia.org` termina en `~all` («lo que no esté en la lista, trátalo como sospechoso»), mientras que `-all` significa «recházalo». Su DMARC dice `p=reject`: los servidores deben rechazar el correo que falle las pruebas. Junto al SPF vas a ver otros TXT, como los de verificación de servicios de Google o de otros proveedores, que nada tienen que ver con el correo.

## FTP: dos canales, modo activo y pasivo, y por qué viaja en texto plano

**FTP** (*File Transfer Protocol*, protocolo de transferencia de archivos) es de 1971 y tiene una particularidad que lo hace único: usa **dos conexiones separadas**. Por la primera, el **canal de control** (*control channel*, puerto 21), el cliente y el servidor conversan en texto: el cliente se identifica, pide la lista de archivos, pide bajar uno. Por la segunda, el **canal de datos** (*data channel*), viaja el archivo en sí, y se abre una nueva para cada archivo o listado.

*Diagrama: **Bajar un archivo por FTP.** Arriba, el canal de control en el puerto 21: el servidor saluda ①, el cliente manda su usuario y su clave, ambos legibles por cualquiera ② a ⑤, y pide el **modo pasivo** (*passive mode*) ⑥. El servidor responde en qué puerto lo espera ⑦. Abajo, el cliente abre ahí el canal de datos ⑧, pide el archivo por el control ⑨ y el archivo viaja por el canal de datos ⑩ ⑪. Al final, el servidor confirma por el control y la sesión se cierra ⑫ ⑬.* ([ver el diagrama](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-4))

La pregunta es quién abre ese segundo canal. En el **modo activo** (*active mode*), el original, el cliente dice «conéctate a mí en este puerto» y es el **servidor** el que llama al cliente. Eso choca de frente con el **NAT** (*Network Address Translation*, traducción de direcciones de red, el mecanismo con que el router de la casa comparte una sola dirección pública) y con los **cortafuegos** (*firewalls*, los filtros que deciden qué tráfico pasa) (capítulo 7): una conexión que llega desde afuera sin que nadie la haya pedido se descarta. En el modo pasivo, el cliente pide «dime dónde te llamo» y es el cliente el que abre las dos conexiones. Por eso casi todo el FTP de hoy es pasivo.

*Diagrama: **Modo activo frente a modo pasivo.** En los dos, el cliente abre el canal de control hacia el puerto 21. En el activo (arriba), el servidor intenta abrir el canal de datos hacia la casa y el router lo bloquea, porque nadie de adentro pidió esa conexión. En el pasivo (abajo), el cliente abre también el canal de datos, hacia un puerto que el servidor le indicó, y el router lo deja pasar como cualquier conexión que sale.* ([ver el diagrama](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-7))

El problema grave de FTP es otro: **todo viaja en texto plano** (*plain text*, sin cifrar), incluido el usuario y la clave. Cualquiera que pueda mirar el tráfico (en el **Wi-Fi** de un hotel, es decir, su red local inalámbrica, de las que siguen la norma IEEE 802.11, o en un equipo comprometido de la red) lee la clave tal cual y la puede usar. Por eso FTP, en su forma original, ya no debería usarse fuera de una red completamente controlada.

## SFTP y FTPS: mover archivos con candado

Hay dos formas de mover archivos con cifrado, y sus nombres se confunden a menudo:

- **FTPS** (*FTP Secure*, FTP seguro) es FTP de siempre dentro de un **túnel** (*tunnel*) **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), el mismo candado de **HTTPS** (*HTTP Secure*, HTTP seguro, capítulo 9). Mantiene los dos canales y los mismos comandos, ahora cifrados. Hereda también las complicaciones de los dos canales con el NAT y los cortafuegos.
- **SFTP** (*SSH File Transfer Protocol*, protocolo de transferencia de archivos de SSH) no tiene nada que ver con FTP salvo el nombre: es una función de **SSH** (*Secure Shell*, intérprete de comandos seguro), el protocolo de la sección siguiente. Usa una sola conexión cifrada en el puerto 22 para todo, la autenticación de SSH (clave o llave) y es mucho más sencillo de pasar por cortafuegos. Es la opción preferida para mover archivos entre servidores.

Además, buena parte del intercambio de archivos ya ni siquiera usa estos protocolos: se hace con HTTPS, subiendo y bajando archivos a un almacenamiento en la nube por medio de una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones, la puerta por la que un programa le pide cosas a otro; capítulo 9).

En una red de telecomunicaciones, mover archivos es parte del trabajo diario: los equipos guardan respaldos de su configuración en un servidor, descargan su nuevo **firmware** (el software interno que hace funcionar el equipo) desde otro, y los sistemas de medición dejan sus archivos de estadísticas para que otro sistema los procese. Algunos equipos antiguos solo entienden FTP o **TFTP** (*Trivial File Transfer Protocol*, protocolo trivial de transferencia de archivos, una versión mínima, sin usuario ni clave); en esos casos, el servidor de archivos se coloca en una **red de gestión** (*management network*, la red aparte por la que se administran los equipos) aislada, a la que no se llega desde Internet.

## Telnet frente a SSH: administrar equipos a distancia

Un router del **core** (el núcleo de la red del operador) puede estar en un edificio a cientos de kilómetros, y un ingeniero necesita entrar a ver su estado o cambiar una configuración de madrugada. Para eso se abre una **sesión remota** (*remote session*): una pantalla de texto en la computadora del ingeniero donde lo que escribe se ejecuta en el equipo lejano, como si estuviera conectado con un cable a su **consola** (*console*, el puerto de administración local del equipo).

El protocolo original para eso es **Telnet** (1969, puerto 23). Funciona, pero como FTP, viaja en texto plano: el usuario, la clave y cada comando que se escribe van legibles por la red. En una red de operador, donde una sola clave abre un equipo por el que pasa el tráfico de miles de clientes, eso es inaceptable.

**SSH** (puerto 22) lo reemplazó desde fines de los noventa. Hace lo mismo que Telnet, pero dentro de un canal cifrado, y agrega dos cosas importantes: el cliente **verifica que el servidor sea el que dice ser**, para no entregarle la clave a un impostor, y el usuario puede identificarse con una **llave** (*key*, un archivo criptográfico) en lugar de una clave.

*Diagrama: **Abrir una sesión SSH.** Después del saludo TCP al puerto 22, el cliente y el router se dicen qué versión hablan ① ② y qué algoritmos conocen ③ ④. Luego intercambian partes públicas para calcular un secreto común ⑤ ⑥; con la respuesta, el router manda su **llave de equipo** (*host key*) firmada, que el cliente compara con la que tiene anotada. Desde ⑦ todo va cifrado. Recién entonces el técnico se identifica con su llave ⑧ ⑨ y se abre la consola ⑩ ⑪.* ([ver el diagrama](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-6))

La verificación del servidor merece atención. La primera vez que te conectas a un equipo, SSH te muestra su **huella** (*fingerprint*, un resumen de su llave) y pregunta si confías en ella. Si dices que sí, la anota. Las veces siguientes la compara sola, y si un día cambia, muestra una advertencia muy llamativa: puede ser que el equipo se reinstaló, o puede ser que alguien en el medio se está haciendo pasar por él. Esa advertencia nunca se debe ignorar sin averiguar la causa.

> **Laboratorio interactivo: Lo que ve un tercero en la red**
>
> Elige Telnet, FTP o SSH e inicia sesión en un router de ejemplo. A la izquierda, lo que escribe el técnico; a la derecha, lo que vería alguien que copia el tráfico en el camino.
>
> Se usa en la página: https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-lab-5

### Práctica (en la terminal): Compara la huella de un servidor SSH con la publicada

GitHub, un sitio público para guardar código, acepta conexiones SSH y publica las huellas de sus llaves. Vas a ver la pregunta de SSH de la primera conexión, comparar la huella y responder **no**. El comando es el mismo en Windows 10 y 11, macOS y Linux.

```
# Windows, macOS y Linux
ssh git@github.com
```

1. SSH te muestra un mensaje como `ED25519 key fingerprint is SHA256:...` y pregunta si quieres seguir. **ED25519** es el tipo de llave del servidor (un algoritmo de firma moderno) y **SHA256** (*Secure Hash Algorithm*, algoritmo de resumen seguro de 256 bits) es la fórmula con que se calcula la huella a partir de la llave.
2. Antes de responder, abre la página de GitHub con [sus huellas SSH](https://docs.github.com/es/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) y busca la del mismo tipo (ED25519).
3. Si coinciden letra por letra, sabes que hablas con GitHub. Escribe `no` y Enter: la conexión se cierra sin guardar nada.

**Qué observar:** la huella que calculó tu computadora es igual a la publicada por otro canal (la web con HTTPS). Esa es la comprobación que esta sección pide no saltarse. Si ya te habías conectado antes, SSH no pregunta nada: la huella está anotada en el archivo `known_hosts` de tu carpeta `.ssh`. Si la red de tu trabajo bloquea el puerto 22, la conexión no avanza.

## Llaves SSH y buenas prácticas

Una **llave SSH** (*SSH key*) es un par de archivos. La llave privada se queda en la computadora del técnico y nunca se comparte, como la llave de tu casa. La llave pública se copia a cada equipo que el técnico necesita administrar, como una cerradura que solo esa llave abre. Al conectarse, el equipo le plantea al cliente un desafío que solo puede resolver quien tiene la llave privada; la llave privada no viaja nunca, así que no hay clave que robar en el camino.

Las buenas prácticas para el acceso remoto en una red de operador se repiten en cualquier manual serio:

- **Nunca Telnet ni FTP sin cifrar**, salvo en equipos antiguos aislados en una red de gestión, y con un plan para reemplazarlos.
- **Llaves en lugar de claves**, protegidas a su vez con una **frase de paso** (*passphrase*, una clave larga que cifra la llave), y desactivar el ingreso con clave donde se pueda.
- **Cada persona con su propia cuenta**, nunca una cuenta compartida «admin», para que los registros digan quién hizo cada cambio. En las redes grandes, las cuentas se validan contra un servidor central (con protocolos como **TACACS+** (*Terminal Access Controller Access-Control System Plus*, sistema de control de acceso del controlador de terminales) o **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por acceso telefónico), capítulo 20) que además registra cada comando.
- **Acceso solo desde la red de gestión**, o pasando por un **servidor de salto** (*jump server* o *bastion host*, bastión) que concentra y registra las conexiones; el puerto 22 de un router nunca debe estar abierto a todo Internet.
- **Revisar las huellas** de los equipos y no aceptar a ciegas una huella que cambió.
- **Retirar las llaves** de quien deja la empresa o cambia de puesto, el mismo día.

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región empezó a recibir reclamos de clientes que no encontraban su factura del mes. Los correos se enviaban, pero un porcentaje grande caía en la carpeta de spam de los grandes servicios de correo gratuito. La causa estaba en el DNS: hacía un tiempo la empresa había contratado una plataforma externa para enviar las facturas y los avisos de corte en su nombre, pero nadie había agregado esa plataforma al registro SPF del dominio ni configurado su firma DKIM. Para los servidores que recibían, un correo que decía venir del operador llegaba desde una máquina no autorizada y sin firma válida: exactamente lo que hace un correo falso. Al corregir el SPF, publicar la llave DKIM de la plataforma y activar DMARC primero en modo de observación (solo informes) y luego en modo de rechazo, las facturas volvieron a la bandeja de entrada, y además los correos falsos que usaban el nombre del operador para estafar a sus clientes empezaron a ser rechazados.

> **En la práctica.** Esto ayuda a atender reclamos que parecen misteriosos. «No me llega la factura» puede ser un SPF o un DKIM mal configurado, un buzón lleno o una dirección mal escrita. «Se me borraron los correos» suele ser POP en un equipo que los descargó y los quitó del servidor. Explica también por qué muchos operadores **bloquean la salida al puerto 25** desde las conexiones residenciales: un equipo infectado en una casa podría usarlo para mandar spam directamente a otros servidores, y la reputación de todas las direcciones del operador se arruinaría; los clientes legítimos envían por el puerto 587, autenticados en su proveedor de correo. Y explica por qué los equipos de red solo se administran por SSH, desde la red de gestión y con cuentas personales.

### Pruébate

- **¿Qué consulta el servidor de correo de Ana en el DNS para saber a dónde entregar un mensaje para `bea@ejemplo.org`?**
  Respuesta: El registro MX de `ejemplo.org`, que dice qué servidores reciben su correo y en qué orden de prioridad.
- **Bea lee su correo con POP en la oficina y después no lo encuentra en el celular. ¿Por qué?**
  Respuesta: Porque POP descargó los mensajes a la computadora de la oficina y los quitó del servidor; con IMAP los mensajes se quedan en el servidor y todos los equipos ven lo mismo.
- **Un correo dice venir de `ejemplo.com` pero salió de un servidor que no figura en su SPF y no tiene firma DKIM válida. ¿Qué decide qué hacer con él?**
  Respuesta: La política DMARC publicada por `ejemplo.com`: puede indicar que se deje pasar, que se mande a spam o que se rechace.
- **¿Por qué el modo activo de FTP falla detrás del router de una casa?**
  Respuesta: Porque en el modo activo es el servidor el que abre el canal de datos hacia el cliente, y el NAT o el cortafuegos del router descarta esa conexión entrante que nadie de adentro pidió.
- **¿Qué diferencia hay entre SFTP y FTPS?**
  Respuesta: FTPS es FTP con cifrado TLS, con sus dos canales; SFTP es una función de SSH que usa una sola conexión cifrada en el puerto 22.
- **¿Por qué un operador no administra sus routers por Telnet?**
  Respuesta: Porque Telnet manda el usuario, la clave y los comandos en texto plano; cualquiera que vea el tráfico puede robar la clave. SSH cifra todo y además verifica la identidad del equipo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué hay tres puertos para enviar correo (25, 465 y 587) y qué hace el comando STARTTLS?
   Pista: busca «puerto 465 frente a 587».
2. ¿Cuáles son los puertos de POP3 e IMAP sin cifrar y por qué casi ya no se usan?
   Pista: compáralos con el 995 y el 993 de la tabla.
3. Si SMTP es una conversación en texto, ¿cómo viaja una foto adjunta dentro de un correo?
   Pista: busca «MIME» y «Base64».
4. ¿Sobre qué transporte funciona TFTP y por qué lo siguen usando los equipos que arrancan por la red?
5. ¿Qué diferencia hay entre una llave SSH de tipo RSA y una de tipo Ed25519, y cuál se recomienda hoy?
   Pista: busca «ssh-keygen tipos de llave».
6. ¿De dónde viene la palabra «spam» para el correo basura?
   Pista: busca su relación con un sketch de Monty Python.

### Para saber más

- [Protocolo para transferencia simple de correo (Wikipedia)](https://es.wikipedia.org/wiki/Protocolo_para_transferencia_simple_de_correo) · lectura
- [Configurar DMARC, con SPF y DKIM (ayuda de Google Workspace)](https://support.google.com/a/answer/2466580?hl=es) · lectura
- [Secure Shell (Wikipedia)](https://es.wikipedia.org/wiki/Secure_Shell) · lectura
- [RFC 5321: el estándar de SMTP (IETF)](https://www.rfc-editor.org/rfc/rfc5321) · lectura técnica
