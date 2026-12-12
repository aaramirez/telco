---
titulo: "Tecnologías de acceso: cómo llega la red a la casa"
curso: "Cómo funciona un telco"
posicion: "Capítulo 16 de 49"
url: https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tecnologías de acceso: cómo llega la red a la casa

*Hay varias formas de llevar Internet a la casa (cobre, cable coaxial, radio, celular, satélite y fibra), y cada una implica una inversión, una calidad y un modelo de negocio distintos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html.

En el capítulo 14 vimos que la red de un operador tiene tramos: acceso, **agregación** (*aggregation*, el tramo que junta el tráfico de muchos clientes), **core** (núcleo, el corazón de la red) e **interconexión** (*interconnection*, la salida al resto de Internet). Este capítulo se detiene en el primero, el que llega a cada casa. Los ingenieros lo llaman **red de acceso** (*access network*) o **última milla** (*last mile*), aunque a veces mida diez metros y a veces cuarenta kilómetros.

Es el tramo más caro de toda la red. El core es una docena de **routers** (enrutadores, los equipos que deciden hacia dónde mandar cada paquete) en unos pocos edificios; el acceso es un cable, una antena o una caja por cada cliente, repartidos en miles de calles. Por eso la forma de construirlo define casi todo: cuánto hay que invertir, qué velocidad se puede vender, cuánto cuesta mantenerlo y contra quién se compite.

> **Imagínalo así.** Llevar agua a un barrio: puedes aprovechar la tubería vieja que ya existe, mandar camiones cisterna o tender una tubería nueva más ancha que durará décadas. La tubería vieja sale barata pero da poco caudal; los camiones llegan a cualquier parte pero cada viaje es limitado; la tubería nueva cuesta mucho al principio y después casi no pide nada. Las tecnologías de acceso son esas mismas tres decisiones.

*Diagrama: **Dónde estamos.** Este capítulo trata la **capa física** (*physical layer*) y la **de enlace** (*data link layer*) del primer tramo del viaje: el medio por el que la señal sale de la casa y llega al primer equipo del operador. En **FTTH** (*Fiber To The Home*, fibra hasta el hogar) ese tramo es la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de la casa), la fibra con sus **splitters** (divisores ópticos) y la **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central); en las otras tecnologías, sus equivalentes. La figura muestra también el resto del viaje: el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha, el equipo que reconoce a cada cliente), el core y, en la casa, el **Wi-Fi** (el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11).* ([ver el diagrama](https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html#16-diagrama-1))

Hay seis grandes familias: el **cobre** (*copper*) de la línea telefónica, el **cable coaxial** (*coaxial cable*) de la televisión paga, la **radio** desde una torre, la **red celular** (*cellular network*), el **satélite** y la **fibra hasta la casa**. Todas resuelven el mismo problema y todas terminan entregando lo mismo, **paquetes** (*packets*, los pedacitos en que viaja la información) **IP** (*Internet Protocol*, protocolo de Internet); lo que cambia es el camino. Las secciones siguientes las recorren una por una, y al final un diagrama las pone una junto a otra.

## DSL sobre la línea telefónica

Durante un siglo, las compañías de teléfono tendieron un par de alambres de cobre trenzados (*twisted pair*, par trenzado) hasta cada casa. Ese par se pensó para la voz, que ocupa una franja muy estrecha de frecuencias. A fines de los noventa alguien hizo la pregunta obvia: ¿y si por el mismo cable mandamos datos en frecuencias mucho más altas, que la voz no usa? Así nació el **DSL** (*Digital Subscriber Line*, línea de abonado digital).

En la casa hay un **módem DSL** (módem: modulador-demodulador, el equipo que convierte los datos en señal y viceversa); en la **central** (*central office*) o en un **gabinete** (*cabinet*) de la calle, un equipo llamado **DSLAM** (*Digital Subscriber Line Access Multiplexer*, multiplexor de acceso DSL) que recibe los pares de cobre de cientos de clientes y junta su tráfico hacia la red del operador. Un pequeño filtro separa la voz de los datos, y por eso se podía hablar por teléfono y navegar a la vez.

El problema del DSL es la física del cobre: cuanto más alta es la frecuencia, más se debilita la señal con la distancia. Las versiones de DSL son una carrera por usar frecuencias cada vez más altas, y cada una alcanza menos distancia:

- **ADSL2+** (*Asymmetric Digital Subscriber Line*, línea de abonado digital asimétrica, versión 2+) llega a unos 20 Mbps (megabits por segundo) de **bajada** (*downstream*, de la red hacia la casa) si la casa está a pocos cientos de metros de la central, y cae a unos pocos megabits a tres o cuatro kilómetros.
- **VDSL2** (*Very-high-bit-rate Digital Subscriber Line 2*, DSL de muy alta velocidad, versión 2) alcanza del orden de 100 Mbps, pero solo con líneas de 300 a 500 metros. Por eso obliga a llevar fibra hasta un gabinete en la esquina y dejar el cobre solo para el último tramo (a esto se le llama **FTTC**, *Fiber To The Cabinet* o *Fiber To The Curb*, fibra hasta el gabinete).

*Diagrama: **La velocidad del DSL según la distancia.** El eje horizontal es la distancia entre la casa y la central (o el gabinete); el vertical, la velocidad de bajada que se puede lograr. La curva que arranca arriba es VDSL2 y la de abajo, ADSL2+. Mira a los dos vecinos: con la misma tecnología y el mismo cable, el que vive a 300 metros recibe unos 100 Mbps y el que vive a 3 kilómetros, unos 5. Las curvas son orientativas: cada línea de cobre es distinta.* ([ver el diagrama](https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html#16-diagrama-6))

Además, la **subida** (*upstream*, de la casa hacia la red) es mucho menor que la bajada (la «A» de ADSL significa asimétrico), los pares de un mismo cable se interfieren entre sí (*crosstalk*, diafonía), y el cobre viejo se oxida y se moja. Con DSL, la velocidad no la decide el plan que se vende: la decide a cuántos metros de la central vive el cliente. Hoy la mayoría de los operadores de cobre están reemplazándolo por fibra.

## Cable coaxial (HFC)

Las empresas de televisión por cable tendieron otro tipo de cable: el **coaxial**, el cable grueso y redondo que llega al televisor. Un coaxial aguanta frecuencias mucho más altas que el par telefónico, y por eso, cuando estas empresas quisieron vender Internet, partieron con ventaja.

Su red moderna se llama **HFC** (*Hybrid Fiber-Coaxial*, híbrida de fibra y coaxial): desde la **cabecera** (*headend*, el centro técnico del operador de cable) sale fibra hasta un **nodo óptico** (*optical node*) en el barrio, y de ahí en adelante sigue coaxial, con **amplificadores** (*amplifiers*) en los postes, hasta unos cientos de casas. En la casa hay un **cablemódem** (*cable modem*); en la cabecera, un equipo llamado **CMTS** (*Cable Modem Termination System*, sistema de terminación de cablemódems) que dirige el tráfico de todos. El idioma que hablan es el estándar **DOCSIS** (*Data Over Cable Service Interface Specification*, especificación de interfaz para servicios de datos por cable).

La versión más extendida hoy, **DOCSIS 3.1**, puede mover varios gigabits por segundo de bajada en un nodo. La clave está en esa palabra: **en un nodo**. Todas las casas colgadas del mismo coaxial comparten esa capacidad, y en la **hora pico** (*peak hour*) se nota. La subida es mucho más estrecha que la bajada, porque la red se diseñó para mandar canales de televisión hacia las casas, no al revés; por eso los planes de cable suelen ser muy asimétricos. La versión siguiente, DOCSIS 4.0, mejora la subida, pero exige renovar amplificadores y equipos.

Hay otro detalle operativo importante: los amplificadores de la calle son **equipos activos** (*active equipment*), necesitan electricidad y se dañan. Cuando se va la luz en el barrio, el cable puede caerse aunque el cliente tenga respaldo en su casa. El capítulo 15 vuelve sobre esto.

## Inalámbrico fijo

En una zona rural, tender un cable por cada casa puede costar más de lo que esa casa pagará en años. La alternativa es la **radio**: el operador pone una antena en una torre o un cerro, y cada cliente, una pequeña antena en su techo, apuntada a esa torre. A esto se le llama **inalámbrico fijo** (*fixed wireless*): fijo porque la antena del cliente no se mueve.

En la casa hay una **antena con radio integrada** (la industria la llama **CPE**, *Customer Premises Equipment*, equipo en las instalaciones del cliente) conectada por un cable de red al router Wi-Fi. En la torre, una radio de **punto a multipunto** (*point-to-multipoint*) atiende a decenas de clientes y se conecta con la red del operador por fibra o por otro enlace de radio.

Sus límites vienen de la física de la radio:

- **Línea de vista** (*line of sight*). Entre la antena del cliente y la torre no debe haber árboles, edificios ni cerros. Un árbol que crece puede bajar la velocidad de un cliente en una temporada.
- **Interferencia** (*interference*). Muchas redes usan bandas de frecuencia **sin licencia** (*unlicensed*; como la de 5 GHz, la misma del Wi-Fi), que son gratuitas pero compartidas con cualquiera. Otras usan bandas licenciadas (*licensed*), más limpias pero que hay que pagar.
- **Capacidad compartida.** La radio de la torre reparte su capacidad entre todos los clientes de ese sector.

A cambio, se despliega en días y con poca inversión. Por eso es la tecnología de muchos operadores pequeños y regionales, y una forma de llegar primero a una zona mientras llega la fibra.

## Móvil: 4G y 5G como acceso a la casa

La red celular también puede ser el acceso de una casa. El cliente recibe un **router con una tarjeta SIM** (*Subscriber Identity Module*, módulo de identidad del abonado, el chip de la línea móvil), lo pone cerca de una ventana y comparte la conexión por Wi-Fi. Los operadores móviles lo venden como **Internet fijo inalámbrico** o **FWA** (*Fixed Wireless Access*, acceso inalámbrico fijo).

La ventaja es enorme: la red ya existe. No hay que tender nada; basta con enviar una caja por correo. El cliente la enchufa y navega.

La desventaja es que la casa **comparte la celda** (*cell*, la zona que cubre una antena) con todos los celulares de alrededor. Una **estación base** (*base station*) **4G** o **5G** (la cuarta y la quinta generación de la telefonía móvil) tiene una capacidad fija que reparte entre quienes están conectados en ese momento, y un hogar consume en una noche de películas lo que un celular gasta en semanas. Por eso la velocidad cambia mucho según la hora, la distancia a la antena y las paredes. Con **5G** en bandas medias (alrededor de 3,5 GHz) la capacidad y la **latencia** (*latency*, el tiempo que tarda un mensaje en ir y volver) mejoran bastante; en bandas muy altas (**ondas milimétricas**, *millimeter waves*) se logran velocidades de fibra, pero solo a pocos cientos de metros y con línea de vista. Para proteger a sus usuarios móviles, muchos operadores limitan cuántos clientes de FWA aceptan por celda.

## Satélite: geoestacionario y de órbita baja

Cuando no hay cables, ni torres, ni cobertura celular, queda el cielo. El cliente pone una **antena satelital** apuntada hacia arriba, la señal sube a un satélite y baja a una **estación terrena** (*earth station*) del operador, conectada a Internet por fibra.

Hay dos familias muy distintas, y la diferencia es la altura:

- **Geoestacionarios** (**GEO**, *Geostationary Earth Orbit*, órbita terrestre geoestacionaria). Están a unos 36.000 km sobre el ecuador, una altura en la que giran al mismo ritmo que la Tierra y parecen quietos en el cielo. Tres satélites cubren casi todo el planeta y la antena se apunta una vez. Pero cada pedido sube y baja dos veces esa distancia: la ida y vuelta mínima ronda el medio segundo (unos 480 ms solo de viaje) y, sumando equipos y tramos en tierra, llega a unos 600 ms. Navegar se siente lento aunque la velocidad sea buena, y las videollamadas y los juegos en línea sufren.
- **Órbita baja** (**LEO**, *Low Earth Orbit*, órbita terrestre baja). Están a unos 500 o 600 km, sesenta veces más cerca. La latencia baja a entre 25 y 60 ms, parecida a la de una red terrestre. A cambio, cada satélite pasa por el cielo en pocos minutos, así que hacen falta miles de ellos y una antena que siga su paso electrónicamente.

*Diagrama: **Geoestacionario contra órbita baja.** A la izquierda, un solo satélite a 36.000 km que parece quieto en el cielo: el pedido sube y baja, la respuesta también, y solo ese viaje tarda unos 480 ms. A la derecha, una fila de satélites a unos 550 km: la casa usa el que tiene encima (el resaltado) y, cuando se aleja, pasa al siguiente; el viaje tarda menos de 8 ms. Las líneas punteadas son radio. La figura no está a escala: el geoestacionario está unas 65 veces más lejos.* ([ver el diagrama](https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html#16-diagrama-7))

En los dos casos, la capacidad de cada **haz** (*beam*) del satélite se comparte entre todos los clientes de esa zona, y la lluvia fuerte debilita la señal. El satélite es imbatible donde no llega nada más, y caro por cada megabit donde sí llega.

### Práctica (en el navegador): Mira los satélites de órbita baja y calcula la latencia de uno geoestacionario

Abre [satellitemap.space](https://satellitemap.space/), un mapa público que muestra en tiempo real dónde están los satélites de las constelaciones de órbita baja. Ten a mano una calculadora o una hoja de cálculo.

1. Busca tu país en el mapa y fíjate cuántos satélites pasan sobre él en este momento. Espera un minuto y mira cuánto se movieron.
2. Calcula el camino mínimo de un pedido por un satélite geoestacionario: el pedido sube 36.000 km y baja 36.000 km, y la respuesta hace lo mismo. Son 144.000 km. Divídelos entre 300.000 km/s, la velocidad de la luz en el vacío.
3. Haz la misma cuenta con un satélite de órbita baja a 550 km de altura.

**Qué observar:** el geoestacionario da 0,48 segundos (480 ms) solo de viaje, antes de sumar equipos y tramos en tierra: por eso en la práctica ronda los 600 ms. El de órbita baja da menos de 8 ms de viaje; el resto de su latencia lo ponen el camino en tierra y los equipos. En el mapa verás por qué hacen falta miles de satélites: cada uno cruza tu cielo en pocos minutos.

## FTTH: fibra hasta la casa

La última familia es la que este libro sigue de punta a punta: la **fibra hasta el hogar** o **FTTH**. Un hilo de vidrio sale de la central, se divide con splitters en la calle y entra a cada casa, donde termina en la **ONT**. En la central, la **OLT** coordina a todas las ONT de una misma fibra. Esa red de vidrio sin electricidad se llama **PON** (*Passive Optical Network*, red óptica pasiva) y los capítulos 17 y 18 la explican en detalle.

¿Por qué casi todos los operadores nuevos eligen fibra?

- **Capacidad.** La luz en la fibra no se debilita con la frecuencia como en el cobre. Una fibra **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits) lleva 2,5 Gbps de bajada y 1,25 Gbps de subida, compartidos entre las casas de ese splitter; una **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits) lleva 10 Gbps en cada sentido. Por eso la fibra permite planes **simétricos** (*symmetric*), con la misma velocidad de subida que de bajada.
- **Distancia.** Funciona a 20 km de la central sin perder velocidad. No importa en qué cuadra vive el cliente.
- **Nada eléctrico en la calle.** Entre la central y la casa solo hay vidrio, cajas y splitters. No hay amplificadores que se dañen, ni baterías que robar, y un apagón en el barrio no afecta a la red de la calle.
- **Vida útil** (*service life*). La fibra tendida hoy servirá más de 25 años. Para subir de velocidad no se cambia la calle: se cambian los equipos de los extremos, la OLT y la ONT, porque las nuevas generaciones de PON usan otros colores de luz sobre el mismo vidrio.

El costo está al principio: tender fibra por postes o **ductos** (*ducts*, tubos enterrados), calle por calle, es la inversión más grande de un operador fijo. La fibra es la tubería nueva y ancha de la analogía.

Aunque los caminos sean tan distintos, por encima todos entregan lo mismo. Cada tecnología cambia solo las dos capas de abajo, la física y la de enlace; de la **capa de red** (*network layer*) hacia arriba, el paquete IP, el **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) y la página web son idénticos. Por eso el capítulo 1 pudo contar el viaje de un clic sin decir por qué medio salía de la casa.

*Diagrama: **Lo que cambia y lo que no.** Cada columna es una tecnología de acceso y cada fila, una capa. Las capas de aplicación, transporte y red son una sola franja común: IP funciona igual sobre cualquier medio. Solo cambian la capa de enlace (el «idioma» que hablan el equipo de la casa y el del operador) y la física (el medio y la señal). Los nombres en cada celda son los estándares de cada tecnología.* ([ver el diagrama](https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html#16-diagrama-5))

## Comparación de costo, calidad y vida útil

Ninguna tecnología gana en todo. La tabla resume, de forma simplificada, en qué se diferencian. Los valores son rangos típicos de la industria, no promesas de ningún producto: la velocidad real depende de cada red, de cada plan y de cuántos la comparten.

| Tecnología | Bajada típica | Latencia típica | Inversión por casa | Vida útil del medio |
|---|---|---|---|---|
| DSL (ADSL2+, VDSL2) | 5 a 100 Mbps según distancia | 15 a 40 ms | Baja (el cobre ya existe) | Al final de su vida |
| Cable HFC (DOCSIS 3.1) | 100 a 1.000 Mbps compartidos | 10 a 30 ms | Media | 15 a 20 años, con mejoras |
| Inalámbrico fijo | 10 a 300 Mbps | 5 a 30 ms | Baja | 5 a 10 años (radios) |
| Móvil 4G/5G (FWA) | 20 a 500 Mbps, variable | 20 a 60 ms | Muy baja | Atada a la red móvil |
| Satélite GEO / LEO | 20 a 200 Mbps | 600 ms / 25 a 60 ms | Baja para el operador, alta en el espacio | 5 a 15 años (satélites) |
| FTTH (GPON, XGS-PON) | 100 a 2.000 Mbps, simétrica | 2 a 10 ms | Alta al principio | Más de 25 años |

Hay tres conceptos de negocio detrás de esa tabla:

- **CAPEX y OPEX.** El **CAPEX** (*Capital Expenditure*, gasto de capital) es la inversión inicial (tender, comprar equipos); el **OPEX** (*Operating Expenditure*, gasto de operación) es el gasto de cada mes (energía, mantenimiento, reparaciones). La fibra tiene el CAPEX más alto y el OPEX más bajo; la radio y el móvil, al revés.
- **Casa pasada** (*home passed*) **y casa conectada** (*home connected*). Un operador de cable o de fibra invierte primero en «pasar» frente a cada casa, la quiera o no, y recupera la inversión solo con las que contratan. Por eso la **penetración** (*penetration* o *take rate*: qué porcentaje de casas pasadas se vuelven clientes) es la cifra que más mira la gerencia.
- **Compartido siempre.** Todas las tecnologías comparten algo: el nodo coaxial, el sector de la torre, la celda, el haz del satélite o el **puerto PON** (*PON port*, la salida de la OLT que alimenta a un grupo de casas). La diferencia es cuánta capacidad hay para repartir y entre cuántos. El capítulo 14 explica esa **sobresuscripción** (*oversubscription*).

*Diagrama: **Seis formas de llegar a la casa.** Ahora que conoces las seis, aquí están juntas. Cada fila es una tecnología. A la izquierda, sobre la franja de la casa, el equipo que el cliente tiene en su sala; en el medio, por dónde viaja la señal (la línea gruesa naranja es fibra, la delgada es cable de cobre o coaxial y la punteada es radio); a la derecha, sobre la franja del operador, el primer equipo que la recibe. Fíjate en que casi todas usan fibra en algún tramo: la diferencia está en qué tan cerca de la casa llega.* ([ver el diagrama](https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html#16-diagrama-4))

### Práctica (en la terminal): Mide la latencia de tu propio acceso

El comando **ping** (*ping*, por el eco de un sonar) manda pequeños mensajes de prueba a un equipo y mide cuánto tarda cada uno en ir y volver. Úsalo para ver en qué fila de la tabla cae tu conexión.

```
# Windows
ping -n 20 1.1.1.1

# macOS y Linux
ping -c 20 1.1.1.1
```

1. Al final, anota el tiempo mínimo, el promedio y el máximo (en Windows aparecen como «Mínimo», «Máximo» y «Media»; en macOS y Linux, en la línea `min/avg/max`).
2. Busca en la columna de latencia de la tabla en qué fila cae tu promedio.
3. Si puedes, repite la prueba con la computadora por cable y por Wi-Fi, o compartiendo los datos móviles del celular.

**Qué observar:** 1.1.1.1 es un **servidor** (*server*) público de **DNS** (*Domain Name System*, el sistema que traduce nombres a direcciones) que suele estar cerca, en tu país o en uno vecino, así que el tiempo que ves es sobre todo tu acceso. Con fibra lo normal son pocos milisegundos; con datos móviles, varias decenas y con más saltos entre el mínimo y el máximo. Si el servidor más cercano está en otro país, o si estás conectado a una **VPN** (*Virtual Private Network*, red privada virtual), el número sube porque el camino es más largo.

La velocidad que se vende y la que se usa no son lo mismo. Prueba el laboratorio para ver los rangos reales y la latencia de cada tecnología.

> **Laboratorio interactivo: Velocidades reales y latencias**
>
> Elige qué mirar (bajada, subida o latencia) y ordena las tecnologías. Cada barra va del peor caso habitual al mejor caso; la marca es el valor típico. Lee la nota de abajo: explica por qué el número del anuncio casi nunca es el de la hora pico.
>
> Valores aproximados de la industria, simplificados para comparar. La escala es logarítmica: cada marca vale diez veces la anterior.
>
> Se usa en la página: https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html#16-lab-3

En la vida real, la decisión de qué tecnología usar en una zona no depende de cuál es «mejor», sino de dónde está, cuántas casas hay y cuánto se puede invertir. Una ciudad densa justifica fibra; un caserío disperso en la montaña quizá solo justifique radio o satélite.

> **Laboratorio interactivo: Comparador de tecnologías**
>
> Mueve la distancia a la central, la cantidad de casas por kilómetro de calle y el horizonte de la inversión, y elige el presupuesto por casa. El laboratorio califica cada tecnología para esa zona y explica por qué la mejor opción cambia.
>
> Modelo simplificado: supone que el cobre ya existe y que la red móvil ya cubre la zona, y que todo lo demás se construye desde cero. Los costos están en unidades relativas por casa (presupuesto bajo 1, medio 2, alto 4). Un estudio real usa costos de la zona, la competencia y cuántos clientes se espera ganar.
>
> Se usa en la página: https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html#16-lab-2

> **Así lo hace un operador.** Un operador regional que nació vendiendo Internet por radio en pueblos pequeños suele llegar, tarde o temprano, a la misma decisión: pasar a FTTH. La radio le permitió crecer rápido y con poco capital, pero cada árbol, cada lluvia y cada vecino con un router ruidoso se convertía en una llamada al centro de atención. Al tender fibra, la inversión por casa se multiplicó, pero las visitas técnicas por cliente bajaron, pudo vender planes simétricos y dejó de competir solo por precio. Hoy enfrenta al operador de cable de la ciudad, que mejora su red con DOCSIS más nuevo; a los operadores móviles, que ofrecen Internet fijo con una caja 5G que se instala sola; y en las zonas rurales, al satélite de órbita baja. Su argumento frente a todos es el mismo: una red que no se comparte con celulares, no depende de la luz de la calle y tiene subida igual a la bajada.

> **En la práctica.** Al vender, los argumentos ciertos convencen más que los adjetivos. Frente al cable: la fibra no tiene equipos eléctricos en la calle y ofrece la misma velocidad de subida que de bajada, clave para videollamadas y para subir archivos. Frente al 5G en casa: la capacidad de la fibra no se reparte con los celulares del barrio, así que no cae a la hora pico de la misma manera. Frente al satélite: la latencia de la fibra es de unos pocos milisegundos. Y frente al cobre: la velocidad no depende de la distancia a la central. Lo que no conviene decir es que la fibra «nunca se cae» o que «no se comparte»: un puerto PON también se comparte, y una fibra también se corta. Entender esto también explica las decisiones de inversión: por qué se construye fibra en una zona y no en otra, y por qué un plan cuesta lo que cuesta.

### Pruébate

- **¿Por qué con DSL dos vecinos del mismo plan pueden tener velocidades muy distintas?**
  Respuesta: Porque la señal del cobre se debilita con la distancia: el que vive más lejos de la central o del gabinete recibe menos velocidad.
- **¿Qué tienen en común un nodo de cable, una celda 5G y un puerto PON?**
  Respuesta: Todos reparten una capacidad fija entre varios clientes; la diferencia es cuánta capacidad hay y entre cuántos se reparte.
- **¿Por qué un satélite geoestacionario tiene una latencia tan alta aunque tenga buena velocidad?**
  Respuesta: Porque está a unos 36.000 km: cada pedido sube y baja dos veces esa distancia, y la ida y vuelta ronda el medio segundo (unos 480 ms solo de viaje).
- **Una red de cable se cae en un apagón del barrio aunque el cliente tenga respaldo en casa. ¿Por qué no pasa lo mismo con la fibra?**
  Respuesta: Porque el cable tiene amplificadores eléctricos en la calle y la red FTTH es pasiva: entre la central y la casa no hay nada que necesite electricidad.
- **Si la fibra cuesta tanto de construir, ¿por qué los operadores la eligen?**
  Respuesta: Porque dura más de 25 años, se mejora cambiando solo los equipos de los extremos, tiene poco mantenimiento y da la mayor capacidad; el costo alto es al principio.
- **¿Qué capas cambian entre una conexión por cable y una por fibra?**
  Respuesta: Solo la física y la de enlace. De IP hacia arriba todo funciona igual.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué un satélite geoestacionario tiene que estar justo a unos 36.000 km sobre el ecuador y no a otra altura?
   Pista: busca «órbita geoestacionaria» y «tercera ley de Kepler».
2. ¿Por qué la lluvia fuerte debilita la señal del satélite y qué tienen que ver con eso las bandas Ku y Ka?
   Pista: busca «atenuación por lluvia» (*rain fade*).
3. ¿Qué es el *vectoring* del VDSL2 y cómo combate la diafonía entre los pares de un mismo cable?
4. ¿Qué cambian los *splits* (*mid-split*, *high-split*) y el *full duplex* de DOCSIS 4.0?
   Pista: busca «DOCSIS mid-split high-split».
5. ¿Cómo sigue una antena satelital plana a un satélite que cruza el cielo sin girar ni moverse?
   Pista: busca «antena de fase en arreglo» (*phased array*).
6. ¿Por qué a las bandas de 26 GHz o más se les llama «ondas milimétricas»? ¿Qué relación hay entre la frecuencia y la longitud de onda?

### Para saber más

- [Línea de abonado digital (Wikipedia)](https://es.wikipedia.org/wiki/L%C3%ADnea_de_abonado_digital) · lectura
- [DOCSIS (Wikipedia)](https://es.wikipedia.org/wiki/DOCSIS) · lectura
- [Internet por satélite (Wikipedia)](https://es.wikipedia.org/wiki/Internet_por_sat%C3%A9lite) · lectura
- [FTTH (Wikipedia)](https://es.wikipedia.org/wiki/FTTH) · lectura
