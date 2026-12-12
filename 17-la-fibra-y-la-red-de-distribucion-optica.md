---
titulo: "La fibra y la red de distribución óptica: luz por la calle"
curso: "Cómo funciona un telco"
posicion: "Capítulo 17 de 49"
url: https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La fibra y la red de distribución óptica: luz por la calle

*En FTTH una sola fibra que sale de la central se divide con divisores pasivos (splitters) para llegar a decenas de casas, y todo el diseño físico consiste en repartir bien la luz para que llegue con fuerza suficiente a cada una.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html.

En el capítulo 1 seguimos un clic que salía de la casa convertido en luz. Aquí nos quedamos en ese tramo: los pocos kilómetros de vidrio, cajas y divisores que unen la **central** (*central office*) del operador con cada casa. Es la parte más cara de construir, la que más dura y la que más visitas técnicas genera. También es la más silenciosa: no tiene electricidad, no tiene software y no avisa cuando algo se rompe.

Entender esta red es entender una sola idea: la luz que sale de la central es un presupuesto. Cada metro de fibra, cada caja y cada división gasta un poco, y lo que queda tiene que alcanzar para que el equipo de la casa la reciba bien.

> **Imagínalo así.** Un prisma que reparte un haz de luz en varios haces más débiles: cuantas más divisiones, menos luz le toca a cada uno. Si divides demasiado, o si la luz tiene que cruzar un vidrio sucio por el camino, al final de alguna de las ramas llega tan poca que ya no se distingue de la oscuridad.

*Diagrama: **Dónde estamos.** Este capítulo vive en la **capa física** (*physical layer*): la fibra y los **splitters** (divisores ópticos) entre la **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central que atiende a una zona) y la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de la casa). No hay direcciones ni protocolos en este tramo, solo luz que se reparte y se pierde por el camino. Más allá de la OLT, la figura muestra el resto del viaje: el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha, el equipo que reconoce a cada cliente), el **core** de la red (su núcleo central; no confundir con el núcleo de la fibra, que verás en la próxima sección) y, en la casa, el **Wi-Fi** (el nombre comercial de las redes inalámbricas que siguen la norma IEEE 802.11).* ([ver el diagrama](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html#17-diagrama-1))

## La fibra óptica por dentro: núcleo, revestimiento y por qué la luz no se escapa

Una **fibra óptica** (*optical fiber*) es un hilo de vidrio muy puro, de 125 micras (*microns*, milésimas de milímetro) de diámetro: un poco más grueso que un cabello. Pero no es un vidrio uniforme. Tiene dos partes hechas de vidrios ligeramente distintos:

- El **núcleo** (*core*), en el centro, por donde viaja la luz. En la fibra que usan los operadores mide unas 9 micras: diez veces más fino que un cabello.
- El **revestimiento** (*cladding*), que rodea al núcleo hasta completar las 125 micras. Es vidrio también, pero con un **índice de refracción** (*refractive index*) un poco menor, es decir, la luz viaja en él un poco más rápido.

Esa pequeña diferencia es todo el truco. Cuando la luz que va por el núcleo choca con el borde del revestimiento en un ángulo rasante, no lo cruza: rebota hacia adentro, como una piedra plana que rebota sobre el agua en vez de hundirse. Ese fenómeno se llama **reflexión total interna** (*total internal reflection*), y gracias a él la luz puede recorrer decenas de kilómetros encerrada en el núcleo aunque la fibra haga curvas suaves.

El vidrio es frágil, así que encima van capas de protección: un **recubrimiento** (*coating*) de plástico que lleva la fibra a 250 micras y le da color para identificarla, un tubo o **buffer**, hilos de refuerzo y la **chaqueta** (*jacket*) exterior del cable. Un cable puede llevar desde una sola fibra, para la casa, hasta cientos, para las rutas principales.

*Diagrama: **La fibra en corte.** A la izquierda, la fibra vista de frente: el núcleo de unas 9 micras, el revestimiento de 125, el recubrimiento de color de 250 y la chaqueta que la protege. A la derecha, la fibra vista de costado: la luz rebota en el borde entre núcleo y revestimiento y sigue su camino. Si la fibra se dobla demasiado, el ángulo deja de ser rasante y parte de la luz escapa.* ([ver el diagrama](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html#17-diagrama-6))

Ese último detalle importa en la calle. Una fibra **doblada demasiado** pierde luz aunque no esté rota, porque en la curva cerrada la luz choca con el borde en un ángulo que ya no la devuelve. Un cable mal amarrado en un poste, o una **acometida** (*drop*, el cable que entra a la casa) apretada contra el marco de una puerta, puede dejar a un cliente con una señal débil sin que nadie vea nada roto.

## Fibra monomodo y multimodo

Hay dos grandes familias de fibra, y se distinguen por el grosor del núcleo:

- **Multimodo** (*multimode*): núcleo ancho, de 50 o 62,5 micras. La luz entra por muchos caminos a la vez (los «modos», *modes*), unos más rectos y otros con más rebotes. Como esos caminos tienen largos distintos, el pulso se va estirando y a partir de unos cientos de metros los destellos se confunden. Es barata de conectar y se usa dentro de edificios y **centros de datos** (*data centers*).
- **Monomodo** (*single-mode*): núcleo de unas 9 micras, tan fino que la luz solo puede ir por un camino. El pulso llega limpio a decenas de kilómetros. Es la que usan los operadores en toda su red, de la central a la casa.

Dentro de la monomodo hay normas que fijan sus características. La más común en cables de **planta externa** (*outside plant*, todo lo que está en la calle) es la que la **UIT** (Unión Internacional de Telecomunicaciones, *International Telecommunication Union*, ITU) llama **G.652**. Para los tramos que se doblan mucho, como la acometida que entra a la casa o el cableado dentro de un edificio, se usa la **G.657**, una fibra diseñada para tolerar curvas más cerradas sin perder luz.

Por una misma fibra monomodo pueden viajar varios «colores» de luz a la vez sin mezclarse, porque cada uno tiene su **longitud de onda** (*wavelength*). Una red **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits), por ejemplo, baja hacia la casa con luz de 1.490 nanómetros y sube hacia la central con luz de 1.310. Son colores infrarrojos, invisibles al ojo: por eso nunca hay que mirar dentro de una fibra encendida, porque el láser puede dañar la vista sin que lo notes.

## Red óptica pasiva: sin electricidad en la calle

Llevar una fibra exclusiva desde la central hasta cada casa sería lo ideal, pero carísimo: harían falta miles de fibras saliendo de cada central y un puerto de equipo por cliente. La red **FTTH** (*Fiber To The Home*, fibra hasta el hogar) resuelve ese problema con un **splitter**, un divisor que toma la luz de una fibra y la reparte en 2, 4, 8, 16, 32 o 64 fibras.

El splitter es un pequeño chip de vidrio, sin electrónica y sin enchufe. Divide la luz por pura geometría, como una bifurcación en un tubo de agua. Por eso a esta red se le llama **red óptica pasiva** o **PON** (*Passive Optical Network*), y a todo el conjunto de fibras, cajas y splitters entre la central y las casas se le llama **red de distribución óptica** u **ODN** (*Optical Distribution Network*).

Que no haya nada eléctrico en la calle es a la vez su gran virtud y su precio. Puesto lado a lado:

| Lo que se gana | Lo que se paga |
|---|---|
| Nada que alimentar: si se va la luz del barrio, la calle sigue igual. Solo piden energía la OLT y la ONT, en los extremos (capítulo 15). | Todo se comparte: las casas detrás de un mismo divisor se reparten la capacidad de un solo puerto de la OLT. |
| Nada que robar ni que se recaliente: sin baterías ni electrónica, la planta bien construida dura más de 25 años. | Cada división se paga en luz, y la luz pone el techo de cuántas casas caben en un puerto y a qué distancia. |
| La calle no envejece con la tecnología: la misma fibra lleva GPON hoy y **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits) o sistemas de 25 y 50 Gbps (gigabits por segundo) mañana, cada uno con otros colores de luz. Se cambian las puntas, no la calle. | La calle es muda: un corte no manda ninguna alarma. Quien lo delata es la OLT, al ver que varias ONT se apagan juntas, y después hay que salir a medir. |

El capítulo 18 explica cómo la OLT reparte los turnos entre las ONT que comparten la fibra.

## Splitters y topologías (centralizada, en cascada, desbalanceada)

Un splitter divide la potencia en partes iguales. Si reparte en dos, a cada salida le toca la mitad de la luz; en cuatro, un cuarto. En la escala que usan los técnicos, los **decibeles** (dB, *decibels*), dividir a la mitad cuesta unos 3 dB, y a eso se suma una pequeña pérdida del propio chip. Cuánto exactamente depende del fabricante. La tabla usa como ejemplo la **pérdida de inserción** (*insertion loss*, la luz que se pierde al atravesar el divisor) que publica en su [hoja de datos](https://www.prysmian.com/sites/www.prysmian.com/files/media/documents/AC005-06_PLC_Splitters.pdf) un fabricante de splitters de tipo **PLC** (*Planar Lightwave Circuit*, circuito óptico plano, el chip de vidrio más usado en las redes PON), para el divisor sin conectores:

| División | Pérdida de inserción (ejemplo) | Luz que llega a cada salida |
|---|---|---|
| 1:2 | 3,4 dB | menos de la mitad |
| 1:4 | 7,3 dB | menos de un cuarto |
| 1:8 | 10,5 dB | menos de un octavo |
| 1:16 | 13,5 dB | 1/22 aprox. |
| 1:32 | 16,7 dB | 1/47 aprox. |
| 1:64 | 20,4 dB | 1/110 aprox. |

Otro fabricante dará cifras parecidas, con unas décimas de diferencia. Lo importante es que los decibeles se suman: un 1:4 seguido de un 1:16 cuesta unos 21 dB (7,3 + 13,5), casi lo mismo que un solo 1:64. La cuenta de luz apenas cambia según cómo se combinen los divisores. Lo que cambia es **dónde** se ponen, y eso decide cuánta fibra hay que tender y cuánto cuesta crecer. Piensa en tres lugares que un mismo operador tiene que cubrir:

- **Una torre de apartamentos: centralizada** (*centralized*). En el sótano o en un **gabinete** (*cabinet*, un armario de calle o de edificio) se pone un único divisor grande, por ejemplo 1:32, y de ahí sale una fibra propia hasta cada apartamento. Como las distancias son cortas, tender muchas fibras sale barato. A cambio, hay un solo lugar donde buscar cuando algo falla, y los puertos de la OLT se llenan sin dejar salidas a medio usar.
- **Un barrio de casas: en cascada** (*cascaded*). Un primer divisor en el gabinete reparte la luz hacia varias calles, y un segundo, en cada **caja NAP** (*Network Access Point*, punto de acceso a la red: la caja de la calle donde se enchufan los clientes), la reparte entre las casas de esa cuadra. Con 1:4 en el gabinete y 1:16 en cada caja, un puerto llega a 64 casas; otras combinaciones, como 1:8 y 1:8, llegan al mismo número. El cable que recorre las calles lleva pocas fibras, y la red se puede construir por etapas.
- **Una carretera con casas sueltas: desbalanceada** (*unbalanced*). Una sola fibra recorre la ruta, y en cada caja un divisor asimétrico «saca» una parte pequeña de la luz (por ejemplo, el 10 o el 20 %) para las pocas casas de ese tramo y deja seguir el resto. Ahorra kilómetros de cable, pero cada caja vive de lo que le dejaron pasar las anteriores: si se cambia una, hay que rehacer la cuenta de todas las que vienen detrás.

*Diagrama: **Tres formas de repartir la luz.** Cada columna es uno de los tres lugares del texto, con la OLT arriba y las casas abajo. En la torre, un solo splitter 1:32 y una fibra por apartamento; en el barrio, un 1:4 en el gabinete y un 1:16 en cada caja NAP; en la carretera, una fibra que en cada caja deja una parte de la luz. Los números indican la división de cada splitter, cuánta luz pierde o qué parte de la luz se deriva en cada caja.* ([ver el diagrama](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html#17-diagrama-7))

### Práctica (en el navegador): Comprueba la tabla de los splitters con una fórmula

Abre una hoja de cálculo (Google Sheets, Excel en línea o LibreOffice Calc) y descubre de dónde salen las pérdidas de la tabla.

1. En la columna A, de A1 a A6, escribe 2, 4, 8, 16, 32 y 64.
2. En B1 escribe `=10*LOG10(A1)` y cópiala hacia abajo: es la pérdida ideal, solo por repartir la luz.
3. En C1 a C6 copia la pérdida de inserción de la tabla y en D1 escribe `=C1-B1`: es lo que gasta el propio chip.
4. En E1 escribe `=10^(-C1/10)` para ver qué fracción de la luz llega a cada salida. Si tu hoja usa coma decimal, escribe así los decimales de la tabla (3,4; 7,3…).

**Qué observar:** la pérdida ideal sube 3 dB cada vez que se duplica la división (3, 6, 9, 12, 15 y 18 dB), y el chip agrega entre 0,4 y 2,4 dB más, cuanto más grande es. La columna E confirma la última columna de la tabla: con 1:32 llega a cada salida apenas un 2 % de la luz. Esa es la gracia de los decibeles: convierten cada división de la luz en una pérdida que simplemente se suma.

> **Laboratorio interactivo: Cuántas casas caben en un puerto**
>
> Elige la división de cada nivel y la tecnología del puerto. Mira cuántos clientes comparten la fibra, cuánta luz se gasta en los splitters y cuánta velocidad le toca a cada uno si todos navegan a la vez o si navegan como en una noche normal.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html#17-lab-3

## Del nodo a la casa: ODF, gabinete, caja NAP, acometida y roseta

Sigamos la luz desde la central hasta el televisor de un cliente. Conviene ordenar las piezas por **cuándo se construyen**, porque así las piensa quien paga la obra.

**Lo que se construye una vez para toda una zona.**

- En el **nodo** (*node*) o la central, cada **puerto PON** (*PON port*, la salida de la OLT que alimenta una red pasiva) se une con un cordón de fibra (*patch cord*) al **ODF** (*Optical Distribution Frame*, repartidor óptico). Es el panel donde también llegan los cables de la calle, y permite decidir qué puerto alimenta qué zona con solo mover un cordón.
- El **cable troncal o de alimentación** (*feeder cable*) es el más grueso: decenas o cientos de fibras que salen del nodo por **ductos** (*ducts*, tubos enterrados) o por postes.
- El gabinete recibe el troncal y guarda el primer splitter. De él cuelga un sector entero del barrio.

**Lo que se construye cuadra por cuadra.**

- El **cable de distribución** (*distribution cable*) es más delgado y pasa frente a las casas, de caja en caja.
- La caja NAP, que también se llama caja terminal o **CTO** (caja terminal óptica), guarda el segundo splitter y ofrece puertos con conector listos para enchufar clientes. Según la calle, cuelga de un poste, se atornilla a una pared o se esconde bajo la acera en una **cámara** (*handhole*, un registro subterráneo).

**Lo que se construye el día de la instalación.**

- La **acometida**: un cable fino que une un puerto de la caja NAP con la casa.
- La **roseta** (*optical wall outlet*): la cajita de pared donde termina la acometida. De ahí, un cordón corto llega a la **ONT**.

*Diagrama: **El recorrido de la luz, por etapas de obra.** De arriba hacia abajo: el nodo, con la OLT y el ODF; la franja de lo que se construye una vez por zona (el cable troncal y el gabinete con su splitter 1:4); la de lo que se construye cuadra por cuadra (cuatro cables de distribución, uno por cada salida del gabinete, hasta cuatro cajas NAP con un splitter 1:16 cada una); y la de lo que se hace el día de la instalación (la acometida, la roseta y la ONT de una casa). Solo el nodo y la casa llevan electricidad; todo lo que hay entre ellos es vidrio.* ([ver el diagrama](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html#17-diagrama-4))

Ordenar así el recorrido explica el negocio. Lo de la primera franja se paga antes de tener un solo cliente; lo de la segunda, a medida que se abren calles; y lo de la tercera, solo cuando alguien compra el servicio. Así el operador gasta lo grande antes de vender, pero lo último y más caro por casa, solo cuando ya hay un cliente.

## Empalmes, conectores y su cuidado

Las fibras no vienen en una sola pieza de la central a la casa. Hay que unirlas, y hay dos maneras:

- **Empalme por fusión** (*fusion splice*). Una máquina alinea las dos puntas con cámaras microscópicas y las suelda con un arco eléctrico. Queda una unión casi perfecta, que pierde entre 0,02 y 0,1 dB. Es permanente y se protege dentro de una caja de empalme o una bandeja (*splice tray*).
- **Conector** (*connector*). Dos puntas pulidas que se enfrentan dentro de un adaptador y se pueden enchufar y desenchufar. Pierde más, entre 0,2 y 0,5 dB, pero permite cambiar conexiones sin herramientas. En las redes PON el más común es el **SC/APC**: un conector de tipo **SC** (*Subscriber Connector*, conector de abonado, de cuerpo cuadrado que encaja a presión) con pulido **APC** (*Angled Physical Contact*, contacto físico en ángulo), de color verde, cuya punta está pulida en ángulo para que la luz reflejada no vuelva al láser.

Un conector es el punto más débil de la red, por una razón de escala: el núcleo de la fibra mide 9 micras y una mota de polvo puede medir lo mismo. Una huella digital, una partícula o un rayón en la punta tapan parte del núcleo y se comen varios decibeles. Peor aún, al conectarlo sucio, la suciedad puede quedar incrustada y rayar también el conector del otro lado.

Por eso la regla de oro de los técnicos es **inspeccionar y limpiar siempre antes de conectar**: un microscopio de fibra (*fiber inspection scope*) para mirar la punta, un limpiador de «clic» o paños especiales, y tapas guardapolvo (*dust caps*) en todo conector que quede libre. Cuesta segundos y evita visitas.

## Presupuesto óptico: cuánta luz se pierde y cuánta hace falta

Ahora podemos hacer la cuenta que hace un diseñador de red. Se llama **presupuesto óptico** (*optical power budget*), y responde una pregunta: ¿la luz que sale de la OLT llega a la ONT con fuerza suficiente?

La potencia de la luz se mide en **dBm** (*decibel-milliwatts*, decibeles referidos a un milivatio): 0 dBm es un milivatio, y cada 10 dB menos es diez veces menos luz. Un láser de OLT emite unos +3 dBm. Una ONT funciona bien recibiendo entre unos −8 y −27 dBm; por debajo de −27 empieza a perder datos, y por encima de −8 la luz es tan fuerte que la deslumbra.

El fabricante garantiza una **clase óptica** (*optical class*), que es cuánta pérdida total soporta el enlace. En GPON las más usadas son la clase **B+**, de 28 dB, y la **C+**, de 32 dB. El diseñador suma todo lo que se pierde en el camino y lo compara con esa cifra. Por ejemplo, para una casa a 4 kilómetros del nodo:

| Elemento | Cuenta | Pérdida |
|---|---|---|
| Fibra | 4 km × 0,35 dB/km | 1,4 dB |
| Splitter del gabinete | 1:4 | 7,3 dB |
| Splitter de la caja NAP | 1:16 | 13,5 dB |
| Conectores | 5 × 0,4 dB | 2,0 dB |
| Empalmes | 8 × 0,1 dB | 0,8 dB |
| **Total** |  | **25,0 dB** |

Con clase B+ quedan 3,0 dB de **margen** (*margin*). La práctica recomienda dejar al menos 3 dB para lo que viene: conectores que envejecen, una reparación con dos empalmes nuevos, una curva en una acometida. Este diseño queda justo en el límite: cualquier imprevisto se come el margen. Con óptica C+ el margen sería de 7,0 dB, y con una casa a 2 kilómetros más cerca casi no cambiaría nada: en PON, lo que más pesa no es la distancia, sino los splitters.

### Práctica (en el navegador): Arma tu propio presupuesto óptico en una hoja de cálculo

Copia la tabla del ejemplo en una hoja de cálculo y conviértela en una calculadora que puedas mover.

1. Pon cada elemento en una fila: los kilómetros de fibra por 0,35 dB/km, la pérdida de cada splitter, la cantidad de conectores por 0,4 dB y la de empalmes por 0,1 dB. Suma las pérdidas con `=SUMA(...)` (`=SUM(...)` si tu hoja está en inglés).
2. Agrega una celda con la potencia del láser de la OLT (+3 dBm) y otra con la luz que llega a la ONT: la potencia menos la pérdida total.
3. Agrega el margen: la clase óptica (28 dB para B+, 32 dB para C+) menos la pérdida total.
4. Ahora juega: lleva la casa a 10 km, cambia los splitters por 1:8 y 1:8 o por un solo 1:32, o suma 1,5 dB por un conector sucio.

**Qué observar:** con el ejemplo del texto llegan −22,0 dBm a la ONT y quedan 3,0 dB de margen con B+. Verás que alejar la casa varios kilómetros cambia poco, y que un splitter más grande o un conector sucio se comen el margen enseguida. Si la luz que llega baja de −27 dBm, la ONT empieza a perder datos: es el «−29» del que hablan los técnicos.

> **Laboratorio interactivo: Presupuesto óptico**
>
> Mueve la distancia, elige los splitters, cuenta conectores y empalmes y elige la clase óptica. Mira cuánta luz llega a la ONT, cuánto margen queda y si el enlace funciona. Prueba a ensuciar un conector sumando 1,5 dB de pérdida.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html#17-lab-2

## Cómo se encuentra una falla en la fibra: medidor de potencia y OTDR

Cuando un cliente se queda sin servicio y la OLT dice que su ONT no responde, alguien tiene que averiguar dónde se perdió la luz. Hay dos instrumentos básicos.

El **medidor de potencia** (*power meter*) se conecta en un punto de la red y dice cuánta luz llega ahí, en dBm. Es como un termómetro: rápido y barato. El técnico mide en la roseta, luego en la caja NAP y luego en el gabinete, y donde la luz «aparece» sabe que el problema está entre ese punto y el anterior. Muchas OLT también informan la potencia que recibe cada ONT, así que desde la oficina se puede ver si un cliente está en −19 dBm (bien) o en −29 (mal) sin salir a la calle.

El **OTDR** (*Optical Time-Domain Reflectometer*, reflectómetro óptico en el dominio del tiempo) es un radar para la fibra. Manda pulsos cortos de luz y escucha el eco: el vidrio devuelve siempre un poquito de luz mientras la fibra sigue, y devuelve un destello fuerte en cada conector, en cada corte y al final. Como la luz viaja en el vidrio a unos 200.000 kilómetros por segundo, el OTDR convierte el tiempo que tarda cada eco en distancia.

El resultado es una **traza** (*trace*): una línea que baja despacio con los kilómetros, porque la fibra pierde un poco a lo largo, y que tiene marcas en cada **evento** (*event*):

- un **escalón** sin pico es un empalme (si el escalón es grande, el empalme está mal o la fibra tiene una curva demasiado cerrada en ese punto);
- un **pico con escalón** es un conector (si el escalón es grande, está sucio o dañado);
- un **escalón muy grande** es un splitter (el mapa de la red dice si ahí hay uno);
- un **pico y caída al ruido** es el final de la fibra o un corte.

Con la traza en la mano, el técnico sabe que el problema está, por ejemplo, a 2,4 kilómetros del nodo, y con el mapa de la red sabe en qué poste buscarlo. El capítulo 45 cuenta cómo esa búsqueda se convierte en un proceso cuando se corta un cable troncal.

*Diagrama: **Cómo se encuentra un corte, paso a paso.** Cada flecha es un aviso, una orden o una medición, y el tiempo corre hacia abajo. ① La OLT avisa al NOC que todas las ONT de una caja dejaron de responder. ② El NOC manda a un técnico, con un dato útil: las otras cajas del mismo gabinete están bien. ③ ④ ⑤ El técnico mide con el medidor de potencia en la roseta, en la caja y en el gabinete, hasta que la luz «aparece»: la falla está en el cable entre el gabinete y la caja. ⑥ ⑦ Desde el gabinete conecta el OTDR, cuya traza cae al ruido a 1,2 km. ⑧ Con el mapa de la red ubica el poste y empalma la fibra, y ⑨ la OLT ve volver las ONT. A la derecha, las fases y el instrumento de cada una.* ([ver el diagrama](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html#17-diagrama-8))

> **Laboratorio interactivo: Leer una traza de OTDR**
>
> Elige un caso y mira la traza: distancia en el eje horizontal y luz que vuelve en el vertical. Toca o elige con las flechas el punto donde crees que está la falla y comprueba si acertaste.
>
> Cómo leerla: la línea baja despacio porque la fibra pierde un poco por kilómetro. Un escalón sin pico es un empalme; un pico con escalón, un conector; un escalón muy grande, un splitter; un pico seguido de ruido, el final de la fibra o un corte. Puedes tocar la traza para mover el cursor.
>
> Se usa en la página: https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html#17-lab-5

## Construir la red: postes, ductos y costo por casa pasada

El vidrio es barato. Lo caro es ponerlo en la calle. En una red FTTH, la mayor parte de la inversión se va en **obra civil** (*civil works*) **y mano de obra**: alquilar o instalar postes, abrir zanjas, tender ductos, pedir permisos, tender cable, empalmar y probar.

Hay dos formas principales de construir:

- **Aérea** (*aerial*), colgando el cable de postes existentes, propios o alquilados a la empresa eléctrica o a otro operador. Es más rápida y barata, pero queda expuesta a choques de vehículos, ramas, tormentas y robos.
- **Subterránea** (*underground*), por ductos y cámaras bajo la acera. Puede costar varias veces más por metro y tarda más en permisos, pero el cable queda protegido y la ciudad lo prefiere en zonas céntricas.

Para medir la inversión, la industria usa dos cifras:

- **Costo por casa pasada** (*cost per home passed*): cuánto cuesta dejar la fibra frente a una casa, con una caja NAP cerca, aunque esa casa todavía no compre. Es la inversión de construir la zona.
- **Costo por casa conectada** (*cost per home connected*): lo que cuesta, además, la acometida, la ONT y la instalación cuando la casa se vuelve cliente.

La relación entre las dos es la **penetración** (*penetration* o *take rate*): qué porcentaje de las casas pasadas termina siendo cliente. Una zona con muchas casas pasadas y pocos clientes tiene la red construida pero no la paga. Por eso la parte 5 dedica un capítulo entero a cómo se decide dónde construir y la parte 6 explica cómo esa cifra pesa en el negocio.

### Práctica (en el navegador): Mide una calle y calcula un costo por casa pasada de juguete

Abre [OpenStreetMap](https://www.openstreetmap.org/), el mapa libre y colaborativo, y busca una calle de tu barrio o de uno que conozcas.

1. Haz clic derecho en un extremo de la calle y elige «Indicaciones desde aquí»; luego clic derecho en el otro extremo y elige «Indicaciones hasta aquí». Elige ir a pie y anota la distancia que muestra.
2. Cuenta cuántas casas o edificios hay a los dos lados de esa calle (en un edificio, cuenta los apartamentos aproximados).
3. En una hoja de cálculo, inventa un costo por metro para la red aérea (por ejemplo, 10 unidades de moneda) y otro para la subterránea (por ejemplo, 50). Multiplica por los metros y divide entre las casas: ese es tu costo por casa pasada.

**Qué observar:** la misma calle cuesta varias veces más por ducto que por poste, y una calle con edificios reparte el costo entre muchas más casas que una de casas sueltas. Por eso las zonas densas suelen construirse primero. Los precios son inventados: lo que importa es la proporción.

> **Así lo hace un operador.** Un operador FTTH de la región que entra a una ciudad nueva rara vez elige una sola topología: las mezcla según el lugar. En los edificios pone un divisor grande en el cuarto de equipos del sótano, porque la fibra hasta cada apartamento es corta. En los barrios de casas usa dos niveles de divisores y, al principio, instala solo las cajas de las calles donde ya vendió; las salidas libres del gabinete quedan reservadas para crecer sin tocar a los clientes ya conectados. En las carreteras de las afueras, con casas cada cientos de metros, tiende una sola fibra con derivaciones desbalanceadas. Y antes de construir cada zona, el diseñador hace el presupuesto óptico de la casa más lejana: si no queda margen, cambia la combinación de divisores, no la fibra.

> **En la práctica.** Cuando un técnico dice que un cliente «tiene −29 de potencia», está hablando de cuánta luz recibe su ONT en dBm: está por debajo de lo que el equipo tolera, y el servicio se corta o va con errores. Las causas más comunes son pocas y conocidas: un conector sucio o mal insertado en la roseta o en la caja NAP, una acometida doblada o aplastada, un empalme defectuoso o un splitter dañado. Si se cae un cliente solo, el problema suele estar en su acometida o su conector; si se caen todos los de una caja, en la caja o antes; si se cae un puerto entero, en el cable troncal o en la central. Saber esto permite a atención al cliente, al **NOC** (*Network Operations Center*, centro de operaciones de red) y a quien agenda visitas mandar a la persona correcta al lugar correcto.

### Pruébate

- **¿Por qué la luz no se escapa de la fibra aunque haga curvas?**
  Respuesta: Porque el núcleo y el revestimiento tienen índices de refracción distintos y la luz que choca con el borde en ángulo rasante rebota hacia adentro (reflexión total interna). Solo se escapa si la curva es demasiado cerrada.
- **¿Por qué los operadores usan fibra monomodo y no multimodo?**
  Respuesta: Porque su núcleo de unas 9 micras deja un solo camino a la luz y el pulso llega limpio a decenas de kilómetros; la multimodo solo sirve para unos cientos de metros.
- **¿Qué quiere decir que la red de distribución es «pasiva»?**
  Respuesta: Que entre la OLT y la ONT no hay ningún equipo con electricidad: solo fibra, splitters, conectores y empalmes.
- **Un 1:4 y un 1:16 en cascada, ¿gastan más o menos luz que un solo 1:64?**
  Respuesta: Casi lo mismo: unos 21 dB los dos juntos contra unos 20,4 dB el 1:64. Lo que cambia es dónde se ubican y cuánta fibra hace falta.
- **Un cliente tiene −29 dBm y el resto de su caja NAP está bien. ¿Dónde buscarías primero?**
  Respuesta: En su tramo propio: el conector de la caja NAP, la acometida y la roseta. Si el resto de la caja está bien, la luz llega hasta ahí.
- **¿Qué indica en una traza de OTDR un escalón grande sin pico?**
  Respuesta: Un empalme por fusión defectuoso o una curva cerrada en ese punto de la fibra; o un splitter, si el mapa de la red ubica uno ahí.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿De dónde viene la pérdida de unos 0,35 dB por kilómetro de la fibra, y por qué a 1.550 nm se pierde menos luz que a 1.310 nm?
   Pista: busca «atenuación en fibra óptica» y «dispersión de Rayleigh».
2. ¿Qué significan las subcategorías de la fibra G.657 (A1, A2, B3) y qué radio de curvatura tolera cada una?
3. ¿Qué es la pérdida de retorno (*return loss*) y cuánto vale en un conector UPC y en uno APC?
   Pista: busca «return loss UPC APC».
4. ¿Qué clases ópticas existen además de B+ y C+, por ejemplo para XGS-PON, y cuánta pérdida admite cada una?
   Pista: busca «clases ópticas N1 N2 E1 XGS-PON».
5. ¿Por qué un láser invisible de pocos milivatios puede dañar el ojo? ¿Qué son las clases de seguridad láser?
   Pista: busca «norma IEC 60825».
6. ¿Qué es la «zona muerta» (*dead zone*) de un OTDR y por qué le cuesta ver dos eventos muy juntos?

### Para saber más

- [GPON: la red óptica pasiva, el curso que lo lleva a fondo](https://aaramirez.github.io/gpon/temario.html) · curso
- [Fibra óptica (Wikipedia)](https://es.wikipedia.org/wiki/Fibra_%C3%B3ptica) · lectura
- [Red óptica pasiva (Wikipedia)](https://es.wikipedia.org/wiki/Red_%C3%B3ptica_pasiva) · lectura
- [OTDR, el radar de la fibra (Wikipedia)](https://es.wikipedia.org/wiki/OTDR) · lectura
- [Recomendación UIT-T G.652: características de la fibra monomodo](https://www.itu.int/rec/T-REC-G.652/es) · lectura
