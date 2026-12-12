---
titulo: "Fichas de protocolos"
curso: "Cómo funciona un telco"
posicion: "Apéndice b"
url: https://aaramirez.github.io/telco/apendice-b-fichas-de-protocolos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Fichas de protocolos

*Cada protocolo del libro en una ficha: capa, puerto, norma, para qué sirve y su flujo principal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/apendice-b-fichas-de-protocolos.html.

## Cómo usar estas fichas

Este apéndice no se lee de corrido: se consulta. Cuando en una reunión, en un ticket o en un correo aparezca una sigla como RADIUS, OMCI o SIP, búscala en la tabla de abajo para saber en qué capa trabaja, por dónde viaja, qué documento la define y en qué capítulo se explica. Después ve a su ficha: una frase de para qué sirve, sus datos básicos, los mensajes de su conversación en el orden en que ocurren y un enlace al diagrama de flujo del capítulo donde está dibujada. El puerto que se indica es siempre el del lado que espera la conexión (el servidor, el agente o el equipo gestionado); el otro lado usa un número cualquiera, como explica el capítulo 7. Las fichas van ordenadas por capa, de la aplicación hacia abajo, igual que el mapa.

## Todos los protocolos de un vistazo

| Protocolo | Capa | Transporte y puerto | Norma | Capítulo |
|---|---|---|---|---|
| DHCP | Aplicación | UDP 67 y 68 | [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) | 8, 19 |
| DNS | Aplicación | UDP 53 (TCP 53 para respuestas grandes) | [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) y [1035](https://www.rfc-editor.org/rfc/rfc1035) | 8 |
| NTP | Aplicación | UDP 123 | [RFC 5905](https://www.rfc-editor.org/rfc/rfc5905) | 8 |
| HTTP | Aplicación | TCP 80 | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) y [9112](https://www.rfc-editor.org/rfc/rfc9112) a [9114](https://www.rfc-editor.org/rfc/rfc9114) | 9 |
| HTTPS/TLS | Aplicación | TCP 443 (UDP 443 con HTTP/3) | [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) (TLS 1.3) | 9, 12 |
| SMTP | Aplicación | TCP 25 entre servidores, 587 para el envío | [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321) | 10 |
| POP3 | Aplicación | TCP 110, 995 con cifrado | [RFC 1939](https://www.rfc-editor.org/rfc/rfc1939) | 10 |
| IMAP | Aplicación | TCP 143, 993 con cifrado | [RFC 9051](https://www.rfc-editor.org/rfc/rfc9051) | 10 |
| FTP | Aplicación | TCP 21 (control) y otro puerto para los datos | [RFC 959](https://www.rfc-editor.org/rfc/rfc959) | 10 |
| SFTP | Aplicación | TCP 22, dentro de SSH | Borrador del IETF (sin RFC final) | 10 |
| SSH | Aplicación | TCP 22 | [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251) a [4254](https://www.rfc-editor.org/rfc/rfc4254) | 10 |
| Telnet | Aplicación | TCP 23 | [RFC 854](https://www.rfc-editor.org/rfc/rfc854) | 10 |
| SIP | Aplicación | UDP o TCP 5060, 5061 con TLS | [RFC 3261](https://www.rfc-editor.org/rfc/rfc3261) | 22 |
| SDP | Aplicación | Sin puerto: viaja dentro de SIP | [RFC 8866](https://www.rfc-editor.org/rfc/rfc8866) y [3264](https://www.rfc-editor.org/rfc/rfc3264) | 22 |
| RTP | Aplicación | UDP, puertos acordados en cada llamada | [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550) | 22 |
| RADIUS | Aplicación | UDP 1812, 1813 y 3799 | [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865), [2866](https://www.rfc-editor.org/rfc/rfc2866) y [5176](https://www.rfc-editor.org/rfc/rfc5176) | 20, 19, 43, 44 |
| SNMP | Aplicación | UDP 161 y 162 | [RFC 3411](https://www.rfc-editor.org/rfc/rfc3411) a [3418](https://www.rfc-editor.org/rfc/rfc3418) | 27, 29 |
| Syslog | Aplicación | UDP 514 | [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424) y [5426](https://www.rfc-editor.org/rfc/rfc5426) | 27, 31 |
| NETCONF | Aplicación | SSH, TCP 830 | [RFC 6241](https://www.rfc-editor.org/rfc/rfc6241) y [6242](https://www.rfc-editor.org/rfc/rfc6242) | 30, 27 |
| TR-069 | Aplicación | HTTPS sobre TCP; aviso al equipo en TCP 7547 | Broadband Forum TR-069 | 28, 41 |
| TR-369 (USP) | Aplicación | MQTT o WebSocket sobre TCP, con TLS | Broadband Forum TR-369 | 28, 41, 49 |
| TCP | Transporte | Dentro de IP (protocolo 6) | [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) | 7 |
| UDP | Transporte | Dentro de IP (protocolo 17) | [RFC 768](https://www.rfc-editor.org/rfc/rfc768) | 7 |
| QUIC | Transporte | Dentro de UDP, normalmente el 443 | [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000) | 7, 9 |
| IP | Red | Sobre la capa de enlace | [RFC 791](https://www.rfc-editor.org/rfc/rfc791) (IPv4) y [8200](https://www.rfc-editor.org/rfc/rfc8200) (IPv6) | 5 |
| ICMP | Red | Dentro de IP (protocolo 1; ICMPv6, 58) | [RFC 792](https://www.rfc-editor.org/rfc/rfc792) y [4443](https://www.rfc-editor.org/rfc/rfc4443) | 6, 13 |
| OSPF | Red | Dentro de IP (protocolo 89) | [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328) | 6 |
| IS-IS | Red | Directo sobre la capa de enlace, sin IP | ISO/IEC 10589 y [RFC 1195](https://www.rfc-editor.org/rfc/rfc1195) | 6 |
| BGP | Red | TCP 179 | [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271) | 6, 21 |
| MPLS | Entre red y enlace | Etiqueta entre la trama y el paquete IP | [RFC 3031](https://www.rfc-editor.org/rfc/rfc3031) y [3032](https://www.rfc-editor.org/rfc/rfc3032) | 21 |
| IGMP | Red | Dentro de IP (protocolo 2) | [RFC 3376](https://www.rfc-editor.org/rfc/rfc3376) | 23 |
| IPsec | Red | ESP dentro de IP (protocolo 50); IKE por UDP 500 y 4500 | [RFC 4301](https://www.rfc-editor.org/rfc/rfc4301), [4303](https://www.rfc-editor.org/rfc/rfc4303) y [7296](https://www.rfc-editor.org/rfc/rfc7296) | 21 |
| Wi-Fi 802.11 y WPA | Enlace y física | Tramas de radio en 2,4, 5 y 6 GHz | IEEE 802.11; WPA2 y WPA3 de la Wi-Fi Alliance | 25 |
| ARP | Enlace | Directo sobre Ethernet, sin IP | [RFC 826](https://www.rfc-editor.org/rfc/rfc826) | 5 |
| PPPoE | Enlace | Directo sobre Ethernet, sin IP | [RFC 2516](https://www.rfc-editor.org/rfc/rfc2516) | 19 |
| PLOAM | Enlace | Dentro de la PON, sin IP | ITU-T G.984.3 y G.9807.1 | 18 |
| OMCI | Enlace | Dentro de la PON, sin IP | ITU-T G.988 | 18, 28 |

## El mapa por capas

El mismo inventario, dibujado. Cada protocolo está en la fila de la capa donde hace su trabajo, con el color que esa capa tiene en todas las figuras del libro, y con el capítulo que lo explica. Fíjate en lo que queda abajo: la capa física no tiene fichas, porque no conversa; es la radio, la luz y el cobre por donde viajan los mensajes de todas las demás.

*Diagrama: **Los protocolos del libro, capa por capa.** Cada fila es una capa, de la aplicación arriba a la física abajo, con su color de siempre: rosa la aplicación, morado el transporte, azul la red, verde el enlace y naranja la física. En la aplicación, los protocolos están agrupados por tema. MPLS va en la franja entre la red y el enlace, porque es la «capa 2,5». El número junto a cada sigla es su capítulo. La nota de abajo recuerda los casos que no caben en una sola fila: BGP hace trabajo de red pero viaja sobre TCP, e IS-IS viaja sin IP.* ([ver el diagrama](https://aaramirez.github.io/telco/apendice-b-fichas-de-protocolos.html#apb-diagrama-1))

Las fichas siguen el mismo orden que el mapa.

## Aplicación: los servicios de base

### DHCP

*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos. Le presta a cada equipo que llega a una red su dirección IP, la máscara, la puerta de enlace y el DNS, para que pueda empezar a hablar.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | UDP 67 (servidor) y 68 (cliente) | [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131); la opción 82 está en el [RFC 3046](https://www.rfc-editor.org/rfc/rfc3046) | El router de la casa reparte direcciones privadas; el BNG o el servidor DHCP del operador le da la suya al router en las redes IPoE |

**Flujo principal**

1. `DISCOVER`: el equipo sin dirección grita a toda la red, en difusión, si hay algún servidor DHCP.
2. `OFFER`: el servidor le ofrece una dirección, la máscara, la puerta de enlace, el DNS y el plazo del préstamo.
3. `REQUEST`: el equipo acepta esa oferta, otra vez en difusión, para que los demás servidores sepan cuál eligió.
4. `ACK`: el servidor anota el préstamo y lo confirma.
5. A mitad del plazo, el equipo renueva con un `REQUEST` directo al servidor y recibe otro `ACK`.

[Ver el flujo en el capítulo 08](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-diagrama-4) · [la versión IPoE, con RADIUS, en el capítulo 19](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html#19-diagrama-5)

### DNS

*Domain Name System*, sistema de nombres de dominio. Traduce nombres como `www.ejemplo.com` a direcciones IP, preguntando por una jerarquía de servidores repartida por el mundo.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | UDP 53; TCP 53 para respuestas grandes y copias de zona | [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) y [1035](https://www.rfc-editor.org/rfc/rfc1035) | Los resolutores del operador contestan las preguntas de todos los clientes; si fallan, el cliente dice «no tengo Internet» |

**Flujo principal**

1. El celular le hace una sola pregunta, recursiva, al resolutor del operador: «¿cuál es la dirección de `www.ejemplo.com`?».
2. Si no la tiene guardada, el resolutor pregunta a un servidor raíz, que lo deriva a los servidores de `.com`.
3. Los servidores de `.com` lo derivan a los autoritativos de `ejemplo.com`.
4. Los autoritativos dan la respuesta definitiva, con su tiempo de vida (TTL).
5. El resolutor la guarda en caché durante ese tiempo y se la entrega al celular.

[Ver el flujo en el capítulo 08](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-diagrama-5)

### NTP

*Network Time Protocol*, protocolo de tiempo de red. Mantiene en hora los relojes de todos los equipos, corrigiendo lo que tarda el mensaje en viajar.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | UDP 123 | [RFC 5905](https://www.rfc-editor.org/rfc/rfc5905) (NTP versión 4) | Routers, OLT, ONT y servidores toman la hora de los servidores del operador; de ella dependen los registros, los certificados y la facturación |

**Flujo principal**

1. El cliente manda un pedido y anota cuándo salió (T1).
2. El servidor anota cuándo le llegó (T2) y cuándo responde (T3), y manda las dos marcas en la respuesta.
3. El cliente anota cuándo le llegó la respuesta (T4).
4. Con las cuatro marcas calcula cuánto tardó el viaje y cuánto está corrido su reloj, y lo corrige.

[Ver el flujo en el capítulo 08](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html#08-diagrama-7)

## Aplicación: la web

### HTTP

*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto. El idioma de la web y de las API: un pedido con un método y una ruta, y una respuesta con un código de tres cifras.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | TCP 80; HTTP/3 viaja dentro de QUIC, por UDP 443 | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) (significado) y [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112), [9113](https://www.rfc-editor.org/rfc/rfc9113) y [9114](https://www.rfc-editor.org/rfc/rfc9114) (HTTP/1.1, HTTP/2 y HTTP/3) | Portales, la app del cliente, las API entre el CRM, la facturación y el orquestador, y el transporte de TR-069 |

**Flujo principal**

1. Antes, el DNS da la dirección del servidor y se abre la conexión (el saludo TCP y, con HTTPS, el de TLS).
2. El cliente manda el pedido: método (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), ruta, cabeceras y, si hace falta, un cuerpo.
3. El servidor responde con un código (`200 OK`, `404 Not Found`, `503 Service Unavailable`…), cabeceras y el contenido.
4. Los pedidos siguientes reaprovechan la misma conexión y cuestan una ida y vuelta cada uno.

[Ver el flujo en el capítulo 09](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-3) · [una API en acción, en el capítulo 09](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-7)

### HTTPS y TLS

*Hypertext Transfer Protocol Secure*, protocolo seguro de transferencia de hipertexto, y *Transport Layer Security*, seguridad de la capa de transporte. TLS arma un túnel cifrado entre dos programas y comprueba con un certificado que el servidor es quien dice ser; HTTPS es HTTP dentro de ese túnel.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación (en OSI, presentación) | TCP 443; con HTTP/3, UDP 443 dentro de QUIC | [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) (TLS 1.3); certificados según el [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) | Toda la web y las API, la app del cliente, el portal de pagos y la gestión de equipos por TR-069 |

**Flujo principal**

1. `ClientHello`: el navegador propone cómo cifrar y manda su parte pública del cálculo de la clave.
2. `ServerHello`: el servidor elige, manda su parte pública, su certificado y su confirmación (`Finished`).
3. El navegador revisa el certificado: firma de una autoridad de confianza, nombre del sitio y vigencia.
4. `Finished`: el navegador confirma y, en el mismo envío, ya manda el primer pedido cifrado. Con TLS 1.3, todo el saludo cuesta una ida y vuelta.

[Ver el flujo en el capítulo 09](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-3) · [la revisión del certificado, en el capítulo 12](https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-diagrama-4)

## Aplicación: correo y archivos

### SMTP

*Simple Mail Transfer Protocol*, protocolo simple de transferencia de correo. Lleva un correo del programa del remitente a su servidor y de ese servidor al servidor del destinatario.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | TCP 25 entre servidores; TCP 587 para el envío desde el programa, con usuario y cifrado | [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321); el envío, en el [RFC 6409](https://www.rfc-editor.org/rfc/rfc6409) | Correo corporativo y avisos a clientes; muchos operadores bloquean la salida al puerto 25 desde las conexiones residenciales |

**Flujo principal**

1. El programa entrega el mensaje a su servidor por el puerto 587, identificándose.
2. El servidor pregunta al DNS por el registro MX del dominio de destino.
3. Abre la conexión al puerto 25 de ese servidor, que saluda con `220`.
4. `EHLO`: se presenta; recibe `250`.
5. `MAIL FROM` (quién manda) y `RCPT TO` (para quién es); cada uno recibe `250 OK`.
6. `DATA`: el receptor dice `354` («adelante»), llega el mensaje, que termina con una línea que solo tiene un punto, y el receptor confirma con `250`.
7. `QUIT`. El receptor revisa SPF, DKIM y DMARC y lo deja en el buzón. Si no respondía, el emisor guarda el mensaje en cola y reintenta.

[Ver el flujo en el capítulo 10](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-2)

### POP3

*Post Office Protocol, version 3*, protocolo de oficina de correos, versión 3. Descarga los correos del buzón al equipo y, normalmente, los borra del servidor.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | TCP 110; TCP 995 con cifrado | [RFC 1939](https://www.rfc-editor.org/rfc/rfc1939) | Cuentas de correo antiguas y de pequeñas empresas; explica muchos reclamos de «se me borraron los correos» |

**Flujo principal**

1. El programa se conecta y el servidor saluda con `+OK`.
2. `USER` y `PASS`: el programa se identifica.
3. `STAT` y `LIST`: pregunta cuántos mensajes hay y cuánto pesa cada uno.
4. `RETR`: descarga cada mensaje.
5. `DELE`: marca los descargados para borrarlos.
6. `QUIT`: el servidor borra los marcados y cierra. Desde ahí, el correo vive solo en ese equipo.

[Ver «El mismo correo en dos equipos» en el capítulo 10](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-lab-3)

### IMAP

*Internet Message Access Protocol*, protocolo de acceso a mensajes de Internet. Deja los correos en el servidor y sincroniza carpetas y marcas de leído entre todos los equipos de la persona.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | TCP 143; TCP 993 con cifrado | [RFC 9051](https://www.rfc-editor.org/rfc/rfc9051) (IMAP4rev2) | Correo corporativo en el celular y en la computadora a la vez, y el servicio de correo que algunos operadores dan a sus clientes |

**Flujo principal**

1. El programa se conecta y el servidor saluda.
2. `LOGIN` (o `AUTHENTICATE`): el programa se identifica.
3. `SELECT`: abre una carpeta, por ejemplo la bandeja de entrada.
4. `FETCH`: trae los encabezados y, cuando se abre un mensaje, su contenido.
5. `STORE`: marca el mensaje como leído; el cambio queda en el servidor y lo ven todos los equipos.
6. `IDLE`: espera conectado a que llegue correo nuevo; al final, `LOGOUT`.

[Ver «El mismo correo en dos equipos» en el capítulo 10](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-lab-3)

### FTP

*File Transfer Protocol*, protocolo de transferencia de archivos. Mueve archivos entre dos equipos con dos conexiones, una para las órdenes y otra para los datos, todo en texto plano.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | TCP 21 para el control; para los datos, el 20 en modo activo o el puerto que indique el servidor en modo pasivo | [RFC 959](https://www.rfc-editor.org/rfc/rfc959) | Equipos antiguos que guardan respaldos o bajan firmware; solo dentro de una red de gestión aislada |

**Flujo principal**

1. Por el canal de control (puerto 21), el servidor saluda con `220`.
2. `USER` y `PASS`, respondidos con `331` y `230`: la clave viaja legible.
3. `PASV`: el cliente pide el modo pasivo y el servidor responde `227` con el puerto donde lo espera.
4. El cliente abre el canal de datos hacia ese puerto.
5. `RETR` por el control; el servidor responde `150` y el archivo viaja por el canal de datos.
6. `226` confirma que terminó y `QUIT` cierra la sesión.

[Ver el flujo en el capítulo 10](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-4)

### SFTP

*SSH File Transfer Protocol*, protocolo de transferencia de archivos por SSH. Mueve archivos dentro de una sesión SSH, con una sola conexión cifrada.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | TCP 22, dentro de SSH | Borrador del IETF que nunca llegó a RFC (*SSH File Transfer Protocol*); se apoya en SSH, [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251) a [4254](https://www.rfc-editor.org/rfc/rfc4254) | Respaldos de configuración, archivos de estadísticas y firmware entre servidores y equipos |

**Flujo principal**

1. Se abre una sesión SSH normal: versiones, algoritmos, claves, verificación del equipo y autenticación del usuario.
2. Dentro de esa sesión, el cliente pide el subsistema `sftp`.
3. `INIT` y `VERSION`: cliente y servidor acuerdan la versión.
4. `OPEN`: el cliente abre un archivo.
5. `READ` (o `WRITE`): el archivo viaja en bloques, cada uno con su respuesta.
6. `CLOSE`: cierra el archivo; después se cierra la sesión SSH.

[Ver la sesión SSH que lo lleva, en el capítulo 10](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-6)

## Aplicación: acceso remoto

### SSH

*Secure Shell*, intérprete de órdenes seguro. Abre una consola cifrada en un equipo lejano y comprueba que el equipo es el verdadero antes de entregarle la clave.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | TCP 22 | [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251) a [4254](https://www.rfc-editor.org/rfc/rfc4254) | Administrar routers, OLT, BNG y servidores; también lleva SFTP y NETCONF |

**Flujo principal**

1. Después del saludo TCP, cada lado anuncia su versión (`SSH-2.0`).
2. `KEXINIT`: los dos dicen qué algoritmos conocen.
3. `ECDH_INIT` y `ECDH_REPLY`: intercambian partes públicas para calcular un secreto común; en la respuesta, el equipo manda su llave firmada y el cliente compara la huella con la que tiene anotada.
4. `NEWKEYS`: desde aquí todo va cifrado.
5. `USERAUTH`: el técnico se identifica con su llave o su clave, y recibe `SUCCESS`.
6. `CHANNEL_OPEN`: se abre la consola del equipo.

[Ver el flujo en el capítulo 10](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-diagrama-6)

### Telnet

*Telnet* (nombre propio), protocolo de terminal remota. La consola remota original: hace lo mismo que SSH, pero todo, incluida la clave, viaja en texto plano.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | TCP 23 | [RFC 854](https://www.rfc-editor.org/rfc/rfc854) | En ningún lado, si se puede evitar: un operador lo deja apagado y administra por SSH |

**Flujo principal**

1. El cliente abre una conexión TCP al puerto 23.
2. Los dos negocian opciones de la terminal, como el eco y el tamaño de la pantalla.
3. El equipo pide el usuario y la clave, que viajan tal cual se escriben.
4. Cada orden viaja legible y la respuesta vuelve igual, hasta que la sesión se cierra.

[Ver «Lo que ve un tercero en la red» en el capítulo 10](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html#10-lab-5)

## Aplicación: voz

### SIP

*Session Initiation Protocol*, protocolo de inicio de sesión. Organiza las llamadas: avisa que alguien llama, hace sonar el otro teléfono, sabe cuándo contestó y cuándo cuelga.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | UDP o TCP 5060; TCP 5061 con TLS | [RFC 3261](https://www.rfc-editor.org/rfc/rfc3261) | La línea telefónica de la ONT, el núcleo de voz, las troncales con otros operadores y la voz en 4G y 5G (IMS) |

**Flujo principal**

1. `REGISTER`: el teléfono avisa dónde está; la red lo desafía con `401 Unauthorized` y un número al azar (*nonce*).
2. `REGISTER` con la prueba de que conoce la contraseña, y `200 OK`. Antes de que venza, lo renueva.
3. Para llamar, `INVITE` con la oferta de códecs; el proxy contesta `100 Trying` y reenvía el `INVITE`.
4. `180 Ringing`: el otro teléfono suena.
5. `200 OK` cuando contesta, con su respuesta de códecs, y `ACK` del que llamó: la llamada queda armada.
6. La voz viaja en RTP. Para colgar, `BYE` y `200 OK`.

[Ver el registro en el capítulo 22](https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-diagrama-2) · [la llamada completa en el capítulo 22](https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-diagrama-3)

### SDP

*Session Description Protocol*, protocolo de descripción de sesión. Describe cómo se va a hablar: qué códecs acepta cada lado y a qué dirección y puerto hay que mandarle la voz.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | Sin puerto propio: viaja dentro de los mensajes SIP | [RFC 8866](https://www.rfc-editor.org/rfc/rfc8866); la oferta y respuesta, en el [RFC 3264](https://www.rfc-editor.org/rfc/rfc3264) | Cada llamada de voz; una línea `c=` equivocada explica casi todos los audios en un solo sentido |

**Flujo principal**

1. La oferta viaja dentro del `INVITE`: dirección (`c=`), puerto y códecs en orden de preferencia (`m=`), y qué es cada códec (`a=rtpmap`).
2. El otro lado elige de esa lista lo que también sabe usar y manda su respuesta dentro del `200 OK`.
3. Si no tienen nada en común, la llamada falla con `488 Not Acceptable Here`.
4. Con la respuesta aceptada, cada lado manda la voz en RTP a la dirección y el puerto que el otro indicó.

[Ver el flujo en el capítulo 22](https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-diagrama-3)

### RTP

*Real-time Transport Protocol*, protocolo de transporte en tiempo real; RTCP es *RTP Control Protocol*, protocolo de control de RTP. Lleva la voz o el video en paquetes numerados y con marca de tiempo; su compañero RTCP informa la calidad.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación, sobre UDP | UDP, en los puertos que se acuerdan en SDP para cada llamada; RTCP usa el siguiente | [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550) (RTP y RTCP) | La voz de cada llamada; los informes de RTCP alimentan el monitoreo de calidad de voz |

**Flujo principal**

1. Con la llamada armada por SIP, cada teléfono empieza a mandar paquetes RTP, típicamente uno cada 20 milisegundos de voz.
2. Cada paquete lleva un número de secuencia, una marca de tiempo y el tipo de códec.
3. El que recibe los acomoda en un pequeño depósito (*jitter buffer*) y los reproduce a ritmo parejo; lo perdido no se reenvía.
4. Cada pocos segundos, cada lado manda un informe RTCP con pérdidas, jitter y tiempo de ida y vuelta.
5. El flujo se detiene cuando SIP cierra la llamada con `BYE`.

[Ver el flujo en el capítulo 22](https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-diagrama-3)

## Aplicación: acceso del cliente y gestión

### RADIUS

*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios. El portero de la red le pregunta a este servidor si un cliente puede entrar y con qué plan, y le informa cuánto usó.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | UDP 1812 (autenticación), 1813 (contabilidad) y 3799 (CoA y desconexión) | [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865), [RFC 2866](https://www.rfc-editor.org/rfc/rfc2866) (contabilidad) y [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176) (CoA) | Entre el BNG y el servidor AAA: cada sesión de cliente, cada cambio de plan, cada corte y reconexión |

**Flujo principal**

1. `Access-Request`: el BNG pregunta por el cliente, con su usuario o con el puerto por el que entró.
2. `Access-Accept` con el perfil de velocidad, o `Access-Reject` si no corresponde.
3. `Accounting-Request` de inicio (*Start*), confirmado por el servidor.
4. Actualizaciones periódicas (*Interim-Update*), cada una confirmada.
5. Al terminar la sesión, `Accounting-Request` de fin (*Stop*) con el tiempo y los datos usados.
6. Para cambiar el plan sin cortar: `CoA-Request` del servidor al BNG, que responde `CoA-ACK` o `CoA-NAK`; como plan B, `Disconnect-Request`.

[Ver el flujo en el capítulo 20](https://aaramirez.github.io/telco/20-aaa-y-radius.html#20-diagrama-3) · [el cambio de plan con CoA, en el capítulo 20](https://aaramirez.github.io/telco/20-aaa-y-radius.html#20-diagrama-4)

### SNMP

*Simple Network Management Protocol*, protocolo simple de gestión de red. Permite que un sistema de monitoreo le pregunte números a cada equipo y que el equipo avise cuando algo pasa.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | UDP 161 (el agente escucha) y UDP 162 (el gestor recibe los avisos) | [RFC 3411](https://www.rfc-editor.org/rfc/rfc3411) a [3418](https://www.rfc-editor.org/rfc/rfc3418) (SNMPv3) | El NMS consulta tráfico, estado y temperatura de OLT, routers, switches y sistemas de energía |

**Flujo principal**

1. `GET`: el gestor pide el valor de un dato (un OID) y el agente responde (`Response`).
2. `GETNEXT`, repetido: el gestor recorre una tabla fila por fila (*walk*). SNMPv2 agregó `GETBULK`, que trae muchas filas de una vez.
3. `SET`: el gestor cambia un valor; poco usado.
4. `TRAP`: el agente avisa por su cuenta, sin esperar respuesta.
5. `INFORM`: un aviso igual, pero que el gestor confirma; si no llega la confirmación, el agente lo repite.

[Ver el flujo en el capítulo 27](https://aaramirez.github.io/telco/27-gestion-de-red.html#27-diagrama-2)

### Syslog

De *system log*, registro del sistema. Cada equipo escribe un diario de eventos y manda cada línea a un servidor central.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | UDP 514 (también puede ir por TCP, y por TLS en el 6514) | [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424) (formato) y [RFC 5426](https://www.rfc-editor.org/rfc/rfc5426) (sobre UDP) | Fallas, cambios de configuración y accesos de todos los equipos de red, reunidos para el NOC y para seguridad |

**Flujo principal**

1. Algo pasa en el equipo: entra un usuario, se cae un vecino, una ONT pierde la señal.
2. El equipo arma una línea con la severidad (de 0, emergencia, a 7, depuración), la hora, su nombre y el mensaje.
3. La manda al servidor central, sin esperar respuesta.
4. El servidor la guarda, la filtra por severidad y, si coincide con una regla, dispara una alerta.

Syslog no tiene un diagrama de flujo propio porque es un solo mensaje de ida. [Ver dónde encaja, junto a SNMP y NETCONF, en el capítulo 27](https://aaramirez.github.io/telco/27-gestion-de-red.html#27-diagrama-6)

### NETCONF

*Network Configuration Protocol*, protocolo de configuración de red. Configura equipos desde un programa, con un borrador que se valida y se aplica todo junto o nada.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | Dentro de SSH, TCP 830 | [RFC 6241](https://www.rfc-editor.org/rfc/rfc6241) y [RFC 6242](https://www.rfc-editor.org/rfc/rfc6242) (sobre SSH); modelos en YANG, [RFC 7950](https://www.rfc-editor.org/rfc/rfc7950) | Automatización de routers, OLT y BNG de distintos fabricantes |

**Flujo principal**

1. `hello`: el programa y el equipo se cuentan qué saben hacer.
2. `lock`: el programa bloquea la configuración para que nadie más la toque.
3. `edit-config`: escribe el cambio en la configuración candidata, el borrador.
4. `validate`: el equipo revisa el borrador; si falla, `discard-changes` y todo queda como estaba.
5. `commit`: aplica el cambio de una sola vez.
6. `unlock` y `close-session`.

[Ver el flujo en el capítulo 30](https://aaramirez.github.io/telco/30-automatizacion-de-red.html#30-diagrama-7)

### TR-069

*Technical Report 069* del Broadband Forum (informe técnico 069); su protocolo se llama CWMP, *CPE WAN Management Protocol*, protocolo de gestión del equipo del cliente desde la red del operador. El servidor de gestión del operador (el ACS) configura los equipos de la casa, pero la conversación siempre la empieza el equipo.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | HTTPS sobre TCP hacia el ACS; el despertador llega al equipo en TCP 7547 | Broadband Forum TR-069 (CWMP), con el modelo de datos TR-181 | Wi-Fi, firmware, diagnósticos y configuración inicial de ONT y routers de cliente |

**Flujo principal**

1. Opcional: `Connection Request`, el despertador del ACS hacia el equipo, que solo dice «llámame».
2. `Inform`: el equipo abre la sesión, dice quién es y por qué llama (por ejemplo, `6 CONNECTION REQUEST` o `2 PERIODIC`).
3. `InformResponse`: el ACS acusa recibo.
4. Un `POST` vacío del equipo: «¿tienes órdenes?».
5. `SetParameterValues` (o `GetParameterValues`, `Download`, `Reboot`…), cada orden con su respuesta.
6. Un `HTTP 204` vacío del ACS cierra la sesión.

[Ver el flujo en el capítulo 28](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html#28-diagrama-5) · [el cambio de clave Wi-Fi, en el capítulo 41](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html#41-diagrama-4)

### TR-369 (USP)

*Technical Report 369* del Broadband Forum; USP es *User Services Platform*, plataforma de servicios al usuario. El sucesor de TR-069: el equipo queda conectado todo el tiempo a un intermediario de mensajes, así que las órdenes y los avisos llegan al instante.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Aplicación | MQTT o WebSocket sobre TCP, cifrados con TLS (MQTT con TLS suele usar el 8883) | Broadband Forum TR-369, con el modelo de datos TR-181 | La app del cliente que cambia el Wi-Fi al instante, mesh y avisos en tiempo real; convive con TR-069 durante la migración |

**Flujo principal**

1. Al encenderse, la ONT abre una conexión permanente con el intermediario y se suscribe a su buzón.
2. El controlador USP publica un mensaje `Set` para ese equipo.
3. El intermediario se lo entrega al instante, sin despertador ni sesión que abrir.
4. La ONT aplica el cambio y responde `SetResp`, que vuelve al controlador por el mismo camino.
5. Cuando algo cambia en la casa, la ONT avisa por su cuenta con un `Notify`.

[Ver el flujo en el capítulo 41](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html#41-diagrama-7)

## Transporte

### TCP

*Transmission Control Protocol*, protocolo de control de transmisión. La carta certificada de Internet: garantiza que lo enviado llegue completo, en orden y sin errores.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Transporte | Dentro de IP (protocolo 6); los puertos identifican a cada programa | [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) | La web, el correo, las API, SSH, BGP y casi toda la gestión |

**Flujo principal**

1. `SYN`: «¿hablamos?, yo cuento desde este número».
2. `SYN-ACK`: «sí, y yo cuento desde este otro».
3. `ACK`: «empecemos». El saludo cuesta una ida y vuelta.
4. Datos numerados por byte; el que recibe acusa (`ACK`) hasta dónde tiene todo. Si algo falta, el que envía lo reenvía.
5. Cierre: `FIN` y `ACK` en cada sentido.

[Ver el flujo en el capítulo 07](https://aaramirez.github.io/telco/07-transporte.html#07-diagrama-4)

### UDP

*User Datagram Protocol*, protocolo de datagramas de usuario. La postal: manda cada mensaje suelto, sin saludo, sin acuse y sin reenvío.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Transporte | Dentro de IP (protocolo 17); los puertos identifican a cada programa | [RFC 768](https://www.rfc-editor.org/rfc/rfc768) | DNS, DHCP, NTP, RADIUS, SNMP, Syslog, la voz (RTP), la TV multicast y QUIC |

**Flujo principal**

1. El programa entrega sus datos; UDP les pone los dos puertos, la longitud y una suma de control (8 bytes en total).
2. El datagrama sale, sin saludo previo.
3. Si la aplicación espera respuesta, la respuesta es otro datagrama suelto. Si algo se pierde, es la aplicación la que decide si pregunta de nuevo.

UDP no tiene conversación propia que dibujar. [Ver su cabecera frente a la de TCP en el capítulo 07](https://aaramirez.github.io/telco/07-transporte.html#07-diagrama-5)

### QUIC

*QUIC* (nombre propio, no una sigla), protocolo de transporte cifrado sobre UDP. Hace el trabajo de TCP y de TLS a la vez, dentro de UDP, y abre una conexión segura en una sola ida y vuelta.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Transporte | Dentro de UDP, normalmente el puerto 443 | [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000); su uso de TLS, en el [RFC 9001](https://www.rfc-editor.org/rfc/rfc9001) | Buena parte del tráfico de video y de las grandes plataformas (HTTP/3); el operador ya no puede medir su calidad mirando los acuses |

**Flujo principal**

1. `Initial` con `ClientHello`: el saludo de transporte y el de cifrado van juntos.
2. `ServerHello`: el servidor responde con su parte, su certificado y su confirmación.
3. `Finished` junto con el primer pedido (`GET`).
4. Llega la respuesta: la página está lista en dos idas y vueltas, contra tres de TCP más TLS.
5. Si el celular ya conocía al servidor, puede mandar el pedido en el primer paquete (0-RTT).

[Ver el flujo en el capítulo 07](https://aaramirez.github.io/telco/07-transporte.html#07-diagrama-6)

## Red

### IP

*Internet Protocol*, protocolo de Internet. Pone en cada paquete la dirección de origen y la de destino, para que los routers lo lleven de red en red hasta su destino.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Red | Sobre la capa de enlace; no usa puertos | [RFC 791](https://www.rfc-editor.org/rfc/rfc791) (IPv4) y [RFC 8200](https://www.rfc-editor.org/rfc/rfc8200) (IPv6) | Todo: las direcciones de los clientes, los pools, el CGNAT, la red de gestión y el core |

**Flujo principal**

1. El equipo arma el paquete con su dirección, la de destino, el TTL y el protocolo que va adentro (TCP, UDP o ICMP).
2. Si el destino está en su misma red, se lo entrega directo; si no, se lo manda a la puerta de enlace (para eso averigua su MAC con ARP).
3. Cada router resta 1 al TTL, busca el destino en su tabla de rutas (gana el prefijo más específico) y lo pasa al siguiente.
4. El destino recibe el paquete y, según el campo de protocolo, se lo entrega a TCP, a UDP o a ICMP.

IP no conversa: cada paquete viaja solo. [Ver el paquete IP campo por campo en el capítulo 05](https://aaramirez.github.io/telco/05-ip.html#05-diagrama-8)

### ICMP

*Internet Control Message Protocol*, protocolo de mensajes de control de Internet. El sistema de avisos de la red: «no hay ruta», «se acabó el tiempo de vida», «¿estás ahí?».

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Red | Dentro de IP (protocolo 1); ICMPv6 es el protocolo 58 | [RFC 792](https://www.rfc-editor.org/rfc/rfc792); ICMPv6, [RFC 4443](https://www.rfc-editor.org/rfc/rfc4443) | `ping` y `traceroute` en cada diagnóstico; en IPv6 lleva además el descubrimiento de vecinos |

**Flujo principal**

1. `ping`: eco (*Echo Request*) de ida y respuesta de eco (*Echo Reply*) de vuelta, con su tiempo.
2. `traceroute`: una sonda con TTL 1 muere en el primer router, que avisa «tiempo excedido» y revela su dirección.
3. Otra con TTL 2 muere en el segundo router, y así, subiendo de a uno.
4. La sonda que llega al destino recibe su respuesta y termina la lista.
5. Cuando no hay camino, un router o el destino avisan «destino inalcanzable».

[Ver el flujo en el capítulo 06](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-10) · [el descubrimiento de vecinos de IPv6, en el capítulo 05](https://aaramirez.github.io/telco/05-ip.html#05-diagrama-15)

### OSPF

*Open Shortest Path First*, abrir primero el camino más corto. Hace que todos los routers de una red compartan el mismo mapa y calculen sobre él el camino más corto.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Red | Dentro de IP (protocolo 89), sin TCP ni UDP | [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328) (OSPFv2); para IPv6, OSPFv3 en el [RFC 5340](https://www.rfc-editor.org/rfc/rfc5340) | Routing interno de operadores medianos y de empresas |

**Flujo principal**

1. `Hello` en cada enlace, cada 10 segundos, hasta que los dos vecinos se ven.
2. `DBD`: cada uno describe qué tiene en su base de datos.
3. `LSR`: piden las piezas del mapa que les faltan.
4. `LSU`: se las mandan (cada pieza es un LSA).
5. `LSAck`: confirman que las recibieron.
6. Con el mapa completo, cada uno corre Dijkstra y llena su tabla de rutas. Los `Hello` siguen como latido: si faltan cuatro seguidos (40 segundos), el vecino se da por caído.

[Ver el flujo en el capítulo 06](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-2)

### IS-IS

*Intermediate System to Intermediate System*, de sistema intermedio a sistema intermedio. El primo de OSPF que prefieren los operadores grandes: el mismo plan de mapa compartido, pero viajando sin IP.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Red (viaja directo sobre la capa de enlace) | Sin IP ni puertos | ISO/IEC 10589; para IP, [RFC 1195](https://www.rfc-editor.org/rfc/rfc1195) | Routing interno del core de muchos operadores, junto con MPLS |

**Flujo principal**

1. `IIH`: los vecinos se saludan hasta verse los dos.
2. `LSP`: cada router inunda su pieza del mapa por toda la red.
3. `CSNP`: cada tanto, un índice de todo lo que se tiene, para comparar.
4. `PSNP`: quien nota que le falta algo lo pide, y recibe el `LSP` que faltaba.
5. Con el mapa completo, cada uno calcula sus rutas.

[Ver el flujo en el capítulo 06](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-9)

### BGP

*Border Gateway Protocol*, protocolo de pasarela de frontera. El protocolo que mantiene unido a Internet: cada operador les dice a sus vecinos qué bloques de direcciones puede alcanzar.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Red (viaja como una aplicación sobre TCP) | TCP 179 | [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271) | Tránsito y peering con otros operadores, IXP y CDN; también reparte las rutas de las VPN de empresas dentro del core |

**Flujo principal**

1. Los routers de borde abren una conexión TCP al puerto 179.
2. `OPEN`: cada uno se presenta con su número de sistema autónomo (AS).
3. `KEEPALIVE`: confirman la sesión y la mantienen viva.
4. `UPDATE`: se anuncian bloques de direcciones con su `AS_PATH`, la lista de AS por los que pasa el camino.
5. `UPDATE` de retiro cuando un bloque deja de ser alcanzable.
6. `NOTIFICATION` ante un error: la sesión se cierra y se borran sus rutas.

[Ver el flujo en el capítulo 06](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-4)

### MPLS

*Multiprotocol Label Switching*, conmutación de etiquetas multiprotocolo. En el core, el router de entrada le pega a cada paquete una etiqueta corta y los del medio solo leen esa etiqueta, sin mirar la dirección IP.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Entre la red y el enlace (la «capa 2,5») | Una etiqueta entre la cabecera de la trama y el paquete IP | [RFC 3031](https://www.rfc-editor.org/rfc/rfc3031) (arquitectura) y [RFC 3032](https://www.rfc-editor.org/rfc/rfc3032) (etiquetas) | El core del operador, las VPN de capa 2 y de capa 3 para empresas y los caminos de respaldo |

**Flujo principal**

1. El PE de entrada mira la dirección IP de destino una sola vez y le pone una etiqueta.
2. Cada router P busca la etiqueta en su tabla, la cambia por la del siguiente tramo y pasa el paquete.
3. El PE de salida quita la etiqueta y entrega el paquete IP intacto.

[Ver el flujo en el capítulo 21](https://aaramirez.github.io/telco/21-el-core-del-operador.html#21-diagrama-2)

### IGMP

*Internet Group Management Protocol*, protocolo de gestión de grupos de Internet. Con él, el decodificador levanta la mano para recibir un canal de TV multicast y avisa cuando lo deja.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Red | Dentro de IP (protocolo 2) | [RFC 3376](https://www.rfc-editor.org/rfc/rfc3376) (IGMPv3); el snooping se describe en el [RFC 4541](https://www.rfc-editor.org/rfc/rfc4541) | La TV por IP: el decodificador le habla a la OLT, que hace snooping o proxy, y el core reparte el canal con PIM |

**Flujo principal**

1. `Report` (*join*): el decodificador pide el grupo del canal.
2. Si nadie en esa zona lo estaba viendo, la OLT lo pide hacia arriba y el router lo trae desde la cabecera con `PIM Join`.
3. El canal baja como video sobre UDP multicast.
4. `Query`: cada tanto, la red pregunta quién sigue mirando; los que siguen responden con un `Report`.
5. `Leave`: al cambiar de canal, el decodificador avisa que se va.
6. La OLT pregunta si queda alguien; si nadie responde, deja de mandar el canal y hacia arriba se poda la rama (`PIM Prune`).

[Ver el flujo en el capítulo 23](https://aaramirez.github.io/telco/23-television-por-ip.html#23-diagrama-2)

### IPsec

*Internet Protocol Security*, seguridad del protocolo de Internet. Une dos sedes por Internet con un túnel cifrado: cada paquete viaja dentro de otro, que nadie puede leer ni alterar.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Red | Los datos en ESP, dentro de IP (protocolo 50); la negociación IKE, por UDP 500 (y 4500 si hay NAT en el camino) | [RFC 4301](https://www.rfc-editor.org/rfc/rfc4301) (arquitectura), [RFC 4303](https://www.rfc-editor.org/rfc/rfc4303) (ESP) y [RFC 7296](https://www.rfc-editor.org/rfc/rfc7296) (IKEv2) | VPN de empresas sobre Internet, acceso remoto y enlaces de gestión que cruzan redes de terceros |

**Flujo principal**

1. `IKE_SA_INIT`, ida y vuelta: propuestas de cifrado y las dos mitades del cálculo Diffie-Hellman; la clave nunca viaja.
2. `IKE_AUTH`, ida y vuelta, ya cifrado: cada lado demuestra quién es y acuerdan qué tráfico va por el túnel.
3. `ESP`: los datos viajan cifrados y firmados.
4. `CREATE_CHILD_SA` para renovar las claves e `INFORMATIONAL` para comprobar que el otro sigue vivo.

[Ver el flujo en el capítulo 21](https://aaramirez.github.io/telco/21-el-core-del-operador.html#21-diagrama-4)

## Enlace

### Wi-Fi 802.11 y WPA

Wi-Fi es el nombre comercial de las redes locales inalámbricas (*wireless LAN*) de la norma IEEE 802.11; WPA es *Wi-Fi Protected Access*, acceso protegido Wi-Fi. Conecta los equipos de la casa por radio; WPA2 y WPA3 cifran esa conexión con claves nuevas para cada equipo.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Enlace y física | Tramas de radio en 2,4, 5 y 6 GHz; sin IP hasta el final del flujo | IEEE 802.11 (la seguridad, en 802.11i); certificaciones WPA2 y WPA3 de la Wi-Fi Alliance | El router o la ONT con Wi-Fi de cada cliente, los sistemas mesh y buena parte de los reclamos de «Internet lento» |

**Flujo principal**

1. `Beacon`: el router anuncia su red unas diez veces por segundo; el celular también puede preguntar con `Probe Request` y recibir `Probe Response`.
2. `Authentication`, ida y vuelta (con WPA3, aquí ocurre el intercambio SAE).
3. `Association Request` y `Association Response`: el celular cuenta qué sabe hacer y queda asociado.
4. Saludo de cuatro pasos: con la clave maestra que derivan de la contraseña, fabrican una clave solo para esta conexión, y el router entrega la del grupo.
5. Ya cifrado, el celular pide su dirección con DHCP.

[Ver el flujo en el capítulo 25](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-diagrama-4)

### ARP

*Address Resolution Protocol*, protocolo de resolución de direcciones. Averigua la dirección MAC que corresponde a una dirección IP de la misma red local.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Enlace (al servicio de la red) | Directo sobre Ethernet, sin IP | [RFC 826](https://www.rfc-editor.org/rfc/rfc826) | Cada equipo con IPv4 de la casa y del operador; en IPv6 lo reemplaza el descubrimiento de vecinos |

**Flujo principal**

1. `ARP Request` en difusión: «¿quién tiene la `192.168.1.1`? Avísale a `192.168.1.10`».
2. `ARP Reply`, directo al que preguntó: «soy yo, mi MAC es esta».
3. El que preguntó anota el par IP-MAC en su tabla ARP por unos minutos.
4. Manda el paquete IP dentro de una trama dirigida a esa MAC.

[Ver el flujo en el capítulo 05](https://aaramirez.github.io/telco/05-ip.html#05-diagrama-6)

### PPPoE

*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet. Abre una sesión con usuario y clave entre el equipo del cliente y el BNG, como en los tiempos del módem telefónico.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Enlace | Directo sobre Ethernet, sin IP | [RFC 2516](https://www.rfc-editor.org/rfc/rfc2516); PPP, [RFC 1661](https://www.rfc-editor.org/rfc/rfc1661) | La sesión de Internet de cada cliente en los operadores que identifican por usuario y clave |

**Flujo principal**

1. Descubrimiento: `PADI` (la ONT busca un BNG), `PADO` (oferta), `PADR` (pedido) y `PADS` (número de sesión).
2. `LCP`: acuerdan las reglas del enlace, como el tamaño máximo del paquete.
3. Autenticación con `CHAP`: el BNG consulta a RADIUS (`Access-Request` y `Access-Accept`) y responde `CHAP Success`.
4. `IPCP`: el BNG le entrega la dirección IP y los DNS.
5. El BNG avisa a RADIUS el inicio de la sesión (`Accounting Start`). Para cerrarla, `PADT`.

[Ver el flujo en el capítulo 19](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html#19-diagrama-3)

### PLOAM

*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física. El canal de mensajes básicos entre la OLT y cada ONT: encontrar equipos nuevos, darles un número y medir a qué distancia están.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Enlace (dentro de la PON) | Dentro de la PON, sin IP | ITU-T G.984.3 (GPON) y G.9807.1 (XGS-PON) | La activación de cada ONT y la vida diaria de la PON: turnos, distancias y avisos básicos |

**Flujo principal**

1. La ONT se sincroniza con la luz de bajada y espera en silencio.
2. La OLT abre una ventana de silencio y pide números de serie de equipos nuevos.
3. `Serial_Number_ONU`: la ONT responde con su número de serie.
4. `Assign_ONU-ID`: la OLT le da un identificador corto.
5. Medición de distancia (*ranging*): la OLT pide una respuesta, mide cuánto tarda y le manda el retardo de compensación (`Ranging_Time`).
6. La OLT revisa si ese número de serie está autorizado; si lo está, sigue la configuración por OMCI.

[Ver el flujo en el capítulo 18](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-3)

### OMCI

*ONU Management and Control Interface*, interfaz de gestión y control de la ONU (*Optical Network Unit*, unidad de red óptica, el nombre que la norma le da a la ONT). El idioma con que la OLT configura cada ONT por dentro: servicios, canales, VLAN y perfiles, sin usar IP.

| Capa | Transporte y puerto | Norma | Dónde se usa en un telco |
|---|---|---|---|
| Enlace (dentro de la PON) | Un canal reservado para cada ONT dentro de la PON, sin IP | ITU-T G.988 | La configuración óptica de cada ONT desde el gestor de OLT, y el arranque que le entrega la dirección del ACS (TR-142) |

**Flujo principal**

1. Con la ONT autorizada por PLOAM, la OLT abre su canal OMCI.
2. La OLT crea las entidades de la ONT: contenedores de subida (T-CONT), puertos GEM y VLAN.
3. Les asigna los perfiles de velocidad y, si corresponde, la conexión IP de gestión y la dirección del ACS.
4. La ONT queda operativa; desde ahí la OLT puede consultar sus entidades y la ONT le avisa sus alarmas.

[Ver el flujo en el capítulo 18](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-3) · [los dos caminos de gestión, en el capítulo 28](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html#28-diagrama-6)

## Física

La capa física no tiene fichas: no hay mensajes ni conversación, solo la forma de mover los bits. En el Wi-Fi son ondas de radio definidas en la misma norma 802.11; en la PON, colores de luz y niveles de potencia definidos por la ITU-T (G.984.2 para GPON, G.9807.1 para XGS-PON); en la fibra, el vidrio mismo (G.652 y G.657); y en el cable de red, señales eléctricas de la norma IEEE 802.3. Los capítulos 2, 17 y 18 cuentan cómo funcionan, y el capítulo 13, cómo se mide la potencia que llega a una ONT.
