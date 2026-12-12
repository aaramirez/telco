---
titulo: "Routing: cómo los routers encuentran el camino (OSPF, IS-IS, BGP e ICMP)"
curso: "Cómo funciona un telco"
posicion: "Capítulo 06 de 49"
url: https://aaramirez.github.io/telco/06-routing.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Routing: cómo los routers encuentran el camino (OSPF, IS-IS, BGP e ICMP)

*Los routers no reciben el mapa de Internet hecho: lo construyen conversando entre ellos con protocolos de routing, OSPF o IS-IS dentro de la red de un operador y BGP entre operadores, y usan ICMP para avisar y diagnosticar cuando algo no llega.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/06-routing.html.

En el capítulo anterior vimos que cada **paquete** (*packet*), cada pedacito en que se divide la información, lleva la **dirección IP** (*IP address*, de *Internet Protocol*, protocolo de Internet) de su destino, y que tu celular, cuando el destino está en otra red, se lo entrega a la **puerta de enlace** (*default gateway*), el router que conoce la salida. ¿Y después? El **router** (*router*, enrutador) de la casa se lo pasa al del operador, ese a otro, y a otro, hasta llegar al **servidor** (*server*). En cada **salto** (*hop*), un router decide en una fracción de microsegundo por cuál de sus cables sigue el viaje. Este capítulo cuenta cómo sabe hacerlo: quién le dibujó el mapa.

> **Imagínalo así.** Las oficinas de correos de un país que se avisan entre sí qué calles están abiertas y cuánto se tarda por cada una, y los acuerdos entre los correos de distintos países sobre qué cartas acepta llevar cada uno. Ninguna oficina conoce todo el recorrido de una carta: cada una sabe a qué oficina vecina pasársela.

*Diagrama: **Dónde estamos.** El **routing** (enrutamiento) es el trabajo de la **capa de red** (*network layer*) en los equipos del medio del viaje: el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), los routers del **core** (núcleo) del operador y los de Internet. Los extremos, el celular y el servidor, casi no participan: solo le entregan el paquete a su puerta de enlace.* ([ver el diagrama](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-1))

## El router y la tabla de rutas

Un **router** es una máquina especializada en una sola pregunta: «este paquete va a tal dirección, ¿por cuál de mis salidas lo mando?». Para responderla consulta su **tabla de rutas** (*routing table*), una lista de destinos (escritos como bloques, con su **prefijo**, *prefix*) y, para cada uno, el siguiente router del camino (el **próximo salto**, *next hop*) y la salida que lleva a él.

El router no busca la dirección exacta: busca el bloque que la contiene. Y si varios bloques la contienen, gana **el más específico**, el de prefijo más largo. Es como el correo: una carta para «calle 5, número 12» va por la ruta de la calle 5 aunque también exista una regla general para toda la ciudad. Al final de la tabla casi siempre hay una ruta `0.0.0.0/0`, la **ruta por defecto** (*default route*): «todo lo que no sepa dónde va, mándalo por aquí». Es la puerta de enlace del router.

*Diagrama: **Una tabla de rutas y la regla del más específico.** Llega un paquete para `203.0.113.77`. Tres filas de la tabla lo contienen: la ruta por defecto `/0`, el bloque `/24` y el `/26`. Gana la de prefijo más largo, el `/26`, y el paquete sale por la **interfaz** (*interface*, cada puerto de salida del router) 3 hacia el router C. Las columnas de la derecha dicen de dónde salió cada ruta: escrita a mano o aprendida de un protocolo.* ([ver el diagrama](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-8))

### Práctica (en la terminal): Mira la tabla de rutas de tu computadora

Tu computadora también decide por dónde mandar cada paquete: tiene su propia tabla de rutas, pequeña.

```
# Windows
route print -4

# macOS
netstat -rn -f inet

# Linux
ip route
```

1. Busca la ruta por defecto: en Windows, la fila con destino `0.0.0.0` y **máscara de subred** (*subnet mask*, la forma antigua de escribir el tamaño del bloque: `255.255.255.0` equivale a `/24`) `0.0.0.0`; en macOS y Linux, la fila `default`. Anota su puerta de enlace.
2. Busca la ruta de tu red local, por ejemplo `192.168.1.0` con máscara `255.255.255.0`. En Windows dice «En vínculo» (*On-link*): se llega directo, sin router de por medio.
3. Busca la red `127.0.0.0`: es la dirección «yo mismo» (*loopback*) del capítulo 5.

**Qué observar:** con pocas filas tu computadora resuelve todo: lo de la casa va directo y lo demás, a la ruta por defecto, igual que el router de una casa del texto. Si usas una **VPN** (*Virtual Private Network*, red privada virtual), un túnel cifrado que lleva tu tráfico hasta otro punto de Internet, quizá veas dos rutas raras, `0.0.0.0` y `128.0.0.0`, ambas con máscara `128.0.0.0`: son las dos mitades de Internet, cada una más específica que `/0`. Por la regla del más específico le ganan a la ruta por defecto, y así la VPN se queda con todo el tráfico sin borrar la ruta original.

## Rutas estáticas frente a rutas aprendidas

Hay dos formas de llenar la tabla. La primera es a mano: alguien escribe «para llegar a tal red, pasa por tal router». Es una **ruta estática** (*static route*). Es simple y predecible, y se usa mucho en los bordes: el router de una casa tiene una sola ruta estática, la ruta por defecto hacia el operador, y no necesita más.

El problema aparece cuando hay cientos de routers y miles de destinos, y cuando los cables se cortan. Una ruta estática no se entera de que el camino se cayó: sigue mandando paquetes al vacío hasta que alguien la cambie. Por eso las redes grandes usan **protocolos de routing** (*routing protocols*, protocolos de enrutamiento): los routers se hablan entre sí, se cuentan qué redes tienen y qué enlaces funcionan, y cada uno arma y corrige su tabla solo. Son las **rutas aprendidas** (*learned routes*), o dinámicas (*dynamic routes*).

Los protocolos de routing se dividen en dos familias según dónde trabajan. **Dentro** de la red de una misma organización se usa un **IGP** (*Interior Gateway Protocol*, protocolo de pasarela interior), un protocolo de routing interno, casi siempre **OSPF** (*Open Shortest Path First*, abrir primero el camino más corto) o **IS-IS** (*Intermediate System to Intermediate System*, de sistema intermedio a sistema intermedio), que buscan el camino más rápido. **Entre** organizaciones distintas se usa **BGP** (*Border Gateway Protocol*, protocolo de pasarela de frontera), que busca el camino que cumpla los acuerdos comerciales. Las dos secciones siguientes los recorren en ese orden.

## OSPF: vecinos, saludos (hello), el mapa compartido y el camino más corto

**OSPF** es el protocolo de routing interno más conocido. Su idea es elegante: que **todos los routers tengan el mismo mapa completo** de la red y que cada uno calcule, sobre ese mapa, el mejor camino a cada destino.

El flujo tiene cuatro momentos:

1. **Saludos.** Cada router manda un mensaje *Hello* (saludo) por cada enlace, cada 10 segundos. Así descubre a sus **vecinos** (*neighbors*) y comprueba que siguen vivos.
2. **Intercambio del mapa.** Cuando dos vecinos se conocen, comparan qué partes del mapa tiene cada uno y se piden lo que les falta. Cada pieza del mapa es un **LSA** (*Link State Advertisement*, anuncio del estado de un enlace): «soy el router B, tengo un enlace a C con costo 5 y uno a D con costo 10».
3. **Inundación** (*flooding*). Cada LSA nuevo se reenvía a todos los vecinos, que lo reenvían a los suyos. En segundos, todos los routers tienen la misma **base de datos de estado de enlace** (*link-state database*): el mapa.
4. **Cálculo.** Cada router corre sobre el mapa el algoritmo de **Dijkstra**, que encuentra el camino de menor **costo** (*cost*) total a cada destino, y con eso llena su tabla de rutas. El costo de un enlace lo pone el ingeniero; normalmente es menor cuanto más rápido es el enlace.

*Diagrama: **El flujo de OSPF entre dos routers vecinos.** Primero se saludan con *Hello* hasta verse los dos (① y ②). Después se describen sus bases de datos con un **DBD** (*Database Description*, descripción de la base de datos), el índice del mapa (③); se piden las piezas que les faltan con un **LSR** (*Link State Request*, pedido de estado de enlace) (④); se las mandan dentro de un **LSU** (*Link State Update*, actualización de estado de enlace), el sobre que lleva los LSA (⑤), y confirman que las recibieron con un **LSAck** (*Link State Acknowledgment*, acuse de recibo) (⑥). Con el mapa completo, cada uno calcula sus rutas (⑦). Los saludos siguen para siempre, cada 10 segundos, como un latido.* ([ver el diagrama](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-2))

En una red grande, OSPF se divide en **áreas** (*areas*) para que el mapa no se vuelva inmanejable: cada área conoce su detalle y solo un resumen de las demás, y todas se conectan a un área central, el área 0 (*backbone area*, área troncal).

## Cuando se cae un enlace: convergencia

La gracia de un protocolo de routing es reaccionar cuando algo falla. Si se corta una fibra entre dos routers, pasa esto:

1. **Detección.** Los routers de las dos puntas notan que el vecino ya no responde. Si la luz se apaga, lo saben al instante; si el enlace queda «medio vivo», esperan a que falten los saludos: 40 segundos con los valores por defecto. Por eso los operadores agregan **BFD** (*Bidirectional Forwarding Detection*, detección de reenvío bidireccional), un latido ultrarrápido que detecta la falla en menos de un segundo.
2. **Aviso.** Cada uno inunda un LSA nuevo: «mi enlace con tal vecino ya no existe».
3. **Recálculo.** Todos los routers corren otra vez Dijkstra con el mapa corregido.
4. **Actualización.** Cada router reescribe su tabla y el tráfico toma el camino nuevo.

Al tiempo que pasa desde la falla hasta que todos los routers vuelven a estar de acuerdo se le llama **convergencia** (*convergence*). Durante ese tiempo, algunos paquetes se pierden. En una red de operador bien ajustada, la convergencia baja de un segundo, y con técnicas de respaldo precalculado (*fast reroute*) baja a decenas de milisegundos: una llamada ni lo nota.

*Diagrama: **El flujo de la convergencia.** Se corta la fibra entre A y B. A pregunta con BFD y no recibe respuesta: el vecino cayó (①). A inunda un LSA nuevo que borra ese enlace del mapa (②); C lo reenvía a D (③), que confirma (④). B hace lo mismo por su lado. Con el mapa corregido, cada router corre Dijkstra otra vez (⑤), A reescribe su tabla (⑥) y el tráfico sigue por el camino nuevo, A, C, D (⑦). Las barras de la derecha son los cuatro momentos de la lista: detección, aviso, recálculo y actualización.* ([ver el diagrama](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-11))

> **Laboratorio interactivo: Se cae un enlace**
>
> Corta enlaces de la red tocando sus botones y mira cómo OSPF recalcula el camino del BNG a la salida a Internet. Cambia la forma de detectar la falla y compara cuánto tiempo queda el tráfico sin camino.
>
> Se usa en la página: https://aaramirez.github.io/telco/06-routing.html#06-lab-3

## IS-IS: el primo que prefieren los operadores

**IS-IS** nació en el mundo de las normas de la **ISO** (*International Organization for Standardization*, Organización Internacional de Normalización), en paralelo a OSPF, y funciona con la misma idea: todos comparten el mapa y cada uno calcula el camino más corto con Dijkstra. Sus mensajes tienen otros nombres, pero el flujo es casi el mismo:

1. Los vecinos se saludan con **IIH** (*IS-IS Hello*, saludo de IS-IS) hasta verse los dos.
2. Cada router publica su pieza del mapa en un **LSP** (*Link State PDU*, paquete de estado de enlace), que se inunda por toda la red. **PDU** (*Protocol Data Unit*, unidad de datos del protocolo) es el nombre genérico que las normas le dan a cada mensaje de un protocolo.
3. Para comprobar que nadie se perdió nada, los routers se mandan cada tanto un índice de todo lo que tienen (**CSNP**, *Complete Sequence Number PDU*, lista completa de números de secuencia), y quien note que le falta algo lo pide con un **PSNP** (*Partial Sequence Number PDU*, lista parcial de números de secuencia).
4. Con el mapa completo, cada uno calcula sus rutas.

¿Por qué muchos operadores grandes lo prefieren? Por tres razones prácticas. IS-IS no viaja sobre IP sino directo sobre la **capa de enlace** (*data link layer*), así que un error de direcciones IP no puede romper el propio protocolo de routing. Su formato es muy fácil de extender: le agregaron **IPv6** (IP versión 6) y las funciones modernas del core del operador (capítulo 21) sin cambiar el protocolo. Y escala bien en redes con miles de routers, con solo dos niveles en lugar de muchas áreas. OSPF sigue siendo muy común en empresas y en operadores medianos; los dos hacen bien el trabajo.

*Diagrama: **El flujo de IS-IS.** Dos routers vecinos se saludan con IIH hasta verse (① y ②). Cada uno inunda su LSP con sus enlaces (③ y ④). El índice CSNP sirve para comparar bases de datos (⑤); si falta una pieza, se pide con un PSNP (⑥) y llega (⑦). Con el mapa completo, cada uno calcula sus rutas (⑧). Compárese con el flujo de OSPF: mismo plan, otros nombres.* ([ver el diagrama](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-9))

## Sistemas autónomos: cada operador es un país

OSPF e IS-IS sirven dentro de una red que administra una sola organización. Pero Internet son decenas de miles de redes de dueños distintos: operadores, empresas de contenido, universidades, nubes. Ninguno le va a mostrar su mapa interno a la competencia, ni aceptar que otro le diga por dónde mandar su tráfico.

Por eso Internet se organiza en **sistemas autónomos** (*Autonomous Systems*, AS): cada red que tiene su propia política de routing hacia el mundo es un AS y recibe un número único, el **ASN** (*Autonomous System Number*, número de sistema autónomo), del mismo **registro regional de Internet** (*Regional Internet Registry*, RIR) que reparte las direcciones IP. Dentro de su AS, cada operador usa el protocolo interno que quiera. Entre AS, todos hablan el mismo idioma: BGP. Es como un país: adentro tiene sus propias carreteras y reglas de tránsito; en la frontera, se rige por tratados.

*Diagrama: **OSPF adentro, BGP entre operadores.** Tres sistemas autónomos: el operador regional, un proveedor de tránsito y una empresa de contenido. Dentro de cada uno, sus routers se hablan con su IGP, el protocolo de routing interno: OSPF o IS-IS (líneas finas). En las fronteras, los **routers de borde** (*border routers*) se hablan con BGP (líneas gruesas) y se cuentan qué direcciones alcanza cada uno.* ([ver el diagrama](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-7))

### Práctica (en el navegador): Averigua el número de AS de tu operador y de un sitio

Abre [bgp.he.net](https://bgp.he.net/), un buscador público de rutas BGP. La página principal muestra desde qué dirección la visitas.

1. Debajo de tu dirección aparecen el bloque que la contiene (*Announced as*) y el AS de tu operador (*Your ISP is*). Anótalos.
2. En el buscador, escribe `wikimedia` y abre el AS de la Fundación Wikimedia, el AS14907. Mira la pestaña de prefijos (*Prefixes v4*).
3. Abre la pestaña de pares (*Peers v4*): son las redes con las que ese AS intercambia rutas.

**Qué observar:** cada red de Internet tiene su número, y tu operador también. Un mismo AS anuncia varios bloques, de **IPv4** (IP versión 4, la de direcciones como `203.0.113.7`) y de IPv6. Si repites la prueba con los datos móviles verás otro AS, el de la red celular. Con una VPN encendida verás el AS de la VPN, no el de tu operador.

## BGP: sesiones, anuncios y políticas

**BGP** es el protocolo que mantiene unido a Internet. Dos routers de distintos AS que quieren intercambiar tráfico abren una **sesión BGP** (*BGP session*) entre ellos, una conversación permanente sobre **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión), el transporte que garantiza que todo llegue completo y en orden. Por esa sesión se dicen qué bloques de direcciones pueden alcanzar. El flujo es así:

1. **Abrir la sesión.** Los dos routers abren una conexión TCP en el **puerto** (*port*) 179 y se mandan un mensaje **OPEN** («abrir») con su número de AS y sus parámetros.
2. **Mantenerla viva.** Se mandan **KEEPALIVE** («mantener viva») periódicos. Si dejan de llegar durante el tiempo acordado (la norma sugiere 90 segundos; muchos equipos usan 3 minutos), la sesión se da por muerta.
3. **Anunciar rutas.** Con mensajes **UPDATE** («actualización»), cada uno le dice al otro: «puedo llevar tráfico a `203.0.113.0/24`, y el camino pasa por estos AS». Esa lista de AS se llama **AS_PATH** (camino de AS), y cada AS que reenvía el anuncio le agrega su número adelante.
4. **Retirar rutas.** Si un bloque deja de ser alcanzable, otro UPDATE lo retira.
5. **Cerrar.** Ante un error, un mensaje **NOTIFICATION** («notificación») explica el motivo y cierra la sesión; todas las rutas aprendidas por ella se borran.

*Diagrama: **El flujo de BGP entre dos operadores.** Los routers de borde abren una conexión TCP (①) y se presentan con OPEN (② y ③). Los KEEPALIVE confirman la sesión (④). Después se anuncian rutas con UPDATE (⑤ y ⑥), con el bloque y la lista de AS por los que pasa. Cuando un bloque deja de estar disponible, un UPDATE lo retira (⑦). Los KEEPALIVE siguen mientras la sesión viva (⑧). BGP viaja como una aplicación sobre TCP; por eso sus flechas llevan el color de la capa de aplicación, aunque su trabajo sea de la capa de red.* ([ver el diagrama](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-4))

Lo que distingue a BGP es la **política** (*policy*). Un operador no anuncia todo a todos ni acepta todo de todos: decide según contratos. Hay dos tipos de relación:

- **Tránsito** (*transit*): un operador le paga a otro más grande para que lo conecte con todo Internet. El proveedor de tránsito le anuncia todas las rutas del mundo y lleva su tráfico a cualquier parte.
- **Peering** (interconexión entre pares): dos redes de tamaño parecido, o un operador y una empresa de contenido, acuerdan intercambiar el tráfico entre sus propios clientes, normalmente sin pagarse. Se conectan directo o en un **punto de intercambio de tráfico** (*Internet Exchange Point*, IXP), un lugar donde muchas redes se interconectan a la vez.

## Cómo elige BGP entre dos caminos

Un operador conectado a varios vecinos suele recibir varias rutas al mismo destino: una por el tránsito, otra por un peering, otra por un segundo tránsito. BGP elige **una sola** siguiendo una lista de criterios en orden; el primero que desempata, decide. En versión simplificada:

1. **Preferencia local** (*local preference*) más alta. Es la decisión de negocio del propio operador: «prefiero el peering, que es gratis, al tránsito, que se paga por megabit». El tránsito se cobra según el tráfico, en **megabits por segundo** (*megabits per second*, Mbps): millones de bits, los unos y ceros de la información, que pasan cada segundo. Esta preferencia manda sobre todo lo demás.
2. **AS_PATH más corto**: el camino que cruza menos redes.
3. **Origen** (*origin*) y **MED** (*Multi-Exit Discriminator*, discriminador de salidas múltiples): detalles técnicos que casi nunca deciden.
4. **Ruta externa antes que interna**: mejor la aprendida directo de un vecino de otro AS.
5. **Salida más cercana** dentro de la propia red.
6. **Desempate final**: la ruta más antigua o el router de número más bajo.

Fíjate que «el camino más rápido» no aparece en la lista. BGP no mide **latencia** (*latency*), el tiempo que tarda un paquete en ir y volver, ni capacidad: elige según la política y, si la política no dice nada, según cuántas redes hay que cruzar. Por eso a veces el tráfico entre dos países vecinos da la vuelta por otro continente: era el camino que los contratos preferían.

> **Laboratorio interactivo: BGP elige: tránsito o peering**
>
> El operador recibe dos rutas a la misma empresa de contenido: una por su proveedor de tránsito y otra por un peering. Cambia la preferencia local, alarga el camino y apaga el peering, y mira qué criterio decide en cada caso.
>
> Se usa en la página: https://aaramirez.github.io/telco/06-routing.html#06-lab-5

> **Así lo hace un operador.** Un operador regional tiene su propio bloque de direcciones y su número de AS, y se conecta a Internet por dos proveedores de tránsito distintos, por dos rutas de fibra que no comparten tramos. A los dos les anuncia sus bloques por BGP. Como prefiere que el tráfico de bajada entre por el proveedor más barato, alarga a propósito el camino que anuncia por el otro, repitiendo su propio número de AS (*AS-path prepending*). Un día se corta la fibra del proveedor principal: las sesiones BGP con él se caen, sus rutas se retiran, y en uno o dos minutos todo Internet aprende que para llegar a ese operador hay que entrar por el segundo proveedor. Los clientes notan un rato de lentitud y algunas conexiones que se reinician, pero no un corte. Además, el operador tiene peering en un punto de intercambio con las grandes empresas de contenido, así que el video y las redes sociales ni siquiera pasaban por los tránsitos.

## Por qué un error de BGP puede tumbar medio Internet

BGP se basa en la confianza: cuando un vecino anuncia «puedo llegar a este bloque», en principio se le cree. Esa confianza tiene dos riesgos.

El primero es **anunciar lo que no es de uno**. En 2008, un operador de Asia quiso bloquear un gran sitio de videos dentro de su país y, por error, anunció las direcciones de ese sitio a todo Internet. Como su anuncio era más específico que el del dueño, buena parte del mundo le mandó el tráfico del sitio a él durante un par de horas. A esto se le llama **secuestro de rutas** (*route hijack*), y también puede ser intencional.

El segundo es **retirar lo que no se debía**. En 2021, una de las redes sociales más grandes del mundo, durante un mantenimiento, retiró por error los anuncios BGP de sus propias direcciones, incluidas las de sus servidores de **DNS** (*Domain Name System*, sistema de nombres de dominio), los que traducen nombres a direcciones IP. Durante unas seis horas, su red simplemente dejó de existir para el resto de Internet, y sus propios empleados no podían entrar a los edificios porque las tarjetas dependían de la misma red.

Las defensas existen y se están extendiendo: filtrar lo que anuncian los clientes, y **RPKI** (*Resource Public Key Infrastructure*, infraestructura de clave pública de recursos), un sistema de **certificados** (*certificates*) digitales que permite comprobar que quien anuncia un bloque está autorizado a hacerlo. Pero dependen de que todos los operadores las apliquen.

## ICMP: ping, traceroute (el truco del TTL) y «destino inalcanzable»

Cuando algo falla en el camino, la red avisa con **ICMP** (*Internet Control Message Protocol*, protocolo de mensajes de control de Internet), que viaja dentro de IP. Es el sistema de avisos de la red: «no encontré ruta», «el paquete era demasiado grande», «se le acabó el tiempo de vida». Los mensajes más conocidos son:

- **Eco y respuesta de eco** (*Echo Request* y *Echo Reply*): la base de `ping`. «¿Estás ahí?» «Sí.» Mide si un equipo responde y cuánto tarda la ida y vuelta.
- **Destino inalcanzable** (*Destination Unreachable*): un router que no tiene ruta al destino, o un equipo que no atiende en ese puerto, lo avisa al origen.
- **Tiempo excedido** (*Time Exceeded*): un router descartó un paquete porque su **TTL** (*Time To Live*, tiempo de vida) llegó a cero.

El TTL es el campo de la cabecera IP que vimos en el capítulo 5. Arranca en un número, como 64, y cada router le resta 1. Si llega a 0, el router descarta el paquete y avisa con un ICMP de tiempo excedido. Sirve para que un paquete atrapado en un círculo no dé vueltas para siempre.

**Traceroute** (en inglés, «rastrear la ruta») aprovecha ese aviso con un truco ingenioso. Manda un primer paquete con TTL 1: el primer router lo descarta y responde «tiempo excedido», y con eso revela su dirección. Después manda uno con TTL 2: llega un router más lejos. Y así, subiendo de a uno, hasta que responde el destino. El resultado es la lista de routers del camino con el tiempo de ida y vuelta a cada uno. Si un router está configurado para no responder, aparece como `* * *`, y no quiere decir que el camino esté roto.

*Diagrama: **El flujo de ping y de traceroute.** Arriba, `ping`: un eco de ida y una respuesta de vuelta (① y ②). Abajo, `traceroute`: un paquete con TTL 1 muere en el router 1, que avisa «tiempo excedido» (③ y ④); uno con TTL 2 muere en el router 2 (⑤ y ⑥); uno con TTL 3 llega al servidor, que responde (⑦ y ⑧). Cada aviso revela un router del camino.* ([ver el diagrama](https://aaramirez.github.io/telco/06-routing.html#06-diagrama-10))

> **Laboratorio interactivo: Traceroute paso a paso**
>
> Manda sondas con TTL creciente y mira en qué router muere cada una, quién responde y cuánto tarda. Activa un router que no responde para ver de dónde salen los asteriscos.
>
> Se usa en la página: https://aaramirez.github.io/telco/06-routing.html#06-lab-6

### Práctica (en la terminal): Lee el TTL de un ping y compáralo con traceroute

El TTL que llega en cada respuesta de `ping` cuenta, sin querer, cuántos routers cruzó la respuesta.

```
# Windows
ping wikipedia.org
tracert -d wikipedia.org

# macOS y Linux
ping -c 4 wikipedia.org
traceroute -n wikipedia.org
```

1. En cada respuesta del `ping`, busca `TTL=` (o `ttl=`) y el tiempo en milisegundos.
2. El TTL que llega es el que puso el servidor menos uno por cada router del camino. Casi todos los servidores arrancan en 64: si ves 56, la respuesta cruzó 8 routers.
3. Cuenta los saltos que muestra traceroute y compara.

**Qué observar:** las dos cuentas suelen parecerse, pero no siempre coinciden: la respuesta puede volver por otro camino, porque en BGP cada red elige por dónde sale su tráfico y la ida y la vuelta no tienen por qué ser iguales. Además, no todos los equipos arrancan en 64: Windows usa 128 y muchos routers, 255.

En IPv6, ICMP es todavía más importante: su versión, **ICMPv6**, lleva también el **descubrimiento de vecinos** (*Neighbor Discovery*) que reemplaza a **ARP** (*Address Resolution Protocol*, protocolo de resolución de direcciones), el que en IPv4 averigua la dirección física de un vecino. Por eso bloquear ICMP «por seguridad» sin pensarlo suele romper cosas.

> **En la práctica.** «Se cayó una ruta» quiere decir que un bloque de direcciones dejó de anunciarse, o que el camino por el que se llegaba a él desapareció. Por eso una falla lejos del país puede dejar sin acceso a ciertos sitios y no a otros: si se corta un cable submarino o se cae la sesión con un proveedor de tránsito, los sitios que el operador alcanzaba por ese camino quedan inaccesibles o lentos hasta que BGP encuentra otro, mientras que los que llegan por peering o por **cachés** (*caches*) locales, copias del contenido guardadas cerca del cliente, siguen funcionando. Para atención al cliente, la pista es esa: si fallan algunos sitios y no todos, y les pasa a muchos clientes a la vez, el problema no está en la casa del cliente.

### Pruébate

- **¿Qué hace un router cuando dos filas de su tabla contienen la dirección de destino?**
  Respuesta: Elige la más específica, la de prefijo más largo.
- **¿Para qué sirven los mensajes *Hello* de OSPF?**
  Respuesta: Para descubrir a los vecinos y comprobar que siguen vivos; si dejan de llegar, el router da el enlace por caído y avisa a toda la red.
- **¿Qué es la convergencia y por qué importa?**
  Respuesta: Es el tiempo que tarda la red en ponerse de acuerdo sobre los caminos nuevos después de una falla. Mientras dura, se pierden paquetes.
- **¿Por qué se usa BGP entre operadores y no OSPF?**
  Respuesta: Porque cada operador quiere decidir con sus propias políticas y contratos qué rutas anuncia y acepta, sin mostrarle su red interna a nadie. BGP está hecho para eso.
- **Si BGP recibe dos rutas al mismo destino, una por tránsito y otra por peering, con la misma preferencia local, ¿cuál elige?**
  Respuesta: La de AS_PATH más corto, el camino que cruza menos redes; casi siempre es la del peering.
- **¿Cómo descubre traceroute los routers del camino?**
  Respuesta: Manda paquetes con TTL 1, 2, 3…; cada router que deja el TTL en cero descarta el paquete y responde con un ICMP de tiempo excedido, revelando su dirección.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona, paso a paso, el algoritmo de Dijkstra, y quién fue Edsger Dijkstra?
   Pista: busca una animación del algoritmo sobre un grafo pequeño.
2. ¿Cuántas rutas tiene hoy la tabla completa de BGP de Internet (*full table*) y por qué preocupa que siga creciendo?
   Pista: busca *CIDR Report* o «tamaño de la tabla BGP».
3. ¿Qué pasó exactamente en el secuestro de rutas de 2008 y en la caída de 2021? ¿Qué redes y qué bloques estaban en juego?
   Pista: busca *2008 YouTube hijack* y *Facebook outage October 2021*.
4. ¿Qué es una ROA en RPKI y cómo sabe un router que un anuncio es «inválido»?
   Pista: prueba tu conexión en isbgpsafeyet.com.
5. ¿Qué es el aviso ICMP de «paquete demasiado grande» y cómo lo usa el descubrimiento de la MTU del camino (*Path MTU Discovery*)?
6. ¿Por qué `tracert` de Windows y `traceroute` de macOS y Linux mandan tipos distintos de paquete, y a veces muestran caminos distintos?
   Pista: busca «traceroute UDP frente a ICMP».

### Para saber más

- [Open Shortest Path First, OSPF (Wikipedia)](https://es.wikipedia.org/wiki/Open_Shortest_Path_First) · lectura
- [Border Gateway Protocol, BGP (Wikipedia)](https://es.wikipedia.org/wiki/Border_Gateway_Protocol) · lectura
- [Traceroute (Wikipedia)](https://es.wikipedia.org/wiki/Traceroute) · lectura
- [MANRS: normas para un routing más seguro (en inglés)](https://www.manrs.org/) · lectura
