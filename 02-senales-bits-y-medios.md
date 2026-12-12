---
titulo: "Señales, bits y medios: cobre, radio y fibra"
curso: "Cómo funciona un telco"
posicion: "Capítulo 02 de 49"
url: https://aaramirez.github.io/telco/02-senales-bits-y-medios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Señales, bits y medios: cobre, radio y fibra

*Toda comunicación es convertir información en ceros y unos y esos ceros y unos en algo físico que viaja (electricidad, ondas de radio o luz), y cada medio tiene límites distintos de distancia, velocidad y ruido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/02-senales-bits-y-medios.html.

En el capítulo anterior seguimos un clic desde el celular hasta un **servidor** (*server*) lejano, la máquina que responde los pedidos. Ahora bajamos al piso de ese viaje: ¿qué es, físicamente, lo que viaja? No viajan letras ni fotos. Viajan **bits** (*binary digits*, dígitos binarios), los unos y ceros con que se escribe toda la información, y los bits tienen que convertirse en algo que se pueda mover: una corriente eléctrica, una onda de radio o un destello de luz.

Ese «algo» y el camino por donde se mueve se llaman **medio** (*medium*, medio de transmisión). Hay tres grandes medios: el cobre, el aire y el vidrio de la fibra. Cada uno tiene su carácter: hasta dónde llega, cuánto aguanta y qué lo molesta. Entenderlos explica por qué los operadores pasaron del cable de teléfono a la fibra, y por qué el **Wi-Fi** de la casa, el nombre comercial de las redes locales inalámbricas que siguen la norma 802.11 del **IEEE** (*Institute of Electrical and Electronics Engineers*, Instituto de Ingenieros Eléctricos y Electrónicos, el organismo que la publica), sigue siendo el tramo más delicado.

> **Imagínalo así.** Hacer señas con una linterna: encendida es 1, apagada es 0. Cuanto más rápido parpadeas, más dices por segundo, hasta que el otro ya no distingue un destello del siguiente. Si hay niebla o el otro está muy lejos, tienes que parpadear más despacio. Todas las redes del mundo luchan con ese mismo dilema.

*Diagrama: **Dónde estamos.** Este capítulo trata solo la capa de abajo, la **capa física** (*physical layer*): cómo se convierten los bits en electricidad, radio o luz. En el viaje del clic, eso es el aire entre el celular y el Wi-Fi, el cable hasta la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo del operador en la casa, y la fibra que va hasta la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo del operador en la central.* ([ver el diagrama](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html#02-diagrama-1))

## Qué es un bit y por qué todo se reduce a bits

Un **bit** es la unidad más pequeña de información: una respuesta de sí o no, un 1 o un 0. Parece poco, pero juntando bits se puede escribir cualquier cosa. Con 8 bits, lo que se llama un **byte** (en español también «octeto»), hay 256 combinaciones posibles, suficientes para todas las letras, números y signos de un teclado. La letra «A», por ejemplo, se escribe `01000001`.

Una foto es una cuadrícula de puntos, y cada punto es un color guardado en unos cuantos bytes. Una canción es una lista de miles de mediciones del sonido por segundo, cada una guardada como un número. Una foto de celular pesa unos 3 megabytes, es decir, unos 24 millones de bits. Todo lo que circula por una red, sea un correo, una llamada o una película, es una larga fila de unos y ceros.

¿Por qué no mandar el sonido o la imagen tal cual, como hacía el teléfono antiguo? Porque una señal así, llamada **analógica** (*analog*), porque imita de manera continua las variaciones del sonido o la luz, se va deformando con la distancia y cada defecto se acumula: al final del camino llega con ruido y no hay forma de saber cómo era el original. Con bits basta que el receptor distinga entre «encendido» y «apagado». Mientras pueda hacerlo, el mensaje llega perfecto, y en el camino se puede **regenerar** (*regenerate*): leer los bits y volver a mandarlos limpios, como nuevos.

La pregunta de este capítulo es entonces: ¿cómo se convierte un 1 o un 0 en algo que viaje? Lo veremos medio por medio. Antes, pruébalo con la linterna: escribe un mensaje, súbele el ruido y la velocidad, y mira qué llega al otro lado.

> **Laboratorio interactivo: La linterna**
>
> Escribe un mensaje corto y mira cómo se convierte en bits. Sube el ruido o la velocidad de la linterna y verás bits que llegan cambiados y letras dañadas. Activa el bit de control para que el receptor detecte algunos errores.
>
> Se usa en la página: https://aaramirez.github.io/telco/02-senales-bits-y-medios.html#02-lab-2

El laboratorio muestra dos ideas que vuelven en todo el libro. La primera: parpadear más rápido manda el mensaje en menos tiempo, pero cada parpadeo es más corto y más fácil de confundir. La segunda: los errores se pueden **detectar** agregando bits de control. Las redes reales usan versiones mucho más potentes de ese **bit de paridad** (*parity bit*), el bit extra que avisa si la cantidad de unos cambió en el camino: detectan casi cualquier error y algunas incluso lo corrigen sin pedir que se repita.

## Ancho de banda y velocidad: megas, gigas y lo que no son

Cuando alguien dice que tiene «300 megas», habla de **300 megabits por segundo** (Mbps, *megabits per second*): la red puede entregarle hasta 300 millones de bits cada segundo. Un **giga** (Gbps, *gigabits per second*, gigabits por segundo) son mil megas.

Ojo con dos confusiones frecuentes:

- **Megabits no son megabytes.** Los planes se venden en megabits (Mb, con «b» minúscula); los archivos se miden en megabytes (MB, con «B» mayúscula). Un byte son 8 bits, así que un plan de 300 Mbps descarga como máximo unos 37 megabytes por segundo. Una película de 3 gigabytes tarda un poco más de un minuto en el mejor caso.
- **Velocidad no es lo mismo que rapidez de respuesta.** La velocidad dice cuántos bits caben por segundo, como el número de carriles de una autopista. La **latencia** (*latency*) dice cuánto tarda un bit en ir y volver, como la distancia entre dos ciudades. Agregar carriles no acorta el viaje. Por eso, como vimos en el capítulo 1, un servidor en otro continente responde lento aunque el plan sea enorme.

También importa la dirección. La **bajada** (*downstream* o *download*) es lo que llega al cliente (ver videos, descargar) y la **subida** (*upstream* o *upload*) es lo que sale (videollamadas, subir fotos a la nube). La fibra suele ofrecer velocidades **simétricas** (*symmetric*), iguales en ambos sentidos; las tecnologías de cobre y muchas de radio dan mucha menos subida que bajada.

¿De dónde sale el límite de velocidad de un medio? En el sentido técnico estricto, **ancho de banda** (*bandwidth*) no son los megas: es el rango de **frecuencias** (*frequencies*) que el medio deja pasar, medido en hercios (Hz, *hertz*). La frecuencia es cuántas veces por segundo oscila una señal. Mientras más ancho es ese rango, más cambios por segundo admite la señal y más bits caben. Un matemático, Claude Shannon, demostró en 1948 que la velocidad máxima de un canal depende de solo dos cosas: ese ancho de frecuencias y cuánto más fuerte es la señal que el ruido. Por eso en el lenguaje diario «ancho de banda» terminó significando «velocidad».

*Diagrama: **El espectro: dónde vive cada medio.** El eje va de las frecuencias bajas a las altas en escala logarítmica, donde cada marca vale mil veces la anterior. El cobre trabaja en las frecuencias bajas, desde la voz hasta cientos de megahercios; la radio, entre los kilohercios de la radio AM (*Amplitude Modulation*, modulación de amplitud) y las decenas de gigahercios de los satélites; la fibra, con luz infrarroja, cerca de 200 terahercios. La ventana de la fibra es tan ancha que caben en ella cientos de veces todas las radios juntas.* ([ver el diagrama](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html#02-diagrama-4))

### Práctica (en el navegador): Mide tu velocidad, tu latencia y la diferencia entre bajada y subida

Abre [speed.cloudflare.com](https://speed.cloudflare.com/) en la computadora o el celular y espera a que termine la prueba (dura menos de un minuto).

1. Anota la **bajada** (*download*), la **subida** (*upload*) y la **latencia** (*latency*) que muestra.
2. Divide la bajada entre 8 para pasarla a megabytes por segundo: ¿cuánto tardaría en descargarse una película de 3 GB?
3. Si puedes, repite la prueba con la computadora conectada por cable de red al **router** (*router*, enrutador), el equipo que reparte la conexión en la casa y emite el Wi-Fi, y compara.

**Qué observar:** si tu plan es de fibra, la subida y la bajada deberían parecerse; si por cable te acercas al plan y por Wi-Fi no, el límite está en los últimos metros de radio, no en la red del operador.

## Cobre: teléfono, DSL y cable de red

El cobre fue el primer medio de las telecomunicaciones. Por un alambre de cobre los bits viajan como **pulsos eléctricos** (*electrical pulses*): cambios de voltaje que recorren el cable casi a la velocidad de la luz. La radio y la fibra hacen lo mismo con otra materia prima: la figura muestra los mismos ocho bits en los tres medios.

*Diagrama: **Un mismo mensaje en tres medios.** Arriba, ocho bits. En el cobre, cada bit es un voltaje alto o bajo; en la radio, una onda que se agranda o se achica; en la fibra, un destello de luz encendido o apagado. En la práctica se usan trucos más elaborados, que meten varios bits en cada cambio de la señal, pero la idea es esta.* ([ver el diagrama](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html#02-diagrama-7))

**El par telefónico.** La línea de teléfono de toda la vida es un **par trenzado** (*twisted pair*) de alambres que va de cada casa a la **central** (*central office*), el edificio del operador donde terminan las líneas. Fue diseñado para la voz, que ocupa apenas las frecuencias de 300 a 3.400 Hz. A fines de los años noventa se descubrió que el mismo par podía llevar frecuencias mucho más altas, por encima de la voz, y así nació el **DSL** (*Digital Subscriber Line*, línea digital de abonado). El **ADSL** (*Asymmetric DSL*, DSL asimétrico, con más bajada que subida) usa frecuencias de hasta 1,1 MHz y el **VDSL2** (*Very-high-bit-rate DSL 2*, DSL de muy alta velocidad, versión 2), hasta 17 o 35 MHz. El problema es que el cobre se «come» las frecuencias altas con la distancia: un cliente a 300 metros de la central podía tener 100 Mbps con VDSL2 y uno a 3 kilómetros, apenas unos pocos con ADSL. La velocidad dependía de dónde vivías.

**El coaxial.** Las empresas de televisión por cable usan un cable con un alambre central rodeado por una malla, el **cable coaxial** (*coaxial cable*), que aguanta frecuencias más altas que el par telefónico. Con la tecnología **DOCSIS** (*Data Over Cable Service Interface Specification*, especificación de interfaz para servicios de datos por cable) también lleva Internet. Lo veremos con las demás tecnologías de acceso en el capítulo 16.

**El cable de red.** Dentro de la casa y de las oficinas, el cobre sigue vivo en el **cable de red** (*network cable*), el que termina en un conector **RJ45** (*Registered Jack 45*), «el de Internet». Tiene cuatro pares trenzados y, según su **categoría** (*category*, abreviada Cat), lleva 1 Gbps (categoría 5e o 6) o 10 Gbps (categoría 6A). Su límite es claro: **100 metros** por tramo. Más allá, la señal llega demasiado débil.

¿Por qué los alambres van trenzados? Porque cada alambre funciona como una pequeña antena que capta ruido eléctrico de motores, lámparas o los cables vecinos. Al trenzar el par, los dos alambres reciben el mismo ruido y el receptor, que mira la diferencia entre ellos, lo cancela. Es un truco simple y muy efectivo, pero no infalible.

## Radio: Wi-Fi, celular y satélite

La radio manda los bits por el aire como **ondas electromagnéticas** (*electromagnetic waves*), la misma familia de la luz pero con frecuencias mucho más bajas. No necesita cable: por eso es el medio de todo lo que se mueve, desde el celular hasta un avión.

Cada servicio usa su porción del **espectro** (*spectrum*), el conjunto de todas las frecuencias de radio:

- **Wi-Fi** usa las bandas de 2,4, 5 y 6 GHz. Son bandas libres: cualquiera puede usarlas sin licencia, siempre que respete límites de potencia. Por eso tu Wi-Fi compite con el de los vecinos.
- **La red celular** (*cellular network*), en sus generaciones **4G** y **5G** (cuarta y quinta generación), usa bandas entre 700 MHz y unos 3,8 GHz, y el 5G también **ondas milimétricas** (*millimeter waves*, mmWave) de 26 GHz o más. Esas bandas son de **uso con licencia** (*licensed spectrum*), exclusivas: el operador paga una licencia al Estado por cada una.
- **El satélite** usa frecuencias de 10 a 30 GHz. Los satélites **geoestacionarios** (*geostationary*, GEO), que giran al mismo ritmo que la Tierra y parecen quietos en el cielo, están a 36.000 km de altura y la señal tarda más de medio segundo en ir y volver; los nuevos de **órbita baja** (*Low Earth Orbit*, LEO) vuelan a unos 550 km y responden mucho más rápido.

La radio tiene una regla de oro: **las frecuencias bajas llegan más lejos y atraviesan mejor las paredes; las altas llevan más bits pero llegan menos lejos.** Por eso el 2,4 GHz del Wi-Fi cubre más casa que el 5 GHz, aunque sea más lento, y por eso las bandas bajas de 700 MHz son las más cotizadas para cubrir zonas rurales con pocas antenas.

La radio tiene además dos debilidades que el cable no tiene. La primera es que el aire es **compartido**: todos los equipos de una misma red Wi-Fi hablan por turnos en el mismo **canal** (*channel*), la franja de frecuencias que comparten, y los de los vecinos interfieren. La segunda es que la señal se **dispersa** en todas direcciones y pierde fuerza muy rápido: a doble distancia llega, como mínimo, cuatro veces más débil, y dentro de una casa bastante menos, porque cada pared, espejo o pecera le quita otro poco.

### Práctica (en la terminal): Descubre en qué banda y canal está tu Wi-Fi

Con la computadora conectada por Wi-Fi, abre una terminal y escribe el comando de tu sistema:

```
# Windows (PowerShell o Símbolo del sistema)
netsh wlan show interfaces

# macOS
system_profiler SPAirPortDataType

# Linux
nmcli dev wifi
```

1. Busca la **banda** (*band*) o frecuencia: 2,4 GHz, 5 GHz o 6 GHz.
2. Busca el **canal** (*channel*) y la **señal** (*signal*), en porcentaje o en dBm (una unidad de potencia de señal).
3. Aléjate dos o tres habitaciones del router, vuelve a ejecutar el comando y compara la señal y la velocidad de conexión.

**Qué observar:** lejos del router la señal y la velocidad bajan, y bajan más rápido en 5 GHz que en 2,4 GHz: es la regla de oro de la radio que acabas de leer.

## Fibra: luz dentro de un vidrio

La **fibra óptica** (*optical fiber*) es un hilo de vidrio muy puro, más delgado que un cabello, por el que viajan **destellos de luz**. La luz no es visible: es infrarroja, con **longitudes de onda** (*wavelengths*), la distancia entre dos crestas de la onda, de 1.310, 1.490 o 1.550 nanómetros, colores que el ojo humano no ve y que el vidrio deja pasar con muy poca pérdida.

Por dentro, la fibra tiene dos vidrios. En el centro va el **núcleo** (*core*), de apenas 9 micras (milésimas de milímetro) en las fibras que usan los operadores. Alrededor va el **revestimiento** (*cladding*), otro vidrio con una composición apenas distinta. Esa diferencia hace que la luz, al tocar el borde del núcleo, rebote hacia adentro en vez de escaparse, como en un tobogán de espejos. El fenómeno se llama **reflexión total interna** (*total internal reflection*) y es el secreto de la fibra: la luz sigue el vidrio aunque este se curve.

*Diagrama: **Una fibra por dentro.** A la izquierda, el corte: el núcleo por donde viaja la luz, el revestimiento que la refleja, el recubrimiento plástico y la cubierta exterior. A la derecha, la luz avanza rebotando en el borde del núcleo. Abajo, lo que pasa en una curva demasiado cerrada: parte de la luz sale del núcleo y se pierde.* ([ver el diagrama](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html#02-diagrama-5))

Que la luz siga el vidrio en las curvas no significa que aguante cualquier curva. Si la fibra se dobla demasiado, el ángulo cambia y parte de la luz se escapa. Por eso los técnicos respetan un **radio mínimo de curvatura** (*minimum bend radius*) y existen fibras especiales que toleran curvas más cerradas. La recomendación G.652 de la **UIT** (Unión Internacional de Telecomunicaciones, *International Telecommunication Union*, ITU), el organismo de las Naciones Unidas (ONU) que fija estándares para las redes, define la fibra común de la planta exterior; la G.657 define las fibras «resistentes a la curvatura» que se usan para entrar a edificios y casas.

Hay dos grandes tipos de fibra. La **monomodo** (*single-mode*), de núcleo muy fino, deja pasar un solo camino de luz y llega a decenas de kilómetros: es la de los operadores. La **multimodo** (*multimode*), de núcleo más grueso, es más barata de conectar pero solo sirve para unos cientos de metros, y se usa dentro de los **centros de datos** (*data centers*), los edificios llenos de servidores.

Además, por una misma fibra pueden viajar varias luces de distinto color al mismo tiempo sin mezclarse, cada una con su propia conversación. En la red de fibra hasta la casa, la bajada viaja en un color y la subida en otro. En las rutas de larga distancia se juntan decenas de colores en una sola fibra, y así una fibra lleva varios terabits por segundo.

## Ruido, atenuación y distancia

Todo medio tiene tres enemigos:

- **La atenuación** (*attenuation*): la señal se debilita a medida que avanza. En el cobre, la electricidad se gasta en calentar el alambre; en la radio, la onda se reparte en todas direcciones; en la fibra, el vidrio absorbe y dispersa un poco de luz.
- **El ruido** (*noise*): señales que no son la nuestra y se mezclan con ella. Motores, lámparas, el microondas, otras redes Wi-Fi o el par telefónico de al lado, que se cuela en el nuestro (a eso se le llama **diafonía**, en inglés *crosstalk*).
- **La distancia**, que agrava los dos anteriores: cuanto más lejos, más débil llega la señal y más pesa el ruido.

Lo que importa no es la fuerza de la señal por sí sola sino **cuánto más fuerte es que el ruido**. Es la **relación señal a ruido** (*signal-to-noise ratio*, SNR): si la señal es bien clara frente al ruido, el receptor puede usar trucos que meten muchos bits en cada cambio; si apenas se distingue, tiene que ir más despacio, como la linterna en la niebla. Así funciona Shannon en la práctica: los equipos modernos miden esa relación todo el tiempo y ajustan su velocidad solos.

Los ingenieros miden las pérdidas en **decibeles** (dB, *decibels*), una escala que compara dos potencias. No hace falta hacer cuentas con ellos; basta una regla: **perder 3 dB es quedarse con la mitad de la señal, y perder 10 dB es quedarse con la décima parte.** Con esa regla se entienden los números de cada medio:

- Una fibra monomodo pierde entre 0,2 y 0,35 dB por kilómetro. Después de 10 km todavía llega casi la mitad de la luz.
- Un cable de red, en sus frecuencias más altas, pierde unos 20 dB en sus 100 metros: llega menos del 1 % de la señal, y por eso no puede ser más largo.
- La radio pierde muchísimo en los primeros metros y después cae más despacio, pero cada pared le resta varios decibeles más.

Cuando la señal se acerca al ruido, el medio no se apaga de golpe: primero se pone lento, después empieza a perder datos y al final se corta. Compruébalo en el laboratorio.

> **Laboratorio interactivo: Hasta dónde llega cada medio**
>
> Mueve la distancia y mira cuánta velocidad le queda a cada medio. Elige el plan contratado y la cantidad de paredes entre el Wi-Fi y el equipo para ver cuándo la conexión deja de entregar lo que se vende.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/02-senales-bits-y-medios.html#02-lab-3

Las curvas del laboratorio son típicas, no exactas, pero el patrón es real. El cable de red entrega su velocidad completa hasta los 100 metros y ahí se acaba. El par telefónico cae poco a poco con cada metro. El Wi-Fi cae a pasos, porque el equipo baja de velocidad cuando la señal ya no le alcanza para la siguiente. Y la fibra ni se inmuta: a 500 metros o a 15 kilómetros entrega lo mismo.

## Por qué la fibra ganó

Durante un siglo, la red de los operadores fue de cobre. Hoy, casi todas las redes nuevas que llegan hasta la casa son de fibra. Las razones se ven en la comparación:

- **Capacidad.** La ventana de frecuencias de la fibra es miles de veces más ancha que la del cobre. La misma fibra que hoy lleva 2,5 Gbps puede llevar 10, 25 o 50 Gbps cambiando solo los equipos de las puntas: la planta en la calle no se toca.
- **Distancia.** Pierde tan poca luz que una red de fibra hasta la casa llega a unos 20 km sin ningún equipo con electricidad en el camino. En DSL, la central tenía que estar a pocos kilómetros del cliente.
- **Inmunidad.** La luz no se ve afectada por motores, tormentas eléctricas ni cables vecinos, y el vidrio no se oxida con la humedad, que era la gran fuente de fallas del cobre.
- **Costo de operación.** Al no llevar electricidad, la red en la calle consume nada y falla menos. Hay menos visitas técnicas.

*Diagrama: **Distancia y velocidad de cada medio.** A la izquierda, hasta dónde llega un tramo sin equipos intermedios; a la derecha, la velocidad típica. Las dos escalas son logarítmicas: cada marca vale diez veces (o cien veces) la anterior. La fibra domina en las dos; la radio gana en otra cosa que la figura no muestra: llegar a donde no hay cable y moverse con el usuario.* ([ver el diagrama](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html#02-diagrama-6))

Eso no significa que el cobre y la radio desaparezcan. El cable de red sigue siendo la mejor forma de conectar una computadora o un televisor a pocos metros, y la radio es insustituible para todo lo que se mueve y para llegar a zonas donde tender fibra no se justifica. La red de un telco moderno es una combinación: fibra hasta la casa o hasta la antena celular, y cobre o radio en los últimos metros.

> **Así lo hace un operador.** Cuando un operador de la región reemplaza su red de cobre por fibra, el cambio para el cliente es visible desde el primer día. La velocidad deja de depender de la distancia a la central: el vecino del fondo del barrio recibe lo mismo que el de la esquina. La subida, que en ADSL era una fracción mínima de la bajada, pasa a ser igual. Las fallas por lluvia y humedad, que llenaban la agenda de los técnicos en temporada de lluvias, casi desaparecen. Aparecen también desafíos nuevos: el Wi-Fi de la casa pasa a ser el cuello de botella y el origen de la mayoría de los reclamos, los cortes de fibra por obras o accidentes exigen cuadrillas preparadas para empalmar, y el teléfono deja de funcionar durante un apagón si la ONT no tiene batería de respaldo, porque la línea de cobre recibía su electricidad desde la central y la fibra no lleva electricidad.

> **En la práctica.** Un plan «de 300 megas» es la velocidad que el operador entrega hasta la ONT. Medida con un cable de red conectado a un **puerto** (*port*: la boca donde se enchufa el cable) de 1 Gbps, debe acercarse a ese número. Por Wi-Fi, en cambio, depende de la distancia al router, las paredes, la banda (5 GHz es más rápida pero llega menos lejos que 2,4 GHz) y del propio dispositivo: un celular de hace algunos años puede no pasar de 100 o 150 Mbps aunque esté al lado del router. Lo honesto es prometer la velocidad del plan en la ONT y por cable, explicar que por Wi-Fi rinde menos lejos del equipo, y ante un reclamo pedir primero una prueba por cable: si por cable llegan los 300, el problema no está en la red del operador sino en los últimos metros de radio.

### Pruébate

- **¿Cuántos megabytes por segundo descarga, como máximo, un plan de 200 Mbps?**
  Respuesta: Unos 25 MB por segundo, porque un byte son 8 bits: 200 ÷ 8 = 25.
- **¿Por qué un cliente de DSL a 3 km de la central navegaba más lento que uno a 300 metros?**
  Respuesta: Porque el cobre atenúa mucho las frecuencias altas con la distancia; con menos señal frente al ruido, el **módem** (*modem*, de modulador-demodulador), el equipo que convierte los bits en señal y la señal en bits, tiene que bajar la velocidad.
- **¿Qué mantiene a la luz dentro de la fibra aunque el cable se curve?**
  Respuesta: La reflexión total interna: el revestimiento es un vidrio un poco distinto del núcleo y la luz rebota en el borde hacia adentro. Solo en curvas muy cerradas se escapa.
- **¿Por qué el Wi-Fi de 2,4 GHz llega más lejos que el de 5 GHz?**
  Respuesta: Porque las frecuencias más bajas pierden menos fuerza con la distancia y atraviesan mejor las paredes; a cambio, llevan menos bits por segundo.
- **Si perder 3 dB es quedarse con la mitad de la señal, ¿cuánta luz queda después de 10 km de fibra que pierde 0,3 dB por kilómetro?**
  Respuesta: Se pierden 3 dB en total, así que queda la mitad de la luz, de sobra para que el receptor la entienda.
- **¿Por qué con la fibra el teléfono fijo puede dejar de funcionar en un apagón?**
  Respuesta: Porque la fibra no lleva electricidad: la ONT de la casa necesita corriente o una batería de respaldo, mientras que la línea de cobre se alimentaba desde la central.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un nanómetro (nm), qué son las ventanas de transmisión de la fibra y por qué las pérdidas son mínimas justo ahí?
   Pista: busca «ventanas de transmisión de la fibra óptica».
2. ¿Qué es la **modulación** (*modulation*) y qué hacen técnicas como QAM para meter más bits en cada oscilación de la señal?
   Pista: busca «modulación de amplitud en cuadratura».
3. ¿Cuántos hercios son 20 MHz (o 2,4 GHz) y qué velocidad máxima da el teorema de Shannon-Hartley para un canal de 20 MHz con una buena relación señal-ruido?
   Pista: busca «prefijos del Sistema Internacional» y la fórmula de Shannon-Hartley.
4. ¿Qué son las bandas ISM y por qué el Wi-Fi puede usarlas sin pagar una licencia?
   Pista: busca también quién regula el espectro en tu país.
5. ¿Qué diferencia hay entre dB y dBm, y por qué el Wi-Fi de tu computadora mostró la señal en dBm (o en porcentaje)?

### Para saber más

- [Fibra óptica (Wikipedia)](https://es.wikipedia.org/wiki/Fibra_%C3%B3ptica) · lectura
- [Ancho de banda en informática (Wikipedia)](https://es.wikipedia.org/wiki/Ancho_de_banda_%28inform%C3%A1tica%29) · lectura
- [Línea de abonado digital, DSL (Wikipedia)](https://es.wikipedia.org/wiki/L%C3%ADnea_de_abonado_digital) · lectura
- [Recomendación UIT-T G.657 (UIT)](https://www.itu.int/rec/T-REC-G.657) · lectura
