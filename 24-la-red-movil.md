---
titulo: "La red móvil: 4G y 5G por dentro"
curso: "Cómo funciona un telco"
posicion: "Capítulo 24 de 49"
url: https://aaramirez.github.io/telco/24-la-red-movil.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La red móvil: 4G y 5G por dentro

*Una red móvil tiene las mismas piezas que una red fija (acceso, core, identificación del cliente y facturación), pero con un reto extra: el cliente se mueve, y la red tiene que seguirlo de antena en antena sin cortar la conexión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/24-la-red-movil.html.

> **Imagínalo así.** Una carrera de relevos: cada antena lleva al cliente un tramo y le pasa el testigo a la siguiente sin que el corredor se detenga; el chip del teléfono es el pasaporte que todas las antenas reconocen.

*Diagrama: **Dónde estamos.** En la red móvil, la antena reemplaza al **Wi-Fi** (el nombre comercial de las redes locales inalámbricas IEEE 802.11), a la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de la casa) y a la **OLT** (*Optical Line Terminal*, terminal de línea óptica, el de la central) del viaje de un clic: el celular le habla directo por radio. El capítulo recorre las capas física (*physical layer*) y de enlace (*data link layer*), es decir, la radio, y la de red (*network layer*), donde trabaja el **core móvil** (*mobile core*, núcleo de la red móvil), que identifica al cliente, le da una **dirección IP** (*IP address*, el número que lo identifica en la red) y lo saca a Internet.* ([ver el diagrama](https://aaramirez.github.io/telco/24-la-red-movil.html#24-diagrama-1))

## Celdas y antenas: por qué se llama «celular»

Una antena no puede cubrir una ciudad entera: su potencia es limitada, y aunque pudiera, todos los teléfonos de la ciudad tendrían que repartirse la misma radio. La solución, de los años setenta, fue dividir el territorio en **celdas** (*cells*): zonas pequeñas, cada una atendida por su propia antena. De ahí viene el nombre «teléfono celular».

La gracia de las celdas es que permiten **reusar** las frecuencias (*frequency reuse*). Dos celdas vecinas usan frecuencias distintas para no interferirse, pero una celda a varios kilómetros puede volver a usar las mismas. Así, la misma porción de radio atiende a miles de personas en distintos barrios. Cuantas más celdas, más pequeñas y más clientes en total puede atender la red.

En la práctica, cada torre suele llevar tres antenas apuntando en distintas direcciones, como tres porciones de una torta, y cada porción es una celda. En las ciudades hay además **celdas pequeñas** (*small cells*) en postes, techos y centros comerciales, que agregan capacidad donde hay mucha gente. La antena con su electrónica se llama **estación base** (*base station*): en **4G** (cuarta generación de telefonía móvil), *eNodeB* (*evolved Node B*, nodo B evolucionado); en **5G** (quinta generación), *gNodeB* (*next-generation Node B*, nodo B de nueva generación).

*Diagrama: **Celdas y bandas.** A la izquierda, las celdas: cada color es un grupo de frecuencias, y las celdas del mismo color están lejos entre sí para poder reusarlas sin interferirse. A la derecha, el compromiso de las bandas: las frecuencias bajas llegan lejos y atraviesan paredes, pero llevan pocos datos; las altas llevan muchos datos, pero alcanzan poco.* ([ver el diagrama](https://aaramirez.github.io/telco/24-la-red-movil.html#24-diagrama-7))

## El espectro: el recurso que se licita

Las ondas de radio son un bien público, y cada país decide quién usa cada porción del **espectro** (*spectrum*), el conjunto de frecuencias de radio. Los operadores móviles obtienen sus frecuencias del Estado, normalmente en **subastas** (*auctions*), por plazos de 15 o 20 años, y pagan montos muy altos. Es uno de los costos más grandes de un operador móvil y una razón de por qué hay pocos en cada país.

No todas las frecuencias son iguales. Se agrupan en **bandas** (*bands*), rangos de frecuencias vecinas:

- **Bandas bajas** (*low bands*; por debajo de 1 GHz, gigahercio): llegan lejos y atraviesan paredes. Ideales para cubrir zonas rurales y el interior de los edificios, pero llevan pocos datos.
- **Bandas medias** (de 1,7 a 3,8 GHz): el equilibrio. La banda de 3,5 GHz es la estrella del 5G.
- **Bandas altas** u **ondas milimétricas** (*millimeter waves*; 26 o 28 GHz): enormes cantidades de datos, pero alcanzan unos cientos de metros y se bloquean con una pared o incluso con la mano.

Un operador combina varias bandas en la misma torre, y el teléfono puede usar varias a la vez para sumar velocidad.

### Práctica (en el navegador): Descubre qué bandas usan las antenas de tu barrio

Abre el mapa de [CellMapper](https://www.cellmapper.net/map), un mapa de antenas armado por voluntarios que se puede mirar sin registrarse. Otras aplicaciones y sitios de cobertura hacen algo parecido.

1. Busca tu ciudad o tu barrio y elige, en el menú del mapa, tu país y uno de los operadores móviles.
2. Toca una antena y anota la tecnología: **LTE** (*Long Term Evolution*, evolución a largo plazo) es el nombre de la radio 4G y **NR** (*New Radio*, nueva radio), el de la radio 5G. Anota también las bandas o frecuencias que muestra.
3. Cambia de operador y compara.

**Qué observar:** cada torre suele tener varias celdas (las porciones de torta del texto) y varias bandas a la vez: alguna baja, de menos de 1 GHz, para cubrir, y alguna media para dar capacidad. Las antenas 5G de 3,5 GHz suelen estar más juntas que las de 4G en bandas bajas, porque alcanzan menos. Como el mapa lo arman voluntarios, puede estar incompleto en tu zona; el regulador de telecomunicaciones de tu país suele publicar qué bandas ganó cada operador en las subastas.

## La SIM y la identidad del abonado

En la red fija, el operador reconoce al cliente por el **número de serie** (*serial number*) de su ONT. En la móvil, el cliente se identifica con la **SIM** (*Subscriber Identity Module*, módulo de identidad del abonado), el chip que va en el teléfono (o la **eSIM**, *embedded SIM* o SIM integrada, que es lo mismo pero grabado en el teléfono). La SIM guarda dos cosas fundamentales:

- El **IMSI** (*International Mobile Subscriber Identity*, identidad internacional del abonado móvil): un número de hasta 15 dígitos que dice de qué país es (código de país móvil), de qué operador (código de red móvil) y qué abonado es. No es el número de teléfono: el número que marcamos es otro dato, asociado al IMSI en las bases del operador.
- Una **clave secreta** que nunca sale de la SIM. La misma clave está guardada solo en la base de abonados del operador.

Ese secreto compartido es el pasaporte de la analogía: cualquier antena del operador, o de otro operador en el extranjero, puede comprobar que la SIM es legítima sin que la clave viaje jamás por el aire. En 5G el IMSI pasa a llamarse **SUPI** (*Subscription Permanent Identifier*, identificador permanente de suscripción) y, a diferencia del 4G, se envía **cifrado** (*encrypted*), es decir, codificado, incluso la primera vez, para que nadie pueda espiar quién está conectado.

### Práctica (en el navegador): Lee el país y el operador escondidos en un IMSI

Abre la [lista de códigos de país móvil en Wikipedia](https://es.wikipedia.org/wiki/Mobile_Country_Code), que tiene una tabla por país con los códigos de cada operador.

1. Busca tu país y anota su **MCC** (*Mobile Country Code*, código de país móvil): tres dígitos.
2. En la tabla de tu país, busca tu operador móvil y anota su **MNC** (*Mobile Network Code*, código de red móvil): dos o tres dígitos.
3. Si el IMSI tiene 15 dígitos, ¿cuántos le quedan al número de abonado? ¿A cuántos abonados alcanza?

**Qué observar:** los primeros cinco o seis dígitos del IMSI dicen el país y el operador, y son los que lee un operador extranjero para saber a quién preguntar cuando llegas en **roaming** (itinerancia: usar la red de otro operador cuando viajas). Con nueve o diez dígitos para el abonado hay lugar para mil millones de SIM o más por operador. Algunos operadores tienen varios MNC, por fusiones o por redes distintas. El IMSI completo de tu SIM no aparece en los ajustes del teléfono, y no hace falta buscarlo.

## Conectarse a la red: el registro (attach) y la autenticación

Al encender el teléfono, este busca una celda de su operador, se conecta por radio y pide registrarse. Este proceso se llama **attach** («adjuntarse», el registro en la red) y tiene cuatro partes: conectarse a la antena, demostrar quién es, activar el cifrado y abrir la sesión de datos.

La parte más ingeniosa es la **autenticación** (*authentication*), comprobar la identidad, llamada **AKA** (*Authentication and Key Agreement*, acuerdo de autenticación y claves). La base de abonados genera un número al azar y, con la clave secreta, calcula tres cosas: un **desafío** (*challenge*) para el teléfono, una prueba de que la red es legítima y la respuesta que espera recibir. El teléfono le pasa el desafío a la SIM; la SIM verifica primero que la red sea auténtica (así un falso operador no puede engañar al teléfono) y después calcula su respuesta. Si coincide con la esperada, el cliente es quien dice ser. Las dos puntas derivan además, del mismo secreto, las claves que cifran la conversación por radio.

Es el mismo principio del registro de voz del capítulo 22, pero en las dos direcciones: el teléfono prueba quién es y la red también.

*Diagrama: **El registro de un teléfono en la red 4G.** Primero el teléfono se conecta por radio a la antena. Después pide registrarse; el core pide a la base de abonados un desafío, la SIM demuestra que conoce la clave secreta (y comprueba que la red también la conoce) y se activa el cifrado. Al final el core avisa en qué zona está el cliente, abre la sesión de datos y le da una dirección IP. En 5G los pasos son los mismos, con otros equipos que se ven en la sección siguiente.* ([ver el diagrama](https://aaramirez.github.io/telco/24-la-red-movil.html#24-diagrama-2))

## El core móvil: de EPC (4G) al core 5G

Detrás de las antenas está el core móvil, que hace lo mismo que el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha, el equipo que reconoce a cada cliente fijo), el servidor **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por marcación, el que valida a cada cliente) y los **routers** (enrutadores) del core fijo, repartido en funciones con nombre propio. En 4G se llama **EPC** (*Evolved Packet Core*, núcleo de paquetes evolucionado):

- El **MME** (*Mobility Management Entity*, entidad de gestión de la movilidad) es el controlador: autentica al teléfono, sabe en qué zona está y coordina los traspasos. Nunca toca los datos del cliente, solo la **señalización** (*signaling*), los mensajes de control.
- El **HSS** (*Home Subscriber Server*, servidor de abonados) es la base de abonados: claves, perfiles y qué servicios tiene cada cliente.
- El **SGW** (*Serving Gateway*, pasarela de servicio) es el punto de anclaje mientras el teléfono se mueve entre antenas.
- El **PGW** (*PDN Gateway*, pasarela hacia las redes de paquetes de datos) es la puerta a Internet: le da la dirección IP al teléfono, aplica las reglas de su plan y cuenta lo que consume. Es el pariente móvil del BNG.

El **core 5G** reparte lo mismo en piezas más pequeñas, pensadas como programas que corren en **servidores** (*servers*) comunes o en la **nube** (*cloud*): el **AMF** (*Access and Mobility Management Function*, función de gestión del acceso y la movilidad) controla el acceso y la movilidad, el **AUSF** (*Authentication Server Function*, función de servidor de autenticación) y el **UDM** (*Unified Data Management*, gestión unificada de datos) guardan las claves y los perfiles, el **SMF** (*Session Management Function*, función de gestión de sesiones) maneja las sesiones y el **UPF** (*User Plane Function*, función del plano de usuario) lleva los datos. La gran idea de los dos diseños es separar el **plano de control** (*control plane*: quién eres, dónde estás) del **plano de usuario** (*user plane*: tus **paquetes**, *packets*, los bloques en que viajan tus datos), para poder agrandar cada uno por separado.

*Diagrama: **Arquitectura de 4G y 5G.** Arriba, la red 4G: el celular habla con la antena (eNodeB), que se conecta por el *backhaul* (red de retorno, los enlaces que unen las antenas con el core) al EPC; abajo, la 5G, con la antena gNodeB y el core 5G. En las dos, las líneas gruesas son tus datos (plano de usuario), que salen a Internet por el PGW o el UPF, y las punteadas son la señalización (plano de control), que maneja el MME o el AMF con la base de abonados.* ([ver el diagrama](https://aaramirez.github.io/telco/24-la-red-movil.html#24-diagrama-5))

### Práctica (en la terminal): Compara el camino por la red móvil y por la fibra

Necesitas la computadora y el celular con datos móviles. Activa en el celular el **punto de acceso** (*hotspot*), que comparte sus datos por Wi-Fi, y conecta la computadora a él. La prueba gasta muy pocos datos.

```
# Windows
tracert -d 1.1.1.1

# macOS y Linux
traceroute -n 1.1.1.1
```

1. Ejecuta el comando conectado al punto de acceso del celular y guarda el resultado.
2. Vuelve a conectarte al Wi-Fi de la casa y repítelo.
3. Compara el tiempo del primer y del segundo **salto** (*hop*, cada equipo por el que pasa el paquete), y el del último. Si una línea muestra asteriscos, ese equipo no responde: sigue con la siguiente.

**Qué observar:** con el celular, el primer salto es el propio teléfono y el segundo ya tarda decenas de milisegundos: la radio, el *backhaul* y el core móvil hasta el PGW o el UPF se ven como un solo salto, porque tus paquetes viajan dentro de un **túnel** (*tunnel*) hasta la salida a Internet. Las primeras direcciones de la red móvil suelen ser privadas (`10.x.x.x` o `100.64.x.x`). Por la fibra, el total suele ser menor y más parejo. Los números dependen del operador, de la cobertura y de la hora.

## Moverse sin cortarse: el traspaso (handover)

Vas en un auto hablando por teléfono. A medida que te alejas de una antena, su señal se debilita y la de la siguiente se hace más fuerte. En algún momento la red tiene que pasarte de una a otra, y debe hacerlo en milisegundos, sin que se corte la llamada. Ese relevo se llama **traspaso** o *handover*.

El teléfono mide todo el tiempo la señal de su celda y de las vecinas, y le informa a la antena cuando una vecina se oye claramente mejor. La antena actual prepara el terreno con la vecina, le ordena al teléfono que se cambie, le reenvía los paquetes que quedaron en camino y, cuando el teléfono ya llegó, el core cambia el camino de los datos hacia la nueva antena. La interrupción dura unas decenas de milisegundos: imperceptible.

Lo delicado es decidir **cuándo**. Si la red cambia apenas la vecina se oye un poquito mejor, en el límite entre dos celdas el teléfono rebota de una a otra (el efecto *ping-pong*), gastando recursos. Si espera demasiado, la señal de la celda vieja puede caer antes del cambio y la llamada se corta. Los ingenieros de radio ajustan ese margen, llamado **histéresis** (*hysteresis*), celda por celda. Pruébalo.

*Diagrama: **El traspaso entre dos antenas.** El teléfono informa que la antena B se oye mejor. La antena A le pide lugar a B, le ordena al teléfono cambiarse y le pasa los datos que estaban en camino. El teléfono se conecta a B, y B le pide al core que mande los datos por ella. Por último, A libera sus recursos.* ([ver el diagrama](https://aaramirez.github.io/telco/24-la-red-movil.html#24-diagrama-6))

> **Laboratorio interactivo: El viaje en auto**
>
> Toca «Arrancar» o mueve el auto por la ruta. Las curvas muestran la señal de cada antena a lo largo del camino y las marcas, cada traspaso. Cambia la histéresis, el margen que exige la red antes de cambiar de antena, para ver cuándo aparece el ping-pong y cuándo se corta la llamada.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/24-la-red-movil.html#24-lab-3

## Roaming: usar la red de otro operador

Cuando viajas a otro país, tu operador no tiene antenas allá. Aun así, tu teléfono funciona gracias al roaming, que se apoya en acuerdos entre operadores para atender a los clientes del otro.

Al llegar, tu teléfono encuentra la red del operador visitado y pide registrarse. Ese operador lee en tu IMSI el código de país y de red, ve que no eres suyo y le pregunta a tu operador, por una red internacional de interconexión entre operadores, si te conoce: tu base de abonados le entrega los desafíos para autenticarte. Si todo está en orden, te deja usar su red y anota tu consumo. Después, los operadores liquidan esas cuentas entre ellos, y tu operador te cobra según tu plan.

Los datos pueden salir a Internet por dos caminos: volviendo a tu país por el core de tu operador (lo más común, y por eso navegar en roaming tiene algo más de retardo) o saliendo directo en el país visitado.

*Diagrama: **El registro en roaming.** Tu teléfono pide registrarse en la red del operador visitado. Esa red lee en el IMSI el código de país y de red, ve que no eres suyo y le pide a la base de abonados de tu operador, por la red internacional entre operadores, los desafíos para autenticarte. Con ellos desafía a la SIM, que responde; si la respuesta coincide, la red visitada avisa a tu operador dónde estás y recibe tu perfil (qué puedes usar en el extranjero). Desde ahí anota tu consumo, y al final del período los dos operadores liquidan las cuentas. Las flechas azules son mensajes de control del core (capa de red); las grises, la liquidación entre operadores. El tiempo corre hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/telco/24-la-red-movil.html#24-diagrama-9))

## VoLTE y la voz en 4G y 5G

Las redes **2G** y **3G** (segunda y tercera generación) tenían dos mitades: una de **circuitos** (*circuit switching*, un camino reservado para cada llamada) para la voz y otra de paquetes para los datos. El 4G es **solo IP**: no tiene circuitos. Al principio, para llamar, el teléfono «se bajaba» a 3G y volvía al 4G al colgar. La solución definitiva fue **VoLTE** (*Voice over LTE*, voz sobre LTE, la radio 4G): la voz viaja como **VoIP** (*Voice over IP*, voz sobre IP), con **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión, que organiza la llamada) y **RTP** (*Real-time Transport Protocol*, protocolo de transporte en tiempo real, que lleva la voz), gestionada por el núcleo **IMS** (*IP Multimedia Subsystem*, subsistema multimedia IP) que vimos en el capítulo 22.

Lo especial de VoLTE es que la red le reserva a la voz un **canal dedicado con prioridad** y una velocidad garantizada, separado de los datos. Así, aunque descargues un video a la vez, la llamada no se entrecorta. Además usa **códecs** (de *coder-decoder*, las recetas que convierten la voz en datos) de voz **HD** (*high definition*, alta definición), conecta en uno o dos segundos y permite navegar durante la llamada. En 5G, su sucesora se llama **VoNR** (*Voice over New Radio*, voz sobre NR, la radio 5G), y la llamada por Wi-Fi del celular usa el mismo núcleo IMS.

## 5G: más velocidad, menos latencia, muchos dispositivos y «rebanadas» de red

La **UIT** (Unión Internacional de Telecomunicaciones, *International Telecommunication Union*) definió para el 5G tres grandes usos, con metas distintas:

- **Banda ancha móvil mejorada** (*enhanced Mobile Broadband*, eMBB): mucha más velocidad (con picos teóricos de 20 Gbps, gigabits por segundo) para video, realidad virtual y conexión de hogares.
- **Comunicaciones ultraconfiables y de baja latencia** (*Ultra-Reliable Low-Latency Communications*, URLLC): la **latencia** (*latency*) es el retardo con que llegan los datos, aquí de pocos milisegundos, y casi cero fallas, para controlar máquinas, robots o vehículos.
- **Comunicaciones masivas de máquinas** (*massive Machine-Type Communications*, mMTC): hasta un millón de dispositivos por kilómetro cuadrado, como sensores y medidores que mandan poquitos datos y duran años con una batería.

Para lograrlo, el 5G suma espectro nuevo, antenas con decenas de elementos que dirigen el haz hacia cada teléfono (*beamforming*, conformación de haz) y un core moderno. Su idea más novedosa es el **network slicing** («rebanadas de red»): crear sobre la misma infraestructura varias redes lógicas, cada una con sus propias garantías. Una rebanada para los celulares comunes, otra de baja latencia para una fábrica y otra para los servicios de emergencia.

Un detalle: muchos de los primeros despliegues 5G son **no autónomos** (NSA, *Non-Standalone*): usan antenas 5G para los datos pero se apoyan en el core 4G. El 5G **autónomo** (SA, *Standalone*), con core 5G propio, es el que habilita de verdad la baja latencia y las rebanadas.

*Diagrama: **Las tres caras del 5G y sus rebanadas.** Cada columna es un uso del 5G con su meta principal: velocidad, latencia o cantidad de dispositivos. Abajo, la misma red física dividida en rebanadas lógicas, cada una ajustada a un tipo de cliente.* ([ver el diagrama](https://aaramirez.github.io/telco/24-la-red-movil.html#24-diagrama-8))

## Acceso fijo inalámbrico: 5G como alternativa a la fibra

El **acceso fijo inalámbrico** (FWA, *Fixed Wireless Access*) usa la red móvil para dar Internet a una casa. En vez de llevar una fibra, el operador instala un equipo con antena 5G (o 4G) que recibe la señal de la torre y la reparte por Wi-Fi dentro del hogar. Es rápido de instalar, no necesita obras en la calle y llega a zonas donde la fibra todavía no llegó.

Su límite es la física de la radio: la capacidad de una celda se **comparte** entre todos los clientes móviles y fijos de esa zona, la señal depende del clima, de los árboles y de los edificios, y la velocidad cae en las horas de más uso. La fibra, en cambio, tiene una capacidad enorme por **puerto** (*port*) de la central, latencia estable y velocidades simétricas. Por eso el FWA compite con la fibra sobre todo donde la fibra no llega o donde el cliente usa poco, y los operadores lo usan para ganar clientes rápido mientras despliegan fibra.

La tabla de abajo muestra que, al final, las dos redes resuelven los mismos problemas con piezas equivalentes.

*Diagrama: **La red móvil y la red FTTH (*fiber to the home*, fibra hasta el hogar), pieza por pieza.** Cada fila es una función de la red y cada columna, cómo la resuelve cada tecnología. El cliente se identifica con la SIM en vez del número de serie de la ONT; la antena hace el papel de la OLT; el PGW o UPF hace el del BNG. Lo que solo tiene la móvil es el traspaso; lo que la limita es el espectro.* ([ver el diagrama](https://aaramirez.github.io/telco/24-la-red-movil.html#24-diagrama-4))

> **Así lo hace un operador.** En una misma ciudad, un operador de fibra y los operadores móviles compiten y a la vez se necesitan. Compiten por la conexión del hogar: los móviles ofrecen acceso fijo inalámbrico 5G y planes con muchos datos que algunos clientes usan como Internet de casa. Pero se complementan en la infraestructura: las torres móviles necesitan fibra para conectarse al core, y el operador de fibra puede vendérsela como **servicio mayorista** (*wholesale*), es decir, a otros operadores. Además, buena parte del tráfico de los celulares dentro de las casas viaja por el Wi-Fi conectado a la fibra, y los operadores de fibra que quieren ofrecer paquetes «fijo más móvil» suelen hacerlo como **operador móvil virtual** (*MVNO*, *Mobile Virtual Network Operator*), usando la red de un operador móvil existente.

> **En la práctica.** Entender la red móvil ayuda a leer a la competencia. Cuando un cliente compara la fibra con un plan 5G para su casa, conviene saber que la capacidad de una celda se comparte y varía con la hora, mientras que la fibra da latencia estable y subida simétrica, algo clave para el teletrabajo, los juegos y las cámaras. También explica por qué los paquetes convergentes (fibra más móvil) fidelizan: el cliente que tiene las dos cosas con el mismo operador se va mucho menos. Y para quien atiende reclamos: si el cliente dice que «el celular anda mal en casa», muchas veces la solución es la llamada por Wi-Fi sobre su fibra.

### Pruébate

- **¿Por qué se divide el territorio en celdas?**
  Respuesta: Porque así se pueden reusar las mismas frecuencias en celdas lejanas y atender a muchos más clientes con el mismo espectro.
- **¿Qué guarda la SIM que permite autenticar al cliente sin enviar contraseñas?**
  Respuesta: El IMSI y una clave secreta que solo conocen la SIM y la base de abonados; con ella responde a un desafío al azar.
- **En la autenticación móvil, ¿quién demuestra su identidad a quién?**
  Respuesta: Los dos: la SIM verifica que la red es legítima y la red verifica que la SIM es legítima.
- **¿Qué equipo de la red móvil cumple un papel parecido al BNG de la red fija?**
  Respuesta: El PGW en 4G (o el UPF con el SMF en 5G): da la dirección IP, aplica el plan y es la salida a Internet.
- **¿Qué pasa si la histéresis del traspaso es muy baja? ¿Y muy alta?**
  Respuesta: Muy baja: el teléfono rebota entre celdas (ping-pong). Muy alta: el cambio llega tarde y la llamada se puede cortar.
- **¿Por qué el acceso fijo inalámbrico puede ir más lento a la noche?**
  Respuesta: Porque comparte la capacidad de la celda con todos los usuarios de la zona, y a esa hora hay más gente conectada.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué a las bandas de 26 y 28 GHz se les llama «ondas milimétricas»? Calcula la longitud de onda de 28 GHz y la de 700 MHz.
   Pista: longitud de onda = velocidad de la luz ÷ frecuencia.
2. Las aplicaciones de cobertura muestran medidas como RSRP, RSRQ y SINR. ¿Qué mide cada una y qué valores se consideran buenos?
   Pista: busca «RSRP RSRQ SINR LTE».
3. ¿Con qué algoritmo calcula la SIM la respuesta al desafío de la red?
   Pista: busca «MILENAGE» y «TUAK».
4. ¿Qué es el túnel GTP que lleva tus paquetes entre la antena y el PGW o el UPF, y por qué la red móvil los mete en un túnel?
   Pista: busca «GPRS Tunnelling Protocol».
5. ¿Qué es la red IPX (antes GRX), la red internacional por la que se hablan los operadores en el roaming?
6. ¿Qué es el 3GPP, quién lo forma y qué es una *release*, como la Release 15, la primera del 5G?

### Para saber más

- [Telefonía móvil (Wikipedia)](https://es.wikipedia.org/wiki/Telefon%C3%ADa_m%C3%B3vil) · lectura
- [5G (Wikipedia)](https://es.wikipedia.org/wiki/5G) · lectura
- [Handover (Wikipedia)](https://es.wikipedia.org/wiki/Handover) · lectura
- [Acerca del 5G y la arquitectura del sistema (3GPP, en inglés)](https://www.3gpp.org/technologies/5g-system-overview) · lectura
