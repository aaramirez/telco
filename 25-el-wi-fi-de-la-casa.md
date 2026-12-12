---
titulo: "El Wi-Fi de la casa: de Wi-Fi 4 a Wi-Fi 7"
curso: "Cómo funciona un telco"
posicion: "Capítulo 25 de 49"
url: https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El Wi-Fi de la casa: de Wi-Fi 4 a Wi-Fi 7

*El Wi-Fi es el último tramo del viaje y el más frágil: es radio compartida dentro de una casa con paredes, vecinos y decenas de dispositivos, y cada generación (Wi-Fi 4, 5, 6, 6E y 7) agregó técnicas para llevar más datos a más equipos a la vez, siempre que el router y el dispositivo las soporten.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html.

> **Imagínalo así.** Una sala donde todos hablan al mismo tiempo: las bandas son salas distintas (una grande pero ruidosa y otras más silenciosas pero de menor alcance), los canales son las mesas de conversación, y cada generación de Wi-Fi enseña a hablar más rápido y a atender a varias personas a la vez sin turnarse.

*Diagrama: **Dónde estamos.** El Wi-Fi ocupa solo las dos capas de abajo, la física (*physical layer*: la radio) y la de enlace (*data link layer*: quién habla y cuándo), en el tramo más corto del viaje: los pocos metros entre el celular y el **router** (enrutador) de la casa, el equipo que une la red de la casa con Internet, que suele vivir dentro de la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de la casa) o junto a ella.* ([ver el diagrama](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-diagrama-1))

## Qué es el Wi-Fi: radio y la familia de normas 802.11

El **Wi-Fi**, un nombre comercial (no es una sigla), es una **red local** (*LAN*, *Local Area Network*) **por radio**: hace lo mismo que un cable **Ethernet**, la norma de redes locales cableadas IEEE 802.3, pero por el aire. Las reglas técnicas las escribe el **IEEE** (*Institute of Electrical and Electronics Engineers*, Instituto de Ingenieros Eléctricos y Electrónicos), la misma asociación de ingenieros que normalizó Ethernet, en una familia de normas que se llaman **802.11** seguidas de letras: 802.11n, 802.11ac, 802.11ax, 802.11be. Como esos nombres no los recuerda nadie, la **Wi-Fi Alliance**, el grupo de fabricantes que certifica que los equipos se entiendan entre sí, les puso números: Wi-Fi 4, 5, 6 y 7.

Que sea radio cambia todo. Un cable es un camino privado entre dos equipos; el aire es **uno solo y compartido**: lo usan tu router, tus dispositivos, los routers de los vecinos, el microondas y hasta el control del portón. Por eso el Wi-Fi funciona como una conversación educada: cada equipo **escucha antes de hablar** y, si el **canal** (*channel*), la porción de radio donde conversan, está ocupado, espera su turno. Y como el aire no es fiable, cada mensaje recibe una **confirmación** (*acknowledgement*, ACK); si no llega, se repite.

El Wi-Fi solo reemplaza las dos capas de abajo. De la **capa de red** (*network layer*) para arriba, todo es igual que con cable: **IP** (*Internet Protocol*, protocolo de Internet), **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión), la web. Por eso un celular puede pasar del Wi-Fi a los datos móviles y seguir funcionando.

*Diagrama: **Dónde vive 802.11.** A la izquierda, un equipo con cable; a la derecha, uno con Wi-Fi. Las tres capas de arriba son idénticas y las comparten. El Wi-Fi reemplaza solo la capa física (la radio, con sus bandas y canales) y la de enlace: los turnos, las confirmaciones, la **asociación** (*association*), que vincula un equipo a una red, y el **cifrado** (*encryption*), que codifica los datos con una clave.* ([ver el diagrama](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-diagrama-8))

## Las bandas: 2,4 GHz, 5 GHz y 6 GHz

El Wi-Fi usa tres porciones del **espectro** (*spectrum*), el conjunto de frecuencias de radio, que se pueden usar sin licencia, llamadas **bandas** (*bands*). Se miden en gigahercios (GHz) y su ancho, en megahercios (MHz):

- **2,4 GHz**: la más antigua. Llega más lejos y atraviesa mejor las paredes, pero es angosta (apenas 83,5 MHz) y está saturada: la usan todos los routers viejos, los audífonos inalámbricos y el microondas.
- **5 GHz**: unas seis veces más ancha. Lleva mucho más rápido, pero pierde más fuerza con cada pared.
- **6 GHz**: la nueva, habilitada para Wi-Fi 6E y Wi-Fi 7. En los países que la abrieron completa son 1.200 MHz, más que las otras dos juntas, y por ahora casi vacía. Alcanza algo menos que la de 5 GHz.

Volviendo a la analogía: la banda de 2,4 GHz es el salón grande donde se oye desde lejos pero todos gritan; las de 5 y 6 GHz son salas más silenciosas y espaciosas, pero hay que estar más cerca para escuchar. Por eso los routers modernos emiten en varias bandas a la vez y tratan de llevar cada dispositivo a la mejor.

*Diagrama: **Bandas y canales del Wi-Fi.** Cada fila es una banda con sus canales. En 2,4 GHz los canales de 20 MHz se pisan entre sí y solo tres no se tocan: el 1, el 6 y el 11. En 5 GHz caben varios canales de 80 MHz, algunos compartidos con radares (DFS, *Dynamic Frequency Selection*, selección dinámica de frecuencia: el router cambia de canal si detecta un radar). En 6 GHz caben hasta tres canales de 320 MHz. La barra de la derecha compara el ancho total de cada banda.* ([ver el diagrama](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-diagrama-7))

## Canales, ancho de canal e interferencia de los vecinos

Cada banda se divide en **canales** (*channels*): las mesas de la sala. Un router y sus dispositivos conversan en una sola mesa. El **ancho de canal** (*channel width*) es el tamaño de la mesa: 20, 40, 80, 160 o 320 MHz. Un canal el doble de ancho lleva el doble de datos, pero hay menos canales de ese tamaño y es más fácil chocar con un vecino.

En 2,4 GHz los canales están numerados del 1 al 13, separados por solo 5 MHz, pero cada uno ocupa 20. Por eso se pisan, y los únicos que no se tocan son el 1, el 6 y el 11. Si tu vecino está en el 6, compartir el 6 con él es mejor que irte al 4: en el mismo canal los dos routers se escuchan y se turnan con educación; en un canal **solapado** (*overlapping*), que se pisa en parte con el otro, se oyen como ruido y se arruinan los mensajes mutuamente.

En un edificio, decenas de redes compiten por los mismos canales. Cuando el aire está ocupado por otros, tu router tiene que esperar, aunque tu fibra esté libre. Es la causa número uno de «el Wi-Fi anda lento de noche». Pruébalo.

> **Laboratorio interactivo: Elige el canal**
>
> Estás en un departamento rodeado de vecinos. Cada curva es el Wi-Fi de un vecino, más alta cuanto más fuerte se oye. Elige el canal de tu router y mira cuánto **tiempo de aire** (*airtime*, el tiempo en que el canal está libre para transmitir) te queda y cuánto ruido recibes. Después cambia a 5 GHz.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-lab-6

### Práctica (en la terminal): Cuenta los vecinos que comparten tu canal

Con la computadora conectada por Wi-Fi, lista las redes que se oyen desde donde estás:

```
# Windows
netsh wlan show networks mode=bssid

# macOS
system_profiler SPAirPortDataType

# Linux
nmcli dev wifi list
```

1. Anota la banda y el canal de cada red. En macOS están al final, en las otras redes Wi-Fi locales (*Other Local Wi-Fi Networks*).
2. Cuenta cuántas redes de 2,4 GHz hay en los canales 1, 6 y 11 y cuántas en otros canales.
3. Haz la misma cuenta para 5 GHz y compara.

**Qué observar:** en un edificio verás decenas de redes, casi todas en 2,4 GHz y apiladas en pocos canales; las que están en canales como el 3 o el 9 pisan a dos grupos de vecinos a la vez. En 5 GHz suele haber menos redes y más repartidas. Cada **BSSID** (*Basic Service Set Identifier*, identificador del conjunto de servicios básico) es una radio distinta: el mismo router aparece dos veces si emite en dos bandas. Si Windows 11 pide permiso de ubicación para mostrar las redes, actívalo en la configuración de privacidad: el comando solo lee.

## Wi-Fi 4 (802.11n): MIMO y varias antenas

Wi-Fi 4, de 2009, trajo la idea que todavía sostiene a las generaciones siguientes: **MIMO** (*Multiple-Input Multiple-Output*, múltiples entradas y salidas). En vez de una antena, el router y el dispositivo usan varias, y aprovechan que la señal rebota en paredes y muebles y llega por caminos distintos. Con dos antenas de cada lado se pueden mandar dos **flujos espaciales** (*spatial streams*) a la vez por el mismo canal, como dos conversaciones en la misma mesa que no se mezclan porque cada una viene de una dirección distinta.

También permitió juntar dos canales en uno de 40 MHz. Con eso, un equipo de dos flujos llega a 300 Mbps (megabits por segundo) en teoría. Funciona en 2,4 y 5 GHz, aunque en 2,4 GHz los canales de 40 MHz casi nunca son buena idea: ocupan dos de las tres mesas libres.

## Wi-Fi 5 (802.11ac): el salto a 5 GHz y los canales anchos

Wi-Fi 5, de 2013, se fue solo a la banda de 5 GHz y aprovechó su espacio: canales de **80 MHz** y hasta de 160 MHz. Además, enseñó a «hablar más denso» con una **modulación** (*modulation*), la forma de escribir los bits en la onda de radio, llamada **256-QAM** (*Quadrature Amplitude Modulation*, modulación de amplitud en cuadratura, con 256 combinaciones), en la que cada **símbolo** (*symbol*) de radio lleva 8 bits en vez de 6. Es como hablar más rápido: funciona si el que escucha está cerca y no hay ruido.

Con dos flujos y 80 MHz, un celular Wi-Fi 5 llega a 867 Mbps teóricos. Wi-Fi 5 también estrenó el **MU-MIMO** (*Multi-User MIMO*, MIMO multiusuario) de bajada, que permite al router hablarle a varios dispositivos a la vez apuntando cada flujo hacia uno distinto. Pero seguía teniendo un límite: en cada momento, el canal entero se lo lleva un solo dispositivo.

## Wi-Fi 6 y 6E (802.11ax): OFDMA, MU-MIMO, menos espera y la banda de 6 GHz

Wi-Fi 6, de 2019, no se pensó para la velocidad máxima sino para la **casa llena de dispositivos**. Su técnica estrella es **OFDMA** (*Orthogonal Frequency-Division Multiple Access*, acceso múltiple por división de frecuencias ortogonales): divide el canal en porciones pequeñas y atiende a varios dispositivos en la misma transmisión, cada uno en su porción. Es como pasar de una mesa donde habla una persona a la vez a una mesa donde el anfitrión atiende a nueve a la vez con frases cortas. Para un mensaje grande no cambia mucho, pero para los cientos de mensajes pequeños de la casa moderna (cámaras, parlantes, enchufes inteligentes, el chat) reduce la espera.

Además suma:

- **MU-MIMO** en los dos sentidos, de bajada y de subida.
- **1024-QAM**: 10 bits por símbolo, alrededor de un 25 % más rápido de cerca.
- **Coloreado de BSS** (*BSS coloring*; el **BSS**, *Basic Service Set* o conjunto de servicios básico, es cada red Wi-Fi con su router): cada red marca sus mensajes con un «color» para que el router pueda ignorar al vecino débil en vez de esperar.
- **Despertador programado** (TWT, *Target Wake Time*): los dispositivos a batería acuerdan cuándo despertarse, y duran más.

**Wi-Fi 6E** es Wi-Fi 6 con permiso para usar la banda de **6 GHz**: las mismas técnicas en una sala nueva, amplia y sin vecinos viejos. Míralo funcionar con treinta dispositivos.

> **Laboratorio interactivo: La casa con 30 dispositivos**
>
> Elige cuántos dispositivos quieren transmitir y qué tipo de tráfico tienen. Arriba, Wi-Fi 5 atiende por turnos; abajo, Wi-Fi 6 reparte el canal con OFDMA. Cada color es un dispositivo y el gris, el tiempo que se gasta en pedir turno y en las **cabeceras** (*headers*, los datos de control de cada mensaje).
>

>
> Se usa en la página: https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-lab-5

## Wi-Fi 7 (802.11be): canales de 320 MHz y varias bandas a la vez (MLO)

Wi-Fi 7, certificado desde 2024, vuelve a subir la velocidad: canales de **320 MHz** en la banda de 6 GHz y **4096-QAM** (12 bits por símbolo). Un celular de dos flujos puede llegar en teoría a casi 5,8 Gbps (gigabits por segundo).

Su novedad más útil es **MLO** (*Multi-Link Operation*, operación multienlace): el dispositivo se conecta a la vez por dos o tres bandas y reparte el tráfico entre ellas, o usa la que esté más libre en cada instante. Si el canal de 5 GHz se llena, el siguiente **paquete** (*packet*, cada bloque de datos) sale por el de 6 GHz sin esperar. Eso baja la **latencia** (*latency*), el retardo con que llegan los datos, y la hace más estable, algo que importa para los juegos, las videollamadas y la realidad virtual. También permite «perforar» (*puncturing*) un canal ancho y seguir usándolo aunque un vecino ocupe un pedacito.

La tabla interactiva resume las cinco generaciones y lo que se puede esperar de cada una en la vida real.

> **Laboratorio interactivo: Las generaciones del Wi-Fi**
>
> Elige una generación, el ancho de canal, cuántas antenas tiene tu dispositivo y dónde estás. La tarjeta muestra la velocidad de la norma, la de tu enlace y la que verías en un test de velocidad.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-lab-2

## Velocidad nominal frente a velocidad real: por qué nunca se ve la cifra de la caja

La caja del router dice «AX3000» o «BE9300». Ese número es la **suma** de las velocidades máximas de todas sus bandas, con todas sus antenas, en las mejores condiciones. Ningún dispositivo la ve, por varias razones que se van restando:

1. Un dispositivo usa **una banda a la vez** (salvo con MLO), así que la suma de bandas no aplica.
2. El celular tiene casi siempre **dos antenas**, no cuatro: la mitad de los flujos.
3. El aire se **comparte** y cada transmisión gasta tiempo en pedir turno, confirmaciones y cabeceras: de la velocidad de la radio, a la aplicación llega entre un 60 y un 70 %.
4. Con **distancia y paredes**, la radio baja a modulaciones más lentas.
5. Los **vecinos** y los demás dispositivos de la casa ocupan parte del tiempo de aire.

*Diagrama: **De la cifra de la caja al test de velocidad.** Cada barra resta un motivo, en un router «AX3000» y un celular Wi-Fi 6 de dos antenas. De 3.000 Mbps en la caja se pasa a unos 350 Mbps reales en una habitación con vecinos. Los valores son de ejemplo; en cada casa cambian.* ([ver el diagrama](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-diagrama-9))

## El dispositivo también cuenta: un celular viejo no aprovecha un router nuevo

La conversación entre el router y el dispositivo siempre va a la velocidad **del que sabe menos**. Un router Wi-Fi 7 con un celular Wi-Fi 5 habla Wi-Fi 5. Un televisor inteligente con una sola antena y solo 2,4 GHz no pasará de unas decenas de megabits, aunque el plan de fibra sea de un gigabit.

Además, en la mayoría de las generaciones el aire se reparte por turnos: un equipo viejo y lento, que tarda mucho en mandar cada mensaje, ocupa el canal más tiempo y frena a los demás. Por eso, antes de culpar a la fibra o al router, conviene preguntar qué dispositivo usa el cliente para medir. Un **test de velocidad** (*speed test*) con cable, directo en el router, es la única forma de medir el plan contratado sin el Wi-Fi de por medio.

### Práctica (en la terminal): Lee la generación y la velocidad de tu enlace Wi-Fi

Con la computadora conectada por Wi-Fi, pregúntale al sistema cómo está hablando con el router:

```
# Windows
netsh wlan show interfaces

# macOS
system_profiler SPAirPortDataType

# Linux (wlan0 puede tener otro nombre)
iw dev wlan0 link
```

1. Busca el tipo de radio («Tipo de radio», *Radio type* o *PHY Mode*): 802.11n es Wi-Fi 4; 802.11ac, Wi-Fi 5; 802.11ax, Wi-Fi 6; 802.11be, Wi-Fi 7. En Linux, la línea `tx bitrate` lo dice con siglas: **HT** (*High Throughput*, alto rendimiento) es Wi-Fi 4; **VHT** (*Very High Throughput*, muy alto rendimiento), Wi-Fi 5; **HE** (*High Efficiency*, alta eficiencia), Wi-Fi 6; y **EHT** (*Extremely High Throughput*, rendimiento extremadamente alto), Wi-Fi 7.
2. Anota la velocidad del enlace («Velocidad de recepción», *Transmit Rate* o `tx bitrate`, en Mbps). En Windows y macOS, mira también la autenticación: **WPA2** o **WPA3** (*Wi-Fi Protected Access*, acceso protegido Wi-Fi, versiones 2 y 3), los sistemas de seguridad que protegen la red con contraseña y que se explican más abajo.
3. Sin moverte, haz una prueba en [speed.cloudflare.com](https://speed.cloudflare.com/) y divide la bajada por la velocidad del enlace.

**Qué observar:** la generación es la del que sabe menos: si tu computadora dice 802.11n, conversa en Wi-Fi 4 aunque el router sea más nuevo. La prueba suele dar entre la mitad y dos tercios de la velocidad del enlace, por los turnos, las confirmaciones y las cabeceras; si da mucho menos, el límite está en otro tramo o en el aire ocupado por los vecinos. La autenticación te dice si tu red usa WPA2, WPA3 o el modo mixto que verás en la sección de seguridad.

## Cómo se conecta un equipo: anuncio de la red, asociación y el saludo de cuatro pasos

Cuando eliges tu red en el celular, pasan cuatro cosas en menos de un segundo:

1. **Descubrir.** El router anuncia su red unas diez veces por segundo con un mensaje llamado *beacon* (baliza): su nombre (**SSID**, *Service Set Identifier*, identificador del conjunto de servicios), sus bandas y qué seguridad usa. El celular también puede preguntar activamente con un *probe request* (solicitud de sondeo).
2. **Unirse.** El celular se presenta (**autenticación**, *authentication*) y pide asociarse, quedar vinculado a esa red, contando qué sabe hacer: generación, antenas, anchos de canal. El router lo acepta y le da un número de asociado.
3. **Acordar las claves.** El **saludo de cuatro pasos** (*four-way handshake*): router y celular, que ya comparten una **clave maestra** (*master key*) derivada de la contraseña, intercambian dos números al azar y con ellos fabrican una clave nueva solo para esta conexión. Cada uno demuestra al otro que conoce la clave maestra sin enviarla, y el router entrega además la **clave de grupo** (*group key*) para los mensajes a todos. Desde ahí, todo va cifrado con esas claves.
4. **Pedir una dirección IP.** Recién ahora el celular habla IP: pide una **dirección IP** (*IP address*, el número que lo identifica en la red) al **servidor** (*server*) **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos) del router, como vimos en el capítulo 8.

*Diagrama: **Conectarse a un Wi-Fi.** Arriba, el anuncio y el sondeo de la red; después, la autenticación y la asociación; luego, el saludo de cuatro pasos que fabrica las claves de cifrado (con WPA3, la autenticación usa **SAE**, *Simultaneous Authentication of Equals* o autenticación simultánea de iguales, y la contraseña no puede adivinarse fuera de línea); al final, los cuatro mensajes DHCP que le dan al celular su dirección IP. Las flechas verdes son de la capa de enlace (802.11) y las rosadas, de aplicación (DHCP).* ([ver el diagrama](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-diagrama-4))

## Seguridad: WEP, WPA2 y WPA3

La seguridad del Wi-Fi pasó por tres etapas:

- **WEP** (*Wired Equivalent Privacy*, privacidad equivalente a la del cable; 1999) fue la primera y quedó rota a los pocos años: hoy se descifra en minutos. Un equipo que solo soporta WEP no debería usarse.
- **WPA2** (2004) usa cifrado **AES** (*Advanced Encryption Standard*, estándar de cifrado avanzado) y es sólida, con una debilidad: alguien que capture el saludo de cuatro pasos puede probar millones de contraseñas en su computadora, sin que el router se entere. Con una contraseña corta o de diccionario, la descubre.
- **WPA3** (2018) cambia el inicio por el intercambio **SAE**, que no deja nada que probar fuera de línea: cada intento de contraseña exige hablar con el router. Además, protege los **mensajes de gestión** (*management frames*), los que controlan la conexión, y, si alguien descubre la contraseña después, no puede descifrar lo que grabó antes.

Muchos routers usan un modo mixto WPA2/WPA3 para que los equipos viejos sigan conectando. Dos consejos que valen para cualquier cliente: una contraseña larga y desactivar el **WPS** (*Wi-Fi Protected Setup*, configuración protegida de Wi-Fi), el botón de conexión rápida, que tiene fallas conocidas.

## Cobertura: paredes, distancia y dónde poner el router

La señal del Wi-Fi se debilita con la distancia y con cada obstáculo. Se mide en **dBm** (decibelios referidos a un milivatio), un número negativo: −40 es excelente, alrededor de −65 alcanza para video y llamadas, y por debajo de −75 la conexión se vuelve lenta e inestable. Cada pared resta: una de yeso, unos 3 o 4 dB (decibelios); una de ladrillo u hormigón, 10 o más; el metal (refrigeradores, espejos, ascensores) y el agua (peceras, el cuerpo humano) bloquean todavía más. Y la banda de 5 GHz pierde más que la de 2,4 con cada pared.

El problema típico es que el router queda donde entró la fibra: en una esquina, en el piso, dentro de un mueble. La regla práctica es la contraria: al **centro** de la casa, **en alto** y **a la vista**, lejos del microondas y de grandes objetos de metal. Ponlo a prueba en el plano.

> **Laboratorio interactivo: Mueve el router**
>
> Arrastra el router por el plano (o usa los controles) y elige la banda. Los colores muestran la señal en cada punto de la casa. Mira cómo cambia la cobertura del dormitorio del fondo al llevar el router de la esquina al centro.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-lab-3

## Mesh, repetidores y EasyMesh

Cuando la casa es grande o tiene muchas paredes, un solo router no alcanza. Hay dos soluciones con resultados muy distintos.

Un **repetidor** (*repeater*) escucha al router y repite lo que oye. Es barato, pero en su forma simple usa el mismo canal para hablar con el router y con los dispositivos: cada dato viaja dos veces por el aire, y la velocidad cae a la mitad o menos. Además crea una red con otro nombre o confunde a los dispositivos sobre a cuál conectarse.

Un sistema **mesh** (malla) usa varios **nodos** (*nodes*), equipos repartidos por la casa, que forman una sola red con el mismo nombre, coordinados por un **controlador** (*controller*). Los buenos sistemas mesh conectan los nodos entre sí por una banda dedicada o, mejor todavía, por cable, y deciden a qué nodo conviene conectar cada dispositivo. **EasyMesh** es la norma de la Wi-Fi Alliance que permite armar un mesh con equipos de distintas marcas, incluido el router que entrega el operador, y que el operador gestione toda la red de la casa desde sus sistemas.

*Diagrama: **Repetidor frente a mesh.** Con un repetidor simple, cada dato cruza dos veces el mismo canal y la velocidad se divide. Con mesh, los nodos se unen por un camino dedicado (otra banda o un cable), forman una sola red y un controlador decide a qué nodo se conecta cada dispositivo.* ([ver el diagrama](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-diagrama-10))

## Moverse por la casa sin cortarse (roaming 802.11k/v/r)

En el Wi-Fi, a diferencia de la red móvil, **el que decide cambiar de nodo es el dispositivo**, no la red. A ese cambio se le llama **roaming** (itinerancia). Y los dispositivos son tercos: muchos se aferran al primer nodo aunque ya estén lejos y haya otro al lado. Tres normas ayudan:

- **802.11k**: el nodo le pasa al dispositivo una lista de vecinos, para que no tenga que buscar por todos los canales.
- **802.11v**: el nodo le **sugiere** al dispositivo que se cambie a otro mejor.
- **802.11r** (*Fast BSS Transition*, transición rápida): las claves se preparan de antemano, así el cambio no repite el saludo completo y dura unas decenas de milisegundos en vez de cientos. Una videollamada sobrevive al paseo por la casa.

Con las tres, un mesh se parece al **traspaso** (*handover*) de la red móvil del capítulo 24, aunque la última palabra sigue siendo del dispositivo.

*Diagrama: **Cambiar de nodo con 802.11k, v y r.** El celular está conectado al nodo de la sala y camina hacia el dormitorio. Primero pide la lista de nodos vecinos (802.11k) y sabe en qué canal está el del dormitorio sin buscar por todos. Cuando su señal se debilita, el nodo de la sala le sugiere cambiarse (802.11v) y el celular acepta. Como las claves ya estaban preparadas entre los nodos (802.11r), el celular se presenta y se reasocia al nodo del dormitorio en dos idas y vueltas, sin repetir el saludo de cuatro pasos. Todas las flechas son mensajes 802.11 de la capa de enlace, y el tiempo corre hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html#25-diagrama-11))

> **Así lo hace un operador.** En un operador **FTTH** (*fiber to the home*, fibra hasta el hogar) típico, la mayoría de los reclamos de «Internet lento» terminan resolviéndose en el Wi-Fi, no en la fibra: la ONT entrega la velocidad completa, pero el router está en una esquina, el cliente se conecta en 2,4 GHz desde el otro extremo de la casa o comparte canal con veinte vecinos. Con la gestión remota del equipo (ver el capítulo 28), el agente puede ver la señal de cada dispositivo, su banda y su generación, cambiar el canal y descartar la fibra en minutos. Los operadores que pasan a entregar routers Wi-Fi 6 con mesh, gestionados de punta a punta, suelen ver menos llamadas por lentitud y menos visitas técnicas, porque la cobertura y la elección de canal se resuelven solas.

> **En la práctica.** Cuando un cliente dice «pagué 600 megas y me llegan 150», casi siempre es el Wi-Fi. Explicarlo ayuda: la cifra del plan se mide con cable; por Wi-Fi depende de la banda, la distancia, las paredes, los vecinos y del dispositivo. El orden práctico es medir con cable o junto al router para descartar la fibra, revisar en qué banda y con qué señal está el dispositivo, mover el router al centro, cambiar de canal y, si la casa es grande, ofrecer un mesh. Un router nuevo no ayuda si el problema es un dispositivo viejo, y un mesh sí ayuda si el problema son las paredes.

### Pruébate

- **¿Por qué los canales 1, 6 y 11 son los recomendados en 2,4 GHz?**
  Respuesta: Porque son los únicos tres que no se solapan; los demás se pisan entre sí y se interfieren.
- **¿Qué cambió Wi-Fi 6 con OFDMA?**
  Respuesta: Permite atender a varios dispositivos en la misma transmisión, cada uno en una porción del canal, en vez de dar el canal completo a uno por turno.
- **¿Para qué sirve el saludo de cuatro pasos?**
  Respuesta: Para que el router y el dispositivo demuestren que conocen la contraseña sin enviarla y fabriquen una clave de cifrado nueva para esa conexión.
- **¿Por qué un router «AX3000» nunca da 3.000 Mbps a un celular?**
  Respuesta: Porque es la suma de todas sus bandas y antenas en condiciones ideales; el celular usa una banda, menos antenas, comparte el aire y pierde por distancia y paredes.
- **¿Qué ventaja tiene WPA3 sobre WPA2?**
  Respuesta: Con SAE no se puede adivinar la contraseña fuera de línea a partir de una conexión capturada, y protege los mensajes de gestión.
- **¿Por qué un repetidor simple reduce la velocidad a la mitad?**
  Respuesta: Porque usa el mismo canal para recibir del router y para retransmitir al dispositivo: cada dato viaja dos veces por el aire.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es CSMA/CA, el nombre técnico de «escuchar antes de hablar», y en qué se diferencia del CSMA/CD del Ethernet antiguo?
   Pista: busca «CSMA/CA Wi-Fi».
2. ¿Qué es el índice MCS (*Modulation and Coding Scheme*, esquema de modulación y codificación) y cómo baja de escalón cuando te alejas del router?
   Pista: busca una «tabla MCS 802.11ax».
3. ¿Por qué en algunos países se usan los canales 12 y 13 de 2,4 GHz y en otros no, y por qué el canal 14 solo existía en Japón?
4. ¿Qué fue el ataque KRACK, de 2017, contra el saludo de cuatro pasos de WPA2, y cómo se corrigió?
5. ¿Qué países abrieron la banda de 6 GHz completa para el Wi-Fi y cuáles solo una parte? ¿Qué decidió tu país?
   Pista: busca «banda de 6 GHz Wi-Fi» junto con el nombre del regulador de tu país.

### Para saber más

- [ONT: el equipo en casa del cliente, el curso que lo lleva a fondo](https://aaramirez.github.io/ont/temario.html) · curso
- [Gestión remota de equipos (ACS), el curso que lo lleva a fondo](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html) · curso
- [Wi-Fi (Wikipedia)](https://es.wikipedia.org/wiki/Wifi) · lectura
- [IEEE 802.11ax (Wikipedia)](https://es.wikipedia.org/wiki/IEEE_802.11ax) · lectura
- [Wi-Fi CERTIFIED 7 (Wi-Fi Alliance, en inglés)](https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-7) · lectura
- [Wi-Fi Protected Access (Wikipedia)](https://es.wikipedia.org/wiki/Wi-Fi_Protected_Access) · lectura
