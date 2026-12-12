---
titulo: "Calidad de servicio: latencia, jitter y pérdida"
curso: "Cómo funciona un telco"
posicion: "Capítulo 26 de 49"
url: https://aaramirez.github.io/telco/26-calidad-de-servicio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Calidad de servicio: latencia, jitter y pérdida

*La experiencia del cliente no depende solo de los megas: depende del retardo, de su variación y de los paquetes perdidos, y la red puede priorizar lo que no puede esperar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/26-calidad-de-servicio.html.

Un cliente con 600 megas llama molesto: en las videollamadas del trabajo su voz llega cortada y los demás lo oyen «como robot». Otro, con un plan de 100 megas, juega en línea sin quejarse. ¿Cómo puede ser? Porque la velocidad contratada es solo una de las cuatro cosas que deciden si una conexión «anda bien». Las otras tres son cuánto tarda cada **paquete** (*packet*), cada pedacito en que se divide la información, en llegar, cuánto varía esa demora y cuántos paquetes se pierden por el camino.

Este capítulo explica esas cuatro medidas, cómo la red de un operador puede dar prioridad a lo que no puede esperar, cómo se mide la calidad sin engañarse y qué promete un operador cuando firma un acuerdo de nivel de servicio.

> **Imagínalo así.** Una autopista. El ancho, la cantidad de carriles, son los megas: cuántos camiones pasan por hora. Pero también importa cuánto tarda el viaje (latencia), si un día tardas 10 minutos y al otro 40 (jitter) y si a veces se cae una caja del camión y hay que mandarla de nuevo (pérdida). Una autopista ancha con un peaje atascado sigue siendo un mal viaje.

*Diagrama: **Dónde estamos.** La calidad de servicio no es un equipo ni un tramo: es una propiedad del viaje completo, de la casa al **servidor** (*server*), la computadora que entrega lo que el cliente pide. Se decide sobre todo en las **capas** (*layers*) de red y de transporte, y se siente en la de aplicación, la que usa el cliente.* ([ver el diagrama](https://aaramirez.github.io/telco/26-calidad-de-servicio.html#26-diagrama-1))

## Ancho de banda, latencia, jitter y pérdida

**Ancho de banda** (*bandwidth*) es cuántos datos caben por segundo en la conexión. Se mide en megabits por segundo (**Mbps**, *megabits per second*) y es lo que dice el plan: «300 megas». Importa para descargar un archivo grande, para ver video en alta definición o para que varias personas usen Internet a la vez en la misma casa.

**Latencia** (*latency*) es cuánto tarda un paquete en ir y volver. Se mide en milisegundos (ms) y se suele llamar «ping», por la herramienta **ping**, que manda un paquete corto y cronometra la respuesta. Tiene tres causas: la distancia (la luz tarda unos 5 ms por cada 1.000 km de fibra, solo de ida), el trabajo de cada equipo del camino y, sobre todo, el tiempo que el paquete pasa **esperando en una fila** (*queue*, cola) cuando un **enlace** (*link*), la conexión entre dos equipos, está lleno. En una fibra sin congestión, ir a un servidor del mismo país toma entre 5 y 20 ms de ida y vuelta; cruzar un océano, más de 100.

**Jitter** (variación del retardo) es cuánto varía la latencia de un paquete a otro. Si un paquete tarda 20 ms, el siguiente 80 y el siguiente 25, el jitter es alto. Para descargar un archivo da igual; para una llamada es un problema, porque la voz se reproduce a ritmo fijo y un paquete que llega tarde es como si no hubiera llegado.

**Pérdida** (*packet loss*, pérdida de paquetes) es el porcentaje de paquetes que nunca llegan. Casi siempre se pierden porque una fila se llenó y el equipo tuvo que descartar lo que ya no le cabía, o porque una señal débil (un **Wi-Fi** lejano, que es la red inalámbrica de la casa según la norma IEEE 802.11; una fibra sucia) llegó con errores. En una descarga, **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) vuelve a pedir lo perdido y el costo es tiempo. En una llamada o un juego no hay tiempo para repetir: el pedazo perdido es un corte.

*Diagrama: **Qué tolera cada servicio.** Cada fila es un uso del cliente y cada columna, una de las cuatro medidas. El color indica qué tan sensible es: un cuadro intenso quiere decir que esa medida decide la experiencia; uno tenue, que casi no importa. La voz y los juegos necesitan pocos megas pero no toleran demora; la descarga de un archivo es lo contrario.* ([ver el diagrama](https://aaramirez.github.io/telco/26-calidad-de-servicio.html#26-diagrama-7))

### Práctica (en la terminal): Mide latencia, jitter y pérdida con ping

Vas a mandar 20 pings a un servidor cercano y 20 a uno lejano. `1.1.1.1` es un servicio público de **DNS** (*Domain Name System*, sistema de nombres de dominio) con servidores en casi todos los países; `www.nic.ad.jp` está en Japón.

```
# Windows
ping -n 20 1.1.1.1
ping -n 20 www.nic.ad.jp

# macOS y Linux
ping -c 20 1.1.1.1
ping -c 20 www.nic.ad.jp
```

1. Anota el mínimo, el promedio y el máximo de cada prueba, y el porcentaje de paquetes perdidos.
2. Mira los tiempos uno por uno: cuánto cambian de una respuesta a la siguiente es el jitter. En macOS y Linux, el resumen lo estima como *stddev* o *mdev*.
3. Repite la prueba cercana por Wi-Fi y por cable, o en la hora pico de la noche, y compara.

**Qué observar:** el servidor cercano debería responder mucho más rápido que el lejano; el de Japón, desde América, suele pasar de 150 ms solo por la distancia (si vives en Asia, elige un servidor de otro continente). Si el cercano pasa de 50 ms, puede que el servidor más próximo de ese servicio esté en otro país. La diferencia entre el mínimo y el máximo da una idea del jitter, que suele crecer por Wi-Fi y en la hora pico. Lo normal es 0 % de pérdida; algunos servidores no contestan pings a propósito, y eso no es pérdida.

Hay un fenómeno que junta las cuatro medidas y explica muchas quejas: el **exceso de fila** (en inglés, *bufferbloat*). Cuando alguien en la casa sube un video pesado a la nube, el enlace de subida se llena y el **router** (enrutador), el equipo de la casa que reparte el tráfico, guarda los paquetes que no alcanza a enviar en una fila grande. La subida va bien, pero cualquier otro paquete, por ejemplo la voz de una videollamada, tiene que esperar detrás de cientos de paquetes del video. La latencia sube de 15 a 300 ms aunque «sobren megas».

Pruébalo: el laboratorio simula una videollamada y te deja mover cada medida por separado.

> **Laboratorio interactivo: ¿Qué se siente?**
>
> Mueve la latencia, el jitter y la pérdida, o elige un escenario, y mira cómo llegan los paquetes de voz de una videollamada. Los que llegan después de que el reproductor los necesitaba cuentan como perdidos. La nota de 1 a 5 estima cómo lo viviría una persona.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/26-calidad-de-servicio.html#26-lab-2

### Práctica (en el navegador): Busca el exceso de fila en tu conexión

Algunas pruebas de velocidad miden la latencia en reposo y también mientras descargan. Haz la prueba en [fast.com](https://fast.com/) y, al terminar, toca «Mostrar más información» (*Show more info*).

1. Anota la latencia sin carga (*unloaded*) y la latencia con carga (*loaded*).
2. Calcula cuántos milisegundos sube la latencia cuando la conexión está llena.
3. En la configuración de la prueba, activa que mida la latencia con carga también durante la subida y repite. Si puedes, hazlo mientras alguien de la casa sube un video o un respaldo a la nube.

**Qué observar:** si la latencia con carga sube apenas unos milisegundos, tu router maneja bien sus filas. Si salta de 15 a 200 ms o más, sobre todo durante la subida, hay exceso de fila: es lo que vive la videollamada cuando alguien sube un archivo, aunque «sobren megas». Los valores cambian con el router, el plan y la hora.

## QoS: priorizar lo que no puede esperar

Cuando un enlace no está lleno, todos los paquetes pasan sin esperar y no hace falta ordenarlos. El problema aparece en los momentos de **congestión** (*congestion*), cuando llega más tráfico del que el enlace puede sacar, que en cualquier red existen: la hora pico de la noche, una subida grande en la casa, un enlace de respaldo que quedó solo después de un corte. **QoS** (*Quality of Service*, calidad de servicio) es el conjunto de técnicas para decidir, en esos momentos, **quién pasa primero y quién espera o se descarta**.

La idea es la de una sala de urgencias: no se atiende por orden de llegada sino por gravedad. Un paquete de voz que llega 200 ms tarde ya no sirve; un paquete de una descarga puede esperar medio segundo y nadie lo nota. QoS no crea capacidad: reparte mejor la que hay.

### Los cuatro pasos de QoS

1. **Clasificar** (*classify*). El equipo mira cada paquete y decide a qué tipo de tráfico pertenece: voz, video, gestión de la red o navegación común.
2. **Marcar** (*mark*). Le escribe una etiqueta para que los equipos siguientes no tengan que volver a adivinar.
3. **Encolar** (*queue*). Cada clase va a su propia fila dentro del equipo.
4. **Despachar** (*schedule*). Un **programador** (*scheduler*) decide de qué fila sale el próximo paquete: la de voz primero, después las otras según el peso que les toca. Cuando una fila se llena, se descarta de las menos importantes.

### Las marcas DSCP

La etiqueta más usada vive en la **cabecera** (*header*) de cada paquete **IP** (*Internet Protocol*, protocolo de Internet), la parte con las direcciones y los datos de control, y se llama **DSCP** (*Differentiated Services Code Point*, punto de código de servicios diferenciados): seis **bits** (dígitos binarios, cada uno un 0 o un 1) que permiten 64 valores. La industria acordó usar unos pocos con nombre propio:

| Marca | Valor | Para qué se usa |
|---|---|---|
| EF (*Expedited Forwarding*, reenvío acelerado) | 46 | Voz: pasa primero, con poca fila |
| AF41 (*Assured Forwarding*, reenvío asegurado) | 34 | Videollamadas y video interactivo |
| CS6 (*Class Selector*, selector de clase) | 48 | Control de la propia red (rutas, gestión) |
| AF21 | 18 | Datos importantes de empresas |
| BE (*Best Effort*, mejor esfuerzo) | 0 | Todo lo demás: navegar, descargar, ver series |

En las redes **Ethernet**, las redes locales cableadas de la norma IEEE 802.3, existe una marca equivalente de tres bits dentro de la etiqueta de **VLAN** (*Virtual LAN*, red local virtual), llamada **prioridad 802.1p** (*802.1p priority*, por la norma IEEE que la define), y en la **PON** (*Passive Optical Network*, red óptica pasiva) la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que habla con las casas de una zona, reparte el permiso de transmitir con contenedores de distinta prioridad (los **T-CONT**, *Transmission Containers*, contenedores de transmisión, del capítulo 18). La idea es la misma en cada capa: el paquete lleva escrito qué tan urgente es.

*Diagrama: **Colas de prioridad en un enlace congestionado.** A la izquierda llega tráfico de cinco tipos. El clasificador lo separa en tres filas: la de voz y gestión sale siempre primero, la de video tiene una parte del enlace reservada y la de «mejor esfuerzo» usa lo que sobra. Cuando el enlace se llena, la que pierde paquetes es la última fila, no la llamada.* ([ver el diagrama](https://aaramirez.github.io/telco/26-calidad-de-servicio.html#26-diagrama-5))

### En quién confiar

Una pregunta práctica: ¿por qué no marca cada cliente todo su tráfico como «voz» y se cuela en la fila rápida? Porque el operador no confía en las marcas que vienen de afuera. En el **borde** (*edge*) de la red, el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), que reconoce a cada cliente, o la OLT **borran o reescriben** las marcas según reglas propias: el tráfico de la línea de voz del operador recibe EF; el resto del cliente residencial, mejor esfuerzo. Por eso QoS funciona dentro de la red de un operador y entre redes que tienen un acuerdo, pero no a través de todo Internet, donde cada red aplica sus propias reglas.

> **Laboratorio interactivo: Un enlace congestionado, con y sin QoS**
>
> Sube el tráfico de fondo (descargas y respaldos) hasta pasar la capacidad del enlace y compara qué le pasa a la llamada de voz y a la videollamada en una sola fila y con colas de prioridad.
>
> Se usa en la página: https://aaramirez.github.io/telco/26-calidad-de-servicio.html#26-lab-3

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) típico lleva por la misma fibra de cada casa tres servicios: Internet, telefonía y la gestión del propio equipo. Cada uno viaja en su VLAN y con su marca. La voz sale de la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo del operador en la casa, con la prioridad más alta y la OLT le reserva un contenedor de subida fijo, de modo que aunque el cliente esté subiendo un video, la llamada no espera. La gestión (el canal por el que el operador configura y diagnostica el equipo) va en una clase alta pero pequeña, para que un reinicio o un cambio de Wi-Fi llegue incluso con la conexión saturada. El resto del tráfico del cliente va como mejor esfuerzo, limitado a la velocidad de su plan. Dentro del **core** (núcleo), la parte central de la red del operador, los enlaces se dimensionan para que no se llenen, y las colas de prioridad quedan como seguro para las horas pico y para los días en que un enlace cae y el tráfico se apretuja en el de respaldo.

## Medir la calidad: pruebas de velocidad y sus trampas

La **prueba de velocidad** (*speed test*) es la herramienta favorita del cliente y la fuente de muchos malentendidos. Para leerla bien hay que saber **qué mide y entre qué dos puntos**.

Una prueba típica hace cuatro cosas: elige un servidor cercano, mide la latencia con unos cuantos paquetes pequeños, descarga datos por varias conexiones TCP en paralelo durante unos diez segundos y luego hace lo mismo subiendo. El resultado es la velocidad promedio que se logró **entre ese dispositivo y ese servidor, en ese momento**. Todo lo que hay en el camino cuenta: el Wi-Fi, la tarjeta de red del equipo, la red del operador, la salida a Internet y la carga del servidor.

*Diagrama: **Una prueba de velocidad, paso a paso.** Arriba, los participantes; el tiempo corre hacia abajo. Primero la aplicación elige servidor y mide la latencia con mensajes cortos; después descarga y sube por varias conexiones a la vez. `GET` y `POST` son dos pedidos de **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), el idioma de la web: `GET` pide datos al servidor (la descarga) y `POST` le envía datos (la subida). La barra de abajo muestra qué tramos quedan incluidos en el resultado: si la prueba se hace por Wi-Fi, el Wi-Fi forma parte de la medida.* ([ver el diagrama](https://aaramirez.github.io/telco/26-calidad-de-servicio.html#26-diagrama-6))

Las trampas más comunes:

- **Medir por Wi-Fi.** Un celular a dos paredes del router puede quedarse en 80 Mbps con un plan de 600. La conexión de la casa está bien; el tramo de radio es el límite (capítulo 25).
- **El equipo no da más.** Muchas computadoras y televisores tienen puerto de red de 100 Mbps. Con ese cable nunca se medirá un plan de 300.
- **El servidor lejano.** Con un servidor en otro continente, cada conexión TCP tarda más en acelerar y el resultado baja, aunque la conexión local sea perfecta.
- **Alguien más está usando la red.** Una consola descargando una actualización le quita su parte a la prueba.
- **La prueba mide velocidad, no calidad.** Un resultado de 500 Mbps no dice nada del jitter ni de la pérdida en la hora pico.

Por eso los operadores también miden **desde el propio equipo de la casa**. La norma **TR-143** (*Technical Report 143*, informe técnico 143) del **Broadband Forum**, el organismo que publica las normas de las redes de banda ancha, define pruebas de descarga, subida y eco que la ONT ejecuta por orden del sistema de gestión (capítulo 28), sin Wi-Fi ni computadora de por medio. Si la ONT mide 600 y el celular 80, la conversación con el cliente cambia: el problema está en la casa, no en la fibra.

> **Laboratorio interactivo: La misma conexión, tres resultados distintos**
>
> Elige cómo se conecta el equipo, qué tan bueno es, contra qué servidor mides y a qué hora. Las barras muestran el límite de cada tramo: el más corto es el que decide el resultado de la prueba.
>

>
> 2,4 GHz y 5 GHz son las dos bandas de radio del Wi-Fi de la casa: la de 5 GHz es más rápida pero atraviesa peor las paredes; la de 2,4 GHz llega más lejos pero va más lenta (capítulo 25).
>
> Se usa en la página: https://aaramirez.github.io/telco/26-calidad-de-servicio.html#26-lab-4

## Indicadores y acuerdos de nivel de servicio

Un operador no puede mirar cada conexión todo el tiempo. Resume la calidad en **indicadores** (**KPI**, *Key Performance Indicators*, indicadores clave de desempeño) que se calculan sobre miles de líneas y se siguen cada día:

- **Disponibilidad** (*availability*): qué porcentaje del tiempo el servicio estuvo funcionando.
- **Tiempo medio de reparación** (**MTTR**, *Mean Time To Repair*): cuánto se tarda, en promedio, desde que algo falla hasta que vuelve a funcionar.
- **Latencia, jitter y pérdida** medidos entre puntos fijos de la red, por ejemplo entre cada OLT y el core.
- **Ocupación de los enlaces** en la hora pico: un enlace que pasa del 80 % todas las noches es un candidato a ampliarse.
- **Fallas por cada 100 clientes** y **reclamos repetidos** en menos de 30 días.

Un **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio) es la promesa por escrito de algunos de esos indicadores, con una consecuencia si no se cumplen. Es común en los servicios para empresas: «disponibilidad mensual de 99,9 %, latencia hasta el core menor de 10 ms, reparación en menos de 4 horas; si no, se descuenta una parte de la factura».

Los «nueves» engañan a primera vista. Vale la pena hacer la cuenta:

| Disponibilidad | Tiempo caído permitido por mes | Por año |
|---|---|---|
| 99 % | 7,3 horas | 3,7 días |
| 99,9 % | 44 minutos | 8,8 horas |
| 99,99 % | 4,4 minutos | 53 minutos |

Cada nueve adicional cuesta mucho más: exige rutas de respaldo, equipos duplicados, energía de reserva y técnicos de guardia. Por eso un plan residencial suele ofrecerse como **mejor esfuerzo**, sin SLA formal, y un enlace dedicado para una empresa cuesta varias veces más por el mismo número de megas: lo que se paga es la garantía.

## Calidad percibida frente a calidad medida

Todo lo anterior es **calidad de servicio medida** (QoS): números que salen de los equipos. Lo que le importa al cliente es la **calidad de la experiencia** (QoE, *Quality of Experience*): si la serie se ve sin pausas, si la llamada se entiende, si la página abre «al toque». Las dos se parecen, pero no son lo mismo.

Para la voz existe una forma clásica de unirlas: la **nota MOS** (*Mean Opinion Score*, puntuación media de opinión), de 1 a 5, que nació poniendo a personas a escuchar llamadas y puntuarlas. Hoy se estima con fórmulas a partir de la latencia, el jitter y la pérdida, como hace el primer laboratorio. Para el video se miden las pausas para cargar y los cambios de calidad de imagen; para la navegación, el tiempo hasta ver la página.

La brecha entre las dos calidades explica conversaciones difíciles. Los **tableros** (*dashboards*) del operador, las pantallas que resumen los indicadores, pueden estar todos en verde y el cliente igual tener una mala experiencia, porque el problema está en un tramo que el operador no ve (el Wi-Fi, el teléfono viejo, el servidor del juego en otro país) o porque el indicador es un promedio que esconde los cinco minutos malos de cada noche. Al revés, un cliente puede estar feliz con una conexión que «mide mal» porque solo usa redes sociales.

La tendencia es medir más cerca del cliente: desde la ONT, desde el router Wi-Fi y desde la aplicación del operador, y cruzar esas medidas con los reclamos. El objetivo ya no es solo que la red esté bien, sino saber cómo la está viviendo cada cliente.

> **En la práctica.** Cuando un cliente dice «tengo 600 megas pero va lento», conviene separar las cuatro medidas. Si la queja es de llamadas cortadas o juegos con retraso, el problema es latencia, jitter o pérdida, no megas, y subir de plan no lo arregla. Si la prueba se hizo por Wi-Fi, pide repetirla con cable o mira la medida que hace la propia ONT. Y si es una empresa, revisa qué dice su SLA: qué indicador se prometió, dónde se mide y qué pasa si no se cumple.

### Pruébate

- **Un cliente tiene 600 megas y sus videollamadas se cortan. ¿Por qué subir a 900 megas probablemente no lo resuelve?**
  Respuesta: Porque las videollamadas necesitan pocos megas; lo que las corta es latencia alta, jitter o pérdida, que no mejoran con más ancho de banda.
- **¿Qué es el jitter y por qué afecta más a la voz que a una descarga?**
  Respuesta: Es la variación de la demora entre paquetes. La voz se reproduce a ritmo fijo y un paquete que llega tarde es como uno perdido; una descarga solo termina un poco después.
- **¿Para qué sirve la marca DSCP EF en un paquete?**
  Respuesta: Para que los equipos de la red lo pongan en la fila de mayor prioridad. Se usa para la voz.
- **¿Por qué QoS no crea capacidad?**
  Respuesta: Porque solo decide el orden en que salen los paquetes cuando el enlace está lleno: lo que gana la voz lo pierde, en espera o descartes, el tráfico de menor prioridad.
- **Una prueba de velocidad por Wi-Fi da 80 Mbps y la que hace la ONT da 590 Mbps. ¿Dónde está el límite?**
  Respuesta: En la casa: el Wi-Fi o el dispositivo. La fibra y la red del operador entregan la velocidad del plan.
- **¿Cuánto tiempo caído permite al mes un SLA de 99,9 %?**
  Respuesta: Unos 44 minutos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. La luz recorre unos 300.000 km por segundo en el vacío. ¿Por qué en la fibra tarda unos 5 ms cada 1.000 km y no 3,3 ms?
   Pista: busca «índice de refracción de la fibra óptica».
2. ¿Qué es ICMP, el protocolo que usa ping, y por qué algunos servidores no responden a los pings?
   Pista: busca «ICMP echo request».
3. ¿Qué significan el 4 y el 1 de la marca AF41? ¿Cuántas clases AF hay?
   Pista: busca «Assured Forwarding [RFC 2597](https://www.rfc-editor.org/rfc/rfc2597)».
4. ¿Qué es la arquitectura DiffServ, de la que salen las marcas DSCP, y qué era IntServ, la propuesta anterior?
5. ¿Cómo se calcula la nota MOS a partir de la latencia, el jitter y la pérdida?
   Pista: busca «modelo E, recomendación UIT-T G.107».
6. ¿Qué son fq_codel y CAKE, y cómo combaten el exceso de fila en un router?
   Pista: busca en bufferbloat.net.

### Para saber más

- [Latencia (Wikipedia)](https://es.wikipedia.org/wiki/Latencia) · lectura
- [Calidad de servicio (Wikipedia)](https://es.wikipedia.org/wiki/Calidad_de_servicio) · lectura
- [Bufferbloat: el proyecto que lo explica (inglés)](https://www.bufferbloat.net/projects/) · lectura
- [RFC 4594: clases de servicio con DiffServ (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc4594) · lectura
