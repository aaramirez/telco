---
titulo: "Anatomía de una red de operador"
curso: "Cómo funciona un telco"
posicion: "Capítulo 14 de 49"
url: https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Anatomía de una red de operador

*La red de un telco se organiza en tramos: acceso (llega a cada casa), agregación (junta a muchos clientes), core (el corazón que enruta) e interconexión (la salida al resto de Internet), y cada tramo tiene su propia economía.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html.

En la primera parte del libro aprendiste cómo se hablan dos máquinas: con qué señales, en qué capas y con qué protocolos. Esta segunda parte cambia la pregunta. Ya no es «cómo se habla un celular con un **servidor** (*server*)», sino «qué tiene que construir un operador para que millones de esas conversaciones ocurran al mismo tiempo, todos los días, sin que nadie lo note».

La respuesta es una red enorme, pero no desordenada. Toda red de operador, sea de fibra, de cable o móvil, se arma con los mismos cuatro tramos. Conocerlos es tener el mapa para el resto de esta parte.

> **Imagínalo así.** La red vial de un país: calles de barrio que llegan a cada puerta, avenidas que juntan el tránsito de muchos barrios, autopistas que unen ciudades, y puertos y aeropuertos que lo conectan con el exterior. Nadie construye una autopista hasta cada casa, ni deja que todo un país salga por una calle de tierra. Cada tramo tiene el tamaño, el costo y el cuidado que le corresponden.

*Diagrama: **Dónde estamos.** Este capítulo se aleja para mirar la red del operador completa, desde el **splitter** (divisor óptico) de la calle hasta la salida a Internet. Trabaja sobre todo en las tres capas de abajo: la física (*physical layer*: fibras y equipos), la de enlace (*data link layer*: cómo se conectan los equipos vecinos) y la de red (*network layer*: por dónde se manda cada **paquete**, *packet*, cada pedacito en que viaja la información). En la figura, la **ONT** (*Optical Network Terminal*, terminal de red óptica) es el equipo de fibra de la casa; la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende la fibra de toda una zona; el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el portero que reconoce a cada cliente; y **Wi-Fi**, el nombre comercial de las redes inalámbricas que siguen la norma IEEE 802.11.* ([ver el diagrama](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html#14-diagrama-1))

## Acceso, agregación, core e interconexión

Sigamos otra vez el pedido de la página que tocaste en el capítulo 1, pero ahora fijándonos en el tamaño de lo que va encontrando.

**El acceso** (*access*) es la «última milla» (*last mile*): el tramo que llega a cada cliente. En una red de fibra son la ONT que el operador instala en la casa, la **acometida** (*drop*, el cable que entra a la casa), las cajas en los postes, los splitters y la OLT de la **central** (*central office*). Es el tramo más grande en cantidad de piezas, porque hay una por casa, y el más caro de construir: la mayor parte de la inversión de un operador se va en llevar fibra calle por calle.

**La agregación** (*aggregation*) junta. Una OLT atiende a unos miles de clientes; una ciudad tiene decenas de OLT repartidas en varios **nodos** (*nodes*, los edificios o salas donde están los equipos). Los **switches** (conmutadores, que conectan equipos dentro de una red) y **routers** (enrutadores, que deciden hacia dónde mandar cada paquete) de agregación recogen el tráfico de todas esas OLT y lo concentran en pocos **enlaces** (*links*) más gruesos, como las avenidas que reciben el tránsito de muchas calles. En este tramo suele estar también el BNG, el portero que reconoce a cada cliente (capítulos 19 y 20).

**El core** (núcleo) es el corazón: unos pocos routers muy potentes, en pocos lugares, unidos por enlaces de gran capacidad. Deciden el camino de cada paquete entre ciudades y hacia la salida. Junto al core viven los servicios que todos usan, como el **DNS** (*Domain Name System*, sistema de nombres de dominio, que traduce nombres a direcciones), el servidor **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios, el que valida a cada cliente y le asigna su plan), la plataforma de voz y los sistemas de gestión.

**La interconexión** (*interconnection*) es la frontera con el resto de Internet. Por ahí salen los pedidos hacia servidores que no están en la red del operador y entran las respuestas. Son los «puertos y aeropuertos» del país: pocos, carísimos de mantener y vigilados con especial cuidado.

El diagrama de abajo muestra el recorrido de un paquete por los cuatro tramos. Fíjate en cómo cambia el grosor de las líneas: cuanto más arriba, menos enlaces, pero más gruesos.

*Diagrama: **La red en cuatro tramos.** De abajo hacia arriba: el acceso llega a cada casa, la agregación junta el tráfico de muchas OLT, el core lo enruta entre ciudades y la interconexión lo entrega al resto de Internet. El punto naranja es un paquete que sube desde una casa y vuelve. A la derecha, cuántos equipos hay en cada tramo y cuántos clientes depende de cada uno: abajo, muchos equipos que atienden a pocos clientes cada uno; arriba, pocos equipos de los que depende toda la red.* ([ver el diagrama](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html#14-diagrama-2))

### Práctica (en la terminal): Reconoce los cuatro tramos en un traceroute

Vas a seguir el camino hasta un sitio lejano y tratar de ubicar en qué tramo está cada salto. Esta vez sin `-d`, para ver los nombres de los routers.

```
# Windows (PowerShell o Símbolo del sistema)
tracert wikipedia.org

# macOS y Linux
traceroute wikipedia.org
```

1. El salto 1 es el router de tu casa. Marca los saltos siguientes que tienen nombres o direcciones de tu propio operador: ese es su acceso, su agregación y su core.
2. Busca el salto donde el nombre cambia a otro dominio: ahí cruzas la interconexión hacia otra red.
3. Busca el salto donde el tiempo sube de golpe y se queda arriba.

**Qué observar:** los primeros saltos son de tu operador y responden en pocos milisegundos; luego el camino entra en otras redes. Si el tiempo salta de unos 20 a más de 100 ms y no baja, probablemente cruzaste un cable submarino o un tramo internacional. Muchos routers no tienen nombre o no responden (`* * *`). Desde una red de empresa o con una **VPN** (*Virtual Private Network*, red privada virtual, que manda todo tu tráfico por un túnel hasta otra red), el camino será otro.

### Cada tramo tiene su economía

Los cuatro tramos no solo se ven distintos: se pagan distinto, y eso explica muchas decisiones que en otras áreas parecen raras.

- **Acceso: mucha inversión al principio, poco gasto después.** Construir la red de fibra de un barrio es caro (postes, cables, mano de obra), pero una vez tendida dura décadas. Su costo se mide en «costo por casa pasada» (*cost per home passed*) y «costo por casa conectada» (*cost per home connected*) (capítulo 17).
- **Agregación y core: equipos compartidos.** Su costo se reparte entre miles de clientes, así que pesa poco por cliente. Pero tienen que crecer cuando crece el tráfico, y hay que renovarlos cada pocos años.
- **Interconexión: un gasto que se paga todos los meses.** La capacidad para salir a Internet, sobre todo la que cruza el mar hacia otros países, se alquila y se paga cada mes según cuánta se use. Es uno de los costos recurrentes más grandes de un operador y crece con cada video que ven sus clientes.

### Mucho más que cables: los sistemas que mandan sobre la red

Lo que viaja por esos cuatro tramos es tráfico de clientes, pero alguien tiene que decirle a cada equipo qué hacer. Por encima de la red hay sistemas informáticos que no mueven ni un paquete del cliente y, sin embargo, sin ellos nada funciona. La industria los reparte desde hace décadas en dos familias:

- Los **BSS** (*Business Support Systems*, sistemas de soporte al negocio) miran al cliente: el catálogo de planes, las ventas, la facturación, el cobro y la atención.
- Los **OSS** (*Operations Support Systems*, sistemas de soporte a la operación) miran a la red. Llevan el **inventario** (*inventory*: qué fibras, cajas y puertos hay y dónde), hacen la **activación** (*provisioning*: configurar los equipos para un servicio nuevo) y el **aseguramiento** (*assurance*: alarmas, fallas y rendimiento). También parten cada pedido comercial en pasos técnicos y los coordinan, un trabajo que muchos llaman **orquestación** (*orchestration*).

*Diagrama: **Negocio, operación y red.** Tres columnas, de izquierda a derecha: los BSS, que hablan con el cliente; los OSS, que convierten cada pedido en trabajo sobre la red y vigilan que funcione; y la red, con sus cuatro tramos. Las flechas llenas llevan pedidos y órdenes hacia la red; las punteadas traen de vuelta el estado del servicio y las alarmas. Abajo, el cliente toca los dos extremos: compra, paga y reclama en los BSS, y usa la red. Solo la columna de la derecha transporta su tráfico.* ([ver el diagrama](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html#14-diagrama-4))

La frontera entre las dos familias no es solo un dibujo: dice quién puede tocar qué. Un vendedor no configura una OLT, y un ingeniero de red no cambia el precio de un plan. Cada pedido cruza de una columna a otra por una puerta bien definida. El diagrama siguiente sigue un pedido concreto, el de un cliente nuevo, de punta a punta.

*Diagrama: **El alta de un cliente, paso a paso.** Cada flecha es un mensaje entre personas o sistemas, y el tiempo corre hacia abajo. ① El cliente contrata un plan. ② El sistema comercial (BSS) crea el pedido y se lo pasa a la operación (OSS). ③ La operación busca en el inventario y reserva un puerto libre en la caja más cercana a la casa. ④ Le manda la orden de instalación a un técnico. ⑤ El técnico tiende la acometida e instala el equipo. ⑥ La operación le ordena a la red reconocer ese equipo y aplicarle la velocidad del plan. ⑦ La red confirma. ⑧ La operación avisa al sistema comercial que el servicio está activo, y ⑨ este le da la bienvenida al cliente y empieza a facturar. A la derecha, las fases y cuánto suele durar cada una. En la práctica hay más pasos, pero la idea es esta.* ([ver el diagrama](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html#14-diagrama-7))

> **Así lo hace un operador.** Muchos operadores **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región separan el negocio de la red con una capa de operación en el medio: los sistemas comerciales nunca le hablan a un equipo; dejan un pedido, y es esa capa la que decide qué equipos tocar y en qué orden. La ventaja aparece el día que algo cambia. Si el operador reemplaza una marca de equipos o el sistema de facturación, ajusta la pieza que traduce y no todo lo demás. El costo es cuidar esa pieza: si se cae, ninguna venta se activa aunque la red esté perfecta. La parte 4 del libro recorre estos sistemas.

## Nodos, centrales y cuartos de equipos

Los equipos de la red no están sueltos por la ciudad: viven en edificios o salas preparados para ellos. Cada operador los llama a su manera (nodo, central, **POP** —*Point of Presence*, punto de presencia—, cabecera o *headend*), pero hay tres tamaños que se repiten.

- **Nodos de acceso.** Salas pequeñas o contenedores en un barrio, donde están las OLT. De ahí salen los cables de fibra hacia la calle. Pueden ser un cuarto alquilado, un **gabinete** (*cabinet*) grande en la acera o un contenedor en un terreno.
- **Nodos de agregación o centrales.** Edificios que concentran el tráfico de varios nodos de acceso. Tienen switches y routers de agregación, a menudo los BNG, y enlaces hacia el core.
- **Centros de datos** (*data centers*) **del core.** Uno o dos (a veces más) sitios grandes, muy protegidos, con los routers del core, los servidores de los servicios centrales y los enlaces de salida a Internet. Muchas veces el operador alquila espacio en un centro de datos neutral (*carrier-neutral*), compartido con otras empresas, en vez de construir uno propio.

Por dentro, todos se parecen. Hay **racks** (bastidores), los armarios metálicos estándar donde se atornillan los equipos. Hay un **ODF** (*Optical Distribution Frame*, distribuidor de fibra óptica), un panel donde terminan las fibras que vienen de la calle y desde donde se conectan a los equipos con cables cortos, llamados *patch cords* (cables de conexión). Y hay todo lo que el cliente nunca piensa: energía con respaldo de baterías y generador, aire acondicionado, control de acceso, cámaras y sensores que avisan si se abre una puerta o sube la temperatura. El capítulo 15 está dedicado a esa parte «invisible», porque un nodo sin luz es un nodo caído aunque la fibra esté perfecta.

Ubicar un nodo es una decisión de negocio. Más cerca de los clientes significa cables de acceso más cortos y menos pérdida de luz; menos nodos significa menos alquileres, menos energía y menos lugares que vigilar. El diseño de la red busca el equilibrio entre las dos cosas.

## Tránsito y peering: cómo se conecta un operador con el mundo

Ningún operador tiene, dentro de su red, todos los sitios que visitan sus clientes. Para llegar al resto de Internet necesita conectarse con otras redes. Cada una de esas redes independientes se llama **sistema autónomo** (*autonomous system*) y se identifica con un número (el **ASN**, *Autonomous System Number*, número de sistema autónomo). Internet no es otra cosa que decenas de miles de sistemas autónomos conectados entre sí, que se cuentan unos a otros qué direcciones pueden alcanzar usando el protocolo **BGP** (*Border Gateway Protocol*, protocolo de pasarela de frontera; capítulo 6).

Hay dos formas de conectarse con otra red, y la diferencia es de dinero.

**Tránsito** (*transit*) es comprar acceso a todo Internet. El operador le paga a un proveedor más grande, un *carrier* (operador mayorista), para que lleve sus paquetes a cualquier destino del mundo y le traiga las respuestas. Es como pagarle a una empresa de mensajería internacional: tú le entregas el paquete y ella se ocupa del resto del camino. Se paga por capacidad, normalmente cada mes y según el tráfico en la hora de más uso.

**Peering** (interconexión entre pares) es un intercambio entre iguales. Dos redes acuerdan pasarse directamente el tráfico que va de una a la otra, y solo ese. Casi siempre es sin pago de por medio, porque a las dos les conviene: ahorran tránsito y sus clientes llegan más rápido. Es como dos vecinos que abren una puerta en la cerca para no dar la vuelta a la manzana. Pero esa puerta solo sirve para ir a la casa del vecino, no para cruzar a la calle de atrás.

*Diagrama: **Tránsito y peering.** El operador (al centro) tiene dos tipos de vecinos. Con los proveedores de tránsito (arriba) paga, y a cambio le dan acceso a todo Internet. Con otras redes y con los proveedores de contenido (a los lados) hace peering: se intercambian solo el tráfico de sus propios clientes, sin pagarse. A la izquierda, varias redes se juntan en un **IXP** (*Internet Exchange Point*, punto de intercambio de Internet), un lugar donde muchas redes se conectan a la vez. Las etiquetas dicen qué se paga cada mes y qué no, y la línea punteada muestra la **caché** (*cache*, una copia guardada cerca) de una **CDN** (*Content Delivery Network*, red de distribución de contenido), que el proveedor de contenido instala dentro de la red: lo que se resuelve por peering o por la caché no paga tránsito.* ([ver el diagrama](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html#14-diagrama-6))

En la práctica, un operador mediano compra tránsito a dos proveedores distintos, para no depender de uno solo, y hace peering con todos los que puede. Cada gigabit que se resuelve por peering es un gigabit menos de tránsito en la factura del mes. Por eso el equipo que negocia estas conexiones cuida un número con atención: qué parte del tráfico sale por peering y qué parte por tránsito.

En muchos países de la región hay un problema adicional: buena parte del contenido vive en otros países, y llegar hasta allá exige cruzar el mar por **cables submarinos** (*submarine cables*). Esa capacidad internacional es de las más caras que compra un operador. Lo que se pueda resolver sin salir del país es ahorro directo.

### Práctica (en el navegador): Mira con quién se conecta una red de verdad

Las relaciones entre sistemas autónomos son públicas, porque se anuncian con BGP. Abre en [bgp.he.net](https://bgp.he.net/AS14907) la ficha del AS14907, el de la fundación que mantiene Wikipedia.

1. En la pestaña **AS Info**, mira cuántos bloques de direcciones anuncia (*Prefixes Originated*) y con cuántas redes se ve conectada (*BGP Peers Observed*).
2. En la pestaña **Graph v4**, mira el dibujo de las redes que le dan salida (*upstreams*).
3. En la pestaña **Peers v4**, recorre la lista de redes con las que se conecta, y en la pestaña **IX**, los puntos de intercambio donde está.
4. En el buscador de arriba, escribe el nombre de un operador de tu país y abre su ficha.

**Qué observar:** una red grande se conecta con cientos de otras, y aparecen tanto proveedores de tránsito como peering. El sitio no dice cuáles relaciones se pagan, porque eso está en los contratos: solo muestra quién se conecta con quién. Los operadores pequeños tienen pocos vecinos, casi siempre dos o tres proveedores de tránsito y algún IXP.

## Puntos de intercambio (IXP) y CDN dentro de la red

Hacer peering uno por uno con cada red sería un trabajo enorme: un cable y un acuerdo por cada vecino. La solución es el punto de intercambio de Internet, o IXP: un lugar neutral, normalmente un centro de datos, donde muchas redes conectan un cable a un switch compartido. Con una sola conexión, el operador puede intercambiar tráfico con todas las redes que estén ahí.

Un IXP hace que el tráfico local se quede local. Sin él, un mensaje entre dos clientes de dos operadores de la misma ciudad podría viajar a otro país y volver, solo porque los dos operadores compran tránsito al mismo proveedor extranjero. Con él, el mensaje cruza la ciudad. Muchos países de América Latina tienen uno o varios IXP, a menudo impulsados por asociaciones de operadores o por organismos académicos.

La otra gran herramienta son las CDN, las redes de distribución de contenido que el capítulo 9 presentó. Los grandes proveedores de video, redes sociales y descargas de software ofrecen a los operadores **cachés**: servidores que se instalan dentro de la red del operador y guardan copias del contenido más visto en esa zona. Algunos ejemplos del mercado son los programas de caché de Google, Netflix y Meta, o los servidores de empresas de CDN como Akamai o Cloudflare.

Para el operador, una caché es un gran negocio: la serie que ven mil clientes esta noche cruza el mar una sola vez, y las otras novecientas noventa y nueve veces se sirve desde su propio nodo. Para el cliente, el video arranca más rápido y se ve con mejor calidad. Por eso, en el viaje de un clic del capítulo 1, muchas veces el «servidor» ni siquiera está en Internet: está a unos kilómetros, en el centro de datos del propio operador.

| Opción | Con quién se conecta | Cuánto cuesta | Qué tráfico resuelve |
|---|---|---|---|
| Tránsito | Un proveedor más grande | Pago mensual por capacidad | Todo Internet |
| Peering directo | Otra red, de tú a tú | Un cable y un acuerdo, sin pago por tráfico | Solo el de esa red y sus clientes |
| IXP | Muchas redes en un switch compartido | Una conexión y una cuota | El de todas las redes presentes |
| Caché de CDN | Un proveedor de contenido, dentro de la red | Espacio, energía y un enlace interno | El contenido más visto de ese proveedor |

### Práctica (en el navegador): Busca los puntos de intercambio de tu país

[PeeringDB](https://www.peeringdb.com/) es una base de datos pública, que mantienen las propias redes, con los IXP del mundo y quién está conectado a cada uno. Se consulta sin registrarse.

1. En el buscador, escribe el nombre de tu país o de tu ciudad y abre la sección de **intercambios** (*Exchanges*).
2. Abre el IXP más grande y anota cuántas redes están conectadas a él.
3. Revisa la lista de participantes y busca operadores de acceso que conozcas y proveedores de contenido o de CDN.

**Qué observar:** en un mismo IXP se encuentran operadores de acceso, proveedores de contenido y CDN: con una sola conexión, cada uno llega a todos los demás. Si tu país no tiene IXP, o tiene uno con pocos miembros, mucho tráfico local probablemente sale del país y vuelve, como explica esta sección.

## Redundancia: por qué hay dos de todo

Una calle cerrada afecta a una cuadra; una autopista cerrada, a una ciudad entera. En una red pasa lo mismo: cuanto más arriba está un equipo, más clientes dependen de él. Por eso la regla de la **redundancia** (*redundancy*, tener equipos y caminos de reserva) es sencilla: **lo que es compartido por muchos se duplica**.

- **En la agregación, anillos** (*rings*). Los nodos se unen formando un anillo de fibra, de modo que cada uno tiene dos caminos hacia el core: uno por la izquierda y otro por la derecha. Si una máquina de obra corta la fibra en una calle, el tráfico da la vuelta por el otro lado. Los **protocolos de protección** (*protection protocols*) pueden hacer ese cambio en una fracción de segundo; muchos clientes ni lo notan.
- **En el core, pares.** Dos routers donde podría haber uno, dos BNG, dos servidores RADIUS, dos DNS, y cada uno con fuentes de energía dobles.
- **En la interconexión, varios proveedores y varios caminos.** Dos o más proveedores de tránsito, a ser posible por cables submarinos distintos, más los enlaces de peering y las cachés.
- **Caminos realmente distintos.** De nada sirve tener dos fibras si van por el mismo **ducto** (*duct*, el tubo enterrado por donde pasan los cables): la misma retroexcavadora las corta a las dos. Los ingenieros hablan de **diversidad de rutas** (*route diversity*): que los dos caminos vayan por calles, postes o ductos diferentes.

*Diagrama: **Redundancia: anillos y caminos dobles.** A la izquierda, cuatro nodos de agregación unidos en anillo con el core; la cruz es un corte de fibra y la flecha punteada muestra cómo el tráfico del nodo afectado da la vuelta por el otro lado. A la derecha, el core duplicado: dos routers, dos BNG y dos salidas a Internet con proveedores distintos. Abajo, el acceso: una sola fibra por casa, sin camino de respaldo.* ([ver el diagrama](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html#14-diagrama-5))

¿Y el acceso? Ahí casi nunca hay redundancia: cada casa tiene una sola acometida y una sola ONT, y cada caja en el poste depende de un solo cable. Duplicarlo costaría casi el doble de la red, y una falla en ese tramo afecta a pocos clientes. Es una decisión económica, no un descuido. Los clientes empresariales que necesitan más **disponibilidad** (*availability*, el porcentaje del tiempo que el servicio funciona) sí pueden contratar una segunda fibra por otra ruta, y la pagan.

Esto explica por qué las fallas tienen tamaños tan distintos. Un conector sucio deja sin servicio a una casa. Un cable cortado en la calle, a una cuadra o a un barrio. Un nodo de agregación sin energía, a varios barrios. Y una falla grave en el core, si la redundancia no funciona, a toda una ciudad o un país.

## Capacidad y sobresuscripción

Imagina un **puerto PON** (*PON port*, la salida de la OLT que alimenta una red óptica pasiva) que atiende a 64 casas, cada una con un plan de 300 Mbps (megabits por segundo). Si las sumas, son 19.200 Mbps, casi 20 Gbps (gigabits por segundo; un gigabit son mil megabits). Pero ese puerto, si es **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits), tiene 2,5 Gbps de **bajada** (*downstream*, de la red hacia el cliente) para repartir; si es **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits), 10 Gbps. ¿Es una estafa? No: es **sobresuscripción** (*oversubscription*), y así funcionan todas las redes del mundo, también las autopistas.

Nadie usa todo su plan todo el tiempo. Mientras ves una serie en alta definición usas unos 5 a 15 Mbps, aunque tengas 300 contratados. Tu plan dice qué tan rápido puede ir tu conexión cuando la necesitas, no cuánto ocupas siempre. Y no todos los vecinos descargan algo enorme en el mismo segundo. La red se dimensiona para lo que de verdad se usa al mismo tiempo en la **hora pico** (*peak hour*), que en una red residencial suele ser entre las ocho y las once de la noche.

La medida que importa es la **utilización** (*utilization*) de cada enlace en la hora pico. Mientras el enlace va holgado, cada cliente recibe toda la velocidad que pide. Cuando se acerca al cien por ciento, los paquetes empiezan a hacer fila, la **latencia** (*latency*, el tiempo que tarda un paquete en ir y volver) sube y la velocidad cae para todos. Por eso los operadores definen un **umbral** (*threshold*) (por ejemplo, ampliar cuando un enlace pasa del 70 u 80 % en la hora pico) y planifican la ampliación antes de llegar a ese punto.

La sobresuscripción se acumula de tramo en tramo: el puerto PON comparte entre decenas de casas; el enlace de la OLT hacia la agregación, entre varios puertos; el enlace del nodo hacia el core, entre varias OLT; y la salida a Internet, entre todos. En cada tramo, la pregunta es la misma: cuántos clientes caben antes de que se note.

> **Laboratorio interactivo: Cuántos clientes caben antes de que se note**
>
> Elige un enlace, cuántos clientes lo comparten, su plan y cuánto usa en promedio cada uno en la hora pico. La curva es el tráfico de un día y la línea horizontal, la capacidad del enlace. Busca el número de clientes con el que la curva toca el umbral de ampliación.
>
> El uso promedio incluye a los que no están conectados: si la mitad de los clientes ve video a 10 Mbps y la otra mitad no usa nada, el promedio es 5 Mbps. La forma de la curva es la de una red residencial típica, con la hora pico de noche.
>
> Se usa en la página: https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html#14-lab-3

Ese umbral convierte la capacidad en una decisión de negocio. Si la red se amplía demasiado pronto, se paga por capacidad que nadie usa. Si se amplía tarde, los clientes de un barrio entero sienten que «Internet está lento por las noches» y llaman, reclaman o se van a la competencia. El equipo de planificación mira la curva de cada enlace semana a semana para llegar justo a tiempo.

> **En la práctica.** Cuando el **NOC** (*Network Operations Center*, centro de operaciones de red) informa una falla, la primera pregunta es en qué tramo está, porque eso dice cuántos clientes afecta. Una falla en el acceso deja sin servicio a una casa o a una cuadra; una en un nodo de agregación, a varios barrios; una en el core, a una ciudad, y por eso el core se duplica y el acceso no. Y cuando finanzas pregunta por qué crece cada año la factura de capacidad internacional, la respuesta está en este capítulo: los clientes ven más video, y cada gigabit que no se resuelve con peering, IXP o cachés se paga cada mes.

### Pruébate

- **¿Cuáles son los cuatro tramos de una red de operador?**
  Respuesta: Acceso (llega a cada casa), agregación (junta el tráfico de muchas OLT), core (enruta entre ciudades y aloja los servicios centrales) e interconexión (la salida al resto de Internet).
- **¿Cuál es la diferencia entre tránsito y peering?**
  Respuesta: El tránsito se paga y da acceso a todo Internet a través de un proveedor más grande; el peering es un intercambio, casi siempre sin pago, del tráfico entre dos redes y sus clientes, y solo de ese tráfico.
- **¿Por qué una caché de video dentro de la red ahorra dinero al operador?**
  Respuesta: Porque el contenido popular cruza la conexión internacional una sola vez y después se sirve muchas veces desde el propio nodo, sin pagar tránsito cada vez.
- **¿Por qué el core tiene dos de todo y la acometida de cada casa no?**
  Respuesta: Porque del core depende toda la red y de una acometida, una sola casa. Duplicar el acceso costaría casi otra red completa para proteger a pocos clientes en cada falla.
- **64 clientes con planes de 300 Mbps comparten un puerto de 10 Gbps. ¿Se van a quedar sin velocidad?**
  Respuesta: No necesariamente. En la hora pico cada cliente usa en promedio mucho menos que su plan, y no todos a la vez. Lo que hay que vigilar es la utilización real del puerto en la hora pico.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién asigna los números de sistema autónomo y las direcciones IP en América Latina y el Caribe?
   Pista: busca «LACNIC» y «registros regionales de Internet».
2. ¿Qué es un operador de nivel 1 (*Tier 1*) y por qué se dice que no le paga tránsito a nadie?
   Pista: busca «Tier 1 network».
3. ¿Qué es la facturación al percentil 95 y por qué se usa para cobrar el tránsito «según el tráfico en la hora de más uso»?
   Pista: busca «95th percentile billing».
4. ¿Cómo se llaman los protocolos de protección de los anillos y por qué se suele hablar de 50 milisegundos para el cambio de camino?
   Pista: busca «ITU-T G.8032 ERPS».
5. Si un puerto GPON tiene 2,5 Gbps de bajada, ¿cuánto tiene de subida, y por qué no es simétrico como XGS-PON?

### Para saber más

- [Puntos de intercambio de Internet (Internet Society)](https://www.internetsociety.org/es/policybriefs/ixps/) · lectura
- [Peering (Wikipedia)](https://es.wikipedia.org/wiki/Peering) · lectura
- [Red de entrega de contenidos (Wikipedia)](https://es.wikipedia.org/wiki/Red_de_entrega_de_contenidos) · lectura
- [Mapa de cables submarinos (TeleGeography)](https://www.submarinecablemap.com/) · mapa interactivo
