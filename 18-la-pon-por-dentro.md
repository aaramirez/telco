---
titulo: "La PON por dentro: arquitectura y variantes"
curso: "Cómo funciona un telco"
posicion: "Capítulo 18 de 49"
url: https://aaramirez.github.io/telco/18-la-pon-por-dentro.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La PON por dentro: arquitectura y variantes

*Una red óptica pasiva (PON) es un sistema de tres partes (la OLT en la central, la red de distribución pasiva y una ONT en cada casa) que comparte una fibra entre muchos clientes: la bajada llega a todos y cada ONT se queda con lo suyo, y la subida se ordena por turnos que reparte la OLT; las variantes (EPON, GPON, XGS-PON, NG-PON2, 25G y 50G-PON) cambian la velocidad, las longitudes de onda y el estándar, pero mantienen la idea.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/18-la-pon-por-dentro.html.

En el capítulo anterior seguimos la fibra por la calle: el vidrio, los **splitters** (divisores ópticos), las cajas y la luz que se pierde en cada tramo. Ahora toca ver quién habla por esa fibra y con qué reglas, para que decenas de casas compartan un mismo hilo de vidrio sin pisarse. Esas reglas tienen un nombre: **PON** (*Passive Optical Network*, red óptica pasiva), la tecnología detrás de casi toda la fibra hasta el hogar y de frases comerciales como «somos GPON» o «ya tenemos XGS-PON». Las dos siglas nombran variantes de PON que este capítulo explica: **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits) y **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits).

> **Imagínalo así.** Un salón de clases: el profesor (el equipo de la central) habla a todos a la vez y cada alumno (el equipo de cada casa) solo anota lo que lleva su nombre; para hablar, los alumnos levantan la mano y el profesor les da turnos según cuánto tienen que decir; las nuevas variantes son salones más rápidos o varios salones que comparten el mismo pasillo usando colores de luz distintos.

*Diagrama: **Dónde estamos.** Este capítulo se queda en el tramo entre el equipo de fibra de la casa y el de la central, pasando por los splitters. Trabaja en las dos capas de abajo: la **capa física** (*physical layer*), que mueve la luz, y la **capa de enlace** (*data link layer*), que decide quién transmite y cuándo.* ([ver el diagrama](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-1))

## Punto a punto frente a punto a multipunto: por qué compartir la fibra

Hay dos maneras de llevar fibra a mil casas. La primera es tender mil fibras desde la central, una por casa, cada una con su propio **puerto** (*port*), la boca donde se conecta la fibra, en un equipo de la central. Es la red **punto a punto** (*point-to-point*): toda la capacidad para cada cliente, pero cara en fibra, en ductos y en puertos.

La segunda es tender pocas fibras y dividirlas por el camino. Una fibra sale de un puerto de la central, llega a un splitter que la parte en 8, cada rama llega a otro splitter que la vuelve a partir en 8, y así un solo puerto atiende hasta 64 casas. Es la red **punto a multipunto** (*point-to-multipoint*), y la PON es exactamente eso.

El precio de compartir es que los clientes de un puerto se reparten su capacidad, y que hacen falta reglas: la luz que baja llega a todos, y la que sube tiene que ordenarse para que dos casas no hablen a la vez.

## Variantes FTTx: hasta la casa, el edificio, la esquina o el punto de distribución

La fibra no siempre llega hasta la sala del cliente. La industria usa la sigla **FTTx** (*fiber to the x*, «fibra hasta x») para decir hasta dónde llega el vidrio y desde dónde sigue otro medio:

- **FTTH** (*fiber to the home*, fibra hasta la casa): la fibra entra a la vivienda y termina en la ONT. Es el caso de este libro.
- **FTTB** (*fiber to the building*, fibra hasta el edificio): la fibra llega al cuarto de equipos de un edificio, y de ahí a cada apartamento se sigue por el cableado de cobre o de red que ya existe.
- **FTTC** (*fiber to the curb* o *to the cabinet*, fibra hasta la esquina o el gabinete): la fibra llega a un gabinete en la calle y los últimos cientos de metros van por el par de cobre telefónico, con tecnología **VDSL** (*Very-high-bit-rate Digital Subscriber Line*, línea digital de abonado de muy alta velocidad).
- **FTTdp** (*fiber to the distribution point*, fibra hasta el punto de distribución): la fibra llega muy cerca, a una caja en el poste o en la fachada, y el último tramo, de pocas decenas de metros, va por cobre con tecnología **G.fast**, una norma internacional para cobre de muy corto alcance.

Cuanto más largo el tramo de cobre, menos velocidad llega. La PON es la misma; cambia dónde termina.

*Diagrama: **Hasta dónde llega la fibra.** Cada fila es una variante FTTx. La línea naranja gruesa es la fibra y la línea gris, el cobre. Cuanto más corto es el tramo de cobre al final, más velocidad llega a la casa. En FTTH no hay cobre: la fibra entra hasta la ONT.* ([ver el diagrama](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-8))

## Las tres piezas: OLT, ODN y ONT/ONU

Toda PON tiene tres partes:

- **La OLT** (*Optical Line Terminal*, terminal de línea óptica) vive en la central o en un nodo. Es el profesor del salón: tiene tarjetas con varios puertos PON, cada puerto emite la luz de bajada para su grupo de casas y escucha la luz de subida. Por el otro lado se conecta con la red del operador.
- **La ODN** (*Optical Distribution Network*, red de distribución óptica) es todo lo que hay en el medio: fibra, splitters, conectores, empalmes y cajas. No tiene electricidad. Es el capítulo 17 entero.
- **La ONT** (*Optical Network Terminal*, terminal de red óptica) es el equipo que el técnico instala en la casa. Cuando el terminal atiende a varios clientes a la vez, como en un edificio, el estándar lo llama **ONU** (*Optical Network Unit*, unidad de red óptica). En la práctica muchos usan las dos palabras como sinónimos.

Solo la OLT y la ONT usan electricidad; entre ellas todo es vidrio, y por eso la red se llama pasiva.

*Diagrama: **La arquitectura de una PON.** La OLT en la central, la red pasiva en la calle (fibra y dos niveles de splitters) y una ONT en cada casa. Debajo, las dos flechas de luz: la de bajada, continua, en un color (1490 nanómetros, nm, en GPON) que llega a todas las casas; la de subida, punteada, en otro color (1310 nm), por la que cada ONT habla en su turno. Por la misma fibra viajan los dos sentidos a la vez.* ([ver el diagrama](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-2))

## Colores de luz: una longitud de onda para bajar y otra para subir

Una sola fibra lleva la bajada y la subida al mismo tiempo usando **dos colores de luz** distintos. Es luz infrarroja, invisible, y cada color se identifica por su **longitud de onda** (*wavelength*), la distancia entre dos crestas de la onda de luz, medida en nanómetros: millonésimas de milímetro.

En GPON, la variante más instalada en la región, la bajada usa luz de 1490 nm y la subida, luz de 1310 nm. No se mezclan, igual que dos emisoras de radio comparten el aire con frecuencias distintas; en cada extremo un filtro óptico los separa. Algunas redes suman un tercer color, 1550 nm, para televisión analógica, y cada generación nueva de PON usa sus propios colores: esa es la clave para que convivan en la misma fibra.

## Bajada por difusión y cifrado: cada ONT solo lee lo suyo

El splitter no tiene inteligencia: copia la luz que le llega en todas sus salidas. Así que todo lo que la OLT manda hacia un puerto **llega a todas las ONT** de ese puerto. A esto se le llama **difusión** (*broadcast*).

Cada pedazo de información viaja marcado con el identificador de su destino. Cada ONT mira las marcas, se queda con lo que lleva su identificador y descarta el resto, como el alumno que solo anota lo que lleva su nombre.

¿Y si una ONT manipulada intenta leer lo que no es suyo? Para eso la bajada va **cifrada** (*encrypted*), es decir, codificada para que solo la lea quien tiene la clave: la OLT y cada ONT acuerdan una clave propia (en GPON se usa el algoritmo **AES**, *Advanced Encryption Standard*, estándar de cifrado avanzado), y el tráfico de cada cliente se cifra con la suya. Una ONT vecina recibe la luz, pero solo ve datos ininteligibles.

## Subida por turnos (TDMA)

La subida es el problema difícil. Si dos ONT encendieran su láser al mismo tiempo, sus señales llegarían juntas al splitter, se sumarían y la OLT recibiría un ruido imposible de separar. Es como si dos alumnos hablaran a la vez: el profesor no entiende a ninguno.

La solución es hablar por turnos. La OLT divide el tiempo de subida en tramos muy cortos y le dice a cada ONT exactamente cuándo puede transmitir y durante cuánto. A esa técnica se le llama **TDMA** (*Time Division Multiple Access*, acceso múltiple por división de tiempo). En GPON, el calendario de turnos se renueva 8.000 veces por segundo: cada 125 microsegundos la OLT publica en la bajada un mapa que dice «ONT 1, del instante tal al tal; ONT 2, del tal al tal».

Fuera de su turno, el láser de cada ONT está apagado: la subida viaja en **ráfagas** (*bursts*), y el receptor de la OLT se ajusta en nanosegundos a cada una.

*Diagrama: **Bajada para todos, subida por turnos.** Arriba, la OLT manda los **paquetes** (*packets*, los bloques en que viaja la información) de las tres casas por la misma fibra; el splitter los copia a todas y cada ONT se queda solo con el que lleva su número (en verde) y descarta los demás (atenuados). Abajo, cada ONT transmite en el hueco que le asignó la OLT: sus ráfagas llegan en fila al splitter, sin chocar.* ([ver el diagrama](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-9))

## Medir la distancia de cada ONT (ranging)

Hay un detalle que complica los turnos: no todas las casas están a la misma distancia. La luz tarda unos 5 microsegundos en recorrer un kilómetro de fibra. Una casa a 2 km y otra a 18 km tienen una diferencia de 80 microsegundos solo de ida, y de 160 de ida y vuelta: más que un ciclo entero de turnos. Si la OLT le dijera a las dos «transmite ahora», las ráfagas llegarían desordenadas y podrían chocar.

Por eso, cuando una ONT se conecta, la OLT **mide su distancia**. A esa medición se le llama **ranging** (medición de distancia): la OLT le pide a la ONT que responda, mide cuánto tarda la respuesta y le asigna un **retardo de compensación** (*equalization delay*). Las ONT cercanas esperan un poco más antes de transmitir, y las lejanas, un poco menos. El resultado es que, para la OLT, todas parecen estar a la misma distancia virtual.

GPON admite hasta 20 km de diferencia entre la ONT más cercana y la más lejana de un puerto.

### Práctica (en el navegador): Calcula cuánto tarda la luz en llegar a cada casa

Abre una hoja de cálculo (Google Sheets, Excel en línea o LibreOffice Calc) y repite la cuenta del ranging con varias distancias.

1. En la columna A, de A1 a A6, escribe distancias en kilómetros: 0,5; 2; 5; 10; 18 y 20.
2. En B1 escribe `=A1*5` para el tiempo de ida en microsegundos (unos 5 µs por kilómetro de fibra) y en C1, `=B1*2` para la ida y vuelta. Cópialas hacia abajo.
3. En D1 escribe `=C1/125` para ver cuántos ciclos de turnos de GPON (125 µs cada uno) dura ese viaje.
4. Resta la ida y vuelta de la casa más cercana a la de la más lejana.

**Qué observar:** la ida y vuelta va de 5 µs a 0,5 km hasta 200 µs a 20 km, más de un ciclo y medio de turnos. Sin ranging, la ráfaga de la casa lejana llegaría a la OLT en el turno de otra. Con el retardo de compensación, las cercanas esperan más y las lejanas menos, hasta que todas parecen estar a la misma distancia que la más lejana.

## Repartir los turnos según la demanda (DBA)

Repartir la subida en partes iguales sería un desperdicio: mientras una casa sube un video, otras diez no transmiten nada, y sus turnos quedarían vacíos.

Por eso la OLT usa **DBA** (*Dynamic Bandwidth Allocation*, asignación dinámica de ancho de banda): cada ONT le informa cuántos datos tiene esperando en su **cola** (*queue*), la fila de datos pendientes de enviar, y la OLT reparte los turnos del siguiente ciclo según esos pedidos. A quien tiene mucho que decir le da turnos largos; a quien no tiene nada, apenas un turno mínimo para que pueda avisar si algo cambia.

El reparto no es a ciegas. Cada servicio tiene un contrato: la voz recibe un turno fijo siempre, aunque no lo use, porque no tolera esperas; el Internet residencial recibe un mínimo garantizado y compite por el resto con los vecinos. El laboratorio muestra la diferencia entre repartir en partes iguales y repartir según la demanda.

*Diagrama: **El reparto de turnos, ciclo a ciclo.** Tres participantes: dos ONT del mismo puerto y la OLT; el tiempo corre hacia abajo. En cada ciclo, la OLT publica en la bajada el **mapa de turnos** (en la norma GPON, *BWmap*, *bandwidth map*, mapa de ancho de banda), que llega a las dos ONT (el punto sobre la línea de B). Cada ONT transmite en su turno y agrega un **informe de cola** (*DBRu*, *Dynamic Bandwidth Report upstream*, informe dinámico de ancho de banda de subida): cuántos **kilobytes** (KB, miles de bytes) tiene esperando. La ONT A, que sube un video, pide mucho; la B, casi nada. Con esos informes, la OLT calcula el ciclo siguiente en el orden del recuadro y publica un mapa nuevo. En la práctica el cambio puede tardar uno o dos ciclos en aplicarse, pero la idea es esta: informar, calcular y publicar, miles de veces por segundo.* ([ver el diagrama](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-12))

> **Laboratorio interactivo: Turnos en la subida**
>
> Mueve cuánto quiere subir cada casa y cambia la forma de repartir. La barra es un ciclo de subida del puerto: cada color es el tiempo que le toca a una ONT; el gris medio es turno asignado que nadie usa, y el claro, tiempo libre que nadie pidió.
>
> Se usa en la página: https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-lab-4

## Cómo se activa una ONT: número de serie, ranging, registro y configuración

Cuando el técnico enciende una ONT nueva, empieza una conversación de unos segundos con la OLT por dos canales de control que viajan dentro de la PON:

- **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física) es el canal de los mensajes básicos: «¿hay alguien nuevo?», «este es tu número», «a qué distancia estás».
- **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT) es el canal de la configuración fina: qué servicios tiene la ONT, por qué canales viaja cada uno y con qué velocidad. Está definido en la norma G.988 de la **ITU-T** (*International Telecommunication Union – Telecommunication Standardization Sector*), el sector de normas de la Unión Internacional de Telecomunicaciones, y el capítulo 28 lo explica en detalle.

La conversación sigue este orden:

1. La ONT se sincroniza con la luz de bajada y espera, en silencio.
2. La OLT abre una «ventana de silencio» en la subida y pregunta: «¿hay ONT nuevas?».
3. La ONT responde con su **número de serie** (*serial number*), un código único grabado de fábrica.
4. La OLT le asigna un **identificador** corto (ONU-ID, *ONU identifier*, identificador de ONU) para el resto de la conversación.
5. La OLT mide la distancia (ranging) y le manda el retardo de compensación.
6. La OLT revisa si ese número de serie está en su lista de ONT autorizadas. Si no está, la ONT queda en espera como «no autorizada».
7. Si está, la OLT abre el canal OMCI y le envía la configuración: los canales de cada servicio, las **VLAN** (*Virtual Local Area Network*, red de área local virtual), que separan el tráfico de cada servicio, y los perfiles de velocidad.
8. La ONT queda **operativa** y la luz de su panel deja de parpadear.

*Diagrama: **Activación de una ONT, paso a paso.** El tiempo corre hacia abajo. Primero la búsqueda (la OLT pregunta por equipos nuevos y la ONT responde con su número de serie); luego el registro (identificador y medición de la distancia); luego la autorización contra la lista de la OLT; y al final la configuración por OMCI. Todos los mensajes van en verde porque viajan dentro de la PON, en la capa de enlace, sin usar todavía **direcciones IP** (*Internet Protocol addresses*, direcciones del protocolo de Internet: los números que identifican a cada equipo en Internet); a la derecha, qué canal usa cada fase.* ([ver el diagrama](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-3))

## Canales dentro de la PON: GEM y T-CONT explicados simple

Dentro de una PON, el tráfico de cada casa viaja en canales con nombre propio, dos de los cuales aparecen siempre en los gestores de OLT:

- Un **puerto GEM** (*GEM port*) es un canal lógico para un servicio. La sigla viene de *GPON Encapsulation Method*, el método de encapsulado de GPON, es decir, la forma en que GPON empaqueta los datos para enviarlos. Si una casa tiene Internet, voz y televisión, tendrá normalmente un puerto GEM para cada uno. En la bajada, la marca que cada ONT mira para quedarse con lo suyo es justamente el número de puerto GEM.
- Un **T-CONT** (*Transmission Container*, contenedor de transmisión) es un turno de subida con un contrato de velocidad. Es la unidad a la que la OLT le asigna tiempo con el DBA. Uno o varios puertos GEM entran en un T-CONT.

Una imagen sencilla: los puertos GEM son los sobres, uno por servicio; el T-CONT es el turno en la ventanilla del correo, con su prioridad. La voz va en un T-CONT de turno fijo; el Internet, en uno de «lo que quede, con un mínimo garantizado».

*Diagrama: **Puertos GEM y T-CONT dentro de una ONT.** A la izquierda, los servicios de la casa; en el medio, el puerto GEM de cada uno; a la derecha, los T-CONT con su tipo de contrato. La voz va en un T-CONT de turno fijo, la gestión en uno asegurado e Internet y la TV en uno que se ajusta a la demanda. Todos salen por la misma fibra.* ([ver el diagrama](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-10))

## La familia PON: BPON, EPON y 10G-EPON (IEEE) frente a GPON, XG-PON y XGS-PON (ITU-T)

La PON tiene dos familias, nacidas de dos organismos de normas distintos:

- **La familia ITU-T**, de la Unión Internacional de Telecomunicaciones. Empezó con **BPON** (*Broadband PON*, PON de banda ancha) a finales de los años noventa, siguió con **GPON** (2,5 Gbps, gigabits por segundo, de bajada y 1,25 de subida), que es la más instalada en América Latina y Europa, y continuó con **XG-PON** (*10-Gigabit-capable PON*; 10 Gbps de bajada, 2,5 de subida) y **XGS-PON** (10 Gbps simétricos, es decir, iguales en los dos sentidos).
- **La familia IEEE** (*Institute of Electrical and Electronics Engineers*, Instituto de Ingenieros Eléctricos y Electrónicos), el mismo organismo que creó **Ethernet**, la norma de redes locales cableadas IEEE 802.3. Su versión es **EPON** (*Ethernet PON*, PON Ethernet; 1 Gbps simétrico), muy popular en Asia, y luego **10G-EPON**, la EPON de 10 Gbps. EPON usa **tramas** (*frames*, los bloques de datos de la capa de enlace) Ethernet de punta a punta y tiene sus propios nombres: en lugar de T-CONT y puertos GEM habla de enlaces lógicos (**LLID**, *Logical Link Identifier*, identificador de enlace lógico), y el reparto de turnos lo hace con mensajes llamados GATE y REPORT.

Las familias **no son compatibles entre sí**: una ONT GPON no funciona en un puerto EPON, ni en uno XGS-PON, porque habla otra «lengua» y usa otros colores. Migrar de tecnología siempre implica cambiar la ONT.

### Práctica (en el navegador): Busca las normas PON en el sitio de la UIT

La UIT publica sus recomendaciones en línea y las deja descargar gratis. Abre la página de la [G.984.1](https://www.itu.int/rec/T-REC-G.984.1), la primera parte de la norma GPON, y la de la [G.9807.1](https://www.itu.int/rec/T-REC-G.9807.1), la de XGS-PON.

1. En cada página, mira la lista de versiones: cuáles están «en vigor» (*In force*) y cuáles quedaron «reemplazadas» (*Superseded*). La fecha va entre paréntesis, como mes y año: (03/08) es marzo de 2008.
2. Busca la versión más antigua de cada norma y anota su fecha.
3. Abre la versión en vigor y lee el resumen (*Summary*): busca las velocidades y el alcance.

**Qué observar:** la primera versión de GPON es de 2003 y la de XGS-PON, de 2016: más o menos la década por generación que cuenta el capítulo. Verás también enmiendas (*Amendment*) y correcciones años después de la primera versión: una norma instalada en millones de casas sigue viva y se va ajustando.

> **Laboratorio interactivo: Las variantes PON lado a lado**
>
> Filtra por familia y ordena la tabla por año o por velocidad. Marca dos o más variantes y mira en la franja de colores de luz si pueden compartir la misma fibra o si chocan.
>
> Se usa en la página: https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-lab-5

## NG-PON2: varios colores de luz en la misma fibra (TWDM)

Todas las variantes anteriores usan un solo color para bajar y otro para subir. **NG-PON2** (*Next-Generation PON 2*, PON de nueva generación 2; norma ITU-T G.989) cambió la idea: usa **cuatro u ocho pares de colores** en la misma fibra, cada par con 10 Gbps. A esa combinación de turnos (**TDM**, *Time Division Multiplexing*, multiplexación por división de tiempo) y colores (**WDM**, *Wavelength Division Multiplexing*, multiplexación por división de longitud de onda) se le llama **TWDM** (*Time and Wavelength Division Multiplexing*, multiplexación por división de tiempo y de longitud de onda).

Son varios salones en el mismo pasillo, cada uno con su color. La ONT tiene un láser **sintonizable** (*tunable*), capaz de cambiar de color, que puede cambiar de salón sin visita. Esos láseres la hacen cara, así que se usó sobre todo para empresas y antenas móviles, mientras el mercado residencial prefirió XGS-PON.

## 25G-PON y 50G-PON: lo que viene

Cada generación multiplica la velocidad por cuatro o cinco, más o menos cada diez años. Las dos siguientes ya existen:

- **25G-PON**: 25 Gbps de bajada y 10 o 25 de subida. Nació de un acuerdo entre fabricantes y operadores, antes de que hubiera una norma ITU-T, para tener algo listo pronto.
- **50G-PON** (norma ITU-T G.9804): 50 Gbps de bajada y hasta 50 de subida. Es la apuesta de largo plazo de la familia ITU-T.

Las dos usan **colores nuevos** para sumarse a una fibra en servicio. Por ahora su uso es para empresas, antenas **5G** (quinta generación de redes móviles) y zonas muy densas.

## Convivencia: varias generaciones sobre la misma fibra

La gran ventaja de la PON: **la red pasiva no se cambia**. De una generación a otra solo cambia la electrónica de los extremos.

Como cada generación usa sus propios colores, GPON y XGS-PON pueden viajar al mismo tiempo por la misma fibra. En la central se instala un **combinador** (en la jerga, un elemento de coexistencia, *coexistence element*, o filtro WDM) que junta la luz del puerto GPON y la del puerto XGS-PON en una sola fibra. Del lado de la casa, cada ONT tiene un filtro que solo deja pasar los colores de su generación. Algunas OLT modernas traen el combinador integrado en el mismo puerto, con dos láseres: se les llama puertos *combo*.

Así se migra a un cliente sin tocar la calle: se le cambia la ONT, y el resto de los vecinos sigue en GPON como si nada.

*Diagrama: **GPON y XGS-PON en la misma fibra.** En la central, un puerto GPON (colores 1490 y 1310 nm) y uno XGS-PON (1577 y 1270 nm) entran a un combinador que los suma en una sola fibra. Por la calle viajan los cuatro colores juntos. En cada casa, la ONT escucha solo los de su generación: la vieja sigue en GPON y la nueva ya navega en XGS-PON.* ([ver el diagrama](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-7))

## Protección: rutas de respaldo para la PON

Una PON tiene un punto débil: la fibra que va de la OLT al primer splitter, llamada **troncal** o *feeder*. Si una máquina rompe esa fibra, se caen todas las casas del puerto a la vez. Lo mismo pasa si se daña el puerto de la OLT.

Para los clientes que no pueden quedarse sin servicio existen esquemas de **protección**. El más usado duplica el tramo troncal: el primer splitter tiene dos entradas (es un splitter 2:N), cada una conectada por una ruta física distinta a un puerto diferente de la OLT, o incluso a otra OLT en otra central. Uno de los puertos trabaja y el otro espera; si el primero deja de recibir luz, el segundo toma el control en menos de un segundo, y las ONT apenas notan un corte breve.

La norma lo llama «tipo B». Duplicar toda la red hasta la ONT cuesta casi el doble y se reserva para hospitales, bancos o antenas; en lo residencial lo común es no proteger y reparar rápido.

*Diagrama: **Protección de la troncal.** Dos puertos PON, en la misma OLT o en dos centrales, llegan por rutas distintas a un splitter de dos entradas. La línea continua es el camino que trabaja y la punteada, el de respaldo. Si una máquina corta la troncal principal (la equis), el puerto de respaldo toma el servicio y la red de la calle y las casas no cambian.* ([ver el diagrama](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-diagrama-11))

## Cuánta capacidad le toca a cada cliente y cuándo migrar de GPON a XGS-PON

Si un puerto GPON tiene 2,5 Gbps y 64 casas, ¿a cada una le tocan 39 Mbps (megabits por segundo)? No: esa cuenta supone que todas usan el máximo a la vez, y casi nunca pasa. Una película usa pocos megabits; una descarga usa todo, pero por minutos.

Por eso un puerto GPON puede vender planes de 300 o 500 Mbps a decenas de clientes: la capacidad se comparte en el tiempo. A esa práctica se le llama **sobresuscripción** (*oversubscription*) y el capítulo 14 la explica para toda la red. El límite aparece en la **hora pico** (*peak hour*), cuando muchos usan a la vez: si la demanda supera la capacidad útil del puerto (unos 2,3 Gbps en GPON, después de restar lo que ocupan los **encabezados** (*headers*, los datos de control que acompañan a cada bloque) y los turnos), todos los clientes del puerto se vuelven lentos al mismo tiempo.

Hay dos salidas cuando un puerto se llena: **dividir** (pasar la mitad de las casas a otro puerto GPON, si la red de la calle lo permite) o **subir de generación** (pasar a XGS-PON, que tiene cuatro veces más capacidad). Con planes de 1 Gbps o más, GPON se queda corto muy rápido, porque un solo cliente puede llevarse la mitad del puerto.

> **Laboratorio interactivo: ¿Cuántos clientes caben en un puerto?**
>
> Elige la tecnología del puerto y el plan que se vende, y mueve cuántos clientes hay y qué parte de ellos usa el máximo en la hora pico. El medidor muestra qué tan lleno queda el puerto y cuántos clientes caben antes de que se note.
>
> Se usa en la página: https://aaramirez.github.io/telco/18-la-pon-por-dentro.html#18-lab-6

> **Así lo hace un operador.** Un operador FTTH de la región con años de GPON empieza a ver puertos llenos en la hora pico en zonas de edificios, justo donde más vende planes altos. En lugar de reconstruir la red, instala tarjetas XGS-PON en las OLT de esas zonas y un combinador por cada puerto, sin tocar la fibra ni los splitters de la calle. Después migra primero a los clientes que más lo necesitan: los que compran planes de 1 Gbps o más, los clientes empresa y los que se quejan de lentitud en la hora pico. A cada uno se le cambia la ONT en una visita corta. Los demás vecinos siguen en GPON y, al quedar el puerto GPON con menos carga, también navegan mejor.

## Ethernet activo y punto a punto: cuándo no conviene una PON

La PON no es la única forma de usar fibra. En una red de **Ethernet activo** (*active Ethernet*), la fibra de cada cliente llega a un **switch** (conmutador), un equipo con electricidad que reparte el tráfico entre sus puertos, en la central o en un gabinete de la calle, y cada cliente tiene su enlace propio, sin compartir. Es la red punto a punto del principio del capítulo.

Conviene cuando el cliente necesita capacidad garantizada y simétrica sin compartir, como una empresa grande, un **centro de datos** (*data center*) o una antena móvil. Para el servicio residencial masivo casi nunca conviene: más fibra, más puertos y energía en la calle. Muchos operadores mezclan: PON para las casas y punto a punto para empresas y antenas.

> **En la práctica.** Un puerto PON tiene un límite de clientes porque todos comparten su capacidad: cuando la hora pico lo llena, se vuelven lentos todos juntos, y la solución es dividir el puerto o migrar a una generación más rápida. «Somos XGS-PON» quiere decir que esa zona tiene puertos de 10 Gbps simétricos, cuatro veces más que GPON, no que cada cliente navegue a 10 Gbps. Y una ONT de una variante no funciona en otra porque habla otro estándar y usa otros colores de luz: al migrar a un cliente siempre hay que cambiarle el equipo.

### Pruébate

- **Si la bajada de una PON llega a todas las casas del puerto, ¿por qué un vecino no puede ver el tráfico de otro?**
  Respuesta: Porque cada ONT descarta lo que no lleva su identificador y, además, el tráfico de cada cliente va cifrado con una clave propia que el vecino no tiene.
- **¿Por qué las ONT no pueden transmitir cuando quieren en la subida?**
  Respuesta: Porque sus señales se sumarían en el splitter y la OLT no podría separarlas. La OLT les asigna turnos (TDMA) y el DBA los reparte según lo que cada una tiene para enviar.
- **¿Para qué sirve el ranging?**
  Respuesta: Para medir cuánto tarda la luz en ir y volver a cada ONT y compensar esa diferencia, de modo que las ráfagas de todas lleguen a la OLT en su turno, sin chocar.
- **Una ONT nueva aparece en la OLT como «no autorizada». ¿Qué paso de la activación falló?**
  Respuesta: La autorización: la ONT respondió con su número de serie, pero ese número no está en la lista de equipos autorizados del puerto.
- **¿Qué hay que cambiar para pasar un cliente de GPON a XGS-PON?**
  Respuesta: La ONT de la casa y, en la central, el puerto de la OLT (más un combinador si conviven las dos). La fibra y los splitters de la calle no se tocan.
- **¿Por qué un puerto GPON con 64 casas puede vender planes de 300 Mbps a todas?**
  Respuesta: Porque no todas usan el máximo a la vez: la capacidad se comparte en el tiempo. El límite aparece en la hora pico, si la demanda simultánea supera la capacidad útil del puerto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el ciclo de turnos de GPON dura justo 125 microsegundos (8.000 veces por segundo)? ¿Qué tiene que ver con la telefonía digital?
   Pista: busca «trama de 125 µs» y «muestreo de la voz a 8 kHz».
2. ¿Por qué se dice que GPON tiene 2,5 Gbps si su velocidad exacta es 2,48832 Gbps?
   Pista: busca «jerarquía digital síncrona SDH STM-16».
3. ¿Por qué en GPON se cifra la bajada y no la subida?
   Pista: busca «GPON cifrado AES bajada subida».
4. ¿Cómo funciona la televisión que viaja en la luz de 1550 nm y por qué no necesita IP?
   Pista: busca «RF overlay GPON».
5. ¿Qué son los esquemas de protección tipo A, tipo C y tipo D, además del tipo B que menciona el capítulo?
6. ¿Qué tipos de T-CONT define GPON (del 1 al 5) y qué contrato de turnos tiene cada uno?
   Pista: busca «T-CONT type 1 fixed assured».

### Para saber más

- [GPON: la red óptica pasiva, el curso que lo lleva a fondo](https://aaramirez.github.io/gpon/temario.html) · curso
- [OLT: la cabecera de la red de fibra, el curso que lo lleva a fondo](https://aaramirez.github.io/olt/temario.html) · curso
- [ONT: el equipo en casa del cliente, el curso que lo lleva a fondo](https://aaramirez.github.io/ont/temario.html) · curso
- [Red óptica pasiva (Wikipedia)](https://es.wikipedia.org/wiki/Red_%C3%B3ptica_pasiva) · lectura
- [GPON (Wikipedia)](https://es.wikipedia.org/wiki/GPON) · lectura
- [Recomendación ITU-T G.9807.1: XGS-PON](https://www.itu.int/rec/T-REC-G.9807.1) · norma
- [Recomendación ITU-T G.9804.1: requisitos de las PON de mayor velocidad](https://www.itu.int/rec/T-REC-G.9804.1) · norma
