---
titulo: "De la casa al core: ONT, OLT, BNG y la sesión del cliente"
curso: "Cómo funciona un telco"
posicion: "Capítulo 19 de 49"
url: https://aaramirez.github.io/telco/19-de-la-casa-al-core.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De la casa al core: ONT, OLT, BNG y la sesión del cliente

*El equipo de la casa (ONT) y el de la central (OLT) forman la parte óptica, y un equipo más adentro (el BNG) es el que reconoce al cliente, le da su dirección y le aplica la velocidad que pagó.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/19-de-la-casa-al-core.html.

Que la luz llegue a la casa no significa que el cliente tenga Internet. Una **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de la casa, puede estar perfectamente conectada, con la luz verde encendida, y aun así el cliente no navega. Entre la casa y el **core** (núcleo), la parte central de la red del operador, hay dos trabajos distintos: uno es **mover la luz** y el otro es **reconocer al cliente** y abrirle la puerta. Los hacen equipos distintos, y suelen atenderlos equipos de personas distintos.

Este capítulo sigue el camino de un pedido desde la ONT, pasa por la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de fibra de la central, y por la red de agregación (*aggregation network*) y llega al **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo que decide quién navega, con qué dirección y a qué velocidad.

> **Imagínalo así.** La caseta de vigilancia de una urbanización: la reja (OLT) deja pasar a los vecinos registrados, y la caseta (BNG) verifica quién es cada uno, le da su pase y le dice por qué vías puede circular.

*Diagrama: **Dónde estamos.** Este capítulo recorre el tramo que va de la ONT al BNG, pasando por los **splitters** (divisores ópticos) y la OLT. Toca tres capas: la física (*physical layer*: la luz), la de enlace (*data link layer*: la **PON**, *Passive Optical Network* o red óptica pasiva, y las etiquetas que separan el tráfico de cada servicio) y la de red (*network layer*), porque en el BNG el cliente recibe la dirección con la que se le reconoce en Internet.* ([ver el diagrama](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html#19-diagrama-1))

## ONT y ONU: el equipo de la casa

La **ONT** es la caja que el técnico deja en la casa, conectada a la fibra. Por un lado tiene el **puerto** (*port*) óptico, la boca donde entra la fibra; por el otro, lo que el cliente usa: puertos de red para cable, a veces un puerto para el teléfono fijo y, casi siempre, **Wi-Fi**, el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11. Como vimos en el capítulo 18, cuando un mismo equipo atiende a varios clientes, como en un edificio, se le llama **ONU** (*Optical Network Unit*, unidad de red óptica); en el día a día los dos nombres se usan igual.

Hay dos grandes tipos de ONT:

- **Puente** (*bridge*; en la jerga, SFU, *Single Family Unit*, unidad unifamiliar): solo convierte la luz en señal de red y la entrega por un puerto. El **router** (enrutador), el equipo que dirige el tráfico entre la red de la casa e Internet, es otro equipo, del cliente o del operador. Es común en empresas y en clientes que quieren su propio router.
- **Con router integrado** (HGU, *home gateway unit*, unidad de pasarela del hogar): en una sola caja tiene la parte óptica, el router, el Wi-Fi, a veces el teléfono. Es lo más común en las casas, porque es un solo equipo que instalar, gestionar y cambiar.

Las luces del frente cuentan mucho. La luz **PON** encendida fija dice que la ONT completó su activación con la OLT. La luz **LOS** (*Loss of Signal*, pérdida de señal), normalmente roja, dice que no le llega luz: fibra rota, conector sucio o desconectado. Saber leer esas dos luces resuelve la mitad de las llamadas de soporte.

## OLT: el equipo de la central y su conexión hacia el core

La **OLT** vive en un nodo o en una central. Suele ser un chasis con tarjetas: unas tienen los puertos PON que van hacia la calle, normalmente 8 o 16 por tarjeta; otras tienen los puertos de subida (*uplinks*) que la conectan con el resto de la red a 10 o 100 Gbps (gigabits por segundo). Una OLT grande puede atender a varios miles de casas.

La OLT no reconoce clientes por su nombre ni les da direcciones de Internet. Su trabajo es la parte óptica: activar las ONT, repartir los turnos de subida, separar el tráfico de cada servicio y entregarlo hacia arriba marcado con su **VLAN** (*Virtual Local Area Network*, red de área local virtual), una etiqueta que dice a qué red virtual pertenece cada **trama** (*frame*, el bloque de datos de la capa de enlace); el capítulo 4 explica las VLAN. Es la reja de la urbanización: deja pasar a los vecinos registrados, pero no les da el pase.

Por encima de las OLT está la **red de agregación**: **switches** (conmutadores) o routers que juntan el tráfico de muchas OLT y lo llevan hasta el BNG. Agregar es juntar: diez OLT con miles de clientes cada una terminan en un par de enlaces gruesos hacia el **borde** (*edge*) de la red, donde la red del operador se encuentra con sus clientes.

*Diagrama: **De la casa al core.** De izquierda a derecha: la ONT y el Wi-Fi en la casa; la OLT y la agregación, que mueven luz y tramas etiquetadas con VLAN; el BNG, que reconoce al cliente con ayuda de un servidor de autenticación y le da su dirección; y el core, que lleva el tráfico a Internet. Las dos llaves de abajo separan la parte óptica de la parte de sesión: cuando algo falla, la primera pregunta es en cuál de las dos está el problema.* ([ver el diagrama](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html#19-diagrama-4))

## Cuando el número de serie no coincide: la ONT que no se registra

Como vimos en el capítulo 18, cuando una ONT se enciende, la OLT le pregunta su **número de serie** (*serial number*) y lo busca en su lista de equipos autorizados. Esa lista se llena antes de la instalación: cuando se vende el servicio, un sistema registra qué ONT va a qué cliente, en qué OLT, en qué tarjeta y en qué puerto.

Si el número que responde la ONT no está en la lista de ese puerto, la OLT no la configura. La ONT queda en una lista de equipos **no autorizados**, con la luz PON parpadeando, y el cliente no tiene nada: ni Internet, ni teléfono, ni televisión. Las causas más comunes son humanas:

- El técnico instaló una ONT distinta de la que se cargó en el sistema, por ejemplo porque cambió el equipo en la camioneta.
- Alguien escribió mal el número al registrarlo: una O por un cero, una I por un uno.
- La ONT se conectó a un puerto PON distinto del que se registró, porque la caja de la calle no estaba donde decía el plano.

La solución es corregir el dato, no tocar la fibra. Muchos operadores evitan el problema con un método alternativo: en lugar del número de serie, la OLT pide una **clave de registro** (en la jerga, LOID, *Logical ONU Identifier*, identificador lógico de ONU, o contraseña de la ONT) que el técnico escribe en el equipo, o el sistema de instalación lee el número con la cámara del celular del técnico.

## Internet, voz, TV y gestión por canales separados

Una misma ONT lleva varios servicios, y cada uno viaja por su propio canal, de punta a punta. Así un problema en uno no afecta a los demás, y cada uno recibe el trato que necesita: la voz, prioridad absoluta; el Internet, lo que quede.

Para verlo, sigue una llamada desde el teléfono fijo de la casa. El teléfono está conectado al puerto de voz de la ONT, y la ONT le tiene reservada a la voz una salida lógica propia, una **conexión WAN** (*Wide Area Network*, red de área amplia): una puerta hacia la red del operador que solo usa ese servicio. Al cruzar esa puerta, cada trama de la llamada recibe la etiqueta de la VLAN de voz.

Ya en la fibra, la **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits), la variante de PON más extendida, lleva la llamada por un canal lógico solo para ella, el **puerto GEM** (de *GPON Encapsulation Method*, método de encapsulación de GPON). Y como en la subida las ONT hablan por turnos (capítulo 18), la voz espera el suyo en un **T-CONT** (*Transmission Container*, contenedor de transmisión) con turnos frecuentes y garantizados, para que la conversación no se entrecorte. Al llegar a la OLT, la etiqueta de la VLAN es lo que la sigue distinguiendo, y la agregación la usa para entregarla a la plataforma de telefonía.

El Internet hace el mismo recorrido por su propia puerta, con turnos más flexibles, y termina en el BNG. La televisión termina en la plataforma de video y la gestión, en los sistemas que administran las ONT.

El canal de **gestión** (*management*) merece una mención aparte. Es la puerta por la que el operador entra a la ONT para cambiar la clave del Wi-Fi, actualizar el software o diagnosticar un problema (el capítulo 28 lo explica). Como va separado del Internet, sigue funcionando aunque la sesión de Internet del cliente esté caída o suspendida.

> **Laboratorio interactivo: Cada servicio por su camino**
>
> Elige un servicio para ver su camino dentro de la ONT, de la casa a la fibra. Después simula una falla y mira qué servicios siguen funcionando y quién tendría que atenderla.
>
> Se usa en la página: https://aaramirez.github.io/telco/19-de-la-casa-al-core.html#19-lab-2

## El BNG: la puerta a Internet

El **BNG** es el primer equipo, viniendo desde la casa, que sabe **quién es** el cliente. Antes se le llamaba **BRAS** (*Broadband Remote Access Server*, servidor de acceso remoto de banda ancha), y muchos lo siguen llamando así. Es un router potente, ubicado en el borde de la red del operador, donde terminan las conexiones de decenas o cientos de miles de clientes.

Sus tareas son la caseta de vigilancia completa:

- **Reconocer al cliente.** Le pregunta a un **servidor** (*server*) llamado **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por marcación) si ese usuario existe y está al día. El capítulo 20 cuenta esa conversación.
- **Darle una dirección IP** (*Internet Protocol address*, dirección del protocolo de Internet), el número que lo identifica en la red, sin la cual no puede hablar con nadie en Internet.
- **Aplicarle su plan**: limitar la velocidad a la que pagó, darle prioridad a ciertos tráficos o redirigirlo a una página de pago si está suspendido.
- **Llevar la cuenta**: cuánto tiempo estuvo conectado y cuántos datos usó.
- **Traducir direcciones** cuando hace falta compartir direcciones públicas (lo veremos al final del capítulo).

El conjunto de todo eso, desde que el cliente se conecta hasta que se desconecta, se llama **sesión** (*session*). Cada cliente tiene una sesión viva en el BNG, y cuando el agente de soporte dice «la sesión está arriba» o «la sesión no levanta» está hablando de esto.

## PPPoE e IPoE: abrir una sesión

Hay dos maneras de abrir una sesión en el BNG, y cada operador elige una. Las dos terminan igual: el cliente reconocido, con una dirección IP y su perfil de velocidad aplicado. Cambia cómo se identifica.

### PPPoE: usuario y clave

**PPPoE** (*PPP over Ethernet*, PPP sobre Ethernet) lleva el protocolo **PPP** (*Point-to-Point Protocol*, protocolo punto a punto) dentro de tramas **Ethernet**, la norma de las redes locales cableadas IEEE 802.3. Viene de los tiempos de la conexión por módem telefónico, cuando el cliente marcaba un número y escribía su usuario y su clave. Hoy la ONT hace lo mismo sola: tiene guardados un usuario y una clave y, al encenderse, abre un «túnel» lógico con el BNG y se identifica. La conversación tiene cuatro momentos:

1. **Descubrimiento.** La ONT grita a toda la red «¿hay algún BNG?»; el BNG responde «aquí estoy»; la ONT pide abrir una sesión y el BNG le da un número de sesión.
2. **Acuerdo del enlace.** Los dos se ponen de acuerdo en las reglas de la conversación, como el tamaño máximo de cada paquete y la forma de identificarse.
3. **Autenticación** (*authentication*). La ONT manda su usuario y su clave; el BNG se los consulta a RADIUS, que responde con un sí y el perfil del cliente, o con un no.
4. **Dirección.** El BNG le entrega a la ONT su dirección IP y la de los servidores **DNS** (*Domain Name System*, sistema de nombres de dominio), los que traducen nombres de sitios a direcciones IP. Desde ese momento, el cliente navega.

PPPoE tiene una ventaja clara: el usuario identifica al cliente, sin importar por dónde se conecte. Su costo es que cada paquete lleva unos bytes extra de sobre, y que el usuario y la clave tienen que estar bien escritos en la ONT. Cuando no lo están, la sesión no levanta y el cliente no navega, aunque la luz esté perfecta.

*Diagrama: **Los sobres de un paquete, tramo por tramo.** Cada columna es un tramo del camino y cada barra, un sobre. El **paquete** IP (*IP packet*, cada bloque de datos con su dirección de origen y de destino) del cliente (azul) va dentro de PPP y PPPoE, dentro de una trama Ethernet con su VLAN, dentro de un puerto GEM, y todo eso viaja como luz. La OLT quita el sobre GEM; el BNG quita PPPoE, PPP y la VLAN, y entrega el paquete IP al core con sus propios sobres.* ([ver el diagrama](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html#19-diagrama-6))

*Diagrama: **La sesión PPPoE, paso a paso.** Tres participantes: la ONT, el BNG y el servidor RADIUS. Primero el descubrimiento (cuatro mensajes con nombres que empiezan con PAD, de *PPPoE Active Discovery*, descubrimiento activo de PPPoE); luego el acuerdo del enlace (LCP, *Link Control Protocol*, protocolo de control del enlace); después la autenticación, en la que el BNG le pregunta a RADIUS; luego la entrega de la dirección IP (IPCP, *IP Control Protocol*, protocolo de control de IP), y al final el BNG avisa a RADIUS que la sesión empezó, para la contabilidad (*accounting*). Los mensajes de PPP van en verde (enlace) y los de RADIUS, en rosa (aplicación).* ([ver el diagrama](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html#19-diagrama-3))

### IPoE: el puerto es la identidad

**IPoE** (*IP over Ethernet*, IP sobre Ethernet) evita el usuario y la clave. La ONT pide una dirección con **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), el mismo protocolo que usa cualquier celular para conectarse a un Wi-Fi (el capítulo 8 lo explica). El truco está en la OLT: cuando el pedido pasa por ella, le agrega una nota que dice **por dónde entró**: qué OLT, qué tarjeta, qué puerto PON y qué ONT. A esa nota se le llama **opción 82** (*option 82*; en la norma, *DHCP Relay Agent Information Option*, opción de información del agente de retransmisión DHCP).

El BNG usa esa nota como identidad: le pregunta a RADIUS «¿quién está conectado en este puerto?», y RADIUS responde con el cliente y su perfil. Es como si la caseta reconociera al vecino por la casa de la que sale, sin pedirle documento.

IPoE es más simple para el cliente y para el técnico, no hay clave que escribir, y su sobre es más liviano. A cambio, depende de que la red sepa exactamente dónde está cada ONT: si un técnico cambia una ONT de puerto sin actualizar el sistema, el cliente aparece «en otra casa».

*Diagrama: **La sesión IPoE con DHCP.** La ONT pide una dirección (Discover); la OLT le agrega la opción 82 con el puerto por el que entró; el BNG consulta a RADIUS con ese dato y recibe el perfil; luego vienen la oferta, el pedido y la confirmación de DHCP; y al final la contabilidad. Los mensajes DHCP van en azul y los de RADIUS, en rosa; los dos son protocolos de aplicación y aquí el color solo sirve para distinguirlos.* ([ver el diagrama](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html#19-diagrama-5))

### Práctica (en la terminal): Mira tu propia concesión de DHCP

Tu computadora pide su dirección con el mismo DHCP que usa la ONT en IPoE, solo que se la pide a tu router. Mira qué le respondieron:

```
# Windows
ipconfig /all

# macOS (en0 suele ser el Wi-Fi)
ipconfig getpacket en0

# Linux
nmcli -f DHCP4 device show
```

1. Busca tu dirección **IPv4** (*Internet Protocol version 4*, versión 4 del protocolo IP), la **puerta de enlace** (*default gateway*, el router al que tu equipo manda todo lo que sale de la casa) y los servidores DNS.
2. Busca quién te dio la dirección: en Windows, «Servidor DHCP»; en macOS, `server_identifier`; en Linux, `dhcp_server_identifier`.
3. Busca por cuánto tiempo te la dio: en Windows, «Concesión obtenida» y «La concesión expira»; en macOS y Linux, `lease_time`, en segundos (en macOS aparece en hexadecimal).

**Qué observar:** quien responde es casi siempre tu router o tu ONT, con una dirección privada como `192.168.1.1`. La **concesión** (*lease*) tiene fecha de vencimiento y tu equipo la renueva solo antes de que venza. La ONT hace lo mismo con el BNG, pero allí la respuesta depende de lo que RADIUS diga del puerto por el que entró el pedido.

## CGNAT en el borde

Las direcciones IPv4 públicas, las que identifican a un equipo en Internet, se agotaron hace años. Un operador que crece no consigue suficientes para darle una a cada cliente, y comprarlas en el mercado es caro. La salida más común es el **CGNAT** (*Carrier-Grade NAT*, NAT de nivel de operador), donde **NAT** (*Network Address Translation*, traducción de direcciones de red) es cambiar unas direcciones por otras al pasar por un equipo.

Funciona como el NAT del router de la casa, pero un piso más arriba. El BNG le da a cada cliente una **dirección privada** (*private address*), que no sirve para salir a Internet por sí sola, del rango reservado para esto, `100.64.0.0/10`. Cuando el tráfico sale a Internet, un equipo de CGNAT, que puede ser el propio BNG, lo traduce a una dirección pública compartida por decenas de clientes. A cada cliente le toca un bloque de **puertos** de esa dirección (aquí *port* es otra cosa: un número que distingue cada conversación dentro de una misma dirección IP), como si un edificio entero compartiera un número de teléfono y cada departamento tuviera su extensión. El flujo paso a paso, con la traducción de ida y la de vuelta, está en el capítulo 5.

Para navegar, ver videos o usar redes sociales, el cliente no nota la diferencia. Sí la nota quien quiere **recibir** conexiones desde afuera: ver sus cámaras de seguridad desde el celular, montar un servidor de juegos o abrir un puerto para trabajar desde casa. Detrás de CGNAT, esas conexiones no encuentran el camino. Por eso muchos operadores venden una IP pública fija como servicio adicional.

El CGNAT también obliga a guardar **registros** (*logs*): si una autoridad pregunta quién usaba una dirección pública a cierta hora, el operador tiene que poder decir qué cliente tenía ese bloque de puertos en ese momento. La salida de largo plazo es **IPv6** (*Internet Protocol version 6*, versión 6 del protocolo IP), con direcciones de sobra para todos (capítulo 5); mientras tanto, la mayoría de los operadores da las dos.

### Práctica (en la terminal): Averigua si estás detrás de CGNAT

Compara la dirección pública con la que sales a Internet con las direcciones de los primeros saltos del camino.

```
# Windows (en PowerShell escribe curl.exe)
curl.exe -s https://api.ipify.org
tracert -d -h 4 1.1.1.1

# macOS y Linux
curl -s https://api.ipify.org
traceroute -n -m 4 1.1.1.1
```

1. Anota la dirección que devuelve el primer comando: es la dirección pública con la que te ven los sitios que visitas.
2. En la traza, el primer salto es tu router. Fíjate si alguno de los saltos siguientes empieza con `100.` y un segundo número entre 64 y 127.
3. Si puedes entrar a la página de estado de tu router, busca la dirección «WAN» o «Internet» y compárala con la del paso 1. Mira, pero no cambies nada.

**Qué observar:** si la dirección WAN del router está en `100.64.0.0/10` o no coincide con la pública, compartes la dirección con otros clientes: estás detrás de CGNAT. Si coinciden, tienes una dirección pública propia, al menos por ahora. Algunos saltos pueden responder con asteriscos: hay equipos que no contestan, y es normal. Si usas una **VPN** (*Virtual Private Network*, red privada virtual), verás la dirección y el camino de la VPN, no los de tu operador.

> **Así lo hace un operador.** Un técnico termina una instalación **FTTH** (*fiber to the home*, fibra hasta el hogar): la fibra llega con buena potencia, la ONT enciende, pero la luz PON parpadea y el cliente no tiene servicio. En la OLT la ONT aparece como «no autorizada». Al revisar, el número de serie cargado en el sistema de órdenes no es el del equipo instalado: en la bodega se cambió la ONT por otra del mismo modelo y nadie actualizó la orden. La solución toma minutos: corregir el número en el sistema, que vuelve a mandar la orden a la OLT, y la ONT se activa sola. Para que no se repita, el operador hace que el técnico escanee el código del equipo con su celular al instalarlo, de modo que el número viaja al sistema sin que nadie lo escriba.

> **En la práctica.** Cuando un cliente dice «no tengo Internet», la primera pregunta es si el problema está en **la luz** o en **la sesión**. Si la ONT tiene la luz LOS roja o la OLT la ve caída, es un problema óptico: fibra, conector o equipo, y lo atiende una cuadrilla de calle o el equipo de red de acceso. Si la ONT está en línea pero la sesión no levanta en el BNG (clave equivocada, cliente suspendido, perfil mal cargado), es un problema de sesión, y se resuelve desde una pantalla, sin visita. Distinguirlos ahorra visitas técnicas y horas de cliente sin servicio.

### Pruébate

- **¿Qué diferencia hay entre una ONT tipo puente y una con router integrado?**
  Respuesta: La de tipo puente solo convierte la luz en señal de red y necesita un router aparte; la de router integrado (HGU) trae en una caja la parte óptica, el router y el Wi-Fi.
- **Una ONT recién instalada tiene luz, pero aparece en la OLT como «no autorizada». ¿Cuál es la causa más probable?**
  Respuesta: Que su número de serie no coincide con el registrado para ese puerto: se instaló otro equipo o el número se cargó mal.
- **¿Qué equipo le da al cliente su dirección IP y le aplica la velocidad de su plan?**
  Respuesta: El BNG, con los datos que le entrega el servidor RADIUS.
- **En IPoE no hay usuario ni clave. ¿Cómo sabe el BNG quién es el cliente?**
  Respuesta: Por la opción 82 que agrega la OLT al pedido DHCP: dice por qué OLT, tarjeta, puerto y ONT entró el pedido, y RADIUS asocia ese puerto con un cliente.
- **¿Por qué el operador puede entrar a la ONT de un cliente cuya sesión de Internet está caída?**
  Respuesta: Porque la gestión hace su propio recorrido, de la ONT a los sistemas que la administran, sin pasar por la sesión de Internet del BNG.
- **Un cliente con CGNAT no puede ver sus cámaras desde afuera de su casa. ¿Por qué?**
  Respuesta: Porque comparte la dirección pública con otros clientes y las conexiones que llegan desde Internet no saben a cuál de ellos ir. Necesita una IP pública propia o usar IPv6.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **MTU** (*Maximum Transmission Unit*, unidad máxima de transmisión) y por qué con PPPoE baja de 1.500 a 1.492 bytes? ¿Qué falla si nadie la ajusta?
   Pista: busca «MTU PPPoE 1492» y «MSS clamping».
2. ¿Qué son PAP y CHAP, las dos formas clásicas de identificarse en PPP, y por qué una es más segura que la otra?
3. ¿En qué documento se reservó el rango `100.64.0.0/10` para CGNAT, y por qué no se usaron las direcciones privadas de siempre, como `10.0.0.0/8`?
   Pista: busca «[RFC 6598](https://www.rfc-editor.org/rfc/rfc6598)».
4. La opción 82 lleva el puerto en dos subopciones, *circuit-id* y *remote-id*. ¿Por qué cada fabricante de OLT las escribe con un formato distinto y qué problema le causa eso a un operador que cambia de proveedor?
   Pista: busca «option 82 circuit-id format» y el documento TR-101 del Broadband Forum.
5. ¿Qué es la **doble pila** (*dual stack*) y cómo recibe una casa todo un bloque de direcciones IPv6 en vez de una sola?
   Pista: busca «delegación de prefijo DHCPv6» (*DHCPv6 prefix delegation*).

### Para saber más

- [BNG: la puerta de banda ancha, el curso que lo lleva a fondo](https://aaramirez.github.io/bng/temario.html) · curso
- [Broadband network gateway (Wikipedia, en inglés)](https://en.wikipedia.org/wiki/Broadband_network_gateway) · lectura
- [PPPoE (Wikipedia)](https://es.wikipedia.org/wiki/PPPoE) · lectura
- [RFC 2516: un método para transmitir PPP sobre Ethernet](https://www.rfc-editor.org/rfc/rfc2516) · norma
- [Carrier-grade NAT (Wikipedia, en inglés)](https://en.wikipedia.org/wiki/Carrier-grade_NAT) · lectura
