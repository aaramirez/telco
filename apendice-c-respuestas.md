---
titulo: "Respuestas de «Pruébate»"
curso: "Cómo funciona un telco"
posicion: "Apéndice c"
url: https://aaramirez.github.io/telco/apendice-c-respuestas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Respuestas de «Pruébate»

*Las preguntas de cada capítulo con su respuesta explicada, para repasar o comprobar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/apendice-c-respuestas.html.

Cada capítulo termina con unas preguntas para comprobar lo aprendido. Aquí están todas, con su respuesta. Intenta contestarlas antes de leer la solución.

## Parte 1 · Las bases: cómo se hablan las máquinas

### 01 · El viaje de un clic

- **¿Por qué el celular consulta al DNS antes de pedir la página?** Porque las máquinas se encuentran por dirección IP, no por nombre. El DNS traduce el nombre del sitio a su dirección.
- **En la arquitectura cliente-servidor, ¿quién empieza la conversación?** El cliente: pide algo cuando el usuario hace una acción. El servidor está siempre encendido esperando pedidos y responde.
- **¿Qué es un protocolo?** Un conjunto de reglas escritas que dicen qué mensajes existen, en qué orden se mandan y qué forma tienen, para que dos equipos de fabricantes distintos se entiendan.
- **El servidor de un sitio, ¿se conecta directo a Internet?** No. Vive en un data center y tiene su propio operador que le da acceso, igual que el cliente tiene el suyo. Entre los dos operadores hay otras redes.
- **¿Qué equipo marca la frontera entre la red de la casa y la red del operador?** La ONT: convierte las señales de la casa en luz y la manda por la fibra del operador.
- **Un splitter reparte la luz entre varias casas. ¿Necesita electricidad?** No. Es un divisor pasivo de vidrio; por eso la red se llama «óptica pasiva» (PON).
- **¿Qué equipo del operador sabe qué plan pagó el cliente y lo suspende si no paga?** El BNG, que recibe esa información del servidor RADIUS.
- **¿Por qué se dice que entre el celular y el servidor hay un «túnel lógico»?** Porque los dos conversan de punta a punta con TCP y TLS como si hubiera un tubo directo, aunque el paquete cruce muchos equipos que solo lo reenvían sin abrirlo.
- **¿Hasta qué capa sube un paquete dentro de un router del core?** Hasta la capa de red: lee la dirección IP de destino para decidir el siguiente salto, y vuelve a bajar.
- **Si el servidor está en otro continente, ¿por qué la página tarda más aunque tengas mucha velocidad contratada?** Porque cada saludo (TCP y TLS) y el pedido necesitan una ida y vuelta completa, y la distancia alarga cada una; la velocidad contratada no acorta esa espera.

### 02 · Señales, bits y medios: cobre, radio y fibra

- **¿Cuántos megabytes por segundo descarga, como máximo, un plan de 200 Mbps?** Unos 25 MB por segundo, porque un byte son 8 bits: 200 ÷ 8 = 25.
- **¿Por qué un cliente de DSL a 3 km de la central navegaba más lento que uno a 300 metros?** Porque el cobre atenúa mucho las frecuencias altas con la distancia; con menos señal frente al ruido, el **módem** (*modem*, de modulador-demodulador), el equipo que convierte los bits en señal y la señal en bits, tiene que bajar la velocidad.
- **¿Qué mantiene a la luz dentro de la fibra aunque el cable se curve?** La reflexión total interna: el revestimiento es un vidrio un poco distinto del núcleo y la luz rebota en el borde hacia adentro. Solo en curvas muy cerradas se escapa.
- **¿Por qué el Wi-Fi de 2,4 GHz llega más lejos que el de 5 GHz?** Porque las frecuencias más bajas pierden menos fuerza con la distancia y atraviesan mejor las paredes; a cambio, llevan menos bits por segundo.
- **Si perder 3 dB es quedarse con la mitad de la señal, ¿cuánta luz queda después de 10 km de fibra que pierde 0,3 dB por kilómetro?** Se pierden 3 dB en total, así que queda la mitad de la luz, de sobra para que el receptor la entienda.
- **¿Por qué con la fibra el teléfono fijo puede dejar de funcionar en un apagón?** Porque la fibra no lleva electricidad: la ONT de la casa necesita corriente o una batería de respaldo, mientras que la línea de cobre se alimentaba desde la central.

### 03 · Capas: el modelo OSI y TCP/IP

- **¿Por qué se divide la red en capas?** Para partir un problema enorme en tareas pequeñas e independientes: cada capa hace una sola cosa, usa el servicio de la de abajo y se puede cambiar sin tocar las demás.
- **¿En qué se diferencia el modelo OSI del modelo TCP/IP?** OSI tiene siete capas y es el mapa de referencia con que se enseña; TCP/IP tiene cuatro, junta sesión y presentación dentro de aplicación, y es el que usa Internet de verdad.
- **¿Qué agrega la capa de red al encapsular un mensaje?** Un encabezado IP con las direcciones de origen y destino, que convierte el segmento en un paquete.
- **Un router recibe una trama. ¿Hasta qué capa la abre y qué hace después?** Hasta la capa 3: lee la IP de destino, decide el siguiente salto y envuelve el paquete en una trama nueva para el siguiente tramo, sin abrir el segmento ni el contenido.
- **La ONT de un cliente tiene la luz LOS encendida y él dice que el DNS no funciona. ¿Por dónde empiezas?** Por la capa 1: sin señal óptica nada de arriba puede funcionar. El DNS es solo el síntoma.
- **¿Qué organismo escribe las reglas de TCP, IP y DNS, y cómo se llaman esos documentos?** El IETF, en documentos llamados RFC.

### 04 · Ethernet y switching: MAC, tramas y VLAN

- **¿Qué identifica una dirección MAC y por qué solo sirve dentro de la misma red local?** Identifica a la tarjeta de red de un equipo, como una cédula, pero no dice dónde está. Para llegar a otra red hace falta una dirección IP y un router.
- **Un switch recibe una trama para una MAC que no tiene en su tabla. ¿Qué hace?** La inunda: la manda por todos los puertos menos por el que entró. Cuando el destino responda, aprenderá dónde está.
- **¿Qué aprende el switch de cada trama que recibe, la dirección de origen o la de destino?** La de origen: anota que esa MAC está en el puerto por donde entró la trama.
- **¿Por qué un broadcast de la VLAN 10 no llega a un equipo de la VLAN 20 conectado al mismo switch?** Porque cada VLAN es un dominio de broadcast separado; el switch se comporta como si fueran dos aparatos distintos. Para cruzar de una a otra hace falta un router.
- **¿Para qué usa un operador la doble etiqueta (QinQ)?** Para superar el límite de unas 4.094 VLAN y darle a cada cliente su propio carril: la etiqueta de afuera identifica el servicio o la OLT y la de adentro, al cliente.
- **Un cliente tiene Internet pero no tono en el teléfono. ¿Cómo puede ser si usan la misma fibra?** Porque Internet y voz viajan en VLAN distintas; si la de voz está mal configurada, solo falla ese servicio.

### 05 · IP: direcciones, subredes, ARP, NAT e IPv6

- **¿Por qué no existe la dirección `192.168.1.256`?** Porque cada número es un octeto de 8 bits, y con 8 bits el máximo es 255 (todos en uno).
- **¿Cuántos equipos caben en un /24 y por qué no son 256?** 254. De las 256 direcciones, la primera es la dirección de red y la última el broadcast; ninguna se le da a un equipo.
- **En `203.0.113.77/26`, ¿cuál es la dirección de red y cuál el broadcast?** El bloque es de 64 (2⁶). El 77 cae entre 64 y 127: la red es `203.0.113.64` y el broadcast `203.0.113.127`.
- **Tu computadora (`192.168.1.20/24`) quiere hablar con `192.168.2.5`. ¿Le habla directo?** No. La parte de red es distinta (`192.168.1` frente a `192.168.2`), así que se lo entrega a la puerta de enlace.
- **Una computadora muestra la dirección `169.254.33.7`. ¿Qué pasó?** Nadie le dio una dirección (no respondió el DHCP del router), así que se inventó una de enlace local. No sale a Internet.
- **¿Por qué un cliente detrás de CGNAT no puede ver su cámara desde afuera aunque abra un puerto en su router?** Porque la conexión que viene de Internet muere en el CGNAT del operador, que comparte la dirección pública entre muchos clientes y no sabe a cuál mandársela.
- **¿Qué tipo de NAT hace el router de una casa y en qué se diferencia del NAT estático?** Hace PAT (o NAPT): saca a todos los equipos por una sola dirección pública y los distingue por el puerto. El NAT estático, en cambio, ata cada dirección privada a una pública propia, uno a uno y de forma fija.
- **Una autoridad pide identificar al cliente que usó `203.0.113.25`, una dirección del CGNAT. ¿Qué más necesita el operador para responder?** El puerto de origen y la hora exacta, porque esa dirección la comparten muchos clientes. Con esos datos busca en su registro qué cliente tenía ese bloque de puertos en ese momento.

### 06 · Routing: cómo los routers encuentran el camino (OSPF, IS-IS, BGP e ICMP)

- **¿Qué hace un router cuando dos filas de su tabla contienen la dirección de destino?** Elige la más específica, la de prefijo más largo.
- **¿Para qué sirven los mensajes *Hello* de OSPF?** Para descubrir a los vecinos y comprobar que siguen vivos; si dejan de llegar, el router da el enlace por caído y avisa a toda la red.
- **¿Qué es la convergencia y por qué importa?** Es el tiempo que tarda la red en ponerse de acuerdo sobre los caminos nuevos después de una falla. Mientras dura, se pierden paquetes.
- **¿Por qué se usa BGP entre operadores y no OSPF?** Porque cada operador quiere decidir con sus propias políticas y contratos qué rutas anuncia y acepta, sin mostrarle su red interna a nadie. BGP está hecho para eso.
- **Si BGP recibe dos rutas al mismo destino, una por tránsito y otra por peering, con la misma preferencia local, ¿cuál elige?** La de AS_PATH más corto, el camino que cruza menos redes; casi siempre es la del peering.
- **¿Cómo descubre traceroute los routers del camino?** Manda paquetes con TTL 1, 2, 3…; cada router que deja el TTL en cero descarta el paquete y responde con un ICMP de tiempo excedido, revelando su dirección.

### 07 · Transporte: TCP, UDP y puertos

- **¿Para qué sirve el puerto si ya existe la dirección IP?** La IP lleva el paquete a la máquina; el puerto dice a qué programa de esa máquina le toca, como el número de apartamento dentro del edificio.
- **¿Cuáles son los tres mensajes del saludo de TCP y cuánto cuesta en tiempo?** SYN, SYN-ACK y ACK. Cuesta una ida y vuelta completa antes del primer dato útil.
- **Si se pierde un segmento TCP en medio de una descarga, ¿qué pasa con el archivo?** Nada malo: el receptor repite el acuse del último byte que tiene, el emisor reenvía el pedazo que falta y el programa recibe el archivo completo y en orden, solo un poco más tarde.
- **¿Por qué las llamadas de voz usan UDP y no TCP?** Porque en una llamada importa más llegar a tiempo que llegar completo. Con TCP un paquete perdido congela todo lo que viene detrás hasta que se reenvía; con UDP ese pedacito se pierde y la conversación sigue.
- **¿Qué gana QUIC frente a TCP más TLS al abrir una página segura?** Junta el saludo de transporte y el de cifrado en una sola ida y vuelta, evita que un paquete perdido bloquee a los demás archivos y sobrevive a un cambio de red.
- **Un cliente pasa de 300 a 900 megas y dice que las páginas abren igual. ¿Por qué?** Porque abrir una página depende sobre todo de la latencia y de cuántas idas y vueltas hacen falta; los megas extra solo se notan al mover mucho volumen.

### 08 · Los servicios invisibles: DNS, DHCP y NTP

- **¿Cuáles son los cuatro mensajes de DHCP y por qué el primero se manda a «todos»?** Descubrir, ofrecer, pedir y confirmar. El primero va en difusión porque el equipo todavía no tiene dirección ni sabe quién es el servidor DHCP.
- **Un celular tiene la dirección `169.254.12.7`. ¿Qué te dice eso?** Que nadie le respondió por DHCP y se puso una dirección a sí mismo; no puede salir a Internet. Hay que revisar el servidor DHCP (normalmente el router).
- **¿Por qué un servidor raíz no sabe la dirección de `www.ejemplo.com`?** Porque el DNS está repartido: la raíz solo sabe quién administra `.com`, y esos solo saben quiénes son los autoritativos de `ejemplo.com`, que son los que tienen la respuesta.
- **Una empresa cambió la dirección de su sitio y algunos clientes todavía ven el viejo. ¿Por qué?** Porque sus resolutores tienen guardada la respuesta anterior hasta que venza su TTL; cuando caduque, preguntarán de nuevo y obtendrán la dirección nueva.
- **¿Por qué un filtro de control parental por DNS no es infalible?** Porque solo aplica si el equipo pregunta a ese resolutor; si se configura otro DNS o se usa DNS cifrado, el filtro no se entera.
- **Un computador que estuvo años guardado no abre ningún sitio con candado. ¿Qué revisarías primero?** La fecha y la hora: si están en el pasado, el equipo cree que los certificados no son válidos todavía. NTP la corrige si puede consultar un servidor de hora.

### 09 · La web y las APIs: HTTP, HTTPS, REST y CDN

- **¿Qué significa que HTTP sea un protocolo «sin estado»?** Que el servidor no recuerda nada entre un pedido y el siguiente; si necesita saber quién eres, se lo dices en cada pedido, por ejemplo con una cookie o un token.
- **Una app recibe un `401` y otra un `503`. ¿Dónde está el problema en cada caso?** El `401` es del lado de quien pide: falta la credencial o venció. El `503` es del lado del servidor: está saturado o en mantenimiento.
- **¿Qué comprueba el navegador antes de mostrar el candado?** Que el certificado del sitio esté firmado por una autoridad en la que confía, que el nombre coincida con el sitio que visitas y que esté vigente. Además, la conexión queda cifrada con una clave que solo conocen los dos extremos.
- **¿Por qué una película se ve borrosa en lugar de detenerse cuando la red se pone lenta?** Porque el reproductor pide la película en pedazos y elige la calidad de cada uno; si los pedazos tardan, pide los siguientes en menor calidad para no quedarse sin reserva.
- **¿Qué gana un operador al hospedar en su red la caché de una gran plataforma de video?** El cliente recibe el contenido desde muy cerca, con menos latencia y mejor calidad, y ese tráfico deja de cruzar los enlaces internacionales que el operador paga.
- **En una API REST, ¿qué método usarías para consultar las facturas de un cliente y cuál para registrar un pago nuevo?** `GET` sobre el recurso de facturas del cliente para consultar, y `POST` sobre el recurso de pagos para crear uno nuevo.

### 10 · Correo, archivos y acceso remoto: SMTP, POP, IMAP, FTP y SSH

- **¿Qué consulta el servidor de correo de Ana en el DNS para saber a dónde entregar un mensaje para `bea@ejemplo.org`?** El registro MX de `ejemplo.org`, que dice qué servidores reciben su correo y en qué orden de prioridad.
- **Bea lee su correo con POP en la oficina y después no lo encuentra en el celular. ¿Por qué?** Porque POP descargó los mensajes a la computadora de la oficina y los quitó del servidor; con IMAP los mensajes se quedan en el servidor y todos los equipos ven lo mismo.
- **Un correo dice venir de `ejemplo.com` pero salió de un servidor que no figura en su SPF y no tiene firma DKIM válida. ¿Qué decide qué hacer con él?** La política DMARC publicada por `ejemplo.com`: puede indicar que se deje pasar, que se mande a spam o que se rechace.
- **¿Por qué el modo activo de FTP falla detrás del router de una casa?** Porque en el modo activo es el servidor el que abre el canal de datos hacia el cliente, y el NAT o el cortafuegos del router descarta esa conexión entrante que nadie de adentro pidió.
- **¿Qué diferencia hay entre SFTP y FTPS?** FTPS es FTP con cifrado TLS, con sus dos canales; SFTP es una función de SSH que usa una sola conexión cifrada en el puerto 22.
- **¿Por qué un operador no administra sus routers por Telnet?** Porque Telnet manda el usuario, la clave y los comandos en texto plano; cualquiera que vea el tráfico puede robar la clave. SSH cifra todo y además verifica la identidad del equipo.

### 11 · Dónde viven las aplicaciones: servidores, data center, virtualización y nube

- **¿Qué diferencia a un servidor de una computadora de escritorio, además del tamaño?** Está hecho para no apagarse: tiene piezas duplicadas (fuentes, discos, red) que se cambian en caliente, se administra a distancia y vive en un rack dentro de un data center.
- **¿Qué hace un hipervisor?** Reparte un servidor físico en varias máquinas virtuales aisladas entre sí, cada una con su propio sistema operativo.
- **¿Por qué un contenedor arranca más rápido que una máquina virtual?** Porque no trae un sistema operativo completo: empaqueta solo la aplicación y sus dependencias y comparte el sistema operativo de la máquina donde corre.
- **Si el balanceador no hace revisiones de salud y se cae uno de tres servidores, ¿qué pasa?** Sigue mandándole pedidos, así que cerca de un tercio de los usuarios recibe errores hasta que alguien lo saque a mano.
- **¿Por qué una réplica de la base de datos no reemplaza a un respaldo?** Porque copia todo en el acto, también los errores: si alguien borra datos o un virus los cifra, la réplica queda igual de dañada. El respaldo permite volver a un momento anterior.
- **¿Qué sistemas de un telco conviene mantener en el data center propio y duplicados?** Los que participan en cada conexión, como RADIUS, DNS, DHCP y el ACS, porque si se caen los clientes se quedan sin servicio.

### 12 · Ciberseguridad básica: proteger la información y las conexiones

- **¿Qué parte de la tríada CIA se rompe si alguien cambia el número de cuenta de un proveedor en el sistema de pagos?** La integridad: la información fue alterada sin permiso.
- **En el cifrado asimétrico, ¿con qué llave se cifra un mensaje para que solo lo lea su destinatario?** Con la llave pública del destinatario. Solo su llave privada, que nunca comparte, puede abrirlo.
- **¿El candado del navegador garantiza que el sitio sea honesto?** No. Garantiza que la conexión está cifrada y que hablas con el dueño de ese nombre de dominio, pero un estafador puede tener un certificado válido para un dominio parecido.
- **¿Por qué el segundo factor frena tantos ataques?** Porque al atacante ya no le basta con robar o adivinar la contraseña: también necesita algo que tienes tú, como tu celular o una llave física.
- **Te llega una notificación para aprobar un inicio de sesión que no hiciste. ¿Qué haces?** La rechazas y lo reportas: alguien tiene tu contraseña e intenta entrar.
- **¿Por qué un respaldo fuera de línea es la mejor defensa contra el ransomware?** Porque el ransomware cifra todo lo que alcanza por la red; un respaldo desconectado queda fuera de su alcance y permite recuperar los datos sin pagar.
- **Un firewall tiene arriba «permitir a cualquiera hacia el servidor web, puerto 443» y abajo «bloquear todo lo que venga de `198.51.100.66`». ¿Ese atacante puede entrar al sitio web?** Sí. Las reglas se leen en orden y gana la primera que coincide: su paquete al puerto 443 coincide con la regla de arriba y nunca llega a la de bloqueo. La regla específica tiene que ir antes que la amplia.
- **¿Qué diferencia a un IDS de un IPS, y por qué los servidores públicos van en una DMZ?** El IDS mira una copia del tráfico y avisa; el IPS está en el camino y puede cortar el ataque. Los servidores públicos van en una DMZ para que, si un atacante toma uno, quede en una red aparte y el firewall no lo deje pasar a la red interna.

### 13 · Manos a la obra: la caja de herramientas del diagnóstico

- **Tu computadora tiene la dirección `169.254.77.12`. ¿Qué quiere decir?** Que no recibió dirección del router por DHCP y se asignó una sola. El problema está dentro de la casa, entre el equipo y el router.
- **El ping a `203.0.113.10` responde bien, pero el ping a `www.ejemplo.com` dice que no encuentra el host. ¿Dónde está el problema?** En el DNS: hay conexión, pero no se traducen los nombres.
- **En un traceroute, el salto 5 muestra `* * *` y los saltos 6 y 7 responden. ¿Hay una falla en el salto 5?** No. Ese router no contesta a los avisos de traceroute, pero deja pasar el tráfico, porque los saltos siguientes responden.
- **¿Por qué conviene hacer la prueba de velocidad por cable?** Porque por Wi-Fi se mide sobre todo el Wi-Fi, que suele ser el cuello de botella, y no la conexión que llega a la casa.
- **En Wireshark, ¿por qué se puede leer el nombre del sitio en el Client Hello pero no el contenido de la página?** Porque el nombre viaja antes de que se acuerde la llave del cifrado; después, todo viaja como Application Data cifrada.
- **¿Qué mira el operador que el cliente no puede ver desde su computadora?** La potencia óptica que recibe la ONT, su estado (en línea, LOS o falta de energía) y la sesión del cliente en el BNG.

## Parte 2 · La red de un telco

### 14 · Anatomía de una red de operador

- **¿Cuáles son los cuatro tramos de una red de operador?** Acceso (llega a cada casa), agregación (junta el tráfico de muchas OLT), core (enruta entre ciudades y aloja los servicios centrales) e interconexión (la salida al resto de Internet).
- **¿Cuál es la diferencia entre tránsito y peering?** El tránsito se paga y da acceso a todo Internet a través de un proveedor más grande; el peering es un intercambio, casi siempre sin pago, del tráfico entre dos redes y sus clientes, y solo de ese tráfico.
- **¿Por qué una caché de video dentro de la red ahorra dinero al operador?** Porque el contenido popular cruza la conexión internacional una sola vez y después se sirve muchas veces desde el propio nodo, sin pagar tránsito cada vez.
- **¿Por qué el core tiene dos de todo y la acometida de cada casa no?** Porque del core depende toda la red y de una acometida, una sola casa. Duplicar el acceso costaría casi otra red completa para proteger a pocos clientes en cada falla.
- **64 clientes con planes de 300 Mbps comparten un puerto de 10 Gbps. ¿Se van a quedar sin velocidad?** No necesariamente. En la hora pico cada cliente usa en promedio mucho menos que su plan, y no todos a la vez. Lo que hay que vigilar es la utilización real del puerto en la hora pico.

### 15 · Energía y respaldo: la red también necesita electricidad

- **¿Por qué un corte de luz en el barrio no afecta a la fibra ni a los splitters de la calle?** Porque son pasivos: no usan electricidad. Solo los equipos activos (OLT, routers, ONT) necesitan energía.
- **¿Qué ventaja tiene alimentar los equipos con −48 V de corriente continua?** Las baterías están conectadas siempre a la misma barra que los equipos, así que cuando se va la luz toman la carga sin ningún corte. Además es un voltaje seguro y el signo negativo reduce la corrosión.
- **Un nodo tiene 9,6 kWh de baterías y consume 1.200 W. ¿Aguantará ocho horas?** Probablemente no: no se puede descargar la batería del todo, envejece con el tiempo y el calor, y hay pérdidas. La autonomía real puede ser cerca de la mitad de la teórica.
- **¿Para qué sirven las baterías si el nodo ya tiene generador?** Para cubrir los segundos o minutos que tarda el generador en arrancar y tomar la carga, y para sostener el nodo si el generador falla.
- **Cincuenta ONT de distintos splitters de un barrio se caen a la vez con dying gasp. ¿Hay que mandar una cuadrilla de fibra?** No. El dying gasp indica que las ONT se quedaron sin energía; repartidas en varios splitters apuntan a un apagón en la zona, no a un corte de fibra.
- **¿Por qué un robo de baterías puede pasar inadvertido durante semanas?** Porque mientras hay luz pública el nodo funciona normal; el problema aparece en el siguiente apagón, cuando no queda autonomía. Por eso se alarma la desconexión de las baterías.

### 16 · Tecnologías de acceso: cómo llega la red a la casa

- **¿Por qué con DSL dos vecinos del mismo plan pueden tener velocidades muy distintas?** Porque la señal del cobre se debilita con la distancia: el que vive más lejos de la central o del gabinete recibe menos velocidad.
- **¿Qué tienen en común un nodo de cable, una celda 5G y un puerto PON?** Todos reparten una capacidad fija entre varios clientes; la diferencia es cuánta capacidad hay y entre cuántos se reparte.
- **¿Por qué un satélite geoestacionario tiene una latencia tan alta aunque tenga buena velocidad?** Porque está a unos 36.000 km: cada pedido sube y baja dos veces esa distancia, y la ida y vuelta ronda el medio segundo (unos 480 ms solo de viaje).
- **Una red de cable se cae en un apagón del barrio aunque el cliente tenga respaldo en casa. ¿Por qué no pasa lo mismo con la fibra?** Porque el cable tiene amplificadores eléctricos en la calle y la red FTTH es pasiva: entre la central y la casa no hay nada que necesite electricidad.
- **Si la fibra cuesta tanto de construir, ¿por qué los operadores la eligen?** Porque dura más de 25 años, se mejora cambiando solo los equipos de los extremos, tiene poco mantenimiento y da la mayor capacidad; el costo alto es al principio.
- **¿Qué capas cambian entre una conexión por cable y una por fibra?** Solo la física y la de enlace. De IP hacia arriba todo funciona igual.

### 17 · La fibra y la red de distribución óptica: luz por la calle

- **¿Por qué la luz no se escapa de la fibra aunque haga curvas?** Porque el núcleo y el revestimiento tienen índices de refracción distintos y la luz que choca con el borde en ángulo rasante rebota hacia adentro (reflexión total interna). Solo se escapa si la curva es demasiado cerrada.
- **¿Por qué los operadores usan fibra monomodo y no multimodo?** Porque su núcleo de unas 9 micras deja un solo camino a la luz y el pulso llega limpio a decenas de kilómetros; la multimodo solo sirve para unos cientos de metros.
- **¿Qué quiere decir que la red de distribución es «pasiva»?** Que entre la OLT y la ONT no hay ningún equipo con electricidad: solo fibra, splitters, conectores y empalmes.
- **Un 1:4 y un 1:16 en cascada, ¿gastan más o menos luz que un solo 1:64?** Casi lo mismo: unos 21 dB los dos juntos contra unos 20,4 dB el 1:64. Lo que cambia es dónde se ubican y cuánta fibra hace falta.
- **Un cliente tiene −29 dBm y el resto de su caja NAP está bien. ¿Dónde buscarías primero?** En su tramo propio: el conector de la caja NAP, la acometida y la roseta. Si el resto de la caja está bien, la luz llega hasta ahí.
- **¿Qué indica en una traza de OTDR un escalón grande sin pico?** Un empalme por fusión defectuoso o una curva cerrada en ese punto de la fibra; o un splitter, si el mapa de la red ubica uno ahí.

### 18 · La PON por dentro: arquitectura y variantes

- **Si la bajada de una PON llega a todas las casas del puerto, ¿por qué un vecino no puede ver el tráfico de otro?** Porque cada ONT descarta lo que no lleva su identificador y, además, el tráfico de cada cliente va cifrado con una clave propia que el vecino no tiene.
- **¿Por qué las ONT no pueden transmitir cuando quieren en la subida?** Porque sus señales se sumarían en el splitter y la OLT no podría separarlas. La OLT les asigna turnos (TDMA) y el DBA los reparte según lo que cada una tiene para enviar.
- **¿Para qué sirve el ranging?** Para medir cuánto tarda la luz en ir y volver a cada ONT y compensar esa diferencia, de modo que las ráfagas de todas lleguen a la OLT en su turno, sin chocar.
- **Una ONT nueva aparece en la OLT como «no autorizada». ¿Qué paso de la activación falló?** La autorización: la ONT respondió con su número de serie, pero ese número no está en la lista de equipos autorizados del puerto.
- **¿Qué hay que cambiar para pasar un cliente de GPON a XGS-PON?** La ONT de la casa y, en la central, el puerto de la OLT (más un combinador si conviven las dos). La fibra y los splitters de la calle no se tocan.
- **¿Por qué un puerto GPON con 64 casas puede vender planes de 300 Mbps a todas?** Porque no todas usan el máximo a la vez: la capacidad se comparte en el tiempo. El límite aparece en la hora pico, si la demanda simultánea supera la capacidad útil del puerto.

### 19 · De la casa al core: ONT, OLT, BNG y la sesión del cliente

- **¿Qué diferencia hay entre una ONT tipo puente y una con router integrado?** La de tipo puente solo convierte la luz en señal de red y necesita un router aparte; la de router integrado (HGU) trae en una caja la parte óptica, el router y el Wi-Fi.
- **Una ONT recién instalada tiene luz, pero aparece en la OLT como «no autorizada». ¿Cuál es la causa más probable?** Que su número de serie no coincide con el registrado para ese puerto: se instaló otro equipo o el número se cargó mal.
- **¿Qué equipo le da al cliente su dirección IP y le aplica la velocidad de su plan?** El BNG, con los datos que le entrega el servidor RADIUS.
- **En IPoE no hay usuario ni clave. ¿Cómo sabe el BNG quién es el cliente?** Por la opción 82 que agrega la OLT al pedido DHCP: dice por qué OLT, tarjeta, puerto y ONT entró el pedido, y RADIUS asocia ese puerto con un cliente.
- **¿Por qué el operador puede entrar a la ONT de un cliente cuya sesión de Internet está caída?** Porque la gestión hace su propio recorrido, de la ONT a los sistemas que la administran, sin pasar por la sesión de Internet del BNG.
- **Un cliente con CGNAT no puede ver sus cámaras desde afuera de su casa. ¿Por qué?** Porque comparte la dirección pública con otros clientes y las conexiones que llegan desde Internet no saben a cuál de ellos ir. Necesita una IP pública propia o usar IPv6.

### 20 · AAA y RADIUS: quién eres, qué puedes, cuánto usaste

- **¿Qué significan las tres A de AAA?** Autenticación (¿eres quien dices ser?), autorización (¿qué puedes hacer?, por ejemplo qué plan y qué dirección) y contabilidad (¿cuánto usaste?, cuándo empezó y terminó la sesión y cuántos datos se movieron).
- **¿Qué responde RADIUS si la clave que presenta la ONT no coincide?** Un Access-Reject. El BNG no abre la sesión y el cliente no navega, aunque la luz esté perfecta.
- **¿Para qué sirve CoA?** Para que el servidor le pida al BNG cambiar las reglas de una sesión que ya está abierta (un plan nuevo, una suspensión o una reconexión) sin cortarla.
- **¿Por qué conviene suspender con walled garden en lugar de apagar la ONT?** Porque el cliente paga desde su casa, la reactivación se hace sola con un CoA y soporte puede seguir diagnosticando la ONT a distancia.
- **Si los dos servidores RADIUS se caen, ¿qué clientes se quedan sin servicio?** Los que intenten abrir una sesión nueva, por ejemplo después de reiniciar la ONT o de un corte de luz. Los que ya estaban conectados siguen navegando.

### 21 · El core del operador: MPLS, VPN de empresa e IPsec

- **¿Qué ventaja tiene que los routers del core lean una etiqueta en lugar de la dirección IP?** Que la búsqueda es más simple y rápida, y que el camino se decide una sola vez a la entrada. Además permite preparar caminos a medida y de respaldo, y separar el tráfico de distintos clientes.
- **¿Cómo pueden dos empresas usar las mismas direcciones privadas en la red del operador sin mezclarse?** Porque en cada PE cada empresa tiene su propia tabla de rutas (VRF), y su tráfico cruza el core con una etiqueta de VPN distinta.
- **¿Qué diferencia hay entre una VPN de capa 2 y una de capa 3?** En la de capa 2 el operador transporta tramas Ethernet, como un cable largo entre sedes, y la empresa maneja su routing; en la de capa 3 el operador enruta los paquetes de la empresa entre sus sedes.
- **En IPsec, ¿cómo acuerdan los dos equipos una clave secreta si la red puede estar espiada?** Con el intercambio Diffie-Hellman del saludo IKE: cada uno manda solo una mitad del cálculo y los dos llegan a la misma clave sin que ella viaje por la red.
- **Si IPsec cifra y la VPN MPLS no, ¿por qué un banco pagaría más por la VPN MPLS?** Porque la VPN del operador viaja por una red controlada, con prioridades y un contrato que garantiza disponibilidad, latencia y tiempo de reparación; IPsec sobre Internet es privado, pero sin garantía de calidad. Muchos combinan las dos cosas.
- **¿Qué decide un equipo SD-WAN?** Por cuál de sus varios enlaces mandar cada aplicación, según la calidad que mide en cada momento y las reglas fijadas en un controlador central.

### 22 · Voz sobre IP: SIP, RTP y la telefonía del operador

- **¿Qué hace SIP y qué hace RTP en una llamada?** SIP organiza la llamada (invitar, hacer sonar, contestar, colgar); RTP lleva la voz misma en paquetes pequeños.
- **¿Para qué sirve el desafío `401 Unauthorized` en el registro?** Para que el teléfono demuestre que conoce la contraseña sin enviarla: mezcla un número al azar de la red con la contraseña y devuelve el resultado.
- **Una llamada se arma bien, pero uno de los dos no escucha al otro. ¿Cuál es la causa más probable?** El NAT: el SDP lleva escrita una dirección privada y la voz de vuelta se manda a un lugar al que no puede llegar. Un SBC lo corrige.
- **¿Por qué la voz viaja sobre UDP y no sobre TCP?** Porque un pedacito de voz que llega tarde ya no sirve; es mejor perderlo que esperar a que se reenvíe.
- **Si G.711 usa 64 kbit/s, ¿por qué la llamada ocupa unos 80 kbit/s?** Porque cada paquete de 20 ms suma 40 bytes de cabeceras IP, UDP y RTP, y se mandan 50 paquetes por segundo.
- **¿Qué consulta el núcleo de voz antes de encaminar una llamada a otro número del país?** La base de datos de portabilidad, para saber en qué operador está hoy ese número.

### 23 · Televisión por IP: multicast e IGMP

- **¿Por qué la TV en vivo usa multicast y no unicast?** Porque miles de casas ven el mismo canal al mismo tiempo; con multicast sale una sola copia y la red la duplica solo donde hace falta, en vez de mandar una copia por casa.
- **¿Qué le manda el decodificador a la red cuando eliges un canal?** Un mensaje IGMP Report (*join*) para unirse a la dirección multicast de ese canal, y un Leave para dejar el anterior.
- **¿Qué hace el IGMP snooping en un switch o en una OLT?** Escucha los mensajes IGMP y anota qué puerto pidió qué canal, para mandar cada canal solo por esos puertos en vez de copiarlo a todos.
- **¿Por qué tarda un cambio de canal aunque la red sea rápida?** Porque el decodificador tiene que esperar la próxima imagen completa (cuadro I) del canal y llenar su depósito antes de mostrar algo.
- **¿Por qué una película bajo demanda no puede ir por multicast?** Porque cada cliente la mira en un momento distinto; no hay una sola copia que compartir.
- **Un cliente dice que su TV se congela pero navega bien. ¿Por qué puede pasar?** Porque la TV en vivo usa otra VLAN y otros protocolos (multicast e IGMP); un problema ahí no afecta al Internet.

### 24 · La red móvil: 4G y 5G por dentro

- **¿Por qué se divide el territorio en celdas?** Porque así se pueden reusar las mismas frecuencias en celdas lejanas y atender a muchos más clientes con el mismo espectro.
- **¿Qué guarda la SIM que permite autenticar al cliente sin enviar contraseñas?** El IMSI y una clave secreta que solo conocen la SIM y la base de abonados; con ella responde a un desafío al azar.
- **En la autenticación móvil, ¿quién demuestra su identidad a quién?** Los dos: la SIM verifica que la red es legítima y la red verifica que la SIM es legítima.
- **¿Qué equipo de la red móvil cumple un papel parecido al BNG de la red fija?** El PGW en 4G (o el UPF con el SMF en 5G): da la dirección IP, aplica el plan y es la salida a Internet.
- **¿Qué pasa si la histéresis del traspaso es muy baja? ¿Y muy alta?** Muy baja: el teléfono rebota entre celdas (ping-pong). Muy alta: el cambio llega tarde y la llamada se puede cortar.
- **¿Por qué el acceso fijo inalámbrico puede ir más lento a la noche?** Porque comparte la capacidad de la celda con todos los usuarios de la zona, y a esa hora hay más gente conectada.

### 25 · El Wi-Fi de la casa: de Wi-Fi 4 a Wi-Fi 7

- **¿Por qué los canales 1, 6 y 11 son los recomendados en 2,4 GHz?** Porque son los únicos tres que no se solapan; los demás se pisan entre sí y se interfieren.
- **¿Qué cambió Wi-Fi 6 con OFDMA?** Permite atender a varios dispositivos en la misma transmisión, cada uno en una porción del canal, en vez de dar el canal completo a uno por turno.
- **¿Para qué sirve el saludo de cuatro pasos?** Para que el router y el dispositivo demuestren que conocen la contraseña sin enviarla y fabriquen una clave de cifrado nueva para esa conexión.
- **¿Por qué un router «AX3000» nunca da 3.000 Mbps a un celular?** Porque es la suma de todas sus bandas y antenas en condiciones ideales; el celular usa una banda, menos antenas, comparte el aire y pierde por distancia y paredes.
- **¿Qué ventaja tiene WPA3 sobre WPA2?** Con SAE no se puede adivinar la contraseña fuera de línea a partir de una conexión capturada, y protege los mensajes de gestión.
- **¿Por qué un repetidor simple reduce la velocidad a la mitad?** Porque usa el mismo canal para recibir del router y para retransmitir al dispositivo: cada dato viaja dos veces por el aire.

### 26 · Calidad de servicio: latencia, jitter y pérdida

- **Un cliente tiene 600 megas y sus videollamadas se cortan. ¿Por qué subir a 900 megas probablemente no lo resuelve?** Porque las videollamadas necesitan pocos megas; lo que las corta es latencia alta, jitter o pérdida, que no mejoran con más ancho de banda.
- **¿Qué es el jitter y por qué afecta más a la voz que a una descarga?** Es la variación de la demora entre paquetes. La voz se reproduce a ritmo fijo y un paquete que llega tarde es como uno perdido; una descarga solo termina un poco después.
- **¿Para qué sirve la marca DSCP EF en un paquete?** Para que los equipos de la red lo pongan en la fila de mayor prioridad. Se usa para la voz.
- **¿Por qué QoS no crea capacidad?** Porque solo decide el orden en que salen los paquetes cuando el enlace está lleno: lo que gana la voz lo pierde, en espera o descartes, el tráfico de menor prioridad.
- **Una prueba de velocidad por Wi-Fi da 80 Mbps y la que hace la ONT da 590 Mbps. ¿Dónde está el límite?** En la casa: el Wi-Fi o el dispositivo. La fibra y la red del operador entregan la velocidad del plan.
- **¿Cuánto tiempo caído permite al mes un SLA de 99,9 %?** Unos 44 minutos.

## Parte 3 · Gestionar la red

### 27 · Gestión de red: vigilar, configurar y medir miles de equipos

- **¿Qué significan las letras de FCAPS?** Fallas, configuración, contabilidad (accounting), rendimiento (performance) y seguridad: las cinco áreas de la gestión de red.
- **En SNMP, ¿quién es el gestor y quién el agente?** El gestor es el sistema central que pregunta; el agente es el programa dentro de cada equipo que responde y manda avisos.
- **¿Por qué hay que leer un contador dos veces para saber el tráfico?** Porque el contador solo acumula bytes desde que el equipo arrancó; el tráfico es la diferencia entre dos lecturas dividida por el tiempo entre ellas.
- **¿Qué diferencia hay entre un TRAP y un INFORM?** Los dos son avisos que el agente manda por su cuenta, pero el INFORM exige que el gestor confirme que lo recibió; el TRAP no.
- **¿Cuál es el problema de seguridad de SNMP v2c?** La comunidad, que funciona como contraseña, viaja sin cifrar. SNMP v3 usa usuarios con autenticación y cifrado.
- **¿Qué ventaja tiene la telemetría frente al sondeo SNMP?** El equipo manda los datos solo y de forma continua, cada pocos segundos, así que se ven picos y cambios que un sondeo cada cinco minutos esconde.

### 28 · Gestionar el equipo en casa del cliente: OMCI, TR-069 y el ACS

- **¿Qué configura la OLT por OMCI y qué configura el ACS por TR-069?** La OLT configura la parte óptica: autorización en la PON, contenedores, puertos y VLAN, y lee alarmas y potencia. El ACS configura lo que usa el cliente: Wi-Fi, conexión a Internet, voz, firmware y diagnósticos.
- **¿Por qué OMCI funciona aunque la ONT no tenga dirección IP?** Porque viaja por un canal propio dentro de la PON, entre la OLT y cada ONT, sin usar IP.
- **En TR-069, ¿quién empieza siempre la conversación?** El equipo de la casa. El ACS solo puede pedirle que llame, con el Connection Request.
- **¿Qué significa un Inform con el evento 0 BOOTSTRAP?** Que el equipo habla por primera vez con ese ACS, así que hay que darle su configuración inicial.
- **¿Qué diferencia hay entre TR-069 y TR-181?** TR-069 es el protocolo, cómo se hablan el ACS y el equipo; TR-181 es el modelo de datos, el árbol de parámetros del que hablan.
- **¿Qué ventaja principal trae TR-369 (USP)?** Una conexión permanente en las dos direcciones, en tiempo real y con varios controladores, como el ACS y la aplicación del cliente.

### 29 · Las plataformas de gestión en la práctica: gestor de OLT, ACS y NMS

- **¿Qué hace un gestor de OLT que no hace un ACS?** Autoriza las ONT en la PON, les asigna perfil y VLAN y muestra su señal óptica y sus caídas; el ACS configura la parte de router del equipo (Wi-Fi, conexión, firmware).
- **Una ONT aparece en línea con buena señal, pero el cliente no navega. ¿Qué dato de la autorización conviene revisar?** La VLAN de Internet: si no es la de la zona, el tráfico no llega al BNG correcto.
- **¿Qué diferencia una caída por LOS de una por dying gasp?** LOS es pérdida de la luz (un problema de fibra); dying gasp es el aviso de la ONT de que se quedó sin energía.
- **¿Para qué sirve un preset en GenieACS?** Para aplicar automáticamente una configuración a los equipos que cumplen una condición, por ejemplo a cada equipo nuevo que llama con BOOTSTRAP.
- **¿Qué aporta Grafana si ya hay un NMS como Zabbix?** Tableros a medida: Grafana no recolecta datos, los muestra, tomándolos del NMS o de otras bases.
- **¿Por qué integrar las plataformas con APIs?** Para que los datos pasen de un sistema a otro sin copiarlos a mano, lo que ahorra tiempo y evita errores como una serie o una VLAN mal escritas.

### 30 · Automatización de red: scripts, Ansible y APIs

- **¿Por qué un script que lee la pantalla de la consola puede romperse con una actualización del equipo?** Porque la consola responde con texto pensado para personas; si el fabricante cambia el formato, el script ya no encuentra el dato. Las API responden con campos con nombre que no dependen de cómo se ve la pantalla.
- **¿Qué significa que un playbook sea idempotente?** Que aplicarlo una vez o varias deja el mismo resultado: solo cambia lo que no coincide con el estado deseado y no toca lo que ya estaba bien.
- **¿Qué aporta la configuración candidata de NETCONF?** Permite escribir los cambios en un borrador, validarlos y aplicarlos todos juntos con un commit, de modo que el equipo nunca queda medio configurado.
- **¿Para qué sirve el lote piloto en un cambio masivo?** Para descubrir un error con pocos equipos afectados, antes de que el programa lo repita en toda la red.
- **¿Qué tareas conviene automatizar primero?** Las que se repiten mucho y casi no pueden romper nada: consultas, inventarios, respaldos y diagnósticos.

### 31 · El NOC: monitoreo, alarmas e incidentes

- **¿Qué diferencia hay entre un evento y una alarma?** Un evento es cualquier cosa que un equipo informa; una alarma es un evento que indica un problema y pide atención.
- **¿Por qué un corte de fibra genera decenas de alarmas si la causa es una sola?** Porque cada equipo afectado avisa por su cuenta: cada ONT, el BNG por sus sesiones y el ACS por los equipos que dejan de reportar. La correlación las agrupa en una sola causa.
- **Muchas ONT del mismo barrio enviaron dying gasp antes de desconectarse. ¿Qué es lo más probable?** Un corte de electricidad en la zona: el dying gasp es el último aviso de una ONT que se queda sin energía. No hace falta una cuadrilla de fibra.
- **¿Para qué sirve un ticket maestro?** Para agrupar todos los reclamos causados por una misma falla masiva, investigarla una sola vez y cerrar todos los reclamos juntos cuando se resuelve.
- **¿Qué es la comunicación proactiva?** Avisar a los clientes afectados, y a atención al cliente, antes de que llamen: qué pasó, qué se está haciendo y cuándo se estima la solución.

### 32 · Seguridad en un telco

- **¿Cuáles son las tres cosas que protege un telco?** Su red y sus equipos, los datos de sus clientes y la continuidad del servicio.
- **¿Por qué el agujero negro (blackhole) detiene un DDoS pero no salva a la víctima?** Porque descarta todo el tráfico hacia la dirección atacada, el malo y el bueno: el resto de la red se salva, pero la víctima queda desconectada igual.
- **¿Qué es la suplantación (spoofing) y cómo ayuda un operador a frenarla?** Mandar paquetes con una dirección de origen falsa. El operador filtra los paquetes que salen de su red con direcciones que no le pertenecen (BCP 38).
- **¿Qué significa el principio de mínimo privilegio?** Que cada persona tiene solo los permisos que su trabajo requiere, asignados por su rol, y nada más.
- **¿Para qué sirve el registro de auditoría?** Para saber quién consultó o cambió qué, sobre qué cliente, cuándo y desde dónde, y así detectar abusos y responder reclamos con certeza.
- **En la respuesta a un incidente, ¿qué se hace primero: investigar a fondo o contener?** Contener: primero se frena el daño (aislar, bloquear) y después se investiga y se corrige la causa.

## Parte 4 · Los sistemas del negocio

### 33 · OSS y BSS: el mapa de los sistemas de un telco

- **¿Qué distingue a un BSS de un OSS?** El BSS se ocupa del cliente, el producto y el dinero (catálogo, CRM, órdenes, facturación, cobranza); el OSS, de la red y el servicio (inventario, aprovisionamiento, monitoreo, trabajo de campo).
- **¿Qué hace el orquestador entre los dos?** Traduce una orden comercial («activar este plan para este cliente») en las tareas técnicas que la red necesita, en el orden correcto, y avisa al BSS cuando el servicio queda activo.
- **¿Cuál es la cadena de datos del modelo SID?** Cliente, producto, servicio y recurso: el cliente compra un producto, que se implementa con servicios, que usan recursos de la red.
- **¿En qué tres grandes flujos divide eTOM la operación diaria?** Cumplimiento (de la venta al servicio funcionando), aseguramiento (que siga funcionando) y facturación (que se cobre bien).
- **¿Qué es la fuente de verdad de un dato?** El único sistema dueño de ese dato; los demás lo copian de él, y cuando hay diferencias, manda la fuente de verdad.

### 34 · BSS: del producto a la factura

- **¿Qué diferencia hay entre una oferta del catálogo y un servicio técnico?** La oferta es lo que se vende (nombre, precio, promoción); el servicio técnico es lo que la red debe configurar para cumplirla (perfil de velocidad, ONT, línea de voz). Separarlos permite cambiar uno sin tocar el otro.
- **Un cliente sube de plan el día 15 de un ciclo de 30 días. ¿Por qué su factura no coincide con ninguno de los dos precios?** Porque el sistema prorratea: cobra el plan viejo por los días que lo tuvo y el nuevo por los días restantes.
- **¿Para qué sirve la mediación si la red ya registra el uso?** Para juntar registros de muchos equipos en un mismo formato, quitar duplicados e incompletos y asociarlos al servicio correcto antes de ponerles precio.
- **¿Qué diferencia hay entre fraude y fuga de ingresos?** El fraude es intencional: alguien quiere no pagar o cargarle el consumo a otro. La fuga es un error de proceso o de sistemas que hace que un servicio entregado no se cobre bien.
- **¿Cómo se detecta un cliente que navega pero no se factura?** Conciliando sistemas: comparando las ONT activas en la red con los servicios del CRM y con las cuentas facturadas, registro por registro.

### 35 · Atención al cliente: canales, tickets y mesa de ayuda

- **¿Qué diferencia hay entre multicanal y omnicanal?** Multicanal es tener muchos canales, cada uno con su propio registro; omnicanal es que todos los contactos, entren por donde entren, queden en una sola historia del cliente.
- **¿Por qué existe el estado «resuelto» antes de «cerrado»?** Porque resuelto es lo que cree el operador y cerrado es la confirmación del cliente (o el paso de un plazo sin reclamos). Ese margen evita cerrar casos que siguen abiertos para el cliente.
- **Veinte clientes de la misma calle llaman sin servicio. ¿A dónde se escala?** Al NOC: varios clientes de una misma zona apuntan a una falla de red (una fibra o una OLT), no a un problema de cada casa.
- **¿Qué diferencia hay entre un incidente y un problema en ITIL?** El incidente es la interrupción que hay que restablecer cuanto antes; el problema es la causa de fondo de uno o varios incidentes, que hay que investigar para que no se repitan.
- **¿Por qué no conviene medir solo el tiempo medio de atención?** Porque premia cortar rápido, y eso baja la resolución al primer contacto: el cliente vuelve a llamar y el costo total sube.
- **¿Qué mide el NPS que no mide el CSAT?** El NPS mide si el cliente recomendaría al operador, es decir, la relación completa; el CSAT mide la satisfacción con una atención puntual.

### 36 · OSS: del pedido al servicio funcionando

- **¿Qué diferencia hay entre el inventario físico y el lógico?** El físico registra lo que se puede tocar (OLT, cables, cajas, splitters, ONT) y el lógico lo que se configura (perfiles, VLAN, IP, identificadores). Su valor está en que estén amarrados entre sí.
- **La fibra pasa frente a una casa, pero la respuesta es «no factible». ¿Por qué puede pasar?** Porque la caja terminal más cercana está llena o fuera del alcance de una acometida, o el cable que pasa es troncal y no tiene cajas en esa cuadra.
- **Nombra tres sistemas que toca el aprovisionamiento de un alta de fibra.** El gestor de la OLT (alta de la ONT y perfil), RADIUS (habilitar al suscriptor) y el ACS (configurar el Wi-Fi), además del inventario para reservar recursos.
- **¿Para qué sirve la correlación de alarmas?** Para agrupar muchas alarmas con una misma causa (por ejemplo, un corte de fibra) en un solo incidente con su causa probable y la lista de clientes afectados.
- **¿Por qué la app del técnico recoge el número de serie, la potencia y el puerto usado?** Para cerrar la orden, actualizar el inventario con lo que realmente se hizo y terminar el aprovisionamiento con los datos correctos.

### 37 · La planta en el mapa: GIS e inventario de red (OZMap y similares)

- **¿Qué es un GIS de planta y qué guarda?** Un mapa digital de la red física: postes, ductos, cables, fibras, cajas de empalme, splitters, cajas terminales y clientes, cada uno con sus datos y sus conexiones.
- **¿Por qué se reserva el puerto al vender?** Para que nadie más lo venda antes de la instalación. La reserva lo saca de los disponibles hasta que se instala o se cancela.
- **¿Para qué sirve registrar cada fusión en las cajas de empalme?** Para poder trazar el camino de la luz hilo por hilo, calcular el presupuesto óptico y saber qué clientes cuelgan de cada fibra.
- **Se corta un cable de distribución. ¿Cómo sabe el NOC a quién afecta?** El GIS sigue las fibras de ese cable hasta los splitters y las cajas terminales que alimentan, y de ahí a los clientes conectados en cada puerto.
- **¿Qué diferencia a NetBox de un GIS de planta como OZMap?** NetBox documenta sobre todo el inventario lógico y de equipos (interfaces, VLAN, direcciones IP); un GIS de planta dibuja la red física externa sobre el mapa, con cables, cajas y fusiones.
- **¿Qué es la deuda de documentación y cómo se evita que crezca?** La diferencia acumulada entre el mapa y la red real. Se evita confirmando el puerto en cada instalación, documentando las reparaciones y conciliando a diario el mapa con las ONT en línea.

### 38 · El orquestador: cómo una orden se vuelve configuración

- **¿Por qué conectar cada sistema del negocio directamente con cada sistema de la red se vuelve un problema?** Porque las integraciones se multiplican (cuatro sistemas que piden y cinco que ejecutan son veinte), las reglas quedan repetidas en varios lugares y nadie ve la orden completa cuando algo falla.
- **¿Qué diferencia hay entre una orden de negocio y un comando técnico?** La orden dice lo que el cliente compró («alta del plan 600»); los comandos son lo que cada sistema de red tiene que hacer para cumplirla (perfil en RADIUS, registro en la OLT, configuración en el ACS).
- **Si la OLT responde «estoy ocupada», ¿qué hace el orquestador? ¿Y si responde «esa ONT ya pertenece a otro cliente»?** En el primer caso es una falla transitoria: reintenta esperando cada vez un poco más. En el segundo es definitiva: deja de reintentar, deshace lo hecho y devuelve la orden como fallida con el motivo.
- **¿Qué es la compensación y por qué hace falta?** Es ejecutar el paso inverso de cada paso ya hecho, en orden contrario, cuando la orden falla a mitad de camino. Sin ella quedan recursos huérfanos, como cuentas sin cliente o puertos reservados que nadie usa.
- **¿Para qué sirven los adaptadores por fabricante?** Para que una orden genérica se traduzca al dialecto de cada equipo en un solo lugar; así agregar o cambiar un fabricante no obliga a tocar el CRM ni los demás sistemas.

## Parte 5 · Todo junto: procesos de punta a punta

### 39 · Construir la red: de la idea a la zona lista para vender

- **¿Qué es una casa «pasada»?** Una casa a la que la red llega lo bastante cerca, con una caja en su cuadra, como para conectarla con una instalación normal.
- **¿Por qué una casa pasada todavía puede no ser vendible?** Porque para ser conectable necesita además un puerto libre en una caja cercana, potencia certificada y estar registrada en el sistema.
- **¿Para qué sirve un OTDR?** Para ver la fibra por dentro: manda pulsos de luz y, por los ecos, muestra a qué distancia hay empalmes, cuánto pierde cada uno y dónde hay un problema.
- **¿Por qué la red aérea se usa tanto si es más vulnerable?** Porque cuesta mucho menos y se construye más rápido, al aprovechar los postes existentes.
- **¿Qué es el as-built y por qué importa?** El plano de lo que realmente se construyó. Cargado en el GIS, permite vender, asignar puertos y ubicar fallas; sin él, la red existe en la calle pero no en los sistemas.
- **Una zona tiene el costo por casa pasada más bajo de la ciudad. ¿Es seguro que conviene construirla primero?** No. Si la penetración esperada es baja, por falta de demanda o por mucha competencia, puede tardar más en devolver la inversión que una zona más cara con más clientes probables.

### 40 · Una instalación sin tocar nada

- **¿Qué dato tiene que coincidir entre la orden y el equipo para que la OLT acepte la ONT?** El número de serie de la ONT. Si el de la orden no coincide con el del equipo instalado, la OLT lo deja como «no autorizado».
- **¿Qué significa «pre-aprovisionar»?** Dejar preparada la red antes de que llegue el equipo: el usuario en RADIUS, el registro de la ONT en la OLT y la configuración lista para cuando la pida.
- **La ONT tiene luz y la OLT la ve en línea, pero tiene el Wi-Fi de fábrica y no navega. ¿Dónde se detuvo?** En la fase de gestión: nunca llegó al ACS, por ejemplo porque le falta la conexión de gestión o el DHCP de gestión no responde.
- **¿Por qué el ACS le pregunta al orquestador antes de configurar la ONT?** Para saber qué cliente tiene ese serial y mandarle los datos de ese cliente (usuario, Wi-Fi, voz) y no unos valores iguales para todos.
- **En la sesión de Internet, ¿quién decide si el cliente puede navegar y a qué velocidad?** RADIUS: el BNG le pregunta y RADIUS responde con un Access-Accept y el perfil de velocidad, o con un Access-Reject.

### 41 · Autogestión del Wi-Fi y actualizaciones de firmware

- **¿Por qué, con TR-069, el ACS tiene que mandar un Connection Request antes de cambiar la clave?** Porque en TR-069 la sesión siempre la abre el equipo. El Connection Request le pide a la ONT que abra una sesión ahora, sin esperar su próximo Inform periódico.
- **¿Qué cambia USP para que el pedido llegue casi al instante?** El equipo mantiene una conexión siempre abierta hacia un intermediario de mensajes, abierta desde adentro, así que el controlador le entrega el pedido de inmediato aunque esté detrás de un NAT.
- **Un cliente activó el horario de control parental para el celular de su hijo y no funciona. ¿Qué es lo primero que revisarías?** Si el celular usa una dirección MAC aleatoria o privada para esa red: si cambia de MAC, la regla deja de reconocerlo.
- **¿Para qué sirve el lote piloto si la ONT tiene dos bancos de memoria?** Los dos bancos protegen de una versión que no arranca, pero no de una que arranca con un error sutil. El piloto y la regla de parada detectan ese error antes de que llegue a todo el parque.
- **¿Por qué las campañas de firmware se hacen de madrugada?** Porque el equipo se reinicia y el cliente queda sin servicio unos minutos; de madrugada casi nadie lo nota.

### 42 · «No tengo Internet»: el diagnóstico por capas

- **¿Por qué el diagnóstico empieza por la luz y no por el Wi-Fi?** Porque cada capa depende de la de abajo: si no llega luz a la ONT, nada de lo que está arriba puede funcionar, así que revisar primero lo de abajo descarta ramas enteras.
- **La OLT dice que la ONT se desconectó con un «último aliento» (dying gasp). ¿Hay que mandar un técnico de fibra?** No. El último aliento es el aviso de que el equipo se quedó sin electricidad; hay que revisar el enchufe o el adaptador con el cliente.
- **Una ONT recibe −29 dBm. ¿Qué pasa y qué se hace?** La luz llega demasiado débil, por debajo del rango de trabajo; hay que buscar un conector sucio, una curva cerrada o un empalme dañado, normalmente con una visita.
- **La ONT está en línea con buena potencia, pero no hay sesión y la cuenta está suspendida. ¿Quién lo resuelve?** Cobranza: no es una avería. Al registrarse el pago, la reconexión es automática.
- **La prueba de velocidad desde la ONT da lo contratado, pero el celular del cliente mide la mitad. ¿Dónde está el problema?** Dentro de la casa: el Wi-Fi (distancia, paredes, canal congestionado) o el propio dispositivo. La red del operador está cumpliendo.

### 43 · Cambio de plan: la velocidad en caliente

- **¿Qué hace un mensaje CoA?** Le pide al BNG que cambie el perfil de una sesión que ya está abierta, por ejemplo la velocidad, sin cortarla. El BNG responde CoA-ACK si lo aplicó o CoA-NAK si no pudo.
- **¿Por qué conviene que la velocidad viva solo en el BNG?** Porque así cada cambio de plan es una sola operación en caliente. Si la OLT también limita, hay que cambiar dos sistemas y, si uno falla, el cliente queda atrapado en el límite más bajo.
- **Un cliente sube de un plan de 30 a uno de 45 el día 10 de un ciclo de 30 días. ¿Cuánto es el ajuste?** Crédito de 20 (20/30 de 30) y cargo de 30 (20/30 de 45): un ajuste de 10 a cobrar.
- **¿Por qué muchos operadores aplican las bajadas de plan al ciclo siguiente?** Para no devolver dinero a mitad de ciclo; el cliente conserva la velocidad alta hasta el cierre y el cambio entra limpio en la factura siguiente.
- **El BNG responde CoA-NAK una y otra vez. ¿Qué puede hacer el orquestador?** Leer el código de error del rechazo. Si el BNG conoce el plan pero no puede cambiarlo en caliente, cerrar la sesión con un Disconnect-Request: el equipo se reconecta y RADIUS le entrega el perfil nuevo. Si el plan no está configurado en el BNG, primero hay que crearlo en la red.

### 44 · Corte y reconexión: cómo se cobra el servicio (prepago y postpago)

- **¿Qué diferencia hay entre la fecha de vencimiento y la fecha de suspensión en postpago?** La de vencimiento es el último día para pagar sin estar en mora; la de suspensión llega después de los días de gracia, cuando se restringe el servicio si el pago no llegó.
- **¿Por qué el portal cautivo recupera más pagos que el corte total?** Porque el cliente entiende qué pasó y puede pagar en el momento desde su propia conexión; con el corte total cree que hay una avería, llama y no tiene cómo pagar desde casa.
- **¿Qué cambia si se suspende en la sesión (RADIUS y BNG) en lugar de en la fibra (gestor de OLT)?** En la sesión la ONT sigue conectada y visible, se puede mostrar un aviso y dejar abiertos el pago o la voz, y la reconexión toma segundos. En la fibra se cae todo, no hay aviso, se pierde la gestión y reconectar toma minutos.
- **¿Para qué casos sí conviene cortar en la fibra?** Cuando la relación con el cliente terminó o es ilegítima (contrato cerrado, conexión fraudulenta, equipo que no se devolvió), como último escalón de una deuda que no se paga y en redes cuyo BNG no admite CoA.
- **Un cliente pagó en un comercio y lo suspendieron igual. ¿Qué falló y cómo se evita?** El pago no se concilió a tiempo y el lote de suspensión corrió antes. Se evita suspendiendo solo después de conciliar y comparando cada día la lista de pagos con la de suspendidos.
- **¿Qué indicador muestra el costo oculto de cortar mal?** Las bajas después de un corte: clientes que, en vez de pagar y volver, se van con otro operador.

### 45 · Cuando se corta la fibra: alarmas y monitoreo proactivo

- **¿Qué diferencia hay entre una alarma de último aliento y una de pérdida de señal?** El último aliento es el aviso que manda la ONT al quedarse sin electricidad: es un problema de energía. La pérdida de señal significa que dejó de llegar luz sin aviso: suele ser un corte de fibra.
- **Caen con pérdida de señal todas las ONT de una caja, pero ninguna de las otras cajas del mismo puerto. ¿Dónde buscas?** En el ramal que llega a esa caja o en su splitter: es el tramo más bajo que comparten todas las afectadas.
- **¿Cómo sabe un OTDR a qué distancia está el corte?** Mide cuánto tarda en volver el reflejo del pulso de luz; como conoce la velocidad de la luz en la fibra, convierte ese tiempo en distancia.
- **¿Por qué se abre un solo ticket masivo en lugar de uno por cliente?** Porque es una sola falla: el ticket masivo concentra la causa y la reparación, y los reclamos de los afectados se asocian a él sin duplicar trabajo.
- **¿Por qué el aviso proactivo de un corte conviene mandarlo por SMS o por la app y no por correo?** Porque el cliente afectado no tiene Internet en su casa; el aviso debe llegar por un canal que funcione sin el servicio caído.
- **¿Qué permite la tendencia de potencia óptica?** Detectar fibras y conectores que se degradan semanas antes de la caída y repararlos con una visita preventiva, antes del reclamo.

## Parte 6 · La cadena de valor

### 46 · Cómo gana dinero un telco

- **¿Cuál es la diferencia entre CAPEX y OPEX?** El CAPEX es lo que se compra o construye una vez y dura años, como la fibra o la OLT; el OPEX es lo que se paga todos los meses para operar, como sueldos, energía o la salida a Internet.
- **Una zona tiene 2.000 hogares pasados y 500 clientes. ¿Cuál es su penetración?** 25 %: de cada cien hogares por los que pasa la red, veinticinco compraron el servicio.
- **¿Por qué subir la penetración baja el costo por cliente aunque no se tienda más fibra?** Porque el costo de pasar los hogares ya se gastó y es el mismo con pocos o muchos clientes; con más clientes se reparte entre más personas.
- **Un cliente deja 10 dólares de margen al mes y costó 330 conseguirlo y conectarlo. Si se va en el mes 20, ¿ganó o perdió dinero el operador?** Perdió: solo devolvió 200 de los 330 invertidos. Necesitaba quedarse al menos 33 meses para recuperar la inversión.
- **¿Por qué un churn alto aumenta también el gasto en adquisición?** Porque cada cliente que se va hay que reemplazarlo con otro nuevo, y cada nuevo cuesta su CAC y su conexión.
- **¿Qué indicador mejora cuando un problema de Wi-Fi se resuelve a distancia en vez de con una visita?** Baja el OPEX de soporte (una llamada cuesta mucho menos que una visita) y suele bajar el churn, porque el cliente queda resuelto antes.

### 47 · Regulación: las reglas del juego

- **¿Qué diferencia hay entre el Estado y el regulador en el sector?** El Estado, normalmente un ministerio, define la política; el regulador es la agencia técnica que la convierte en reglas, habilita a los operadores, asigna espectro, controla la calidad y sanciona.
- **¿Por qué el Wi-Fi de un vecino puede interferir con el tuyo y no pasa lo mismo entre dos operadores móviles?** Porque el Wi-Fi usa bandas de uso libre que todos comparten, mientras que cada operador móvil tiene bandas con licencia exclusiva en su zona.
- **Un cliente reclamó y no quedó conforme con la respuesta. ¿Qué puede hacer?** Acudir al regulador o a la autoridad de consumo, que pedirá información y descargos al operador y resolverá.
- **¿La neutralidad de red prohíbe toda gestión del tráfico?** No. Permite medidas razonables, transparentes y no discriminatorias, como proteger la red de un ataque o administrar una congestión excepcional; prohíbe bloquear, frenar o favorecer contenidos según quién los ofrece.
- **Una empresa aliada pide la base de clientes para ofrecerles un seguro. ¿Qué regla entra en juego?** La de protección de datos personales: los datos solo pueden usarse para otro fin si el cliente dio su consentimiento.
- **¿De dónde sale el dinero de los fondos de servicio universal?** Principalmente de aportes que pagan los propios operadores, un porcentaje de sus ingresos, que el Estado usa para conectar zonas no rentables.

### 48 · La cadena de valor de punta a punta

- **¿Cuál es la diferencia entre el eslabón de demanda y el de cobertura?** Demanda responde dónde hay mercado y cuánto puede pagar; cobertura responde desde qué direcciones se puede vender hoy porque la red llega y tiene lugar libre.
- **¿Qué pasa si una zona se construye pero no se carga en el inventario?** La red existe pero el negocio no la ve: la consulta de cobertura dice que no hay factibilidad y la zona no vende.
- **Un cliente fue instalado pero llama el mismo día porque no navega. ¿Qué eslabón falló probablemente?** La activación: la ONT quedó instalada, pero su configuración o su autorización en RADIUS y el BNG no llegaron.
- **¿Por qué «servicio activo sin factura» es tan peligroso?** Porque el cliente usa la red sin pagar y nadie lo nota, ya que el cliente no reclama; es ingreso perdido que solo aparece en una auditoría o conciliación.
- **¿Por qué datos e IA y gobierno se dibujan como un piso y no como un eslabón más de la fila?** Porque no son una etapa por la que pasa el cliente, sino capacidades que sostienen a todas las etapas: la información para decidir y los responsables, reglas y controles.

### 49 · Hacia dónde va: redes programables, nuevas fibras, datos e IA

- **¿Qué separa SDN que antes estaba junto en cada equipo?** El control de la red (las decisiones de cómo mover el tráfico), que pasa a un controlador central, de la parte que mueve los paquetes, que sigue en los equipos.
- **¿Qué diferencia principal tiene USP frente a TR-069?** El equipo queda conectado de forma permanente y avisa con eventos, así que los pedidos y diagnósticos ocurren en segundos; con TR-069 el equipo llama cada cierto tiempo y hay que esperar.
- **¿Por qué se puede pasar de GPON a XGS-PON o a 50G-PON sin cambiar la fibra?** Porque cada generación usa su propia longitud de onda; con un filtro de coexistencia en la central, todas viajan por la misma fibra y el mismo splitter, y solo se cambian la OLT y la ONT.
- **¿Qué es MLO en Wi-Fi 7?** La operación multienlace: un dispositivo usa varias bandas a la vez, por ejemplo 5 y 6 GHz, para ganar velocidad y no depender de una sola si se congestiona.
- **Un modelo de bajas marca a casi todos los clientes como «en riesgo». ¿Cuál es el problema?** Se gastan ofertas de retención en muchos clientes que se iban a quedar igual; el costo de las falsas alarmas puede superar lo que se salva.
- **¿Qué tres reglas protegen a un telco que usa agentes de IA en la operación?** Permisos mínimos para el agente, aprobación de una persona para las acciones con impacto y registro de todo lo que el agente consulta y hace.
