---
titulo: "Voz sobre IP: SIP, RTP y la telefonía del operador"
curso: "Cómo funciona un telco"
posicion: "Capítulo 22 de 49"
url: https://aaramirez.github.io/telco/22-voz-sobre-ip.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Voz sobre IP: SIP, RTP y la telefonía del operador

*La telefonía de hoy es una aplicación más sobre la red IP: un protocolo (SIP) prepara, controla y termina la llamada, otro (RTP) lleva la voz en paquetes pequeños, y el operador agrega lo que hace que siga siendo un servicio telefónico (números, interconexión con otras redes, emergencias y portabilidad).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/22-voz-sobre-ip.html.

> **Imagínalo así.** Organizar una reunión: primero las invitaciones, las confirmaciones y el acuerdo de en qué idioma se va a hablar; después, la conversación en sí; y una recepción que sabe en qué oficina está cada persona hoy.

## De la central telefónica a la voz por IP

Durante cien años, una llamada telefónica fue un **circuito** (*circuit*): al marcar, las centrales unían cables y **conmutadores** (*switches*) hasta formar un camino exclusivo entre los dos teléfonos, y ese camino quedaba reservado mientras durara la conversación, aunque nadie hablara. Cada llamada ocupaba un canal fijo de 64 kilobits por segundo (kbit/s), hablaran o callaran.

La **voz sobre IP** (VoIP, *Voice over Internet Protocol*) cambia esa idea de raíz. La voz se corta en pedacitos de 20 milisegundos, cada pedacito viaja en un **paquete** IP (*IP packet*), un bloque de datos con su dirección de origen y de destino, como cualquier otro dato, y del otro lado se vuelven a juntar. No hay camino reservado: los paquetes de voz comparten la red con el video, el correo y las páginas web. Es más barato y flexible, pero obliga a cuidar algo que el circuito daba gratis: que los paquetes lleguen a tiempo y en orden.

Hoy casi toda la telefonía es IP por dentro, incluso cuando el cliente usa un teléfono de los de siempre. En una red de fibra, el teléfono se enchufa a la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de la casa, y la ONT convierte la voz en paquetes. Para el operador, la voz es una aplicación más que viaja por su red, como muestra el mapa de abajo.

*Diagrama: **Dónde estamos.** La voz sobre IP vive en las capas de aplicación (*application layer*), donde se organiza la llamada, y de transporte (*transport layer*), donde viaja la voz. Recorre el tramo que va de la ONT del cliente al núcleo de voz del operador y, desde ahí, a otras redes telefónicas.* ([ver el diagrama](https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-diagrama-1))

## SIP: el protocolo que arma la llamada

Una llamada tiene dos partes muy distintas. Una es la **organización**: avisar que alguien llama, hacer sonar el otro teléfono, saber si contestó y avisar cuando cuelga. La otra es la **conversación**: la voz misma. En VoIP cada parte tiene su protocolo.

La organización la hace **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión). SIP se parece mucho a **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), el protocolo de la web: son mensajes de texto que se pueden leer, con un pedido de un lado y una respuesta numerada del otro. Los pedidos se llaman **métodos** (*methods*) y los principales son pocos:

- `REGISTER`: «estoy aquí, este es mi número».
- `INVITE`: «quiero llamarte».
- `ACK`: «recibí tu respuesta, empecemos».
- `BYE`: «cuelgo».
- `CANCEL`: «me arrepentí antes de que contestaras».

Las respuestas usan códigos de tres cifras, igual que la web. Los que empiezan con 1 son avisos de que algo está en curso (`100 Trying`, «lo estoy intentando»; `180 Ringing`, «está sonando»). Los que empiezan con 2 son éxitos (`200 OK`). Los 4xx son errores del que llama (`404 Not Found`, número inexistente; `486 Busy Here`, ocupado; `401 Unauthorized`, falta identificarse) y los 5xx, fallas de la red.

En SIP cada teléfono es un **agente de usuario** (*user agent*) y tiene una dirección parecida a un correo: `sip:+525555550123@voz.ejemplo.com`. Entre los teléfonos trabajan **servidores** (*servers*) que reciben y reenvían los mensajes: el **registrador** (*registrar*), que lleva la lista de quién está conectado y dónde, y el **proxy** (intermediario), que encamina cada llamada hacia su destino. En la red de un operador, esos servidores forman el **núcleo de voz** (*voice core*).

### Práctica (en la terminal): Busca en el DNS dónde atiende un servicio SIP

Para saber a qué servidor mandar un `REGISTER` o un `INVITE`, un teléfono SIP le pregunta al **DNS** (*Domain Name System*, el sistema que traduce nombres a direcciones) por un **registro SRV** (*service record*, registro de servicio), que dice qué servidor atiende un servicio y en qué **puerto** (*port*, el número que identifica la conversación dentro de una dirección). Prueba con linphone.org, un servicio público y gratuito de voz por SIP:

```
# Windows
nslookup -type=SRV _sip._udp.linphone.org

# macOS y Linux
dig SRV _sip._udp.linphone.org +short
```

1. Anota el nombre del servidor y el puerto. En Windows aparecen como `svr hostname` y `port`; en macOS y Linux, la línea trae cuatro datos: prioridad, peso, puerto y servidor.
2. Repite la consulta cambiando `_sip._udp` por `_sips._tcp`, la variante cifrada, y compara el puerto.

**Qué observar:** SIP sin cifrar atiende en el puerto 5060 y la variante cifrada, en el 5061. La prioridad y el peso sirven para que un servicio grande reparta los teléfonos entre varios servidores y tenga respaldo. Solo estás consultando el DNS: no te conectas al servidor de voz.

## Registrarse: cómo la red sabe dónde está tu teléfono (REGISTER)

Antes de poder recibir llamadas, el teléfono tiene que avisar dónde está. Es como llegar a una oficina y pasar por recepción: «soy Ana, hoy estoy en la sala 3». Así, cuando alguien pregunte por Ana, la recepcionista sabe a dónde mandarlo.

El teléfono manda un `REGISTER` al registrador con su número y su **dirección IP** (*IP address*, el número que identifica al equipo en la red) actual. Pero la red no le cree a cualquiera: responde con un **desafío** (*challenge*, `401 Unauthorized`) que trae un número al azar, llamado *nonce* (número de un solo uso). El teléfono mezcla ese número con su contraseña mediante una función matemática de un solo sentido (un *hash*) y devuelve el resultado. El registrador hace la misma cuenta con la contraseña que tiene guardada; si coinciden, contesta `200 OK`. La contraseña nunca viaja por la red, y como el nonce cambia cada vez, copiar la respuesta no sirve para entrar después.

El registro no es para siempre: dura un tiempo pactado (por ejemplo, una hora) y el teléfono lo renueva antes de que venza. Si deja de renovarlo, porque se cortó la fibra o se reinició la ONT, la red lo da por desconectado y las llamadas entrantes no lo encuentran.

*Diagrama: **El registro SIP.** El teléfono pide registrarse, la red lo desafía con un número al azar, el teléfono responde con la prueba de que conoce la contraseña y la red confirma el registro por un tiempo limitado. Antes de que venza, el teléfono lo renueva. Las flechas son mensajes SIP (capa de aplicación) y el tiempo corre hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-diagrama-2))

## Una llamada de punta a punta: INVITE, «sonando», contestar, confirmar y colgar

Ana llama a Beto. Los dos están registrados, así que el núcleo de voz sabe dónde encontrar a cada uno. La llamada se arma con una secuencia de mensajes que conviene conocer de memoria, porque es la que se mira cuando algo falla:

1. El teléfono de Ana manda un `INVITE` al proxy con el número de Beto y una propuesta de cómo hablar (los **códecs** que sabe usar, de *coder-decoder*: las recetas para convertir la voz en datos).
2. El proxy contesta de inmediato `100 Trying` para que el teléfono de Ana no repita el pedido.
3. El proxy busca dónde está registrado Beto y le reenvía el `INVITE`.
4. El teléfono de Beto empieza a sonar y avisa con `180 Ringing`; Ana escucha el tono de llamada.
5. Beto contesta. Su teléfono manda `200 OK` con su respuesta sobre cómo hablar.
6. El teléfono de Ana confirma con `ACK`. Este paso de tres mensajes (`INVITE`, `200 OK`, `ACK`) es el saludo que deja la llamada armada.
7. Empieza la conversación: la voz viaja en paquetes **RTP** (*Real-time Transport Protocol*, protocolo de transporte en tiempo real) en los dos sentidos, normalmente por un camino distinto del de SIP.
8. Cuando uno cuelga, su teléfono manda `BYE` y el otro responde `200 OK`. El núcleo de voz anota la duración para la factura.

*Diagrama: **Una llamada completa.** Arriba, la señalización (*signaling*) SIP que arma la llamada: invitación, «lo intento», «está sonando», contestación y confirmación. En el medio, la voz en paquetes RTP en ambos sentidos. Abajo, el `BYE` que la termina. Las flechas rosadas son SIP (aplicación) y las moradas, la voz sobre UDP (transporte).* ([ver el diagrama](https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-diagrama-3))

Ese `ACK` parece un detalle, pero no lo es. Si el `200 OK` de Beto no recibe su `ACK`, su teléfono lo repite una y otra vez y, a los 32 segundos, se rinde y corta. De ahí sale uno de los reclamos más típicos de la voz: «la llamada se corta a los 30 segundos». Casi siempre es un `ACK` que se perdió en un equipo intermedio, como un **router** (enrutador) con **NAT** (*Network Address Translation*, traducción de direcciones de red) que no sabe dónde entregarlo.

## SDP: ponerse de acuerdo en el códec

Dentro del `INVITE` y del `200 OK` viaja un segundo lenguaje, **SDP** (*Session Description Protocol*, protocolo de descripción de sesión). Es la parte de la invitación que dice «hablemos en español o en inglés»: qué códecs acepta cada lado, a qué dirección IP y a qué puerto hay que mandarle la voz.

El mecanismo se llama **oferta y respuesta** (*offer/answer*). Ana ofrece una lista ordenada por preferencia; Beto elige de esa lista lo que también sabe usar y responde. Una oferta real se ve así (G.711 y G.729 son dos códecs que se presentan más abajo; **PCMA** es el nombre corto que SDP le da a G.711 en su variante «ley A»):

| Línea SDP | Qué dice |
|---|---|
| `c=IN IP4 192.0.2.20` | Mándame la voz a esta dirección IP |
| `m=audio 40000 RTP/AVP 8 0 18` | Recibo audio en el puerto 40000 y acepto los códecs 8, 0 y 18 |
| `a=rtpmap:8 PCMA/8000` | El 8 es G.711 (ley A), muestreado 8.000 veces por segundo |
| `a=rtpmap:18 G729/8000` | El 18 es G.729 |

Si las listas no tienen nada en común, la llamada falla con un error `488 Not Acceptable Here`. Y si la dirección de la línea `c=` está equivocada, la llamada se arma, suena y se contesta, pero la voz va a parar a otro lado. Ese detalle explica casi todos los problemas de audio en un solo sentido, como veremos con el NAT.

## RTP y RTCP: la voz en paquetes y su informe de calidad

Con la llamada armada, la voz viaja en **RTP**, que va encima de **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario), un transporte que manda sin confirmar. Se usa UDP y no **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión), que confirma y reenvía lo perdido, porque en una conversación no sirve reenviar lo que se perdió: un pedacito de voz que llega medio segundo tarde ya no se puede reproducir. Es mejor un pequeño hueco que una pausa.

Cada paquete RTP lleva tres datos que hacen posible la magia:

- Un **número de secuencia** (*sequence number*), para detectar paquetes perdidos o desordenados.
- Una **marca de tiempo** (*timestamp*), para reproducir cada pedacito en su momento exacto.
- El **tipo de contenido** (*payload type*), que dice con qué códec está codificada la voz.

Los paquetes no llegan con un ritmo perfecto: uno tarda 30 milisegundos, el siguiente 45, el otro 28. Esa variación se llama **jitter** (variación del retardo). Para disimularla, el teléfono que recibe guarda los paquetes unos milisegundos en un pequeño depósito, el *jitter buffer* (búfer de jitter), y los reproduce a ritmo parejo. Cuanto más jitter, más grande el depósito y más **retardo** (*delay*), el tiempo que tarda la voz en llegar, suma.

A RTP lo acompaña **RTCP** (*RTP Control Protocol*), su protocolo de control. Cada pocos segundos, cada lado le cuenta al otro cuántos paquetes perdió, cuánto jitter midió y cuánto tarda la ida y vuelta. Es el informe de calidad de la llamada, y es lo que miran los sistemas de monitoreo de voz para saber, sin escuchar a nadie, si una llamada sonó bien.

### Práctica (en la terminal): Mide el jitter de tu conexión con ping

El comando **ping** (*ping*, por el eco de un sonar) manda un paquete por segundo y te dice cuánto tardó cada uno en ir y volver. La variación entre uno y otro te da una idea del jitter.

```
# Windows
ping -n 30 1.1.1.1

# macOS y Linux
ping -c 30 1.1.1.1
```

1. Mira los tiempos uno por uno: ¿son casi iguales o saltan?
2. Al final, anota el mínimo y el máximo; la diferencia es el jitter del peor caso. En macOS y Linux, el último número de la línea `min/avg/max` (`mdev` o `stddev`) es la variación típica.
3. Repite la prueba por **Wi-Fi**, el nombre comercial de las redes locales inalámbricas IEEE 802.11, lejos del router, y si puedes mientras otro equipo de la casa descarga algo pesado.

**Qué observar:** por cable y con la red tranquila los tiempos casi no cambian; por Wi-Fi lejano o con la red cargada pueden saltar decenas de milisegundos. Eso es lo que el jitter buffer del teléfono tiene que absorber, y cuando la variación es muy grande la voz se oye entrecortada. Los valores cambian según tu conexión y la hora.

## Códecs: G.711, G.729, Opus y cuánto ancho de banda usa una llamada

Un **códec** (codificador y decodificador) es la receta para convertir la voz en bits y de vuelta en sonido. Hay recetas que guardan todo y ocupan mucho, y otras que comprimen y ocupan poco, a costa de algo de calidad o de más cálculo:

- **G.711** es el códec de la telefonía de siempre: 64 kbit/s, sin compresión, calidad de teléfono fijo. Es el idioma común de las interconexiones entre operadores.
- **G.729** comprime la misma voz en 8 kbit/s. Se usó mucho cuando el **ancho de banda** (*bandwidth*, la capacidad de datos que ocupa una comunicación) era caro, pero sufre más con la pérdida de paquetes.
- **Opus** es moderno y flexible: ajusta su tasa entre 6 y 510 kbit/s según la red y puede transmitir voz de banda ancha, con más agudos y graves que el teléfono clásico. Lo usan muchas aplicaciones de videollamada.
- **AMR-WB** (*Adaptive Multi-Rate Wideband*, multitasa adaptativa de banda ancha) y **EVS** (*Enhanced Voice Services*, servicios de voz mejorados) son los códecs de la voz **HD** (*high definition*, alta definición) en las redes móviles.

El ancho de banda real no es solo el del códec: hay que sumar las **cabeceras** (*headers*, los datos de control que agrega cada capa). Con paquetes de 20 milisegundos se mandan 50 paquetes por segundo, y cada uno arrastra 40 bytes de IP, UDP y RTP. Por eso una llamada G.711 ocupa unos 80 kbit/s por sentido a nivel IP, y una G.729, unos 24. Frente a un plan de fibra de cientos de megabits es nada; el desafío de la voz no es la cantidad, sino la **puntualidad**.

*Diagrama: **Lo que pesa un paquete de voz.** Cada barra es un paquete con 20 milisegundos de voz. A la izquierda van las cabeceras que agrega cada capa (IP, UDP y RTP, siempre 40 bytes) y a la derecha, la voz. Con G.711 la voz ocupa casi todo el paquete; con G.729 las cabeceras pesan el doble que la voz. A la derecha, el ancho de banda de una llamada en cada sentido.* ([ver el diagrama](https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-diagrama-7))

### Práctica (en el navegador): Calcula cuánto ocupa una llamada

Abre una hoja de cálculo en línea (Google Sheets o Excel en línea) y repite la cuenta del texto para varios códecs.

1. En la columna A escribe la tasa de cada códec en kbit/s: 64 (G.711), 8 (G.729) y 24 (un valor típico de Opus para voz).
2. En la columna B escribe cuántos milisegundos de voz lleva cada paquete: 20.
3. En C1 calcula los bytes de voz por paquete con `=A1*B1/8`; en D1, los paquetes por segundo con `=1000/B1`; y en E1, el ancho de banda a nivel IP en kbit/s con `=(C1+40)*8*D1/1000`. Copia las fórmulas hacia abajo.
4. Cambia los 20 ms por 30 o 40 y mira qué pasa con la columna E.

**Qué observar:** salen los 80 y 24 kbit/s del texto. Con paquetes más largos las cabeceras pesan menos y la llamada ocupa menos (G.729 con 40 ms baja a 16 kbit/s), pero cada paquete espera más antes de salir, el retardo crece y perder un paquete se lleva más voz. Es un equilibrio que el operador fija al configurar la línea. La cuenta es a nivel IP: en el cable se suman además las cabeceras de la capa de enlace.

La calidad percibida se resume en una nota de 1 a 5, el **MOS** (*Mean Opinion Score*, puntuación media de opinión). Una llamada de teléfono fijo ronda 4,2; por debajo de 3,6 la gente empieza a quejarse. Las enemigas de esa nota son tres: el retardo (más de 150 milisegundos en un sentido y las personas empiezan a pisarse al hablar), el jitter y la pérdida de paquetes. Pruébalo.

> **Laboratorio interactivo: Qué se siente: la misma llamada en redes distintas**
>
> Elige un códec y mueve el retardo, el jitter y la pérdida, o prueba los escenarios. Las tres filas muestran cuándo sale cada paquete (uno cada 20 ms), cuándo llega y cuándo suena. La nota MOS y la descripción cambian según lo que elijas.
>
> Escala MOS: 1 es imposible de entender, por debajo de 3,6 la gente se queja y 4,4 es lo mejor que da un teléfono clásico.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-lab-4

## Por qué la voz sufre con el NAT y qué hace un SBC

En el capítulo 5 vimos el **NAT**: el router de la casa reemplaza las **direcciones privadas** (*private addresses*) de los equipos (como `192.168.1.20`) por una sola **dirección pública** (*public address*), la que es válida en Internet. Para la web funciona de maravilla, porque el router recuerda quién pidió qué y entrega la respuesta. Con la voz hay un problema: la dirección IP no solo va en la cabecera del paquete, también va escrita **dentro** del mensaje SIP, en la línea `c=` del SDP.

El teléfono de la casa escribe en su SDP «mándame la voz a `192.168.1.20`». El router cambia la cabecera, pero no el texto de adentro. Del otro lado, el teléfono de Beto obedece y manda la voz a una dirección privada que en Internet no lleva a ningún lado. Resultado: la llamada se arma, Beto escucha a Ana (porque los paquetes de Ana salen sin problema), pero Ana no escucha a Beto. Es el famoso **audio en un solo sentido**.

Algunos routers traen una función llamada **SIP ALG** (*Application Layer Gateway*, pasarela de capa de aplicación) que intenta reescribir el SDP. A veces acierta y a veces rompe más de lo que arregla, por eso en muchos operadores la primera receta ante problemas de voz es desactivarla.

La solución profesional es un **SBC** (*Session Border Controller*, controlador de frontera de sesión), un equipo que el operador pone en el borde de su red de voz. El SBC hace de intermediario para todo: reescribe el SDP con su propia dirección, recibe la voz de los dos lados y, en vez de creerle a la dirección escrita en el mensaje, aprende la dirección real del primer paquete que le llega (a esto se le llama *latching*, «enganche»). Además, esconde la red interna, filtra ataques, limita la cantidad de llamadas y traduce entre códecs cuando hace falta. Míralo funcionar.

> **Laboratorio interactivo: La llamada que no se oye**
>
> Ana llama desde su casa, detrás del NAT del router. Elige cómo está armada la red y observa qué dirección viaja en el SDP, por dónde va la voz de ida y la de vuelta, y si cada uno escucha al otro.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-lab-5

## La telefonía del operador: numeración E.164, interconexión, portabilidad y llamadas de emergencia

Hablar por IP lo puede hacer cualquier aplicación. Lo que convierte a la voz en un **servicio telefónico** es todo lo que el operador agrega alrededor: números que todo el mundo puede marcar, conexión con todas las demás redes y obligaciones que pone la ley.

**Numeración E.164.** Es el plan mundial de números telefónicos de la **UIT** (Unión Internacional de Telecomunicaciones, *International Telecommunication Union*), el organismo de la ONU para las telecomunicaciones. Un número completo tiene hasta 15 dígitos: un código de país de una a tres cifras (`+1` para Norteamérica, `+52` para México, `+34` para España) y el número nacional, que el regulador de cada país reparte entre los operadores en bloques. El operador no es dueño de los números: los recibe en asignación y debe usarlos según las reglas.

**Interconexión** (*interconnection*). Un cliente de un operador tiene que poder llamar a cualquier otro número del país y del mundo. Para eso los operadores conectan sus núcleos de voz entre sí, hoy casi siempre con **troncales SIP** (*SIP trunks*), enlaces que llevan muchas llamadas a la vez, y, con las redes más antiguas, mediante **pasarelas** (*gateways*) que traducen a la telefonía de circuitos. Cada llamada que termina en la red de otro operador genera un **cargo de interconexión** (*interconnection charge*) que se liquida entre ellos; el regulador fija o supervisa esos precios.

**Portabilidad numérica** (*number portability*). El cliente puede cambiarse de operador y llevarse su número. Entonces el número ya no dice a qué red pertenece. Antes de encaminar una llamada, el núcleo de voz consulta una **base de datos de portabilidad** que responde «este número ahora está en tal operador» y la llamada sale hacia la red correcta.

*Diagrama: **La consulta de portabilidad.** Ana marca un número que nació en el operador A, pero su dueño se cambió al operador B. El núcleo de voz recibe el `INVITE`, pregunta a la base de portabilidad a qué operador pertenece hoy ese número y recibe la respuesta: operador B, con un código de encaminamiento. Con ese dato, manda la llamada por la troncal SIP hacia la red de B, que hace sonar el teléfono y avisa de vuelta. El tiempo corre hacia abajo; las flechas rosadas son SIP y la consulta a la base (capa de aplicación).* ([ver el diagrama](https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-diagrama-8))

**Emergencias.** Una llamada al número de emergencia (911, 112 u otro según el país) debe llegar siempre, rápido y al centro de atención que corresponde a la zona. En telefonía fija el operador sabe dónde está la línea por la dirección de instalación, y envía la llamada al centro de esa zona con la ubicación. Las reglas de cada país suelen exigir que funcione incluso en situaciones especiales, como cuando la línea tiene restricciones.

*Diagrama: **La red de voz de un operador.** En la casa, el teléfono se conecta a la ONT, que lo convierte en un cliente SIP; un celular con una app de voz puede entrar por el Wi-Fi. La voz viaja por la red del operador hasta el SBC de acceso y el núcleo de voz, que consulta la base de abonados y la de portabilidad y registra cada llamada para facturarla. Desde el núcleo, un SBC de interconexión lleva las llamadas a otros operadores y al centro de emergencias. Las líneas rosadas son señalización SIP; las moradas, la voz en RTP.* ([ver el diagrama](https://aaramirez.github.io/telco/22-voz-sobre-ip.html#22-diagrama-6))

## IMS y VoLTE: la voz en las redes modernas

A medida que la voz se volvió IP en todas las redes, la industria definió una arquitectura común para el núcleo de voz: **IMS** (*IP Multimedia Subsystem*, subsistema multimedia IP), normalizada por el organismo de las redes móviles, el **3GPP** (*3rd Generation Partnership Project*, Proyecto de Asociación de Tercera Generación). IMS usa SIP por dentro y reparte el trabajo en funciones con nombre propio:

- El **P-CSCF** (*Proxy Call Session Control Function*, función proxy de control de sesiones de llamada) es la puerta de entrada que recibe al teléfono (cumple un papel parecido al SBC de acceso).
- El **S-CSCF** (*Serving Call Session Control Function*, función de servicio de control de sesiones de llamada) es el que registra a los usuarios y controla sus llamadas.
- El **HSS** (*Home Subscriber Server*, servidor de abonados) es la base de abonados: quién es quién y qué servicios tiene.
- Los **servidores de aplicaciones** (*application servers*) agregan los servicios: desvío de llamadas, llamada en espera, buzón de voz.

Sobre IMS corre **VoLTE** (*Voice over LTE*, voz sobre LTE; **LTE**, *Long Term Evolution*, es la tecnología de las redes móviles **4G**, de cuarta generación): la voz de los celulares en redes 4G, que ya no usa la vieja red de circuitos del 2G y 3G (segunda y tercera generación). Su sucesora en **5G** (quinta generación) se llama **VoNR** (*Voice over New Radio*, voz sobre Nueva Radio, la radio de 5G), y la llamada por Wi-Fi del celular (**VoWiFi**, *Voice over Wi-Fi*) usa el mismo núcleo IMS. Para el cliente es lo mismo que siempre: marca y habla, con voz HD y conexión rápida. Para el operador es la misma pieza que ya conoce: SIP para organizar, RTP para hablar. El capítulo 24 cuenta cómo la red móvil le reserva a la voz un canal con prioridad.

## Fraude telefónico y cómo se previene

Donde hay llamadas que se cobran, hay fraude. Las formas más comunes son:

- **Fraude de reparto de ingresos internacional** (IRSF, *International Revenue Share Fraud*). El atacante obtiene acceso a una línea, por ejemplo adivinando la contraseña SIP de una central telefónica de empresa, y hace miles de llamadas a números internacionales de tarifa alta de los que cobra una parte. La factura, que puede ser enorme, llega al dueño de la línea.
- **Wangiri** («una llamada y cortar», en japonés). Llamadas perdidas desde números internacionales para que la víctima devuelva la llamada a un número de tarifa alta.
- **Bypass** (desvío) **o SIM box** (caja de SIM). Llamadas internacionales que entran al país disfrazadas de llamadas locales, usando muchas tarjetas **SIM** (*Subscriber Identity Module*, módulo de identidad del abonado), el chip que identifica a cada línea móvil, para no pagar la interconexión internacional.
- **Robo de credenciales** (*credential theft*). Robots que prueban millones de contraseñas contra cualquier equipo que responda SIP en Internet.

La prevención combina varias capas: contraseñas SIP largas y únicas, el SBC que bloquea a quien insiste con contraseñas falsas, límites de llamadas simultáneas y de gasto por línea, destinos de alto riesgo bloqueados por defecto y un sistema de gestión de fraude que vigila los registros de llamadas y alerta cuando una línea se comporta de forma rara, como cientos de llamadas internacionales de madrugada.

> **Así lo hace un operador.** Un operador **FTTH** (*fiber to the home*, fibra hasta el hogar) de la región que vende telefonía fija la entrega desde la propia ONT: el cliente enchufa su teléfono de siempre en el puerto de voz y la ONT actúa como teléfono SIP. Esa voz no se mezcla con el Internet del cliente: viaja por una **VLAN** (*Virtual Local Area Network*, red de área local virtual) propia, con su propia dirección IP y con prioridad sobre el resto del tráfico, hasta el SBC del operador. Como no pasa por el router Wi-Fi ni por su NAT, se evitan los problemas de audio en un solo sentido, y la línea sigue registrada aunque el cliente desconecte o cambie su router. La configuración de la línea (número y contraseña SIP) se carga en la ONT desde los sistemas de gestión del operador al activar el servicio.

> **En la práctica.** Los reclamos de voz tienen patrones. «**No suena** cuando me llaman» suele ser una línea que perdió el registro: ONT reiniciada, sin fibra o con la configuración de voz incompleta; se revisa el estado de registro antes de mandar un técnico. «**Me oyen pero no los oigo**» (o al revés) es audio en un solo sentido: NAT, SIP ALG o un **firewall** (cortafuegos) que bloquea la voz; va a soporte de segundo nivel o al equipo de voz. «**Se corta a los 30 segundos**» es un `ACK` que no llega, casi siempre por NAT o por una configuración del SBC. Y «**se oye robotizada o entrecortada**» es pérdida de paquetes o jitter: hay que mirar el Wi-Fi si es una app, o la calidad del enlace si es la ONT.

### Pruébate

- **¿Qué hace SIP y qué hace RTP en una llamada?**
  Respuesta: SIP organiza la llamada (invitar, hacer sonar, contestar, colgar); RTP lleva la voz misma en paquetes pequeños.
- **¿Para qué sirve el desafío `401 Unauthorized` en el registro?**
  Respuesta: Para que el teléfono demuestre que conoce la contraseña sin enviarla: mezcla un número al azar de la red con la contraseña y devuelve el resultado.
- **Una llamada se arma bien, pero uno de los dos no escucha al otro. ¿Cuál es la causa más probable?**
  Respuesta: El NAT: el SDP lleva escrita una dirección privada y la voz de vuelta se manda a un lugar al que no puede llegar. Un SBC lo corrige.
- **¿Por qué la voz viaja sobre UDP y no sobre TCP?**
  Respuesta: Porque un pedacito de voz que llega tarde ya no sirve; es mejor perderlo que esperar a que se reenvíe.
- **Si G.711 usa 64 kbit/s, ¿por qué la llamada ocupa unos 80 kbit/s?**
  Respuesta: Porque cada paquete de 20 ms suma 40 bytes de cabeceras IP, UDP y RTP, y se mandan 50 paquetes por segundo.
- **¿Qué consulta el núcleo de voz antes de encaminar una llamada a otro número del país?**
  Respuesta: La base de datos de portabilidad, para saber en qué operador está hoy ese número.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son la ley A y la ley μ de G.711, y por qué unos países usan una y otros la otra?
   Pista: busca «G.711 ley A ley mu».
2. ¿Por qué la voz telefónica se muestrea justo 8.000 veces por segundo?
   Pista: busca «teorema de muestreo de Nyquist» y «banda telefónica de 300 a 3.400 Hz».
3. ¿Por qué el teléfono se rinde justo a los 32 segundos si no recibe el `ACK`?
   Pista: busca «temporizador T1 de SIP» y «64 × T1».
4. ¿Qué son STUN, TURN e ICE, y cómo cruzan el NAT las aplicaciones de voz que no pasan por un SBC?
5. ¿Qué es SS7, la señalización de la telefonía de circuitos que traducen las pasarelas?
6. ¿Cómo se calcula una nota MOS sin preguntarle a ninguna persona?
   Pista: busca «modelo E, UIT-T G.107».

### Para saber más

- [Session Initiation Protocol (Wikipedia)](https://es.wikipedia.org/wiki/Session_Initiation_Protocol) · lectura
- [RFC 3665: ejemplos de flujos SIP básicos (IETF, en inglés)](https://www.rfc-editor.org/rfc/rfc3665) · lectura
- [Real-time Transport Protocol (Wikipedia)](https://es.wikipedia.org/wiki/Real-time_Transport_Protocol) · lectura
- [Recomendación UIT-T E.164 (UIT)](https://www.itu.int/rec/T-REC-E.164) · lectura
