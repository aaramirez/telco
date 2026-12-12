---
titulo: "Ethernet y switching: MAC, tramas y VLAN"
curso: "Cómo funciona un telco"
posicion: "Capítulo 04 de 49"
url: https://aaramirez.github.io/telco/04-ethernet-y-switching.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ethernet y switching: MAC, tramas y VLAN

*Dentro de una misma red local, los equipos se encuentran por una dirección física (la MAC) y un switch aprende quién está en cada puerto para entregar cada mensaje solo a quien corresponde.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/04-ethernet-y-switching.html.

En el capítulo anterior vimos que las redes se dividen en capas. Este capítulo se queda en una sola: la **capa de enlace** (*data link layer*), la que entrega mensajes entre dos equipos que están conectados al mismo cable, al mismo **Wi-Fi** (el nombre comercial de las redes locales inalámbricas que siguen la norma 802.11 del **IEEE**, *Institute of Electrical and Electronics Engineers*, Instituto de Ingenieros Eléctricos y Electrónicos, el organismo que publica las normas de las redes locales) o a la misma caja. Es el tramo corto del viaje: del celular al **router** (*router*, enrutador), el equipo que decide por dónde va cada mensaje; del router a la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo del operador en la casa; de la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las ONT de una zona, al **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), la puerta por donde los clientes entran a la red del operador.

En casi todas esas conexiones se habla el mismo idioma: **Ethernet**, la familia de normas IEEE 802.3 para redes locales cableadas. Nació en los años setenta para unir computadoras de una oficina y hoy está en todas partes, desde el cable que sale del televisor hasta los enlaces de cien gigabits entre los equipos de una central. Entender cómo funciona Ethernet, y sobre todo cómo trabaja el equipo que reparte sus mensajes, el **switch** (conmutador), explica muchas cosas que pasan dentro de la red de un operador.

> **Imagínalo así.** Piensa en el conserje de un edificio grande. Al principio no conoce a nadie, pero cada vez que un vecino baja a dejar un paquete, anota de qué apartamento salió. Con el tiempo sabe exactamente dónde vive cada quien y lleva cada paquete directo a la puerta correcta, sin tocar el timbre de todos. Y si el edificio tiene pisos separados, cada uno con su propio conserje, los vecinos de un piso nunca reciben por error lo que era para otro: eso son las redes virtuales que veremos al final del capítulo.

*Diagrama: **Dónde estamos.** Este capítulo enciende una sola capa, la de enlace, y los tramos donde Ethernet hace el trabajo: dentro de la casa, de la ONT a la OLT y de la OLT al BNG. Más allá del BNG, los mensajes también viajan en tramas Ethernet, pero el camino ya lo decide la capa de red.* ([ver el diagrama](https://aaramirez.github.io/telco/04-ethernet-y-switching.html#04-diagrama-1))

## La trama Ethernet

En Ethernet, cada mensaje viaja dentro de un sobre con un formato fijo que se llama **trama** (*frame*). La trama no sabe nada de páginas web ni de llamadas: lleva adentro un **paquete** (*packet*) de la capa de arriba (casi siempre un paquete **IP**, de *Internet Protocol*, protocolo de Internet, que veremos en el capítulo 5) y le pone por fuera lo que hace falta para llegar al vecino correcto.

La trama tiene pocas partes y cada una tiene un trabajo claro:

- **Preámbulo** (*preamble*): una ráfaga de unos y ceros alternados que avisa «ahí viene una trama» y permite que el receptor se sincronice. Es un pedazo de capa física pegado a la trama.
- **Dirección de destino** (*destination address*): a quién va la trama.
- **Dirección de origen** (*source address*): quién la manda.
- **Tipo** (*EtherType*): qué hay adentro, para que el receptor sepa a quién entregarle el contenido. `0x0800` quiere decir «un paquete IPv4» (IP versión 4); `0x86DD`, «un paquete IPv6» (IP versión 6).
- **Datos**: la **carga útil** (*payload*), entre 46 y 1.500 **bytes** (*byte*, grupo de 8 bits). Si el paquete es más grande, la capa de arriba tiene que partirlo.
- **FCS** (*Frame Check Sequence*, secuencia de control de la trama): una especie de dígito verificador de 4 bytes. El receptor recalcula la cuenta y, si no coincide, sabe que algún bit se dañó en el camino y tira la trama.

Fíjate que el destino va **primero**. No es casualidad: así un switch puede empezar a decidir a dónde mandar la trama apenas leyó los primeros bytes, sin esperar a que llegue completa.

*Diagrama: **La trama Ethernet, campo por campo.** De izquierda a derecha, en el orden en que viajan los bits: preámbulo, dirección de destino, dirección de origen, tipo, datos y verificación. El encabezado ocupa 14 bytes; los datos, hasta 1.500. Debajo de cada campo hay un ejemplo de su valor y para qué sirve.* ([ver el diagrama](https://aaramirez.github.io/telco/04-ethernet-y-switching.html#04-diagrama-4))

## Direcciones MAC

Las direcciones de origen y de destino de una trama se llaman **direcciones MAC** (por *Media Access Control*, control de acceso al medio). Cada **tarjeta de red** (*network interface card*, NIC) del mundo, la del celular, la del televisor, la del **puerto** (*port*, cada boca donde se conecta un cable) de la ONT, trae una grabada de fábrica.

Una dirección MAC tiene 48 bits y se escribe como seis pares de caracteres **hexadecimales** (*hexadecimal*, en base 16: del 0 al 9 y de la «a» a la «f») separados por dos puntos, por ejemplo `00:00:5e:00:53:0a`. Los primeros tres pares identifican al fabricante: la organización IEEE le asigna a cada uno un prefijo propio, llamado **OUI** (*Organizationally Unique Identifier*, identificador único de organización). Los otros tres los numera el fabricante para que no haya dos tarjetas iguales. Por eso, con solo ver el comienzo de una MAC, un técnico puede saber si el equipo conectado es un teléfono de cierta marca o una ONT de otra.

Una diferencia importante con la dirección IP: la MAC dice **quién es** el equipo, no **dónde está**. Es como el número de cédula de una persona, que la acompaña a donde vaya, frente a la dirección de su casa, que cambia si se muda. Por eso la MAC solo sirve dentro de la misma **red local** (*Local Area Network*, LAN): para cruzar a otra red hace falta una dirección IP y un router.

Dos aclaraciones que evitan confusiones en soporte. Primero, una MAC especial, `ff:ff:ff:ff:ff:ff`, no pertenece a nadie: quiere decir «para todos» y la veremos en la sección de **broadcast** (difusión, el envío a todos). Segundo, los celulares modernos, por privacidad, inventan una MAC distinta para cada red Wi-Fi a la que se conectan. Si un cliente dice que su teléfono «cambió de MAC», probablemente es eso y no una falla.

### Práctica (en la terminal): Encuentra la MAC de tu computadora y averigua el fabricante

Cada tarjeta de red tiene la suya. Busca la de tu conexión Wi-Fi o de cable.

```
# Windows
getmac /v

# macOS (en0 suele ser el Wi-Fi)
ifconfig en0

# Linux
ip link
```

1. Anota la dirección física de tu tarjeta Wi-Fi o Ethernet: en Windows es la columna «Dirección física» (*Physical Address*), escrita con guiones; en macOS, la línea `ether`; en Linux, la línea `link/ether`.
2. Copia los tres primeros pares y búscalos en el [buscador de fabricantes de Wireshark](https://www.wireshark.org/tools/oui-lookup.html).
3. En el celular, abre los ajustes de la red Wi-Fi a la que estás conectado y busca «dirección MAC privada» o «MAC aleatoria».

**Qué observar:** el prefijo de la computadora devuelve el fabricante de la tarjeta de red, que no siempre es la marca de la computadora. Si buscas la MAC privada del celular, no aparece ningún fabricante: es inventada, como dice el texto. Una computadora con Wi-Fi, cable y Bluetooth (la radio de corto alcance de audífonos y teclados) tiene una MAC por cada tarjeta.

## El hub que gritaba y el switch que aprende

Las primeras redes Ethernet eran un solo cable compartido. Después llegaron los **hubs** (concentradores), cajas con varios puertos que hacían algo muy simple: todo lo que entraba por un puerto lo repetían por todos los demás. Si la computadora A le mandaba algo a la B, también lo recibían la C, la D y todas las otras, que lo leían, veían que no era para ellas y lo tiraban.

El hub era como un pregonero en una plaza: grita cada mensaje para que lo oiga todo el mundo. Funciona con pocos equipos, pero tiene dos problemas. El primero, el ruido: si dos equipos hablaban a la vez, sus señales chocaban (una **colisión**, *collision*) y había que repetir. Cuantos más equipos, más choques y menos velocidad. El segundo, la privacidad: cualquiera podía escuchar lo de todos.

El **switch** resolvió las dos cosas. Por fuera se parece a un hub, pero por dentro tiene memoria y criterio. Cada vez que recibe una trama hace tres cosas, en este orden:

1. **Aprende**: mira la dirección de origen y anota «este equipo está en el puerto por donde entró».
2. **Busca**: mira la dirección de destino y la busca en lo que ya aprendió.
3. **Decide**: si sabe en qué puerto está el destino, **reenvía** (*forwards*) la trama solo por ese puerto. Si no lo sabe, la **inunda** (*flooding*, inundación): la manda por todos los puertos menos por el que entró, igual que un hub, y espera a que el destino responda para aprenderlo.

La gracia es que la inundación solo pasa al principio. En cuanto el destino contesta, el switch ya sabe dónde vive y desde ese momento le habla solo a él. Además, cada puerto del switch tiene su propio canal en las dos direcciones a la vez (*full duplex*, dúplex completo), así que las colisiones desaparecen.

*Diagrama: **Cómo decide un switch.** Tres computadoras conectadas a un switch que acaba de encenderse. El tiempo corre hacia abajo. Primero A le escribe a B y el switch, que todavía no conoce a B, inunda: C también recibe la copia y la descarta. Cuando B responde, el switch aprende dónde está B y le entrega la respuesta solo a A. Desde ahí, cada trama va directo a su destino.* ([ver el diagrama](https://aaramirez.github.io/telco/04-ethernet-y-switching.html#04-diagrama-5))

## La tabla MAC

Lo que el switch aprende lo guarda en la **tabla MAC** (*MAC address table*; también llamada tabla de direcciones o, en algunos manuales, tabla CAM, por *Content-Addressable Memory*, memoria direccionable por contenido, el tipo de memoria rápida donde se guarda). Es una lista de dos columnas: dirección MAC y puerto. Un switch de oficina guarda miles de entradas; uno de una central, cientos de miles.

La tabla no es eterna. Cada entrada tiene un reloj, normalmente de cinco minutos: si en ese tiempo no llega ninguna trama desde esa MAC, el switch la borra. Esto se llama **envejecimiento** (*aging*), y tiene sentido: si desconectas la computadora y la llevas a otra oficina, el switch no debe seguir mandando sus tramas al puerto viejo para siempre. Y si el equipo aparece en otro puerto antes de que venza el reloj, el switch actualiza la entrada en cuanto lo ve hablar.

Para un técnico, la tabla MAC es una herramienta de diagnóstico de primera. Si la MAC de la ONT de un cliente aparece en el puerto correcto de la OLT, el enlace está vivo hasta ahí. Si no aparece, el problema está más abajo: la fibra, la ONT apagada o mal registrada. Pruébalo en el laboratorio: manda tramas entre cuatro computadoras y mira cómo se va llenando la tabla.

> **Laboratorio interactivo: El switch que aprende**
>
> Elige quién envía y a quién. Mira qué puertos reciben la trama, cómo se llena la tabla MAC y cuándo el switch deja de inundar. Empieza con A enviando a C y luego haz que C le responda a A.
>
> Se usa en la página: https://aaramirez.github.io/telco/04-ethernet-y-switching.html#04-lab-2

## Broadcast: cuando se le habla a todos

A veces un equipo **quiere** hablarle a todos. Recién conectado a una red, una computadora no sabe quién le va a dar una dirección IP ni cuál es la MAC del router. Entonces manda una trama a la dirección `ff:ff:ff:ff:ff:ff`, el **broadcast**, que el switch siempre inunda por todos sus puertos. Es el equivalente a pararse en el pasillo y preguntar en voz alta: «¿quién es el router aquí?». Dos protocolos que veremos en los capítulos 5 y 8, **ARP** (*Address Resolution Protocol*, protocolo de resolución de direcciones), que averigua la MAC que corresponde a una IP, y **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), que reparte direcciones IP, empiezan exactamente así.

Todos los equipos que reciben un mismo broadcast forman un **dominio de broadcast** (*broadcast domain*). Hasta aquí, todo el switch es un solo dominio: cada «¿quién es…?» lo escuchan todos los equipos conectados.

### Práctica (en la terminal): Mira a tus vecinos de red y la dirección de broadcast

Tu computadora guarda una lista de los vecinos con los que habló hace poco, con su dirección IP y su MAC. Esa lista la arma ARP a fuerza de broadcasts.

```
# Windows y macOS
arp -a

# Linux
ip neigh
```

1. Busca la dirección de tu router (casi siempre termina en `.1`) y anota su MAC.
2. En Windows, y a veces en macOS, busca las filas con la MAC `ff-ff-ff-ff-ff-ff` (o `ff:ff:ff:ff:ff:ff`).
3. Busca filas cuya MAC empiece con `01-00-5e`: son direcciones de grupo, que aparecen en el capítulo 5.

**Qué observar:** la MAC del router es la que tu computadora pone como destino en cada trama que sale hacia Internet. La `ff-ff-ff-ff-ff-ff` aparece junto a la dirección que termina en `.255`: es el «para todos» de esta sección, que tu computadora tiene anotado de forma fija (Windows dice «estático»). Si le haces `ping` (la prueba de eco que pregunta «¿estás ahí?») a otro equipo de la casa y vuelves a mirar, aparece una fila nueva: la respuesta a su primer broadcast de ARP.

Eso está bien en una casa con diez equipos. En una red con miles se vuelve un problema: cada broadcast interrumpe a todas las máquinas, consume **ancho de banda** (*bandwidth*), la capacidad de los enlaces, en todos los enlaces y, si alguien conecta por error un cable que forma un círculo entre dos switches, los broadcasts dan vueltas para siempre y se multiplican hasta tumbar la red. A esto se le llama **tormenta de broadcast** (*broadcast storm*), y es una de las caídas más clásicas en redes mal diseñadas. Los switches serios se defienden con un protocolo que detecta los círculos y apaga el puerto que sobra (**STP**, *Spanning Tree Protocol*, protocolo de árbol de expansión), pero la mejor defensa es no tener dominios gigantes. Para eso existen las VLAN.

## VLAN: varias redes sobre el mismo cable

Una **VLAN** (*Virtual LAN*, red local virtual) es una forma de partir un switch en varios switches lógicos. Cada puerto se asigna a una VLAN, identificada con un número del 1 al 4094, y el switch se comporta como si cada VLAN fuera un aparato aparte: las tramas de la VLAN 10 nunca salen por un puerto de la VLAN 20, ni siquiera los broadcasts. Cada VLAN es su propio dominio de broadcast, con su propia tabla MAC. Es el edificio con pisos separados y un conserje por piso.

Para que dos equipos de VLAN distintas se hablen hace falta pasar por un **router**, que trabaja en la **capa de red** (*network layer*), la que lleva los paquetes de una red a otra. Eso, lejos de ser una molestia, es la idea: obliga a que todo lo que cruza de una red a otra pase por un punto donde se puede controlar.

Ahora, ¿qué pasa con el cable que une dos switches o que va de la OLT al BNG, por donde tienen que viajar todas las VLAN a la vez? Ahí cada trama lleva una **etiqueta** (*tag*) de 4 bytes, definida en la norma IEEE **802.1Q**, que dice a qué VLAN pertenece. Por eso hay dos tipos de puerto:

- **Puerto de acceso** (*access port*): pertenece a una sola VLAN. Las tramas entran y salen sin etiqueta; el equipo conectado ni se entera de que existe una VLAN. Es el puerto donde enchufas una computadora o un teléfono.
- **Puerto troncal** (*trunk port*): lleva muchas VLAN a la vez y cada trama viaja etiquetada. El switch del otro lado lee la etiqueta y sabe a qué red pertenece la trama.

La etiqueta se mete entre la dirección de origen y el campo de tipo. Además del número de VLAN, lleva tres bits de **prioridad** (*priority*), que le dicen a los equipos qué tramas atender primero cuando hay **congestión** (*congestion*), es decir, más tráfico del que cabe, por ejemplo la voz antes que una descarga. El capítulo 26 vuelve sobre eso.

> **Laboratorio interactivo: Un switch, tres redes**
>
> Asigna cada puerto a la VLAN de Internet, de voz o de gestión y manda un broadcast o una trama hacia el router. Mira quién la recibe, quién no y con qué etiqueta sale por el puerto troncal.
>
> Los números de VLAN son de ejemplo. El puerto 5 es troncal: lleva las tres VLAN y por eso cada trama sale etiquetada.
>
> Se usa en la página: https://aaramirez.github.io/telco/04-ethernet-y-switching.html#04-lab-3

## Etiquetas dobles (QinQ) en un operador

Una VLAN se identifica con 12 bits, así que hay unas 4.094 disponibles. Para una empresa sobra. Para un operador con cientos de miles de clientes, no alcanza si quiere darle a cada cliente su propio carril separado de los demás.

La solución es poner **dos etiquetas**, una encima de la otra. Se llama **QinQ** (una «Q» de 802.1Q dentro de otra) y la norma que la define es la IEEE **802.1ad**. La etiqueta de afuera, la **S-VLAN** (*Service VLAN*, VLAN de servicio), suele identificar un servicio o una OLT completa; la de adentro, la **C-VLAN** (*Customer VLAN*, VLAN de cliente), identifica al cliente dentro de ella. Con dos etiquetas hay 4.094 × 4.094 combinaciones, más de 16 millones de carriles posibles.

En la práctica, los operadores de fibra usan dos modelos, descritos por el **Broadband Forum** (Foro de Banda Ancha), que reúne a operadores y fabricantes, en su documento TR-101 (TR es *Technical Report*, informe técnico):

- **N:1** (muchos a uno): todos los clientes de un servicio comparten una misma VLAN. Por ejemplo, una VLAN para el Internet de todos los clientes de una OLT. Es simple y gasta pocas VLAN, pero obliga a que los equipos de la red impidan que los clientes se vean entre sí.
- **1:1** (uno a uno): cada cliente tiene su propia combinación de dos etiquetas. Separa por completo a cada cliente y permite saber, solo mirando las etiquetas, de qué OLT y de qué puerto viene una trama. Es el modelo que usa QinQ.

Lo más común es una mezcla: Internet en una VLAN, voz en otra y gestión en una tercera, con QinQ donde hace falta separar por cliente. El BNG, al recibir la trama, quita las etiquetas y sabe exactamente a qué cliente y a qué servicio corresponde, antes de mirar siquiera su dirección IP.

*Diagrama: **El viaje de las etiquetas, de ida y de vuelta.** Cada flecha es una trama y el tiempo corre hacia abajo. De ida, la trama sale del celular sin etiqueta; la ONT le pone la de su servicio, la OLT la traduce y agrega una segunda (QinQ), y el troncal de agregación las lleva sin tocarlas. El BNG las quita y con ellas sabe qué cliente y qué servicio son. De vuelta pasa lo mismo al revés: cada equipo quita lo que puso. Los números de VLAN son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/telco/04-ethernet-y-switching.html#04-diagrama-7))

*Diagrama: **La misma trama, con una y con dos etiquetas.** Arriba, una trama Ethernet normal. En el medio, la misma trama con una etiqueta 802.1Q que la marca como VLAN 10. Abajo, con doble etiqueta (QinQ): la de afuera la pone la red del operador y la de adentro identifica al cliente. Cada etiqueta suma 4 bytes y se mete entre la dirección de origen y el tipo. Los números de VLAN son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/telco/04-ethernet-y-switching.html#04-diagrama-6))

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) típico separa los servicios de cada cliente en VLAN distintas sobre la misma fibra. Dentro de la ONT, el puerto de datos y el Wi-Fi van a la VLAN de Internet; el puerto de teléfono, a la VLAN de voz; y la propia ONT tiene una tercera VLAN de gestión, por donde el operador la configura y la vigila sin mezclarse con el tráfico del cliente. La OLT recibe todo eso por la **PON** (*Passive Optical Network*, red óptica pasiva), la red de fibra y divisores que la une con las ONT, le agrega o traduce etiquetas y lo sube por un troncal hacia la **red de agregación** (*aggregation network*), la que junta el tráfico de muchas OLT. Al final, el BNG recibe el Internet, la plataforma de voz recibe la voz y los sistemas de gestión reciben la gestión, cada uno por su VLAN. En un esquema ilustrativo podrían ser la VLAN 10 para Internet, la 20 para voz y la 30 para gestión; cada operador elige sus propios números y los documenta en su diseño de red.

> **En la práctica.** Como Internet, voz y gestión viajan por VLAN separadas, cada servicio puede fallar por su cuenta. Un cliente puede navegar sin problema y no tener tono, porque la VLAN de voz quedó mal configurada en su ONT o en la OLT; o al revés, tener tono y no Internet. También explica por qué el operador puede ver y configurar la ONT de un cliente que «no tiene Internet»: la VLAN de gestión sigue viva. Cuando atiendas un caso así, la pregunta útil no es «¿hay fibra?», sino «¿qué servicio falla y cuál funciona?».

### Pruébate

- **¿Qué identifica una dirección MAC y por qué solo sirve dentro de la misma red local?**
  Respuesta: Identifica a la tarjeta de red de un equipo, como una cédula, pero no dice dónde está. Para llegar a otra red hace falta una dirección IP y un router.
- **Un switch recibe una trama para una MAC que no tiene en su tabla. ¿Qué hace?**
  Respuesta: La inunda: la manda por todos los puertos menos por el que entró. Cuando el destino responda, aprenderá dónde está.
- **¿Qué aprende el switch de cada trama que recibe, la dirección de origen o la de destino?**
  Respuesta: La de origen: anota que esa MAC está en el puerto por donde entró la trama.
- **¿Por qué un broadcast de la VLAN 10 no llega a un equipo de la VLAN 20 conectado al mismo switch?**
  Respuesta: Porque cada VLAN es un dominio de broadcast separado; el switch se comporta como si fueran dos aparatos distintos. Para cruzar de una a otra hace falta un router.
- **¿Para qué usa un operador la doble etiqueta (QinQ)?**
  Respuesta: Para superar el límite de unas 4.094 VLAN y darle a cada cliente su propio carril: la etiqueta de afuera identifica el servicio o la OLT y la de adentro, al cliente.
- **Un cliente tiene Internet pero no tono en el teléfono. ¿Cómo puede ser si usan la misma fibra?**
  Respuesta: Porque Internet y voz viajan en VLAN distintas; si la de voz está mal configurada, solo falla ese servicio.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula el receptor el FCS? ¿Qué es un CRC y por qué detecta casi cualquier daño?
   Pista: busca «verificación de redundancia cíclica».
2. ¿Por qué los datos de una trama Ethernet tienen un mínimo de 46 bytes y un máximo de 1.500? ¿Qué son las tramas gigantes (*jumbo frames*)?
   Pista: busca «MTU de Ethernet» y «tamaño mínimo de trama de 64 bytes».
3. En el Ethernet original, ¿cómo escuchaba cada equipo el cable antes de hablar, cómo detectaba un choque y por qué esperaba un tiempo al azar antes de repetir?
   Pista: busca «CSMA/CD» y «retroceso exponencial binario».
4. Si 12 bits dan 4.096 números, ¿por qué las VLAN válidas van del 1 al 4094?
5. ¿Cómo decide STP qué puerto apagar? ¿Qué es el puente raíz (*root bridge*)?
   Pista: busca «Spanning Tree Protocol puente raíz».
6. ¿Qué es el bit U/L de una dirección MAC y en qué posición está?
   Pista: busca «dirección MAC administrada localmente».

### Para saber más

- [Ethernet (Wikipedia)](https://es.wikipedia.org/wiki/Ethernet) · lectura
- [Dirección MAC (Wikipedia)](https://es.wikipedia.org/wiki/Direcci%C3%B3n_MAC) · lectura
- [Red de área local virtual, VLAN (Wikipedia)](https://es.wikipedia.org/wiki/VLAN) · lectura
- [IEEE 802.1ad, QinQ (Wikipedia)](https://en.wikipedia.org/wiki/IEEE_802.1ad) · lectura
