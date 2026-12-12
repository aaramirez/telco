---
titulo: "El core del operador: MPLS, VPN de empresa e IPsec"
curso: "Cómo funciona un telco"
posicion: "Capítulo 21 de 49"
url: https://aaramirez.github.io/telco/21-el-core-del-operador.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El core del operador: MPLS, VPN de empresa e IPsec

*En el corazón de la red los paquetes no se enrutan uno por uno mirando la dirección completa: viajan con etiquetas por caminos preparados (MPLS), y sobre esa misma red el operador arma redes privadas para empresas (VPN), que compiten con las VPN cifradas que cualquiera monta sobre Internet (IPsec).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/21-el-core-del-operador.html.

Pasado el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo que reconoce a cada cliente, el tráfico de cientos de miles de clientes entra al **core** (núcleo): el corazón de la red del operador. Ahí no hay **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de la casa) ni sesiones ni planes. Hay pocos **routers** (enrutadores), los equipos que deciden por dónde va cada paquete, muy potentes, unidos por fibras de 100 o 400 Gbps (gigabits por segundo), que mueven el tráfico de ciudades enteras entre centrales, hacia los **centros de datos** (*data centers*) y hacia la salida a Internet.

El core también es el lugar donde el operador hace uno de sus negocios más rentables: las **redes privadas para empresas**. Un banco con cien sucursales o una cadena con trescientas tiendas necesita que todas se hablen entre sí, rápido y en privado. Este capítulo explica tres piezas. La primera es **MPLS** (*Multiprotocol Label Switching*, conmutación de etiquetas multiprotocolo), la técnica con la que el core mueve los paquetes por caminos marcados con etiquetas. La segunda son las **VPN** (*Virtual Private Network*, red privada virtual) de empresa, las redes privadas que el operador arma sobre la misma red que lleva el Internet de las casas. La tercera es **IPsec** (*Internet Protocol Security*, seguridad del protocolo de Internet), la alternativa que cualquiera puede montar sobre Internet con túneles cifrados.

> **Imagínalo así.** Un sistema de autopistas con carriles exclusivos y peajes que leen una calcomanía en el parabrisas sin detener el auto (MPLS); y la diferencia entre alquilar un carril privado en esa autopista (VPN MPLS) y viajar por la vía pública dentro de un camión blindado (IPsec).

*Diagrama: **Dónde estamos.** Este capítulo entra al core del operador y a su borde con Internet. Trabaja en la **capa de red** (*network layer*), donde se deciden los caminos, y justo debajo, en la **capa de enlace** (*data link layer*), porque MPLS pone su etiqueta entre las dos.* ([ver el diagrama](https://aaramirez.github.io/telco/21-el-core-del-operador.html#21-diagrama-1))

## Qué hace el core y por qué es distinto del acceso

La **red de acceso** (*access network*), la de los capítulos 17 a 19, es ancha y ramificada: miles de fibras, decenas de miles de ONT, un equipo por casa. El core es lo contrario: **pocos equipos, enlaces enormes y caminos repetidos**. Si el acceso son las calles de barrio, el core son las autopistas.

Esa diferencia cambia las prioridades. En el acceso, una falla deja sin servicio a una cuadra o a un edificio. En el core, una falla puede dejar sin servicio a una ciudad. Por eso el core se diseña con tres obsesiones:

- **Velocidad**: cada router mueve billones de bits por segundo y no puede perder tiempo pensando cada **paquete** (*packet*), cada bloque de datos que viaja por la red.
- **Redundancia** (*redundancy*): siempre hay al menos dos caminos entre dos puntos, y el tráfico se pasa al otro en milisegundos si uno falla (capítulo 14).
- **Separación**: por los mismos routers pasan el Internet residencial, la voz, la televisión y las redes privadas de cientos de empresas, y ninguno puede mezclarse con otro.

La tecnología que resuelve las tres a la vez, en casi todos los operadores del mundo, se llama MPLS.

### Práctica (en la terminal): Cuenta cuántos saltos da tu tráfico dentro de tu operador

Traza el camino hasta un sitio lejano y averigua a quién pertenece cada router.

```
# Windows
tracert -d wikipedia.org

# macOS y Linux
traceroute -n wikipedia.org
```

1. Copia las direcciones de los saltos que respondan.
2. Pega cada una en el buscador de [bgp.he.net](https://bgp.he.net/), un sitio público de información de rutas de Internet, y anota a qué organización y a qué **sistema autónomo** (*autonomous system*, AS: la red de un operador vista desde Internet) pertenece.
3. Marca en qué salto termina la red de tu operador y empieza la de otro.

**Qué observar:** los primeros saltos son tu casa y el acceso; los siguientes suelen ser la agregación, el core y el borde de tu operador, hasta que la dirección pasa a otro sistema autónomo. Algunos saltos pueden responder con asteriscos o no aparecer: hay operadores que esconden los routers del medio de sus caminos MPLS. El resultado depende de tu país, de tu operador y de si usas una VPN en tu computadora.

## MPLS: etiquetas en lugar de direcciones

En el capítulo 6 vimos cómo trabaja un router normal: recibe un paquete, mira la **dirección IP** (*Internet Protocol address*, dirección del protocolo de Internet: el número que identifica a cada equipo en la red) de destino y la busca en su **tabla de rutas** (*routing table*), que en un router del core puede tener cerca de un millón de entradas. Esa búsqueda se hace en cada router del camino, para cada paquete.

MPLS propone algo más simple. El primer router del core, el de entrada, mira la dirección **una sola vez**, decide por qué camino debe ir el paquete y le pega una **etiqueta** (*label*): un número corto. Los routers del medio ya no miran la dirección; miran la etiqueta, la buscan en una tabla pequeña («si llega con 17, sale por la interfaz 3 con 22», donde la **interfaz**, *interface*, es cada puerto del router), la cambian por otra y lo pasan. El último router quita la etiqueta y entrega el paquete IP tal como entró.

Es el peaje que lee la calcomanía del parabrisas sin detener el auto. El auto no tiene que bajarse a explicar a dónde va en cada caseta: la calcomanía ya lo dice.

En la jerga, los routers de entrada y salida se llaman **PE** (*provider edge*, borde del proveedor) y los del medio, **P** (*provider*). Al camino que sigue un paquete con etiquetas se le llama **LSP** (*Label Switched Path*, camino conmutado por etiquetas).

*Diagrama: **Un paquete atraviesa el core con MPLS.** El paquete IP sale de la sede del cliente hacia un destino. El PE de entrada mira la dirección y le pone la etiqueta 17. Cada router P cambia la etiqueta por la que corresponde al siguiente tramo (17 por 22, 22 por 30). El PE de salida la quita y entrega el paquete IP intacto. En azul, los tramos donde se mira la dirección IP; en verde, los tramos donde solo se lee la etiqueta.* ([ver el diagrama](https://aaramirez.github.io/telco/21-el-core-del-operador.html#21-diagrama-2))

Que la etiqueta se cambie en cada **salto** (*hop*), el paso de un router al siguiente, no es un capricho: cada número solo tiene sentido entre dos routers vecinos, como el número de andén de una estación. Así cada router maneja su propia numeración sin coordinarse con toda la red.

¿Dónde va la etiqueta? Entre el sobre de la capa de enlace y el paquete IP. Por eso se dice que MPLS es «capa 2,5». Y como es solo un número que viaja delante del paquete, lo que va detrás puede ser cualquier cosa: un paquete **IPv4** (*Internet Protocol version 4*, versión 4 del protocolo IP), uno **IPv6** (*Internet Protocol version 6*, versión 6 del protocolo IP, con muchas más direcciones) o incluso una **trama** (*frame*, el bloque de datos de la capa de enlace) completa de un cliente, en formato **Ethernet**, la norma de redes locales cableadas IEEE 802.3. De ahí lo de «multiprotocolo».

*Diagrama: **Dónde va la etiqueta.** Arriba, un paquete normal: el sobre de enlace (Ethernet), el de red (IP), el de transporte (TCP, *Transmission Control Protocol*, protocolo de control de transmisión) y los datos. En el medio, el mismo paquete dentro del core, con la etiqueta MPLS entre Ethernet e IP. Más abajo, un paquete de una VPN de empresa, que lleva dos etiquetas: la de fuera dice por dónde cruzar el core y la de dentro, a qué cliente pertenece. Al final, la etiqueta por dentro: 32 bits con el número, la prioridad, la marca de «última etiqueta» y el contador de saltos.* ([ver el diagrama](https://aaramirez.github.io/telco/21-el-core-del-operador.html#21-diagrama-6))

## Caminos preparados y rutas de respaldo

Antes de que pase el primer paquete, los routers del core ya acordaron las etiquetas. Lo hacen con protocolos que conversan entre vecinos: el más simple, **LDP** (*Label Distribution Protocol*, protocolo de distribución de etiquetas), reparte etiquetas siguiendo los caminos más cortos que calculó el **routing** (enrutamiento) normal, con protocolos como **OSPF** (*Open Shortest Path First*, primero el camino más corto) o **IS-IS** (*Intermediate System to Intermediate System*, de sistema intermedio a sistema intermedio), del capítulo 6. Así, cuando llega el paquete, el camino ya está preparado.

Con MPLS el operador también puede **elegir caminos a mano**, que no siempre son los más cortos. A eso se le llama **ingeniería de tráfico** (*traffic engineering*): si la ruta directa entre dos ciudades está llena, se puede mandar parte del tráfico por un camino más largo pero desocupado. Es el carril exclusivo de la autopista.

Y puede preparar **caminos de respaldo**. Para cada enlace importante, el router calcula de antemano por dónde desviaría el tráfico si ese enlace se cortara. Cuando una máquina rompe una fibra, el router no tiene que pensar: activa el desvío ya preparado en menos de 50 milisegundos, menos de lo que dura un parpadeo. Una llamada en curso apenas nota un corte breve. A esa técnica se le llama **reenrutamiento rápido** (FRR, *Fast Reroute*).

## VPN de capa 2 y de capa 3: la red privada de una empresa sobre la red del operador

Una VPN es una red que se comporta como si fuera de una sola empresa, aunque viaje por equipos compartidos. Con MPLS, el operador puede armar cientos de VPN sobre el mismo core, cada una aislada de las demás. Hay dos sabores:

- **VPN de capa 2.** El operador le entrega a la empresa algo que se comporta como un **cable Ethernet larguísimo** entre sus sedes. Si son dos sedes, es un enlace **punto a punto** (*point-to-point*; en la jerga, VPWS, *Virtual Private Wire Service*, servicio de cable privado virtual, o *pseudowire*, pseudocable). Si son varias, es como un **switch** (conmutador) gigante que las une a todas (VPLS, *Virtual Private LAN Service*, servicio de red local privada virtual, o su versión moderna, EVPN, *Ethernet VPN*, VPN Ethernet). La empresa maneja sus propias direcciones y su propio routing; el operador solo transporta tramas.
- **VPN de capa 3.** El operador **enruta** (*routes*), es decir, decide el camino de cada paquete, el tráfico de la empresa. Cada sede conecta un router propio, llamado **CE** (*customer edge*, borde del cliente), al PE del operador, y el operador aprende qué redes hay en cada sede y lleva los paquetes de una a otra. Es lo más común para bancos y cadenas, porque la empresa no tiene que administrar el routing entre sus cien sucursales.

El truco de la VPN de capa 3 se llama **VRF** (*virtual routing and forwarding*, enrutamiento y reenvío virtual): dentro de cada PE hay una **tabla de rutas separada para cada cliente**. El **puerto** (*port*) donde se conecta la tienda de la empresa A pertenece a la VRF de A, y el de la sucursal de la empresa B, a la VRF de B. Por eso dos empresas pueden usar exactamente las mismas **direcciones privadas** (*private addresses*), las reservadas para uso interno, por ejemplo `10.1.0.0/16`, sin mezclarse: cada una busca sus destinos solo en su propia tabla.

*Diagrama: **Una VPN de capa 3 por dentro.** A los lados, las sedes de dos empresas que usan las mismas direcciones privadas. Cada sede conecta su router (CE) a un PE del operador, donde entra a la tabla separada de su empresa (VRF A o VRF B). En el medio, los routers P del core llevan el tráfico de las dos con etiquetas distintas, sin mirar sus direcciones. Arriba, la línea punteada es la conversación con la que los PE se cuentan qué redes hay en cada sede; la sección siguiente explica cómo es.* ([ver el diagrama](https://aaramirez.github.io/telco/21-el-core-del-operador.html#21-diagrama-7))

> **Laboratorio interactivo: Dos empresas, la misma red**
>
> Elige desde qué sede sale el paquete y a qué dirección va. Después apaga las VRF, como si el operador usara una sola tabla para todos, y mira qué pasa con dos empresas que usan las mismas direcciones.
>
> Se usa en la página: https://aaramirez.github.io/telco/21-el-core-del-operador.html#21-lab-3

## BGP dentro del operador: cómo se reparten las rutas de cada cliente empresa

Queda una pregunta: ¿cómo sabe el PE de una ciudad qué redes de la empresa A hay detrás del PE de otra ciudad? Se lo cuentan entre ellos con **BGP** (*Border Gateway Protocol*, protocolo de pasarela de frontera), el mismo protocolo que usan los operadores para intercambiar rutas en Internet (capítulo 6), en una versión ampliada que lleva rutas de muchos clientes a la vez.

Para que las rutas de dos clientes con direcciones iguales no se confundan, cada ruta viaja con dos marcas:

- Un **distinguidor de ruta** (RD, *Route Distinguisher*), que vuelve única a cada dirección: «`10.1.2.0/24` de la empresa A» es distinto de «`10.1.2.0/24` de la empresa B».
- Uno o varios **destinos de ruta** (RT, *Route Target*), que funcionan como etiquetas de reparto: dicen a qué VRF debe entrar la ruta en cada PE. Con ellos se arman topologías a medida, por ejemplo que todas las tiendas hablen con la casa matriz pero no entre sí.

Junto con la ruta, el PE anuncia la **etiqueta de VPN** que los demás deben ponerle a los paquetes de ese cliente. Por eso el paquete de una VPN cruza el core con dos etiquetas: la de fuera lo lleva hasta el PE correcto y la de dentro le dice a ese PE a qué VRF entregarlo.

En un operador con decenas de PE, que todos conversaran con todos sería inmanejable. Se usan **reflectores de rutas** (*route reflectors*): unos pocos routers que reciben las rutas de todos los PE y se las reenvían a los demás, como una central telefónica de rutas.

*Diagrama: **Una ruta de VPN viaja de un PE a otro.** Cinco participantes: las dos sedes de la empresa A (sus routers CE), el PE de cada ciudad y, en el medio, el reflector de rutas. La sede 1 le cuenta a su PE qué red tiene (①). El PE 1 la guarda en la VRF A y la anuncia por BGP al reflector con sus marcas: el RD que la vuelve única, el RT que dice a qué VRF debe entrar y la etiqueta de VPN, 3001 en el ejemplo (②). El reflector la reenvía sin cambios a todos los PE (③). El PE 2 compara el RT con sus VRF: la instala en la de la empresa A, la de la empresa B la ignora, y se la anuncia a la sede 2 (④). Desde ahí, cada paquete de la sede 2 hacia esa red cruza el core con dos etiquetas, y el PE 1 usa la 3001 para entregarlo en la VRF correcta (⑤ a ⑦). Los números de RD y RT son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/telco/21-el-core-del-operador.html#21-diagrama-8))

## IPsec: túneles cifrados sobre Internet

La VPN del operador tiene un límite: solo llega a donde llega su red. Una empresa con sedes en varias ciudades o países, o que quiere ahorrar, tiene otra opción: conectar cada sede a Internet, con el proveedor que sea, y unirlas con **túneles cifrados** (*encrypted tunnels*): conexiones en las que cada paquete viaja codificado dentro de otro. El estándar más usado para eso es IPsec.

La idea es el camión blindado: los paquetes viajan por la vía pública, Internet, pero dentro de una caja que nadie puede abrir ni alterar. El equipo de una sede toma cada paquete interno, lo cifra, lo mete dentro de un paquete nuevo dirigido al equipo de la otra sede y lo manda por Internet. Del otro lado, el equipo lo saca, lo descifra, comprueba que nadie lo tocó y lo entrega.

Antes de cifrar, los dos equipos tienen que ponerse de acuerdo en cómo y con qué clave. Esa negociación la hace **IKE** (*Internet Key Exchange*, intercambio de claves por Internet), hoy en su versión 2, y tiene dos momentos de una ida y vuelta cada uno:

1. **Saludo** (`IKE_SA_INIT`): cada lado propone algoritmos de cifrado y manda su mitad de un cálculo matemático llamado **Diffie-Hellman**, por el apellido de sus autores. Con las dos mitades, cada uno calcula la misma clave secreta sin que esa clave viaje nunca por la red.
2. **Autenticación** (`IKE_AUTH`): ya con la conversación cifrada, cada lado demuestra quién es, con un **certificado digital** (*digital certificate*), una especie de documento de identidad electrónico, o una clave compartida, y los dos acuerdan qué tráfico irá por el túnel.

A partir de ahí, los datos viajan en paquetes **ESP** (*Encapsulating Security Payload*, carga de seguridad encapsulada), cifrados y firmados. Cada cierto tiempo los equipos renuevan las claves, y se mandan pequeños mensajes para comprobar que el otro sigue vivo.

### Práctica (en el navegador): Mira un intercambio Diffie-Hellman en tu navegador

El candado de las páginas web, **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), también acuerda su clave con Diffie-Hellman, igual que el saludo IKE. Puedes ver cuál usó tu navegador con Chrome o Edge.

1. Abre [wikipedia.org](https://www.wikipedia.org/) y pulsa F12 para abrir las herramientas de desarrollador (*DevTools*).
2. Busca la pestaña Seguridad (*Security*; en versiones recientes, Privacidad y seguridad). Si no la ves, búscala en el menú » de las pestañas.
3. En la sección de la conexión, lee la frase que dice con qué está cifrada: tiene tres partes, por ejemplo «TLS 1.3, X25519MLKEM768 y AES_128_GCM».

**Qué observar:** la parte del medio es el intercambio de claves. X25519 es una versión moderna de Diffie-Hellman con curvas elípticas; si además dice MLKEM, va combinada con un algoritmo nuevo pensado para resistir a las futuras computadoras cuánticas. La primera parte es el protocolo y la última, el cifrado de los datos con **AES** (*Advanced Encryption Standard*, estándar de cifrado avanzado), el equivalente de lo que ESP hace en IPsec. Lo que veas depende de tu navegador y del sitio.

*Diagrama: **Un túnel IPsec, paso a paso.** Dos equipos, uno en la sucursal y otro en la casa matriz, conversan a través de Internet. Primero el saludo IKE (propuestas y Diffie-Hellman), después la autenticación (quién es cada uno y qué tráfico va por el túnel), luego los datos cifrados en paquetes ESP y, de vez en cuando, mensajes para renovar claves y comprobar que el túnel sigue vivo. En rosa, la negociación IKE, que viaja sobre UDP (*User Datagram Protocol*, protocolo de datagramas de usuario); en azul, los paquetes cifrados ESP, en la capa de red.* ([ver el diagrama](https://aaramirez.github.io/telco/21-el-core-del-operador.html#21-diagrama-4))

IPsec da **privacidad**, pero no **calidad**. El camión blindado va por la vía pública y se queda en el mismo embotellamiento que todos: si Internet está congestionada entre las dos sedes, el túnel va lento, y nadie le garantiza a la empresa un tiempo de respuesta. La VPN MPLS del operador, en cambio, no cifra por defecto (la separación es lógica, con VRF y etiquetas), pero viaja por una red controlada, con prioridades y con un contrato que garantiza disponibilidad y **latencia** (*latency*), el tiempo que tarda un paquete en llegar.

## VPN de acceso remoto para teletrabajo

Hay un tercer uso de los túneles: conectar **personas**, no sedes. Un empleado que trabaja desde su casa abre en su computador un programa de VPN, que arma un túnel cifrado desde el computador hasta la red de la empresa. Mientras está conectado, es como si estuviera sentado en la oficina.

Para esto se usa IPsec con IKEv2, VPN basadas en **TLS** (*Transport Layer Security*, seguridad de la capa de transporte: el mismo candado de las páginas web, que pasa más fácilmente por redes de hoteles y aeropuertos) o protocolos más nuevos y livianos como **WireGuard**, un protocolo de VPN abierto y sencillo. La tendencia actual va un paso más allá: en lugar de meter al empleado «dentro» de la red, se le da acceso solo a las aplicaciones que necesita, verificando en cada conexión quién es y desde qué equipo se conecta. A ese enfoque se le llama **confianza cero** (*zero trust*): nadie es de confianza solo por estar «adentro» de la red.

Para el operador, el teletrabajo importa por dos lados: su Internet residencial es el que lleva esos túneles, y muchas empresas le compran el servicio de VPN administrada completo.

## SD-WAN: mezclar enlaces y decidir por software

**SD-WAN** (*Software-Defined Wide Area Network*, red de área amplia definida por software) es la respuesta del mercado a la pregunta «¿y si uso las dos cosas?». En cada sede se instala un equipo que tiene varios enlaces a la vez, por ejemplo una VPN MPLS, una conexión de fibra a Internet y un respaldo celular **4G** o **5G** (cuarta o quinta generación de redes móviles), y arma túneles cifrados sobre todos.

La gracia está en que un **controlador** (*controller*) central, un software que da las órdenes a todos los equipos, decide, **aplicación por aplicación**, por cuál enlace va cada tráfico. El equipo mide todo el tiempo la latencia, la **pérdida** (*packet loss*, paquetes que no llegan) y el **ancho de banda** (*bandwidth*, la capacidad disponible) de cada enlace: las llamadas y las transacciones de caja van por el enlace con mejor calidad en ese momento; los respaldos y las actualizaciones, por el más barato. Si un enlace se degrada, el tráfico importante se mueve solo al otro. Todo se configura desde una consola, para cientos de sedes a la vez.

Para el operador, SD-WAN es a la vez una amenaza, porque permite reemplazar parte de las VPN MPLS por Internet más barato, y una oportunidad, porque puede vender el servicio completo: los enlaces, los equipos y la administración.

> **Laboratorio interactivo: ¿VPN del operador, IPsec o SD-WAN?**
>
> Describe a la empresa cliente: cuántas sedes tiene, qué tráfico mueve entre ellas, si todas están en la cobertura del operador y cuánto puede pagar. Las barras comparan las tres opciones en costo, calidad garantizada, seguridad y cobertura.
>
> Se usa en la página: https://aaramirez.github.io/telco/21-el-core-del-operador.html#21-lab-5

## Segment routing: hacia dónde va el core

MPLS tiene más de veinte años y, para preparar sus caminos, necesita varios protocolos funcionando a la vez en cada router. La evolución que están adoptando los operadores se llama **segment routing** (enrutamiento por segmentos).

La idea es que el router de entrada escriba **en el propio paquete la lista de pasos** del camino: «ve al router de la ciudad A, después al de la ciudad B, después sal por tal enlace». Cada router del medio lee el primer paso, lo cumple y lo tacha. Ya no hace falta que todos los routers recuerden cada camino preparado: el camino viaja con el paquete, como un itinerario impreso en el boleto.

Hay dos versiones: una reutiliza las etiquetas de MPLS (SR-MPLS) y otra escribe los pasos como direcciones IPv6 (SRv6). Las dos simplifican la red, facilitan que un software central calcule caminos a medida y abren la puerta a la automatización de la red (capítulo 30). El paquete del cliente, mientras tanto, no nota la diferencia.

> **Así lo hace un operador.** Una cadena de tiendas de la región con decenas de locales, una casa matriz y un centro de datos contrata a un operador una VPN de capa 3. Cada tienda recibe un enlace de fibra y un router administrado por el operador; todas quedan en la misma VRF, con rutas para hablar con la casa matriz y el centro de datos, pero no entre ellas. El contrato garantiza por escrito la disponibilidad mensual de cada enlace, la latencia máxima entre tienda y centro de datos, la prioridad para el tráfico de las cajas y la voz, y el tiempo máximo de reparación ante una falla; si no se cumplen, el operador descuenta parte de la factura. Las tiendas más alejadas, fuera de la red propia, se unen con un túnel IPsec sobre Internet de otro proveedor, que el mismo equipo de la tienda conecta a la VPN.

> **En la práctica.** Una VPN corporativa no se cobra como el Internet de una casa porque no se vende lo mismo: se vende una red privada, aislada, con prioridades, con un contrato de calidad y con alguien vigilándola. Para vender y dar soporte a clientes empresa hay que saber qué compró cada uno (VPN de capa 2 o 3, IPsec, SD-WAN), qué le garantiza el contrato y dónde termina la responsabilidad del operador: normalmente en el router de la sede, no en la red interna del cliente.

### Pruébate

- **¿Qué ventaja tiene que los routers del core lean una etiqueta en lugar de la dirección IP?**
  Respuesta: Que la búsqueda es más simple y rápida, y que el camino se decide una sola vez a la entrada. Además permite preparar caminos a medida y de respaldo, y separar el tráfico de distintos clientes.
- **¿Cómo pueden dos empresas usar las mismas direcciones privadas en la red del operador sin mezclarse?**
  Respuesta: Porque en cada PE cada empresa tiene su propia tabla de rutas (VRF), y su tráfico cruza el core con una etiqueta de VPN distinta.
- **¿Qué diferencia hay entre una VPN de capa 2 y una de capa 3?**
  Respuesta: En la de capa 2 el operador transporta tramas Ethernet, como un cable largo entre sedes, y la empresa maneja su routing; en la de capa 3 el operador enruta los paquetes de la empresa entre sus sedes.
- **En IPsec, ¿cómo acuerdan los dos equipos una clave secreta si la red puede estar espiada?**
  Respuesta: Con el intercambio Diffie-Hellman del saludo IKE: cada uno manda solo una mitad del cálculo y los dos llegan a la misma clave sin que ella viaje por la red.
- **Si IPsec cifra y la VPN MPLS no, ¿por qué un banco pagaría más por la VPN MPLS?**
  Respuesta: Porque la VPN del operador viaja por una red controlada, con prioridades y un contrato que garantiza disponibilidad, latencia y tiempo de reparación; IPsec sobre Internet es privado, pero sin garantía de calidad. Muchos combinan las dos cosas.
- **¿Qué decide un equipo SD-WAN?**
  Respuesta: Por cuál de sus varios enlaces mandar cada aplicación, según la calidad que mide en cada momento y las reglas fijadas en un controlador central.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el número de la etiqueta MPLS ocupa 20 bits y cuántas etiquetas distintas caben ahí? ¿Qué números están reservados para usos especiales?
   Pista: busca «encabezado MPLS» o el [RFC 3032](https://www.rfc-editor.org/rfc/rfc3032).
2. ¿Qué es el *penultimate hop popping* (quitar la etiqueta en el penúltimo salto) y por qué conviene?
3. ¿Qué es RSVP-TE, el protocolo con el que se reservan los caminos de la ingeniería de tráfico?
4. ¿Cómo funciona Diffie-Hellman por dentro? Busca un ejemplo con números pequeños o con mezclas de pintura.
   Pista: busca «Diffie-Hellman explicado con colores».
5. ¿Qué diferencia hay entre el modo túnel y el modo transporte de IPsec, y qué era AH, el otro protocolo de IPsec además de ESP?
6. Un contrato que garantiza 99,9 % de disponibilidad mensual, ¿cuántos minutos de caída permite al mes? ¿Y uno de 99,99 %?
   Pista: busca «tabla de los nueves de disponibilidad».

### Para saber más

- [MPLS (Wikipedia)](https://es.wikipedia.org/wiki/Multiprotocol_Label_Switching) · lectura
- [Red privada virtual (Wikipedia)](https://es.wikipedia.org/wiki/Red_privada_virtual) · lectura
- [IPsec (Wikipedia)](https://es.wikipedia.org/wiki/IPsec) · lectura
- [RFC 7296: IKEv2](https://www.rfc-editor.org/rfc/rfc7296) · norma
