---
titulo: "Una instalación sin tocar nada"
curso: "Cómo funciona un telco"
posicion: "Capítulo 40 de 49"
url: https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Una instalación sin tocar nada

*En una instalación bien orquestada el técnico solo conecta la fibra y, en pocos minutos, el equipo se reconoce, se configura y el cliente navega sin que nadie escriba un comando.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html.

Hace no tantos años, instalar Internet en una casa era casi un oficio artesanal. El técnico llegaba con una **laptop** (computadora portátil), se conectaba al equipo con un cable, escribía a mano el usuario y la clave del cliente, elegía el nombre del **Wi-Fi**, el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11, llamaba a la central para que «dieran de alta» el puerto y esperaba. Si alguien se equivocaba en una letra, el cliente se quedaba sin servicio y nadie sabía por qué.

Hoy un operador bien organizado hace lo contrario: el técnico **no configura nada**. Tiende la fibra, conecta el equipo, lo enciende y mira cómo se van prendiendo las luces. En pocos minutos el equipo se presenta solo ante la red, recibe su configuración y el cliente navega. A eso la industria le llama **instalación cero toque** (*zero-touch provisioning*).

Este capítulo junta piezas que el libro explicó por separado: la **PON** (*Passive Optical Network*, red óptica pasiva), la gestión remota del equipo, **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha) y el **orquestador** (*orchestrator*). Aquí se ven trabajando juntas, en orden, durante una sola instalación.

> **Imagínalo así.** Un celular nuevo que, al encenderlo con tu cuenta, baja solo tus apps y tu configuración. Tú no instalas nada a mano: el teléfono dice «soy yo», la **nube** (*cloud*), los servidores del fabricante a los que llega por Internet, lo reconoce y le manda todo lo que ya tenías preparado. En una instalación cero toque, el equipo de fibra de la casa hace lo mismo con la red del operador.

*Diagrama: **Dónde estamos.** Este capítulo cruza todos los sistemas del telco, de los canales de venta a la red, y recorre cuatro eslabones seguidos de la cadena de valor: la orden, la agenda, la instalación y la activación.* ([ver el diagrama](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html#40-diagrama-1))

## Antes de llegar: la orden y el pre-aprovisionamiento

Todo empieza mucho antes de que el técnico toque una fibra. Un cliente pide el servicio en una tienda, por teléfono o en la web. El vendedor confirma en el mapa de la red que la dirección tiene **cobertura** (*coverage*) y que la caja más cercana tiene un puerto libre (capítulo 37). Si todo está bien, el sistema de ventas, el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), crea una **orden de servicio** (*service order*): qué cliente, en qué dirección, qué plan.

Esa orden pasa por varias manos. El área de agenda le busca un día y una franja horaria al cliente y se la asigna a una **cuadrilla** (*field crew*), un equipo de técnicos. El almacén le entrega al técnico una **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de la casa, y ese equipo tiene algo que lo hace único en el mundo: su **número de serie** (*serial number*), una etiqueta del estilo `ABCD1234EF56` que viene grabada de fábrica. El serial es la llave de todo lo que sigue.

Cuando la orden ya sabe qué ONT va a qué cliente, entra en juego el **orquestador**, el traductor entre el negocio y la red (capítulo 38). Hace el trabajo de preparar la casa antes de que llegue el invitado:

1. En **RADIUS**, el servidor que autoriza a los clientes (capítulo 20), crea el usuario de navegación y le asocia el perfil de velocidad del plan.
2. En la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las ONT, de la zona, o en la plataforma que administra las OLT, registra que en ese puerto se va a conectar una ONT con ese número de serie, y le asigna sus perfiles de servicio.
3. Deja anotado qué configuración de Wi-Fi y de servicio le corresponde a ese serial, para cuando el equipo la pida.

A esto se le llama **pre-aprovisionamiento** (*pre-provisioning*): la red ya espera a la ONT antes de que exista físicamente en la casa. Es como dejar el nombre del invitado en la recepción del edificio: cuando llegue, el portero lo deja pasar sin hacer preguntas.

*Diagrama: **Tres carriles, una sola instalación.** Cada franja horizontal es un protagonista: el técnico, los sistemas del operador y el cliente. El tiempo corre de izquierda a derecha. Fíjate en que casi todo el trabajo de configuración ocurre en el carril del medio, antes y después de la visita, y que el técnico solo hace tareas físicas: tender, conectar, medir y comprobar.* ([ver el diagrama](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html#40-diagrama-5))

### Práctica (en la terminal): Encuentra la identidad única de tus equipos

Igual que la ONT tiene un número de serie, cada placa de red tiene una dirección física grabada de fábrica: la **dirección MAC** (*Media Access Control address*, dirección de control de acceso al medio). Mira la de tu computadora:

```
# Windows (PowerShell o Símbolo del sistema)
getmac /v

# macOS
ifconfig en0 | grep ether

# Linux
ip link
```

1. Anota la dirección de la placa Wi-Fi o de red: seis pares de caracteres, como `00-1A-2B-3C-4D-5E`.
2. Escribe los tres primeros pares en [maclookup.app](https://maclookup.app/) para ver a qué fabricante pertenecen.
3. Sin desconectar nada, mira la etiqueta de la ONT o del **router** (enrutador), el equipo que reparte Internet dentro de la casa: busca el número de serie (a veces dice *SN* o *GPON SN*; **GPON** es *Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits, la norma de fibra más usada) y la MAC.

**Qué observar:** la primera mitad de la MAC identifica al fabricante y la segunda, al equipo. El serial de la ONT cumple el mismo papel: es la llave con la que la OLT reconoce al equipo que esperaba. Si tu MAC no aparece en el buscador, puede ser una dirección aleatoria que tu sistema inventa por privacidad (el capítulo 41 lo cuenta).

## Se conecta la fibra: la OLT reconoce la ONT

Llega el técnico. Tiende la **acometida** (*drop*), el tramo de fibra que va de la caja en el poste hasta la casa, instala la **roseta óptica** (*optical wall outlet*), la caja donde termina la fibra, en la pared y conecta la ONT. Antes de encenderla mide la **potencia óptica** (*optical power*), es decir, cuánta luz llega desde la central. Si la luz es demasiado débil, por un conector sucio o un **empalme** (*splice*), la unión entre dos fibras, mal hecho, nada de lo que sigue va a funcionar bien, así que se corrige ahora y no en una visita de reclamo.

Al encender la ONT empieza la primera conversación, que ocurre en la **capa de enlace** (*data link layer*), la que entrega mensajes entre equipos vecinos, dentro de la propia PON (capítulo 18):

- La OLT pregunta periódicamente por la fibra «¿hay alguien nuevo?». La ONT responde con su **número de serie**. Esos mensajes de control se llaman **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física).
- La OLT busca ese serial en su lista de equipos esperados. Si está, le asigna un número de identificación dentro del puerto y mide la distancia a la que está la casa (el **ranging**, medición de distancia), para que su luz no choque con la de los vecinos.
- Luego la OLT configura la ONT por dentro con otro canal de gestión, **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT): le crea los «carriles» por donde va a viajar el tráfico, le asigna las **VLAN** (*Virtual LAN*, red local virtual: etiquetas que separan Internet, voz y gestión) y, muy importante, le arma una **conexión de gestión** (*management connection*): un acceso aparte que la ONT usará solo para hablar con los sistemas del operador.

Si el serial no estaba en la lista, la OLT no lo rechaza a los gritos: lo deja en una sala de espera de «equipos no autorizados». La luz de la ONT queda encendida, pero el equipo no avanza. Más adelante veremos cómo se nota.

## La ONT encuentra al ACS y recibe su configuración

Con su conexión de gestión lista, la ONT necesita una **dirección IP** (*Internet Protocol address*, dirección del protocolo de Internet), el número que la identifica en la red, para poder hablar. La pide con **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica), el mismo mecanismo con el que tu celular obtiene dirección al conectarse a un Wi-Fi (capítulo 8). Junto con la dirección, la ONT ya sabe, porque se lo dejó OMCI o porque se lo dice el DHCP, la dirección web de su **ACS** (*Auto Configuration Server*, servidor de autoconfiguración).

El ACS es el sistema que gestiona a distancia los equipos de los clientes con el protocolo **TR-069**, una norma del Broadband Forum, la organización de la industria de banda ancha (capítulo 28). La ONT lo llama por su cuenta con un mensaje que se llama **Inform**, una especie de «hola, soy el equipo con este serial, este modelo y esta versión de software, y es la primera vez que arranco». El ACS responde y, en la misma conversación, hace lo más interesante del flujo: **le pregunta al orquestador** qué cliente tiene ese serial.

Con la respuesta en la mano, el ACS le manda a la ONT un **SetParameterValues**, una lista de valores que debe guardar: el usuario y la clave de navegación, el nombre y la clave del Wi-Fi, la cuenta de voz si el plan la tiene. La ONT los aplica y contesta «listo». Si el equipo trae una versión de software vieja, el ACS aprovecha la visita para ordenarle que se actualice (capítulo 41).

Esa consulta al orquestador es lo que separa una instalación cero toque de una instalación «con plantilla» (*template*). Sin ella, todas las ONT saldrían iguales, con los mismos valores de fábrica del operador, y alguien tendría que ajustarlas una por una después. Con ella, cada equipo recibe los datos de **su** cliente desde el primer arranque.

*Diagrama: **La instalación cero toque, en doce pasos.** Cinco columnas: la ONT, la OLT, los servidores de **gestión** (el DHCP y el ACS), el **acceso** (el BNG con RADIUS) y el **negocio** (el CRM con el orquestador); el tiempo corre hacia abajo. Cada flecha resume un intercambio, aunque en la red sean varios mensajes de ida y vuelta. Arriba, **la red espera** (① y ②): todo queda listo antes de la visita. En el medio, **la ONT se presenta** (③ a ⑧): primero ante la OLT, por la fibra (flechas verdes, la capa de enlace, con los mensajes que fija la norma G.984 de la **UIT**, Unión Internacional de Telecomunicaciones, *ITU* en inglés), después pide su dirección de gestión con DHCP (⑤) y se anuncia ante el ACS con TR-069 (flechas rosadas, la capa de aplicación). La flecha punteada ⑦ es la consulta del ACS al negocio por una **API** (*Application Programming Interface*, interfaz de programación entre sistemas). Abajo, **el cliente entra** (⑨ a ⑫): la ONT abre su sesión con PPPoE y RADIUS la autoriza. Las flechas azules, de la capa de red, son las que reparten direcciones: la de gestión (⑤) y la pública (⑪), junto con la identificación de la sesión (⑨).* ([ver el diagrama](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html#40-diagrama-3))

### Práctica (en la terminal): Mira la dirección que te prestó el DHCP

Tu computadora le pide su dirección al router de la casa con el mismo DHCP con que la ONT se la pide a la red del operador.

```
# Windows (PowerShell o Símbolo del sistema)
ipconfig /all

# macOS (el Wi-Fi suele ser en0)
ipconfig getpacket en0

# Linux
nmcli device show
```

1. En Windows, busca la placa Wi-Fi o **Ethernet** (la red local por cable) y anota «Dirección IPv4» (**IPv4** es la versión 4 del protocolo de Internet, la de direcciones como `192.168.1.10`), «Servidor DHCP», «Concesión obtenida» y «La concesión expira».
2. En macOS, busca `yiaddr` (tu dirección), `server_identifier` (el servidor DHCP) y `lease_time` (cuánto dura el préstamo). En Linux, las líneas `IP4.ADDRESS` y `DHCP4.OPTION`.
3. Compara el servidor DHCP con la **puerta de enlace predeterminada** (*default gateway*, la salida de tu red hacia Internet).

**Qué observar:** la dirección es un préstamo con fecha de vencimiento, la **concesión** (*lease*), y casi siempre te la da el mismo router que hace de puerta de enlace. La ONT recibe lo mismo del DHCP del operador y, a veces, algo más: la dirección de su ACS. Tu router no te manda ese dato porque tu computadora no tiene un ACS que buscar.

## Se abre la sesión y el cliente navega

Configurada la ONT, falta lo que el cliente de verdad quiere: Internet. La ONT abre su conexión de servicio hacia el **BNG**, el portero de la red (capítulo 19). En muchas redes esa conexión es **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet): la ONT busca un BNG en su VLAN, este le contesta, y la ONT se identifica con el usuario y la clave que acaba de recibir del ACS.

El BNG no decide solo. Le pregunta a **RADIUS** con un *Access-Request*: «este usuario quiere entrar, ¿lo dejo?». RADIUS revisa que exista, que la clave coincida y que la cuenta esté activa, y contesta *Access-Accept* con el perfil de velocidad del plan. El BNG le da a la ONT una dirección IP, aplica el límite de velocidad y avisa a RADIUS que la sesión empezó, para que quede registrada.

En ese momento el cliente navega. El orquestador recibe la confirmación, le avisa al CRM que el servicio está **activo**, la orden se cierra y **facturación** (*billing*) empieza a contar los días del primer cobro. El técnico, con el celular del cliente, hace una **prueba de velocidad** (*speed test*) junto a él, toma las fotos de evidencia y se va. Entre conectar la fibra y navegar suelen pasar pocos minutos; casi todo ese tiempo es la ONT arrancando y descargando, no gente trabajando.

*Diagrama: **De la venta al primer cobro, con todos los sistemas.** Este diagrama mira el mismo proceso desde más lejos: cada flecha es un aviso entre áreas o sistemas, no un mensaje de protocolo. La parte de arriba es el negocio preparando la instalación; el bloque del medio es la red trabajando sola (lo que el diagrama anterior muestra en detalle); y la de abajo, el cierre: la orden se cierra y empieza la facturación.* ([ver el diagrama](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html#40-diagrama-4))

> **Laboratorio interactivo: Instalación cero toque**
>
> Avanza la instalación fase por fase con el botón. Después elige una falla, vuelve a empezar y mira en qué fase se detiene, qué ve el técnico y qué tendría que hacer para destrabarla.
>
> Se usa en la página: https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html#40-lab-2

### Práctica (en la terminal): Averigua qué dirección te dio el operador y de quién es

Pídele a un servicio público que te diga con qué dirección te ve llegar desde Internet.

```
# Windows (PowerShell)
curl.exe ifconfig.me

# macOS y Linux
curl ifconfig.me
```

1. Anota la dirección que aparece: es la dirección IP pública con la que sales a Internet.
2. Búscala en [bgp.he.net](https://bgp.he.net/) y mira a qué organización pertenece y en qué país está registrada.
3. Compárala con la «Dirección IPv4» de tu computadora que viste en la práctica anterior: casi siempre son distintas.

**Qué observar:** la dirección pública la entrega la red del operador al abrir la sesión (en muchas redes, el BNG); la de tu computadora es privada y solo vale dentro de tu casa. Si el buscador muestra el nombre de tu operador, todo cuadra. Si aparece otra empresa, quizá estás detrás de una **VPN** (*Virtual Private Network*, red privada virtual) o de la red de tu trabajo.

## Qué puede fallar y cómo se nota

La gracia del cero toque es que, cuando funciona, nadie piensa en él. La contracara es que, cuando falla, el técnico ve una ONT que «no levanta» y no siempre sabe por qué. Por eso conviene conocer las fallas típicas por la fase en la que se detienen:

- **Poca luz.** La potencia óptica llega fuera de rango: conector sucio, fibra doblada, empalme defectuoso o una caja demasiado lejos. La ONT ni siquiera logra presentarse bien ante la OLT, o se presenta y se cae. Se nota en la luz de señal de la ONT y en la medición del técnico. Arreglo: limpiar, rehacer el empalme, cambiar el conector.
- **Serial equivocado.** El serial cargado en la orden no coincide con el del equipo que se instaló: el técnico cambió de caja en el camión, alguien tecleó mal una letra o el equipo se asignó a otra orden. La OLT ve un equipo «no autorizado» y no lo deja pasar. Es de las fallas que más se repiten. Arreglo: corregir el serial en la orden, para que el orquestador vuelva a registrar el equipo correcto.
- **Sin conexión de gestión.** La OLT reconoció la ONT, pero el perfil que le aplicó no incluye la conexión de gestión, o el DHCP de gestión no responde. La ONT tiene luz y está «en línea» en la OLT, pero **nunca llega al ACS**, así que se queda sin configuración: sin usuario de navegación y con el Wi-Fi de fábrica. Arreglo: corregir el perfil en la OLT o revisar el servidor de gestión.
- **El ACS no encuentra al cliente.** El equipo llega al ACS, pero el orquestador no tiene una orden para ese serial o le faltan datos. La ONT queda con la configuración genérica. Arreglo: completar la orden y forzar una nueva configuración desde el ACS.
- **Credenciales** (*credentials*) **rechazadas.** Todo llegó a la ONT, pero RADIUS contesta *Access-Reject*: el usuario no se creó, la clave no coincide o la cuenta quedó suspendida por un error de facturación. La ONT intenta y vuelve a intentar. Arreglo: revisar el usuario en RADIUS y el estado de la cuenta.

Fíjate en que solo la primera falla es física. Las otras cuatro son **datos que no coinciden entre sistemas**, y ninguna se arregla en la casa del cliente: se arreglan en una oficina. Por eso los técnicos tienen hoy en su celular una herramienta que les muestra en qué fase está la ONT, y por eso muchos operadores tienen una **mesa de soporte** (*help desk*) que atiende a los técnicos en vivo.

> **Así lo hace un operador.** En un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) típico, una instalación cero toque bien armada pasa de «fibra conectada» a «cliente navegando» en unos pocos minutos, y la mayor parte de la visita se va en el trabajo físico: tender la acometida, fijar la roseta y ordenar los cables. Cuando una instalación se traba, las causas se repiten: números de serie que no coinciden con la orden, potencia óptica fuera de rango por conectores o empalmes, cajas que en el mapa tenían puertos libres y en la calle no, y perfiles de la OLT sin la conexión de gestión. Los operadores que miden estas causas por separado, en lugar de anotar solo «instalación fallida», descubren que la mayoría se corrige con mejores datos y no con más técnicos.

## El ciclo de vida de una ONT

La instalación es solo un momento en la vida de una ONT. Mirar su vida entera ayuda a entender que los mismos sistemas que la instalaron la acompañan hasta el final. En esa vida se distinguen siete situaciones. Cuatro forman el camino de ida, el de la instalación:

- **Disponible.** El equipo espera en el almacén con su serial anotado, todavía sin cliente.
- **Reservada.** Una orden le puso dueño: ya se sabe en qué casa y con qué plan va a trabajar.
- **Configurándose.** Llegó la fibra. En unos minutos la OLT la autoriza y el ACS le carga los datos del cliente; es todo lo que este capítulo contó paso a paso.
- **Navegando.** El cliente usa el servicio. Es donde el equipo pasa casi toda su vida.

Las otras tres son desvíos desde «navegando»:

- **Restringida.** Hay una deuda; RADIUS y el BNG llevan al cliente a la página de pago sin tocar el equipo (capítulo 44). Con el pago, vuelve a navegar.
- **Caída.** No le llega luz, por un corte de fibra o porque se fue la electricidad en la casa; la OLT lo nota y da aviso (capítulo 42). Cuando la luz vuelve, se recupera sola.
- **Retirada.** El cliente dio de baja el servicio. El equipo vuelve al taller, se **restablece a fábrica** (*factory reset*), se revisa y, si sirve, queda otra vez disponible para otra casa.

*Diagrama: **La vida de una ONT.** Cada caja es una situación del equipo y cada flecha, lo que la hace cambiar. Arriba, de izquierda a derecha, el camino de ida que cuenta este capítulo, con lo que provoca cada paso escrito sobre la flecha. Abajo, a la derecha, los dos desvíos de ida y vuelta desde «navegando»; a la izquierda, el retiro, que cierra el círculo y deja el equipo otra vez disponible.* ([ver el diagrama](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html#40-diagrama-6))

Cada flecha de ese ciclo es un proceso que el libro cuenta en algún capítulo de esta parte. Y en todas, la pieza que no puede fallar es la misma: que el serial del equipo, el cliente y el plan estén bien asociados en todos los sistemas a la vez.

> **En la práctica.** El vendedor ve una venta; la agenda, una cita; el técnico, una casa con una fibra que tender; soporte, un cliente que llama porque no navega. Cada uno ve un pedazo, y la película completa es esta: una orden con un serial que viaja por el CRM, el orquestador, RADIUS, la OLT, el ACS y el BNG. Cuando una instalación se traba, la pregunta útil no es «¿qué hizo mal el técnico?» sino «¿en qué fase se detuvo?». La respuesta dice a quién llamar.

### Pruébate

- **¿Qué dato tiene que coincidir entre la orden y el equipo para que la OLT acepte la ONT?**
  Respuesta: El número de serie de la ONT. Si el de la orden no coincide con el del equipo instalado, la OLT lo deja como «no autorizado».
- **¿Qué significa «pre-aprovisionar»?**
  Respuesta: Dejar preparada la red antes de que llegue el equipo: el usuario en RADIUS, el registro de la ONT en la OLT y la configuración lista para cuando la pida.
- **La ONT tiene luz y la OLT la ve en línea, pero tiene el Wi-Fi de fábrica y no navega. ¿Dónde se detuvo?**
  Respuesta: En la fase de gestión: nunca llegó al ACS, por ejemplo porque le falta la conexión de gestión o el DHCP de gestión no responde.
- **¿Por qué el ACS le pregunta al orquestador antes de configurar la ONT?**
  Respuesta: Para saber qué cliente tiene ese serial y mandarle los datos de ese cliente (usuario, Wi-Fi, voz) y no unos valores iguales para todos.
- **En la sesión de Internet, ¿quién decide si el cliente puede navegar y a qué velocidad?**
  Respuesta: RADIUS: el BNG le pregunta y RADIUS responde con un Access-Accept y el perfil de velocidad, o con un Access-Reject.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el número de serie de una ONT GPON empieza con cuatro letras y qué dicen esas letras del equipo?
   Pista: busca «GPON serial number vendor ID».
2. ¿Qué es la opción 43 de DHCP y cómo sirve para decirle a un equipo dónde está su ACS?
3. ¿Hasta qué distancia puede estar una ONT de la OLT en GPON, y qué fija ese límite?
   Pista: busca «GPON logical reach» y «differential reach».
4. ¿Qué es IPoE y por qué algunos operadores lo prefieren a PPPoE para la sesión de Internet?
5. ¿Por qué con PPPoE el tamaño máximo de paquete (**MTU**, *Maximum Transmission Unit*) baja de 1.500 a 1.492 bytes, y qué problemas aparecen si nadie lo ajusta?

### Para saber más

- [OLT: la cabecera de la red de fibra, el curso que lo lleva a fondo](https://aaramirez.github.io/olt/temario.html) · curso
- [ONT: el equipo en casa del cliente, el curso que lo lleva a fondo](https://aaramirez.github.io/ont/temario.html) · curso
- [TR-069 (Wikipedia)](https://es.wikipedia.org/wiki/TR-069) · lectura
- [Red óptica pasiva (Wikipedia)](https://es.wikipedia.org/wiki/Red_%C3%B3ptica_pasiva) · lectura
- [Recomendación UIT-T G.984.3: la capa de transmisión de GPON](https://www.itu.int/rec/T-REC-G.984.3) · referencia
- [RFC 2516: PPP sobre Ethernet, o PPPoE](https://www.rfc-editor.org/rfc/rfc2516) · referencia
