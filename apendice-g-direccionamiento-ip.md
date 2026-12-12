---
titulo: "Direccionamiento IP paso a paso"
curso: "Cómo funciona un telco"
posicion: "Apéndice g"
url: https://aaramirez.github.io/telco/apendice-g-direccionamiento-ip.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Direccionamiento IP paso a paso

*Prefijos, máscaras, binario, subredes y ejercicios resueltos para dominar las direcciones IP.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/apendice-g-direccionamiento-ip.html.

El [capítulo 5](https://aaramirez.github.io/telco/05-ip.html) explica qué es una **dirección IP** (*IP address*, dirección del protocolo de Internet o *Internet Protocol*), el número que identifica a cada equipo en una red; para qué sirve la **máscara** (*subnet mask*, máscara de subred), que separa la parte de red de la parte de equipo, y por qué un /24, un **prefijo** (*prefix*) de 24 bits de red, tiene 254 equipos. Este apéndice es su cuaderno de práctica: reúne en un solo lugar las tablas que conviene tener a mano, el método para calcular una red con lápiz y papel, y diez ejercicios resueltos que van de lo más simple a lo que se ve en la red de un operador.

No hace falta leerlo de corrido. Si necesitas una máscara, ve a la tabla de prefijos; si quieres aprender a calcular, empieza por el método y sigue con los ejercicios. Todas las direcciones de ejemplo son de documentación o **privadas** (*private*, reservadas para redes internas): no pertenecen a nadie en Internet.

> **Imagínalo así.** Una regla de carpintero. Las marcas grandes son los metros; las medianas, los decímetros; las pequeñas, los centímetros. Para medir no cuentas cada milímetro: buscas la marca grande más cercana y sumas desde ahí. Calcular una **subred** (*subnet*, cada parte en que se divide una red) es igual: buscas el «bloque» en el que cae la dirección y todo lo demás sale de contar dentro de ese bloque.

## Todos los prefijos, de /8 a /32

La tabla tiene una fila por prefijo. **Direcciones** es el tamaño total del bloque, 2 elevado a los **bits de equipo** (*host bits*); **equipos usables** descuenta la **dirección de red** (*network address*, la primera del bloque, que nombra a la red) y la de **broadcast** (difusión: la última, que llega a todos los equipos de la red). La columna **octeto · bloque** dice en cuál de los cuatro números (cada uno es un **octeto**, *octet*, de 8 bits) cae la línea entre red y equipo, y de a cuánto saltan las redes en ese número: es el atajo del método que verás más abajo.

| Prefijo | Máscara | Direcciones | Equipos usables | Octeto · bloque |
|---|---|---|---|---|
| /8 | `255.0.0.0` | 16.777.216 | 16.777.214 | 1.º · 1 |
| /9 | `255.128.0.0` | 8.388.608 | 8.388.606 | 2.º · 128 |
| /10 | `255.192.0.0` | 4.194.304 | 4.194.302 | 2.º · 64 |
| /11 | `255.224.0.0` | 2.097.152 | 2.097.150 | 2.º · 32 |
| /12 | `255.240.0.0` | 1.048.576 | 1.048.574 | 2.º · 16 |
| /13 | `255.248.0.0` | 524.288 | 524.286 | 2.º · 8 |
| /14 | `255.252.0.0` | 262.144 | 262.142 | 2.º · 4 |
| /15 | `255.254.0.0` | 131.072 | 131.070 | 2.º · 2 |
| /16 | `255.255.0.0` | 65.536 | 65.534 | 2.º · 1 |
| /17 | `255.255.128.0` | 32.768 | 32.766 | 3.º · 128 |
| /18 | `255.255.192.0` | 16.384 | 16.382 | 3.º · 64 |
| /19 | `255.255.224.0` | 8.192 | 8.190 | 3.º · 32 |
| /20 | `255.255.240.0` | 4.096 | 4.094 | 3.º · 16 |
| /21 | `255.255.248.0` | 2.048 | 2.046 | 3.º · 8 |
| /22 | `255.255.252.0` | 1.024 | 1.022 | 3.º · 4 |
| /23 | `255.255.254.0` | 512 | 510 | 3.º · 2 |
| /24 | `255.255.255.0` | 256 | 254 | 3.º · 1 |
| /25 | `255.255.255.128` | 128 | 126 | 4.º · 128 |
| /26 | `255.255.255.192` | 64 | 62 | 4.º · 64 |
| /27 | `255.255.255.224` | 32 | 30 | 4.º · 32 |
| /28 | `255.255.255.240` | 16 | 14 | 4.º · 16 |
| /29 | `255.255.255.248` | 8 | 6 | 4.º · 8 |
| /30 | `255.255.255.252` | 4 | 2 | 4.º · 4 |
| /31 | `255.255.255.254` | 2 | 2 (sin red ni broadcast) | 4.º · 2 |
| /32 | `255.255.255.255` | 1 | 1 (la propia dirección) | 4.º · 1 |

Dos filas son especiales y merecen su nota:

- **/31**: un bloque de dos direcciones, y las dos se usan. En un enlace entre dos **routers** (enrutadores) no hace falta ni dirección de red ni broadcast, porque solo hay dos puntas y cada una sabe quién es la otra. Lo describe el **RFC** 3021 (*Request for Comments*, la serie de documentos que publica los estándares de Internet) y hoy es común en los enlaces de un operador, porque ahorra la mitad de las direcciones que gastaba un /30.
- **/32**: una sola dirección. No es una red para conectar equipos sino una dirección suelta: la **loopback** de un router (interfaz de retorno: su dirección de gestión, que no depende de ningún puerto), una ruta hacia un único equipo o la **IP fija** (*static IP*, la que no cambia) que el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha, el equipo que reconoce a cada cliente) le entrega a un cliente.

Algunos prefijos aparecen mucho más que otros. Estos son los que vas a ver en el trabajo de todos los días:

| Prefijo | Dónde aparece |
|---|---|
| /8, /12 y /16 | Los tres rangos privados: `10.0.0.0/8`, `172.16.0.0/12` y `192.168.0.0/16` |
| /10 | El rango compartido `100.64.0.0/10`, entre el router de la casa y el **CGNAT** (*Carrier-Grade NAT*, NAT a escala de operador, que hace que muchos clientes compartan una dirección pública) |
| /20 a /22 | Bloques públicos de un operador mediano, que después se parten en **pools** (conjuntos de direcciones que se reparten) |
| /24 | La red de una casa o de una oficina chica |
| /26 y /27 | Un piso, un área o una **VLAN** (*Virtual LAN*, red local virtual) de una oficina |
| /28 y /29 | Las **IP públicas** (*public IP*, direcciones visibles desde Internet) que se le venden a una empresa |
| /30 y /31 | Un enlace entre dos routers |
| /32 | Una sola dirección: la *loopback* de un router o la IP fija de un cliente |

Fíjate en la regla de oro del capítulo 5 en la tabla: **cada bit que se suma al prefijo parte el bloque a la mitad**. De /24 a /25 se pasa de 256 a 128 direcciones; de /25 a /26, a 64. Y al revés: cada bit que se resta lo duplica.

*Diagrama: **Cómo un equipo saca la red de una dirección.** Arriba, `203.0.113.77` en sus 32 bits: en azul los 26 de red y en verde los 6 de equipo. En el medio, la máscara /26: 26 unos seguidos de 6 ceros. Abajo, el resultado de combinarlas bit a bit con la operación **AND** («y» lógico), que da 1 solo cuando los dos bits son 1: la parte de red pasa igual y la parte de equipo queda en cero. El resultado, `203.0.113.64`, es la dirección de la red.* ([ver el diagrama](https://aaramirez.github.io/telco/apendice-g-direccionamiento-ip.html#apg-diagrama-1))

## Del decimal al binario y de vuelta

Cada octeto son ocho casillas con un valor fijo. Para escribir un número en **binario** (*binary*, con solo unos y ceros) se encienden las casillas que lo suman; para leerlo, se suman las encendidas.

| Casilla | 1.ª | 2.ª | 3.ª | 4.ª | 5.ª | 6.ª | 7.ª | 8.ª |
|---|---|---|---|---|---|---|---|---|
| Valor | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| `200` | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| `77` | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 1 |
| `172` | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 0 |

### De decimal a binario: restar de izquierda a derecha

Para convertir `200`, recorre las casillas de izquierda a derecha y pregúntate en cada una si su valor cabe en lo que te queda:

1. ¿Cabe 128 en 200? Sí: escribe 1 y quedan 72.
2. ¿Cabe 64 en 72? Sí: 1, y quedan 8.
3. ¿Caben 32 y 16 en 8? No: 0 y 0.
4. ¿Cabe 8 en 8? Sí: 1, y queda 0.
5. Las casillas que faltan (4, 2 y 1) van en 0. Resultado: `11001000`.

### De binario a decimal: sumar las casillas encendidas

`10101100` tiene encendidas las casillas de 128, 32, 8 y 4: 128 + 32 + 8 + 4 = **172**. Y `11100000` tiene encendidas las tres primeras: 128 + 64 + 32 = **224**.

### Los nueve valores que puede tomar un octeto de la máscara

Como la máscara siempre son unos seguidos y después ceros, un octeto de máscara solo puede valer nueve cosas. Conviene aprendérselas de memoria, porque con ellas se lee cualquier máscara al vuelo:

| Unos en el octeto | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| Binario | `00000000` | `10000000` | `11000000` | `11100000` | `11110000` | `11111000` | `11111100` | `11111110` | `11111111` |
| Decimal | 0 | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |
| Tamaño del bloque | 256 | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

La última fila es el truco de todo el apéndice: **el tamaño del bloque es 256 menos el valor de la máscara en ese octeto**. Una máscara `255.255.255.224` tiene bloques de 256 − 224 = 32.

## Rangos privados, compartidos, de documentación y especiales

No todas las direcciones **IPv4** (*Internet Protocol version 4*, la versión 4 del protocolo de Internet) se pueden usar en Internet. Estos rangos están reservados para un fin, y conviene reconocerlos a primera vista:

| Rango | De… a… | Para qué | Norma |
|---|---|---|---|
| `10.0.0.0/8` | 10.0.0.0 a 10.255.255.255 | Privado: redes internas de empresas y operadores | [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) |
| `172.16.0.0/12` | 172.16.0.0 a 172.31.255.255 | Privado | [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) |
| `192.168.0.0/16` | 192.168.0.0 a 192.168.255.255 | Privado: casi todas las casas | [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) |
| `100.64.0.0/10` | 100.64.0.0 a 100.127.255.255 | Compartido: entre el router de la casa y el CGNAT del operador | [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598) |
| `192.0.2.0/24` | 192.0.2.0 a 192.0.2.255 | Documentación y ejemplos | [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) |
| `198.51.100.0/24` | 198.51.100.0 a 198.51.100.255 | Documentación y ejemplos | [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) |
| `203.0.113.0/24` | 203.0.113.0 a 203.0.113.255 | Documentación y ejemplos | [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) |
| `127.0.0.0/8` | 127.0.0.0 a 127.255.255.255 | *Loopback*: el equipo hablándose a sí mismo | [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) |
| `169.254.0.0/16` | 169.254.0.0 a 169.254.255.255 | **Enlace local** (*link-local*): la dirección que un equipo se inventa si nadie le da una | [RFC 3927](https://www.rfc-editor.org/rfc/rfc3927) |
| `0.0.0.0/8` | 0.0.0.0 a 0.255.255.255 | «Esta red»: un equipo que todavía no tiene dirección | [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) |
| `198.18.0.0/15` | 198.18.0.0 a 198.19.255.255 | Pruebas de rendimiento en laboratorio | [RFC 2544](https://www.rfc-editor.org/rfc/rfc2544) |
| `224.0.0.0/4` | 224.0.0.0 a 239.255.255.255 | **Multicast** (multidifusión: un envío a un grupo de equipos): televisión por IP y protocolos de **routing** (enrutamiento) | [RFC 5771](https://www.rfc-editor.org/rfc/rfc5771) |
| `240.0.0.0/4` | 240.0.0.0 a 255.255.255.254 | Reservado para uso futuro | [RFC 1112](https://www.rfc-editor.org/rfc/rfc1112) |
| `255.255.255.255/32` | Una sola dirección | Broadcast a toda la red local | [RFC 919](https://www.rfc-editor.org/rfc/rfc919) |

Los **privados** se pueden repetir en millones de redes porque nunca salen a Internet: el **NAT** (*Network Address Translation*, traducción de direcciones de red) los traduce antes. El **compartido** (*shared address space*) es un privado de uso exclusivo de los operadores, para que el CGNAT no choque con el `192.168.1.0/24` que el cliente tiene en su casa. Y los de **documentación** existen para que los libros, los manuales y los ejemplos no usen por accidente la dirección de alguien real; por eso este libro los usa siempre.

## El método del tamaño del bloque: red, broadcast y rango usable a mano

Con este método se calcula cualquier red sin escribir un solo número en binario. Sirve para todos los prefijos, caiga donde caiga la línea entre red y equipo.

1. **Busca el octeto donde cae la línea.** Resta 8 al prefijo tantas veces como puedas: cada 8 es un octeto entero de red. Lo que sobra son los bits de red del octeto siguiente. En un /21: 8 + 8 = 16, sobran 5 bits en el **tercer** octeto.
2. **Calcula el tamaño del bloque.** Es 256 menos el valor de la máscara en ese octeto, o 2 elevado a los bits de equipo de ese octeto. En el /21 la máscara del tercer octeto es 248 (cinco unos), así que el bloque es 256 − 248 = **8**.
3. **Encuentra el múltiplo del bloque.** Toma el número de la dirección en ese octeto y busca el múltiplo del bloque más grande que no lo pase. Ahí empieza la red.
4. **Completa la red.** Los octetos de la izquierda se copian igual; los de la derecha van en 0.
5. **Calcula el broadcast.** En el octeto de la línea: el inicio de la red más el bloque menos 1. Los octetos de la derecha van en 255.
6. **Saca el rango usable.** La primera usable es la red más 1 en el último octeto; la última, el broadcast menos 1.
7. **Cuenta los equipos.** 2 elevado a los bits de equipo (32 menos el prefijo), menos 2.

### Ejemplo: `10.45.203.17/21`

1. 21 = 8 + 8 + 5: la línea cae en el tercer octeto, que vale 203.
2. Máscara del tercer octeto: 248. Bloque: 256 − 248 = 8. La máscara completa es `255.255.248.0`.
3. Múltiplos de 8: …, 192, 200, 208… El mayor que no pasa de 203 es **200**.
4. Red: `10.45.200.0` (el 10 y el 45 se copian; el cuarto octeto, a 0).
5. Broadcast: 200 + 8 − 1 = 207 en el tercer octeto, y 255 en el cuarto: `10.45.207.255`.
6. Rango usable: de `10.45.200.1` a `10.45.207.254`.
7. Equipos: 2¹¹ − 2 = **2.046**.

Fíjate en que el rango usable cruza varios valores del tercer octeto: `10.45.201.0` o `10.45.204.255` son direcciones de equipo perfectamente válidas dentro de este /21. Un número terminado en 0 o en 255 no siempre es red ni broadcast; depende del prefijo.

> **Laboratorio interactivo: Calculadora IP**
>
> Comprueba con la calculadora del capítulo 5 cada ejemplo y cada ejercicio de este apéndice: escribe la dirección, mueve el prefijo y compara la red, el broadcast y el rango usable con los que calculaste a mano.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/apendice-g-direccionamiento-ip.html#05-lab-3

## Subredes de tamaño variable (VLSM)

En el capítulo 5 se partió un /24 en cuatro /26 iguales. Pero las áreas de una empresa casi nunca son del mismo tamaño, y dar a todas el bloque de la más grande desperdicia direcciones. La solución es usar **subredes de tamaño variable**, que en inglés se llaman VLSM (*variable length subnet mask*): a cada área se le da el bloque más chico en el que cabe.

La receta tiene tres reglas: **ordena las necesidades de mayor a menor**, **elige para cada una el prefijo más largo que alcance** y **asígnalas una detrás de otra**, empezando por la más grande. Empezar por la grande no es un capricho: así cada bloque cae en un múltiplo de su propio tamaño y nada queda desalineado.

### Ejemplo completo: una sede con `192.168.20.0/24`

Una sede necesita direcciones para cinco usos: ventas (100 equipos), oficina (50), cámaras (20), gestión de equipos de red (10) y dos enlaces con routers (2 cada uno).

1. **Ventas, 100 equipos.** Un /26 da 62: no alcanza. Un /25 da 126: sí. Se le asigna `192.168.20.0/25`: usables `.1` a `.126`, broadcast `.127`.
2. **Oficina, 50 equipos.** Un /27 da 30: no alcanza. Un /26 da 62: sí. Empieza donde terminó ventas: `192.168.20.128/26`, usables `.129` a `.190`, broadcast `.191`.
3. **Cámaras, 20 equipos.** Un /27 da 30: sí. `192.168.20.192/27`, usables `.193` a `.222`, broadcast `.223`.
4. **Gestión, 10 equipos.** Un /28 da 14: sí. `192.168.20.224/28`, usables `.225` a `.238`, broadcast `.239`.
5. **Enlaces, 2 equipos cada uno.** Un /30 da 2: justo. `192.168.20.240/30` (usables `.241` y `.242`) y `192.168.20.244/30` (usables `.245` y `.246`).
6. **Lo que sobra:** `192.168.20.248/29`, ocho direcciones libres para crecer.

| Uso | Necesita | Prefijo | Red | Usables | Broadcast |
|---|---|---|---|---|---|
| Ventas | 100 | /25 | 192.168.20.0 | .1 a .126 | .127 |
| Oficina | 50 | /26 | 192.168.20.128 | .129 a .190 | .191 |
| Cámaras | 20 | /27 | 192.168.20.192 | .193 a .222 | .223 |
| Gestión | 10 | /28 | 192.168.20.224 | .225 a .238 | .239 |
| Enlace 1 | 2 | /30 | 192.168.20.240 | .241 y .242 | .243 |
| Enlace 2 | 2 | /30 | 192.168.20.244 | .245 y .246 | .247 |
| Libre | — | /29 | 192.168.20.248 | .249 a .254 | .255 |

Con cuatro /26 iguales, este plan no habría cabido: ventas no entra en 62 direcciones. Con bloques variables entran los cinco usos y todavía sobran ocho direcciones.

*Diagrama: **Un /24 partido de cuatro maneras.** La regla de arriba son las 256 direcciones de `192.168.20.0/24`, de la `.0` a la `.255`. Las tres primeras filas lo parten en bloques iguales: dos /25, cuatro /26 y ocho /27; cada fila suma un bit al prefijo y parte cada bloque a la mitad. La última fila es el plan de tamaño variable del ejemplo: un /25, un /26, un /27, un /28, dos /30 y un /29 libre, todos alineados con la regla.* ([ver el diagrama](https://aaramirez.github.io/telco/apendice-g-direccionamiento-ip.html#apg-diagrama-2))

## IPv6: las equivalencias que hay que conocer

En **IPv6** (*Internet Protocol version 6*, la versión 6 del protocolo de Internet) las direcciones tienen 128 bits y se escriben en **hexadecimal** (base 16: cifras del 0 al 9 y letras de la a a la f), en ocho grupos de cuatro cifras. Cada cifra hexadecimal son 4 bits y cada grupo son 16, así que los prefijos de IPv6 casi siempre caen en un límite fácil de ver: el /48 son los tres primeros grupos, el /56 tres grupos y dos cifras más, el /64 los cuatro primeros grupos.

Lo que sí cambia es la escala. En IPv6 nadie cuenta direcciones de equipos, porque sobran: se cuentan **redes /64**, que es el tamaño estándar de una red local.

| Prefijo | Cuántas redes /64 contiene | Uso típico |
|---|---|---|
| /32 | 4.294.967.296 | El bloque que un **registro regional** (*RIR*, *Regional Internet Registry*, la entidad que reparte direcciones en una región) entrega a un operador (lo más común) |
| /48 | 65.536 | Una empresa o una sede |
| /56 | 256 | Un hogar: lo que se recomienda entregar a cada cliente residencial |
| /64 | 1 | Una sola red local: el **Wi-Fi** de la casa (red inalámbrica IEEE 802.11), una VLAN, un enlace |
| /128 | Una sola dirección | Una interfaz concreta, la *loopback* de un router |

Un solo /64 tiene 2⁶⁴ direcciones: 18.446.744.073.709.551.616, unos 18 trillones. Por eso a nadie le preocupa cuántos equipos caben en un /64: caben todos los que existen. Y por eso un operador con un /32 puede darle un /56 a 16.777.216 clientes, que es 2 elevado a 56 − 32.

### Por qué un hogar recibe un /56 o un /64

Una red IPv6 local **tiene que ser un /64**. El mecanismo con el que cada equipo arma su propia dirección (el capítulo 5 lo explica: el router anuncia el prefijo y el equipo completa el resto) da por hecho que la parte de equipo mide 64 bits. Si el operador le diera a la casa algo más chico que un /64, la **autoconfiguración** (*SLAAC*, *Stateless Address Autoconfiguration*, autoconfiguración de direcciones sin estado) no funcionaría.

Con un **/64** la casa tiene una sola red. Alcanza para el Wi-Fi de siempre, pero no deja separar nada. Con un **/56**, el router de la casa recibe 256 redes /64 y puede armar varias: una para la familia, otra para los invitados, otra para las cámaras y los aparatos inteligentes. Esa entrega de un bloque al router del cliente se llama **delegación de prefijo** (*prefix delegation*) y la hace el operador con **DHCPv6** (*Dynamic Host Configuration Protocol for IPv6*, protocolo de configuración dinámica de equipos para IPv6). Por ejemplo, si a un cliente le toca `2001:db8:1234:5600::/56`, su router puede usar desde `2001:db8:1234:5600::/64` hasta `2001:db8:1234:56ff::/64`.

Las guías de la industria recomiendan entregar un /56 (o un /48) a cada cliente y que sea **estable**, que no cambie con cada reconexión; un /64 solo se recomienda cuando no hay otra opción. Una empresa con varias sedes suele recibir un /48.

### Rangos especiales de IPv6

| Rango | Para qué |
|---|---|
| `2000::/3` | Direcciones globales: las que se usan en Internet |
| `2001:db8::/32` | Documentación y ejemplos, como los rangos de documentación de IPv4 |
| `fc00::/7` | **Locales únicas** (*unique local addresses*): el equivalente de las privadas, para redes internas |
| `fe80::/10` | Enlace local: cada interfaz tiene una, y sirve para hablar con el vecino directo |
| `ff00::/8` | Multicast |
| `::1/128` | *Loopback*: el equipo hablándose a sí mismo |

## Diez ejercicios resueltos

Los ejercicios van de menos a más. Intenta cada uno antes de leer la solución, y después compruébalo con la calculadora de más arriba.

### Ejercicio 1

¿Qué máscara corresponde a un /27, cuántas direcciones tiene el bloque y cuántos equipos caben?

1. Bits de equipo: 32 − 27 = 5.
2. Direcciones del bloque: 2⁵ = **32**.
3. Equipos: 32 − 2 = **30** (se descuentan la red y el broadcast).
4. Máscara: 27 = 8 + 8 + 8 + 3, es decir, tres octetos de 255 y un cuarto con tres unos: `11100000` = 128 + 64 + 32 = 224. Máscara: **`255.255.255.224`**.

### Ejercicio 2

Escribe `172.16.200.5` en binario.

1. `172`: cabe 128 (quedan 44), no cabe 64, cabe 32 (quedan 12), no cabe 16, cabe 8 (quedan 4), cabe 4 (queda 0), no caben 2 ni 1 → `10101100`.
2. `16`: solo la casilla de 16 → `00010000`.
3. `200`: 128 + 64 + 8 → `11001000`.
4. `5`: 4 + 1 → `00000101`.
5. Resultado: **`10101100.00010000.11001000.00000101`**.

### Ejercicio 3

¿Qué dirección es `11000000.10101000.00001010.01000001`? ¿En cuál de las cuatro subredes del ejemplo 4 del capítulo 5 (`192.168.10.0/24` partido en /26) cae?

1. `11000000` = 128 + 64 = 192.
2. `10101000` = 128 + 32 + 8 = 168.
3. `00001010` = 8 + 2 = 10.
4. `01000001` = 64 + 1 = 65.
5. La dirección es **`192.168.10.65`**.
6. Los /26 empiezan en 0, 64, 128 y 192; el 65 cae en el que empieza en 64: la subred de **finanzas**, `192.168.10.64/26`.

### Ejercicio 4

Calcula la red, el broadcast y el rango usable de `192.168.5.130/25`.

1. 25 = 8 + 8 + 8 + 1: la línea cae en el cuarto octeto, con 1 bit de red.
2. Máscara del cuarto octeto: 128. Bloque: 256 − 128 = 128. Los bloques empiezan en 0 y en 128.
3. El 130 cae en el que empieza en 128. Red: **`192.168.5.128`**.
4. Broadcast: 128 + 128 − 1 = 255 → **`192.168.5.255`**.
5. Rango usable: de **`192.168.5.129`** a **`192.168.5.254`**: **126** equipos.

### Ejercicio 5

Lo mismo para `198.51.100.200/28`.

1. 28 = 24 + 4: cuarto octeto, 4 bits de red. Máscara: `255.255.255.240`.
2. Bloque: 256 − 240 = 16. Múltiplos: …, 176, 192, 208…
3. El mayor que no pasa de 200 es 192. Red: **`198.51.100.192`**.
4. Broadcast: 192 + 16 − 1 = 207 → **`198.51.100.207`**.
5. Rango usable: de **`198.51.100.193`** a **`198.51.100.206`**: **14** equipos.

### Ejercicio 6

Dos equipos tienen `203.0.113.70/27` y `203.0.113.100/27`. ¿Se hablan directo o necesitan la puerta de enlace? ¿Y si los dos fueran /26?

1. Con /27 el bloque es 32: las redes empiezan en 0, 32, 64, 96, 128…
2. El 70 cae en la red que empieza en 64 (`203.0.113.64/27`, de .64 a .95).
3. El 100 cae en la que empieza en 96 (`203.0.113.96/27`, de .96 a .127).
4. Son redes distintas: cada equipo le entrega el paquete a su **puerta de enlace** (*gateway*, el router que conecta con otras redes), que lo pasa a la otra red.
5. Con /26 el bloque es 64 y los dos caen en `203.0.113.64/26` (de .64 a .127): estarían en **la misma red** y se hablarían directo. El mismo par de direcciones da respuestas distintas según la máscara.

### Ejercicio 7

Calcula la red, el broadcast y el rango usable de `10.20.37.9/20`. Aquí la línea cae en el tercer octeto.

1. 20 = 16 + 4: tercer octeto, con 4 bits de red. Máscara: `255.255.240.0`.
2. Bloque en el tercer octeto: 256 − 240 = 16. Múltiplos: 0, 16, 32, 48…
3. El 37 cae en el bloque que empieza en 32. El cuarto octeto va en 0: red **`10.20.32.0`**.
4. Broadcast: 32 + 16 − 1 = 47 en el tercer octeto y 255 en el cuarto → **`10.20.47.255`**.
5. Rango usable: de **`10.20.32.1`** a **`10.20.47.254`**.
6. Equipos: 2¹² − 2 = **4.094**.

### Ejercicio 8

Una red necesita 500 equipos y otra, 60. ¿Qué prefijo y qué máscara le corresponde a cada una, sin desperdiciar más de lo necesario?

1. Se busca el menor número de bits de equipo cuyo bloque, menos 2, alcance. Para 500: 2⁸ − 2 = 254 no alcanza; 2⁹ − 2 = 510 sí. Hacen falta **9 bits** de equipo.
2. Prefijo: 32 − 9 = **/23**. Máscara: `255.255.254.0` (el tercer octeto tiene 7 unos: 254). Caben 510 equipos.
3. Para 60: 2⁶ − 2 = 62 alcanza y 2⁵ − 2 = 30 no. Hacen falta **6 bits**: prefijo **/26**, máscara `255.255.255.192`.
4. Ojo con el borde: si fueran 63 equipos, un /26 ya no alcanzaría (62) y habría que pasar a un /25.

### Ejercicio 9

Una oficina tiene `192.168.50.0/24` y necesita cinco subredes: 60 equipos, 28 equipos, 12 equipos y dos enlaces entre routers. Arma el plan con subredes de tamaño variable.

1. Ordenadas de mayor a menor: 60, 28, 12, 2 y 2.
2. **60 equipos → /26** (62). Primer bloque: `192.168.50.0/26`, usables .1 a .62, broadcast .63.
3. **28 equipos → /27** (30). Sigue en .64: `192.168.50.64/27`, usables .65 a .94, broadcast .95.
4. **12 equipos → /28** (14). Sigue en .96: `192.168.50.96/28`, usables .97 a .110, broadcast .111.
5. **Enlace 1 → /30**. Sigue en .112: `192.168.50.112/30`, usables .113 y .114, broadcast .115.
6. **Enlace 2 → /30**. Sigue en .116: `192.168.50.116/30`, usables .117 y .118, broadcast .119.
7. Queda libre todo desde `192.168.50.120` hasta `192.168.50.255`: 136 direcciones para crecer (un /29 en .120 y un /25 en .128).

### Ejercicio 10

El router de un cliente detrás de CGNAT recibió `100.100.37.200/10`. ¿De qué red forma parte, cuántas direcciones tiene y por qué esa dirección no sirve para entrar desde Internet?

1. 10 = 8 + 2: la línea cae en el **segundo** octeto, con 2 bits de red. Máscara: `255.192.0.0`.
2. Bloque en el segundo octeto: 256 − 192 = 64. Múltiplos: 0, 64, 128, 192.
3. El 100 cae en el bloque que empieza en 64. Los octetos de la derecha van en 0: red **`100.64.0.0`**.
4. Broadcast: 64 + 64 − 1 = 127 en el segundo octeto y 255 en los demás → **`100.127.255.255`**.
5. El bloque tiene 2²² = 4.194.304 direcciones: **4.194.302** usables, de `100.64.0.1` a `100.127.255.254`.
6. Es exactamente el **rango compartido** `100.64.0.0/10`, reservado para el tramo entre el router de la casa y el CGNAT del operador. No existe en Internet: por eso nadie de afuera puede iniciar una conexión hacia esa dirección, y el cliente que quiere ver sus cámaras necesita una IP pública (capítulo 5).

> **En la práctica.** Saber calcular una subred a mano sirve más de lo que parece. Cuando un técnico configura un equipo con IP fija, cuando un cliente empresarial pregunta cuántas direcciones le da su /29, cuando alguien de sistemas pide «una IP en la red de gestión» o cuando en una llamada aparece una dirección `100.64…` o `169.254…`, la persona que reconoce el bloque y su tamaño en diez segundos ahorra una **escalada** (*escalation*, pasar el caso a otra área). Y en la planificación de un operador, repartir bien los bloques con tamaños variables es la diferencia entre que las direcciones alcancen o tener que comprar más en un mercado donde ya son escasas.
