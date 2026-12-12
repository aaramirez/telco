---
titulo: "Capas: el modelo OSI y TCP/IP"
curso: "Cómo funciona un telco"
posicion: "Capítulo 03 de 49"
url: https://aaramirez.github.io/telco/03-capas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Capas: el modelo OSI y TCP/IP

*Las redes funcionan porque el problema se divide en capas que se ocupan cada una de una sola cosa, y cada capa confía en que la de abajo hace su trabajo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/03-capas.html.

En el capítulo 1 seguimos un clic desde el celular hasta un **servidor** (*server*) lejano, la máquina que responde los pedidos. Pasó por más de una docena de máquinas, cada una de un fabricante distinto, y todas se entendieron. ¿Cómo es posible que un teléfono de una marca, un **router** (*router*, enrutador: el equipo que decide por dónde va cada mensaje) de otra, una **fibra óptica** (*optical fiber*) fabricada en un tercer país y un servidor en otro continente cooperen sin conocerse? La respuesta es una idea muy simple que sostiene toda la industria: **dividir el problema en capas** (*layers*).

Este capítulo presenta esas capas, explica cómo un mensaje se envuelve y se desenvuelve al pasar por ellas y te da el vocabulario que se usa todos los días en soporte y en el **centro de operaciones de red** (*Network Operations Center*, NOC): «es capa 1», «es un problema de capa 2», «la capa 7 está bien».

> **Imagínalo así.** Una carta dentro de un sobre, dentro de una saca de correo, dentro de un camión. Quien escribe la carta no sabe nada de camiones; el chofer no abre los sobres; el empleado que arma las sacas solo lee el código postal. Cada nivel mira su propia etiqueta, hace su parte y confía en que los demás harán la suya.

*Diagrama: **Dónde estamos.** Este capítulo no se detiene en un tramo del viaje: enciende las cinco capas y todas las estaciones, porque las capas son el idioma con que se describe cualquier equipo de la red, de la casa al servidor.* ([ver el diagrama](https://aaramirez.github.io/telco/03-capas.html#03-diagrama-1))

## Por qué dividir en capas

Imagina que tuvieras que diseñar, tú solo, todo lo necesario para que una foto llegue de tu celular al de un amigo en otro país. Tendrías que decidir cómo convertir la foto en señales, cómo viajan esas señales por el aire y por una fibra, cómo se encuentra el camino entre miles de redes, qué pasa si se pierde un pedazo y cómo sabe el otro teléfono que eso es una foto y no un audio. Es demasiado para un solo diseño.

Los ingenieros resolvieron ese problema como se resuelve cualquier problema grande: partiéndolo en problemas pequeños, uno encima del otro. Cada pedazo es una **capa**, y cada capa tiene tres reglas:

- Se ocupa de **una sola tarea**: mover bits, entregar al vecino, encontrar el camino, cuidar la conversación o entender el contenido.
- **Le presta un servicio a la capa de arriba** y usa el servicio de la capa de abajo, sin preguntar cómo lo hace.
- **Habla con su par** del otro lado: la capa de red del celular «conversa» con la capa de red del router, aunque físicamente el mensaje baje y suba por las demás.

La ganancia es enorme. Si mañana aparece una fibra más rápida, solo cambia la capa física; las páginas web siguen funcionando igual. Si se inventa una aplicación nueva, no hay que tocar los routers. Y cada fabricante puede especializarse en una capa: unos hacen fibra, otros **switches** (conmutadores), los equipos que conectan a los vecinos de una misma red, otros routers, otros aplicaciones, y todo encaja porque las fronteras entre capas están escritas en normas públicas.

## Las siete capas de OSI, una por una

En los años setenta y ochenta, la Organización Internacional de Normalización (**ISO**, *International Organization for Standardization*) publicó un modelo de referencia para ordenar esta idea: el modelo **OSI** (*Open Systems Interconnection*, interconexión de sistemas abiertos), con siete capas. Se numeran de abajo hacia arriba, y de ahí vienen expresiones como «capa 2» o «capa 7». En inglés se llaman *Physical*, *Data Link*, *Network*, *Transport*, *Session*, *Presentation* y *Application*.

### 1 · Física

Mueve **bits** (*binary digits*, dígitos binarios), los unos y ceros de la información, de un punto a otro como algo físico: pulsos de luz en una fibra, voltajes en un cable de cobre, ondas de radio en el aire. Le importan los conectores, los colores de la luz, la potencia de la señal y la distancia. No sabe qué significan los bits; solo los transporta. Es el tema del capítulo 2.

### 2 · Enlace

Entrega un bloque de datos, la **trama** (*frame*), al equipo vecino directo: del celular al router **Wi-Fi** (el nombre comercial de las redes locales inalámbricas que siguen la norma 802.11 del **IEEE**, *Institute of Electrical and Electronics Engineers*, Instituto de Ingenieros Eléctricos y Electrónicos), de la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo del operador en la casa, a la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las ONT de una zona, de un switch a otro. Usa direcciones físicas (las direcciones **MAC**, de *Media Access Control*, control de acceso al medio) y detecta si la trama llegó dañada. **Ethernet**, la norma IEEE 802.3 de las redes locales cableadas, y Wi-Fi viven aquí; el capítulo 4 los explica.

### 3 · Red

Encuentra el camino a través de muchas redes, **salto** (*hop*) a salto, hasta el destino final. Usa las **direcciones IP** (*IP addresses*, de *Internet Protocol*, protocolo de Internet), los números que identifican a cada equipo en Internet, y la deciden los **routers**. Es la capa que hace posible Internet como «red de redes» (capítulos 5 y 6).

### 4 · Transporte

Cuida la conversación de **punta a punta** (*end-to-end*): que lleguen todos los pedazos, en orden, y que cada uno se entregue a la aplicación correcta dentro del equipo, gracias a los **puertos** (*ports*), números que identifican a cada aplicación. **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) es el transporte cuidadoso; **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario), el rápido que no reclama lo perdido (capítulo 7).

### 5 · Sesión

Abre, mantiene y cierra el diálogo entre dos aplicaciones: quién habla, cuándo y cómo retomar si se corta.

### 6 · Presentación

Se ocupa del formato: cómo se representan las letras, cómo se comprime una imagen y cómo se **cifra** (*encrypt*) el contenido para que nadie lo lea en el camino.

### 7 · Aplicación

Es la capa que entiende el contenido: pedir una página (**HTTP**, *Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), averiguar una dirección (**DNS**, *Domain Name System*, sistema de nombres de dominio), mandar un correo o iniciar una llamada. Ojo: «aplicación» no es la app del celular, sino el protocolo que esa app usa para hablar con la red.

Un truco para recordar el orden de abajo hacia arriba: **F**ísica, **E**nlace, **R**ed, **T**ransporte, **S**esión, **P**resentación, **A**plicación.

## El modelo TCP/IP, el que se usa de verdad

OSI es el mapa con que se enseña y se conversa, pero Internet no se construyó sobre él. Se construyó sobre la familia de protocolos **TCP/IP** (*Internet protocol suite*), desarrollada en paralelo y descrita por la comunidad de Internet en documentos llamados **RFC** (*Request for Comments*, solicitud de comentarios), como el [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122). Ese modelo es más práctico y tiene menos capas: junta las tres capas de arriba de OSI en una sola de **aplicación** (*application*) y las dos de abajo en una de **acceso a la red** (*network access*).

¿Por qué ganó? Porque funcionaba, era gratis de usar y ya conectaba universidades y redes de investigación cuando OSI todavía era papel. En la práctica, nadie distingue hoy una capa de sesión o de presentación: esas tareas las resuelven la propia aplicación y **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), el protocolo que pone el candado en el navegador.

Este libro usa un modelo **híbrido de cinco capas**, el más común en la industria: las cuatro de TCP/IP, pero separando la física del enlace, porque en un telco son mundos distintos (no es lo mismo un corte de fibra que una **VLAN** (*Virtual LAN*, red local virtual) mal configurada). Los números de OSI se siguen usando para nombrar las capas: por eso un ingeniero dice «capa 7» para hablar de la aplicación aunque el modelo tenga cinco.

*Diagrama: **Tres maneras de contar las mismas capas.** A la izquierda, las siete capas de OSI con su número; al centro, las cuatro de TCP/IP; a la derecha, las cinco que usa este libro, con sus colores. Las líneas punteadas muestran qué capas se juntan: sesión y presentación quedan dentro de aplicación, y TCP/IP no separa la física del enlace.* ([ver el diagrama](https://aaramirez.github.io/telco/03-capas.html#03-diagrama-6))

## Encapsular: sobres dentro de sobres

Ahora veamos qué pasa con un mensaje concreto. Cuando tu navegador pide la página de `www.ejemplo.com`, el pedido baja por las capas del celular y cada una le agrega su propia etiqueta, llamada **encabezado** (*header*), como quien mete una carta en un sobre y ese sobre en otro:

1. La aplicación escribe el pedido: `GET /` (en HTTP, `GET` significa «obtener»), «quiero la página principal».
2. Transporte lo envuelve con un encabezado TCP que dice de qué puerto sale y a qué puerto va (el 443 de las páginas seguras). El conjunto se llama **segmento** (*segment*).
3. Red agrega un encabezado IP con la dirección de origen y la de destino, `203.0.113.10`. Ahora es un **paquete** (*packet*).
4. Enlace agrega un encabezado Ethernet o Wi-Fi con la MAC del vecino al que se lo entrega y una **cola** (*trailer*) de control para detectar daños. Es una **trama**.
5. Física convierte la trama en **bits** y los manda como ondas de radio, voltajes o luz.

Todo este proceso se llama **encapsular** (*encapsulation*). Del otro lado ocurre lo inverso, **desencapsular** (*decapsulation*): cada capa lee su encabezado, comprueba que el mensaje es para ella, se lo quita y le pasa el resto a la capa de arriba. Al final, la aplicación del servidor recibe exactamente el `GET /` que escribió el navegador, sin rastro de los sobres.

Hay un detalle importante: en el camino, cada equipo abre solo los sobres que necesita. Un switch mira la trama y la vuelve a enviar sin tocar el paquete. Un router abre hasta el paquete, mira la IP de destino, decide el **siguiente salto** (*next hop*) y **le pone una trama nueva** para el siguiente tramo. Nadie en el medio abre el segmento ni lee la página.

*Diagrama: **Encapsular al enviar, desencapsular al recibir.** Cada columna es una capa: a la izquierda las del celular, a la derecha las del servidor. Las flechas ①②③ bajan por el emisor agregando encabezados, la flecha ④ es el único viaje físico real, por la fibra, y las ⑤⑥⑦ suben por el receptor quitando un encabezado en cada paso. El tiempo corre hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/telco/03-capas.html#03-diagrama-5))

Los sobres cuestan: cada encabezado ocupa espacio que no es contenido. Un pedido corto puede viajar con más sobre que carta. Pruébalo en el laboratorio.

> **Laboratorio interactivo: Sobres dentro de sobres**
>
> Elige qué mensaje mandar y avanza paso a paso: mira qué agrega cada capa al bajar por el celular, cómo viaja en bits y qué quita cada capa al subir por el servidor. Observa cuánto pesan los sobres frente al contenido.
>
> Se usa en la página: https://aaramirez.github.io/telco/03-capas.html#03-lab-2

### Práctica (en la terminal): Mira las capas de un pedido real

`curl` es un pequeño programa que pide páginas desde la terminal; viene instalado en Windows 10 y 11, en macOS y en casi todos los Linux. Con `-v` (*verbose*, detallado) cuenta lo que hace en cada paso. En PowerShell escribe `curl.exe`: ahí `curl` a secas es otro comando.

```
# Windows (PowerShell)
curl.exe -v -o NUL https://example.com

# macOS y Linux
curl -v -o /dev/null https://example.com
```

1. Busca la línea que empieza con `Trying` o `Connected`: muestra la dirección IP de destino y el puerto 443.
2. Busca las líneas que empiezan con `>`: es el pedido que escribió la aplicación, empezando por `GET /`.
3. Busca las que empiezan con `<`: es la respuesta del servidor, que arranca con `HTTP/1.1 200 OK` o `HTTP/2 200`.

**Qué observar:** en pocas líneas aparecen tres capas: red (la dirección IP), transporte (el puerto 443 y, en algunas versiones, también tu puerto de origen) y aplicación (el `GET /` y la respuesta). Entre la conexión y el pedido, curl cuenta el saludo de TLS, con más o menos detalle según el sistema. Las capas de enlace y física no aparecen: curl no las ve, se las deja al sistema operativo y a la tarjeta de red.

## Dónde vive cada equipo y cada protocolo

Con las capas en la mano, cada equipo del libro se puede describir por **hasta qué capa lee**. Es una forma rápida de saber qué hace y qué no:

- La **fibra**, el **splitter** (divisor óptico), que reparte la luz de una fibra entre varias casas, y los conectores son capa 1: mueven luz y no entienden nada de lo que llevan.
- El **switch**, la **ONT** y la **OLT** trabajan en capa 2: entregan tramas entre vecinos y separan tráfico con VLAN.
- El **router** de la casa, el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), la puerta por donde los clientes entran a la red del operador, y los routers del **core** (núcleo), el corazón de la red, trabajan en capa 3: deciden caminos según la dirección IP.
- Un **firewall** (cortafuegos), el equipo que deja pasar o bloquea tráfico según reglas, o el traductor de direcciones del router de casa (**NAT**, *Network Address Translation*, traducción de direcciones de red) miran también la capa 4, los puertos.
- El **celular** y el **servidor** usan las siete: son los únicos que entienden la página completa.

Con los protocolos pasa lo mismo. Cada sigla del libro tiene su lugar en la **pila de protocolos** (*protocol stack*), las capas apiladas una sobre otra, y saberlo ayuda a entender de qué depende: el DNS (capa 7) no puede funcionar si la sesión IP del cliente (capa 3) no está arriba, y esa sesión no existe si la ONT (capa 2) no se registró en la OLT, lo que a su vez exige que llegue luz (capa 1).

*Diagrama: **La pila OSI con los protocolos y equipos del libro.** Cada fila es una capa, de la física abajo a la aplicación arriba. La segunda columna resume su tarea; la tercera, qué protocolos del libro viven en ella; y la última, qué equipos trabajan hasta esa capa. Un equipo de una fila también usa todas las filas de abajo.* ([ver el diagrama](https://aaramirez.github.io/telco/03-capas.html#03-diagrama-3))

Ojo con las etiquetas absolutas: la realidad es más desordenada que el modelo. Hay protocolos «entre capas», como **MPLS** (*Multiprotocol Label Switching*, conmutación de etiquetas multiprotocolo; capítulo 21), al que se le dice capa 2,5, y equipos que mezclan funciones, como el router Wi-Fi de la casa, que es a la vez switch, router, firewall y **punto de acceso** (*access point*) de radio. El modelo es un mapa, no el territorio.

## Diagnosticar por capas

La mayor utilidad práctica de las capas está en el diagnóstico. Cuando algo falla, se revisa **de abajo hacia arriba**: no tiene sentido buscar un error en la configuración del DNS si la ONT tiene la luz roja de pérdida de señal. Cada capa depende de las de abajo, así que la primera que falla explica todas las demás.

| Capa | Pregunta que se hace | Señal típica de falla |
|---|---|---|
| 1 · Física | ¿Llega la señal? | Luz LOS (*Loss of Signal*, pérdida de señal) roja en la ONT, potencia óptica baja, cable suelto |
| 2 · Enlace | ¿El equipo habla con su vecino? | ONT no registrada en la OLT, VLAN equivocada |
| 3 · Red | ¿Tiene dirección y camino? | Sin IP, sesión caída en el BNG, **ping** (prueba de eco que pregunta «¿estás ahí?») que no responde |
| 4 · Transporte | ¿Se abre la conversación? | Un puerto bloqueado por un firewall |
| 7 · Aplicación | ¿El servicio responde bien? | El DNS no resuelve, la página da error, la app se cae |

En soporte, esta tabla se convierte en un guion. Si el cliente ve la luz roja, es capa 1 y probablemente hay que enviar a un técnico. Si la ONT está bien pero no navega, puede ser capa 2 o 3, y casi siempre se resuelve desde los sistemas, sin visita. Si navega en todo menos en una aplicación, es capa 7 y muchas veces el problema ni siquiera está en la red del operador.

### Práctica (en la terminal): Diagnostica tu propia conexión de abajo hacia arriba

Sigue el guion de la tabla con tus propios comandos. Si uno falla, ya sabes en qué capa buscar.

```
# Windows (PowerShell)
ipconfig
ping 192.168.1.1
ping 1.1.1.1
nslookup example.com
curl.exe -I https://example.com

# macOS
netstat -rn
ping -c 4 192.168.1.1
ping -c 4 1.1.1.1
nslookup example.com
curl -I https://example.com

# Linux
ip route
ping -c 4 192.168.1.1
ping -c 4 1.1.1.1
nslookup example.com
curl -I https://example.com
```

1. Con `ipconfig` (o `netstat -rn`, o `ip route`) busca tu **puerta de enlace** (*default gateway*): el router de la casa, la fila `default` en macOS y Linux. Si no es `192.168.1.1`, usa la tuya en el primer `ping`.
2. El `ping` a la puerta de enlace prueba el tramo de la casa; el `ping` a `1.1.1.1`, un servidor público de Internet, prueba la salida. Los dos son capa 3.
3. `nslookup` prueba el DNS y `curl -I` pide solo los encabezados de una página: si llega un `200`, la capa 7 responde.

**Qué observar:** si todo contesta, todas las capas funcionan en ese momento. Si falla el `ping` a la puerta de enlace, el problema está dentro de la casa; si responde la puerta de enlace pero no `1.1.1.1`, está más allá; si responde `1.1.1.1` pero `nslookup` no, es el DNS: el clásico «no tengo Internet» con la conexión bien. Algunas redes de empresa bloquean el `ping`, así que ahí un fallo aislado no prueba nada.

## Quién escribe las reglas: IETF y los RFC, IEEE, ITU-T, 3GPP y Broadband Forum

Que equipos de distintos fabricantes se entiendan no es magia: hay organizaciones que escriben las reglas, los **estándares** (*standards*), y los fabricantes las cumplen. Las que más aparecen en este libro son estas:

- **IETF** (*Internet Engineering Task Force*, Grupo de Trabajo de Ingeniería de Internet): una comunidad abierta de ingenieros que escribe las reglas de Internet en los RFC. IP, TCP, UDP, DNS, HTTP y TLS son RFC, y también **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos, el que reparte direcciones), **BGP** (*Border Gateway Protocol*, protocolo de pasarela de frontera, el que intercambia rutas entre operadores), **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión, el de las llamadas por Internet) y **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios, el que verifica a los clientes). Su lema informal es «consenso aproximado y código que funciona».
- **IEEE**: define las redes locales con la familia 802: Ethernet (802.3), Wi-Fi (802.11) y las VLAN (802.1Q).
- **ITU-T** (*International Telecommunication Union – Telecommunication Standardization Sector*, el sector de normalización de la Unión Internacional de Telecomunicaciones, de Naciones Unidas): define los tipos de fibra (G.652, G.657) y las **redes ópticas pasivas** (*Passive Optical Networks*, PON), como **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits; G.984) y **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits; G.9807).
- **3GPP** (*3rd Generation Partnership Project*, Proyecto de Asociación de Tercera Generación): una alianza de organismos de varios países que escribe las normas de la telefonía móvil: 4G, la cuarta generación (**LTE**, *Long Term Evolution*, evolución a largo plazo), y 5G, la quinta.
- **Broadband Forum** (Foro de Banda Ancha): reúne a operadores y fabricantes de **banda ancha** (*broadband*), el acceso a Internet de alta velocidad, y escribe guías de cómo armar la red de acceso (TR-101; TR es *Technical Report*, informe técnico) y cómo gestionar los equipos de la casa a distancia (TR-069).
- **ISO**: además del modelo OSI, dejó algunos protocolos que siguen vivos, como **IS-IS** (*Intermediate System to Intermediate System*, sistema intermedio a sistema intermedio), muy usado en el core de los operadores.

*Diagrama: **Quién escribe cada regla.** A la izquierda, cada organismo; a la derecha, los protocolos y normas del libro que define, con el color de la capa donde trabajan. La mayor parte de la capa de red hacia arriba es del IETF; el enlace y la física se reparten entre IEEE e ITU-T.* ([ver el diagrama](https://aaramirez.github.io/telco/03-capas.html#03-diagrama-4))

Los estándares no son solo un tema de ingenieros. Cuando un operador compra equipos, exige que cumplan ciertas normas para poder mezclar marcas y no quedar atado a un solo proveedor. Y cuando un cliente pregunta si su router «es compatible», la respuesta está en qué normas cumple.

### Práctica (en el navegador): Encuentra un RFC y mira quién lo escribió

Abre [rfc-editor.org](https://www.rfc-editor.org/), el sitio oficial donde se publican los RFC, y busca el [RFC 791](https://www.rfc-editor.org/rfc/rfc791), el que define IP.

1. Ábrelo y mira el encabezado: la fecha, el autor y la institución donde trabajaba.
2. Arriba del texto, el sitio avisa si el documento fue actualizado o reemplazado por otros más nuevos y los enumera.
3. Busca el [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293), el de TCP, y compara las fechas. En su resumen dice a qué documentos reemplaza.

**Qué observar:** IP es de 1981 y sigue vigente, con algunos retoques; TCP se reescribió en 2022 para juntar en un solo documento cuarenta años de correcciones. Los RFC son públicos y gratuitos: cualquiera puede leer las reglas exactas que siguen los equipos de todos los fabricantes.

## Cómo leer un diagrama de flujo de protocolo

A lo largo del libro, cada protocolo se explica con un **diagrama de flujo** (*flow diagram*), también llamado **diagrama de secuencia** (*sequence diagram*). Todos tienen la misma forma, así que vale la pena aprender a leerlos una vez:

- Arriba están los **participantes**, cada uno en su recuadro con su ícono: los equipos o sistemas que conversan.
- De cada participante baja una línea punteada, su **línea de vida** (*lifeline*). El **tiempo corre hacia abajo**: lo que está más arriba pasó primero.
- Cada **flecha es un mensaje**: sale de quien lo manda y apunta a quien lo recibe. Lleva un número en círculo (①②③) para seguir el orden y el nombre del mensaje en letra de código, con su significado en palabras.
- El **color de la flecha es la capa** del protocolo: rosa para aplicación, violeta para transporte, azul para red, verde para enlace y ámbar para física.
- A la derecha, unas **barras de fase** agrupan los mensajes por etapa y dicen cuántas **idas y vueltas** (*round trips*) cuesta cada una. Cada ida y vuelta es tiempo de espera.

*Diagrama: **Anatomía de un diagrama de flujo.** Un ejemplo mínimo, la consulta al DNS del capítulo 1, con cada parte señalada: participantes, líneas de vida, mensajes numerados, el color de la capa y la barra de fase con su costo en idas y vueltas.* ([ver el diagrama](https://aaramirez.github.io/telco/03-capas.html#03-diagrama-7))

Con esta clave puedes leer cualquier flujo del libro, desde el saludo de TCP hasta el alta de un cliente en el BNG. Un consejo: lee primero la columna de fases para saber de qué se trata y después sigue las flechas en orden.

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región dibuja su red con este mismo mapa de capas, y lo usa para separar dos mundos que comparten la misma fibra: el tráfico del cliente y el **tráfico de gestión** (*management traffic*), el que usa el operador para administrar sus equipos. En la capa física son la misma luz. En la capa de enlace se separan con VLAN distintas: una para Internet, otra para la voz y otra para gestionar la ONT. En la capa de red usan direcciones distintas: el cliente recibe una IP con salida a Internet y la ONT recibe otra en una red privada de gestión, inalcanzable desde afuera. Y en la capa de aplicación hablan protocolos distintos: el cliente, HTTP y DNS; el sistema de gestión, el protocolo que configura la ONT a distancia. Así, aunque un cliente intente atacar su propio equipo desde Internet, el camino de gestión no está en su capa de red.

> **En la práctica.** «Es capa 1» quiere decir que el problema es físico (fibra, potencia, conector) y casi siempre necesita a un técnico. «Es capa 2 o 3» suele resolverse desde los sistemas: el registro de la ONT, la VLAN, la sesión o la dirección IP. «Es capa 7» apunta a un servicio o a una aplicación, a veces fuera de la red del operador. Saber traducir esas frases te permite entender un reporte del NOC, explicarle a un cliente qué está pasando y saber a qué área escalar un caso.

### Pruébate

- **¿Por qué se divide la red en capas?**
  Respuesta: Para partir un problema enorme en tareas pequeñas e independientes: cada capa hace una sola cosa, usa el servicio de la de abajo y se puede cambiar sin tocar las demás.
- **¿En qué se diferencia el modelo OSI del modelo TCP/IP?**
  Respuesta: OSI tiene siete capas y es el mapa de referencia con que se enseña; TCP/IP tiene cuatro, junta sesión y presentación dentro de aplicación, y es el que usa Internet de verdad.
- **¿Qué agrega la capa de red al encapsular un mensaje?**
  Respuesta: Un encabezado IP con las direcciones de origen y destino, que convierte el segmento en un paquete.
- **Un router recibe una trama. ¿Hasta qué capa la abre y qué hace después?**
  Respuesta: Hasta la capa 3: lee la IP de destino, decide el siguiente salto y envuelve el paquete en una trama nueva para el siguiente tramo, sin abrir el segmento ni el contenido.
- **La ONT de un cliente tiene la luz LOS encendida y él dice que el DNS no funciona. ¿Por dónde empiezas?**
  Respuesta: Por la capa 1: sin señal óptica nada de arriba puede funcionar. El DNS es solo el síntoma.
- **¿Qué organismo escribe las reglas de TCP, IP y DNS, y cómo se llaman esos documentos?**
  Respuesta: El IETF, en documentos llamados RFC.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el puerto de las páginas seguras es justo el 443 y quién asigna esos números?
   Pista: busca «IANA registro de números de puerto».
2. ¿De dónde viene la frase «consenso aproximado y código que funciona» (*rough consensus and running code*) y cómo decide el IETF sin votar?
   Pista: busca el [RFC 7282](https://www.rfc-editor.org/rfc/rfc7282).
3. ¿Qué fue la «guerra de los protocolos» entre OSI y TCP/IP, y qué gobiernos apostaron por OSI?
   Pista: busca *Protocol Wars* y GOSIP.
4. ¿Por qué la herramienta se llama *ping* y quién la escribió?
   Pista: busca la historia de Mike Muuss y el sonar.
5. ¿Qué son los RFC del 1 de abril y por qué existe uno sobre transmitir IP con palomas mensajeras?
   Pista: busca el [RFC 1149](https://www.rfc-editor.org/rfc/rfc1149).

### Para saber más

- [Modelo OSI (Wikipedia)](https://es.wikipedia.org/wiki/Modelo_OSI) · lectura
- [Familia de protocolos de Internet, TCP/IP (Wikipedia)](https://es.wikipedia.org/wiki/Familia_de_protocolos_de_internet) · lectura
- [Qué es el IETF y cómo trabaja (en inglés)](https://www.ietf.org/about/introduction/) · lectura
- [RFC 1122: los requisitos de los equipos de Internet y sus capas (en inglés)](https://www.rfc-editor.org/rfc/rfc1122) · referencia
