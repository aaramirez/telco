---
titulo: "La planta en el mapa: GIS e inventario de red (OZMap y similares)"
curso: "Cómo funciona un telco"
posicion: "Capítulo 37 de 49"
url: https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La planta en el mapa: GIS e inventario de red (OZMap y similares)

*Una red de fibra que no está dibujada no se puede vender, instalar ni reparar bien: los sistemas de documentación de planta (GIS), como OZMap, registran sobre un mapa cada poste, cable, caja, splitter y fibra, y con eso responden quién puede contratar, en qué puerto conectar al cliente y a quién afecta un corte.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html.

Un operador de fibra tiene miles de kilómetros de cable colgados de postes o enterrados en **ductos** (*ducts*), los tubos subterráneos por donde pasan los cables, miles de cajas en las esquinas y, dentro de cada cable, decenas de hilos de vidrio que se **empalman** (*splice*), es decir, se unen, uno por uno. A todo eso se le llama la **planta externa** (*outside plant*). Es la parte más cara de la red y la más difícil de ver: no avisa cuando está mal documentada, simplemente hace que las cosas salgan mal más tarde.

Este capítulo trata de cómo se dibuja esa planta en un mapa digital, qué preguntas responde ese mapa y por qué mantenerlo al día es un trabajo de todos, no solo de los ingenieros.

> **Imagínalo así.** El plano de tuberías de una ciudad: sin él, cada excavación es a ciegas y se rompe lo que no se veía. Con él, se sabe qué tubo pasa por cada calle, qué casas alimenta y qué válvula cerrar cuando algo revienta. La red de fibra es una tubería de luz, y el mapa es su plano.

*Diagrama: **Dónde estamos.** En el mapa de sistemas, este capítulo vive en el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), en la parte del inventario. En la cadena de valor toca cinco eslabones que se apoyan en el mismo mapa: dónde hay cobertura, cómo es la red, dónde se puede vender, cómo se instala y cómo se opera.* ([ver el diagrama](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html#37-diagrama-1))

## Por qué documentar la planta

Imagina tres escenas de un mismo día. A las nueve, un vendedor cierra un contrato en una casa que parecía tener cobertura; a las tres, el técnico llega y la caja del poste está llena. A las once, una retroexcavadora corta un cable y el **NOC** (*Network Operations Center*, centro de operaciones de red) ve caer decenas de **ONT** (*Optical Network Terminal*, terminal de red óptica), los equipos de fibra de las casas, pero no sabe dónde está el corte ni a quién avisar. A las cinco, un ingeniero diseña una ampliación sin saber que dos cuadras más allá había fibras libres en un cable que ya estaba tendido.

Las tres escenas tienen la misma causa: la planta no está dibujada, o está dibujada mal. Un **sistema de información geográfica** (**GIS**, *Geographic Information System*) para planta de telecomunicaciones es un mapa digital donde cada elemento de la red tiene su lugar, sus datos y sus conexiones. Con él, el vendedor consulta la **viabilidad** (*feasibility*), si se puede instalar en esa dirección, antes de vender, el NOC ve el tramo cortado y la lista de clientes afectados, y el ingeniero diseña sobre lo que realmente existe.

## Inventario físico e inventario lógico

El capítulo 36 presentó las dos mitades del inventario: la física (lo que se puede tocar) y la lógica (lo que se configura). Los GIS de planta se especializan en la mitad física, y la organizan en **capas** (*layers*) apiladas sobre el mapa, como hojas transparentes:

*Diagrama: **Las capas del inventario de planta.** De abajo hacia arriba: el mapa base (calles y manzanas), la infraestructura que sostiene la red (postes, ductos, cámaras), los cables y sus fibras, los equipos pasivos (cajas de empalme, splitters y cajas terminales), los servicios (qué puerto de qué caja usa cada cliente) y los clientes. Cada capa se apoya en la de abajo, y la columna de la derecha dice qué pregunta responde.* ([ver el diagrama](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html#37-diagrama-2))

Las capas de abajo cambian poco: una calle o un poste duran años. Las de arriba cambian todos los días, con cada instalación y cada baja. Por eso el mapa necesita dos tipos de cuidado: un buen **levantamiento** (*survey*) inicial, el recorrido en campo para registrar lo que existe, y una disciplina diaria para registrar cada cambio.

## Qué se dibuja: postes, ductos, cables, cajas, splitters, fibras y clientes

Un GIS de planta no dibuja líneas sueltas; cada elemento es un objeto con datos:

- **Postes y ductos**: dónde están, de quién son (muchas veces se alquilan a la empresa eléctrica) y qué cables llevan.
- **Cables**: su recorrido sobre el mapa, su largo, su tipo y cuántas fibras tienen (12, 24, 48, 144…). Un cable **troncal** (*feeder*) sale de la central; los de **distribución** (*distribution*) reparten por el barrio.
- **Cajas de empalme** (*splice closures*): donde un cable se une con otro o se ramifica. Adentro se decide qué fibra sigue hacia dónde.
- **Splitters** (divisores ópticos), que reparten la luz de una fibra entre varias: dónde están (en la central, en una caja de empalme o en la caja terminal), de qué relación (1:4, 1:8, 1:16) y qué salidas están usadas.
- **Cajas terminales (CTO**, cajas de terminación óptica, en inglés *fiber access terminal*): las cajitas en el poste donde se conecta la **acometida** (*drop*), el cable que llega a cada cliente, con su número de puertos y cuáles están ocupados.
- **Clientes**: la dirección, el puerto que usan y la acometida que los une a la caja.

*Diagrama: **Un barrio en el GIS.** Así se ve un tramo de planta en un mapa: la central con la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las ONT de una zona; el cable troncal que recorre la avenida, una caja de empalme con un splitter, los cables de distribución que suben por las calles, las cajas terminales en los postes con sus puertos ocupados y libres, y las casas conectadas con su acometida. La leyenda de abajo explica cada símbolo.* ([ver el diagrama](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html#37-diagrama-7))

### Práctica (en el navegador): Busca postes y gabinetes en un mapa abierto

Abre [OpenStreetMap](https://www.openstreetmap.org/), un mapa del mundo hecho por voluntarios y libre de usar, y acércate a tu barrio o al centro de tu ciudad.

1. En la barra de la derecha, toca el botón **Consultar objetos** (el del signo de pregunta) y haz clic sobre una esquina o un poste que conozcas.
2. Abre los objetos de la lista y mira sus **etiquetas** (*tags*, pares de clave y valor que describen cada objeto): `power=pole` es un poste eléctrico y `man_made=street_cabinet`, un gabinete en la calle.
3. Haz clic en una calle y fíjate en que también es un objeto con datos: nombre, tipo y, a veces, el sentido del tránsito.

**Qué observar:** el mapa no es un dibujo, es una base de datos con forma de mapa: cada objeto tiene una ubicación y sus datos, igual que en un GIS de planta. Lo que no verás es la fibra: los cables, las fusiones y los puertos de un operador son información privada y viven en su propio GIS. Según tu zona, puede haber pocos postes mapeados; depende de cuánto hayan trabajado los voluntarios.

## El empalme fibra por fibra

Dentro de un cable de 48 fibras viajan 48 caminos de luz independientes. En cada caja de empalme, el técnico decide qué fibra del cable que entra se une con qué fibra del cable que sale, o con qué entrada de un splitter. Esas uniones se hacen por **fusión** (*fusion splicing*): los dos extremos de vidrio se alinean y se sueldan con un arco eléctrico.

Para no perderse, las fibras se identifican por **colores**, agrupadas en tubos que también tienen color: azul, naranja, verde, marrón, gris, blanco, rojo, negro, amarillo, violeta, rosa y celeste, en un orden normalizado. «Tubo 2, fibra verde» identifica un hilo exacto dentro del cable.

*Diagrama: **Una caja de empalme por dentro.** A la izquierda entra el cable troncal; a la derecha salen dos cables de distribución. Las líneas de colores son las fusiones: la fibra azul del troncal sigue directo por un cable de distribución; la naranja entra a un splitter 1:8 cuyas salidas alimentan otro cable; las demás fibras siguen de largo sin cortarse, reservadas para el futuro. El GIS guarda exactamente este dibujo para cada caja.* ([ver el diagrama](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html#37-diagrama-8))

Si el mapa solo dijera «hay un cable entre la central y el barrio», no serviría para trazar el camino de un cliente. Lo que hace útil al GIS es que registra cada fusión: así puede seguir la luz hilo por hilo, como se verá más adelante.

## Viabilidad de venta: ¿hay una caja con puerto libre cerca de esta dirección?

La pregunta más frecuente que recibe el mapa viene de ventas: ¿se puede instalar en esta dirección? El capítulo 36 la planteó como factibilidad; aquí se ve cómo la responde el GIS, paso a paso.

*Diagrama: **Viabilidad de venta, paso a paso.** El tiempo corre hacia abajo. Ventas ingresa la dirección del cliente desde el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el sistema con la ficha de cada cliente; el GIS la convierte en un punto del mapa; busca las cajas terminales dentro del alcance de una acometida; revisa cuáles tienen puertos libres y le pregunta al gestor de la OLT si la cadena hacia atrás tiene capacidad, es decir, si el puerto **PON** (*Passive Optical Network*, red óptica pasiva), la salida de la OLT que reparte una fibra entre decenas de casas, no va saturado; y responde a ventas con la caja, la distancia y el puerto sugerido, o con un «no viable» y el motivo.* ([ver el diagrama](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html#37-diagrama-3))

Dos detalles hacen la diferencia en la práctica. El primero es la **geocodificación** (*geocoding*): convertir una dirección escrita («Calle 5 n.º 120, casa del fondo») en un punto exacto del mapa. En muchos barrios de América Latina las direcciones son ambiguas, y un punto mal ubicado da una respuesta equivocada. El segundo es que la distancia que importa es la del recorrido real de la acometida, siguiendo postes y calles, no la línea recta.

### Práctica (en el navegador): Geocodifica una dirección y mide el recorrido de una acometida

En [OpenStreetMap](https://www.openstreetmap.org/), escribe en el buscador de arriba a la izquierda una dirección conocida: la de una plaza, una escuela o un edificio público (no hace falta que sea la tuya).

1. Escríbela de dos o tres maneras distintas («Calle 5 120», «C. 5 #120», con y sin el barrio) y anota dónde cae el marcador cada vez.
2. Haz clic derecho en un punto del mapa y elige **Mostrar dirección**: es la **geocodificación inversa** (*reverse geocoding*, del punto a la dirección).
3. Con el botón de **indicaciones** (la flecha junto al buscador), pide el recorrido **a pie** desde esa dirección hasta la esquina más cercana y anota la distancia.

**Qué observar:** con direcciones ambiguas el marcador salta de lugar o no aparece: es el mismo problema que enfrenta la consulta de viabilidad. Y la distancia a pie, por las calles, es mayor que la línea recta entre los dos puntos: la acometida también sigue postes y calles, no vuela por encima de las casas.

## Reservar el puerto al vender y confirmarlo al instalar

Que haya un puerto libre a la hora de vender no garantiza que siga libre el día de la instalación: otro vendedor puede venderlo en la misma tarde. Por eso los operadores ordenados **reservan** el puerto en el momento de la venta. La reserva lo saca de la lista de disponibles durante un plazo, hasta que se instala o se cancela.

*Diagrama: **Instalación documentada.** El tiempo corre hacia abajo. Al vender, el GIS reserva el puerto; la orden de trabajo lleva ese puerto a la app del técnico; el técnico conecta la acometida, mide la luz y confirma en la app el puerto realmente usado, con fotos; el GIS pasa el puerto de reservado a ocupado y dibuja la acometida; el gestor de la OLT activa la ONT. Si el técnico usó otro puerto, el mapa se corrige en ese mismo momento.* ([ver el diagrama](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html#37-diagrama-4))

La confirmación es tan importante como la reserva. Si el técnico encuentra el puerto reservado ocupado (por una instalación vieja que nunca se registró) y conecta al cliente en otro, ese cambio tiene que volver al mapa. Si no vuelve, la próxima venta en esa caja usará datos falsos, y el error se multiplica.

## Trazar el camino óptico de un cliente, de la OLT a la roseta

Con todas las fusiones registradas, el GIS puede hacer algo muy útil: **trazar** (*trace*) el camino completo de la luz de un cliente. Desde el puerto PON de la OLT, por qué fibra del cable troncal sale, en qué caja de empalme entra a qué splitter, por qué salida y qué fibra del cable de distribución sigue, a qué caja terminal llega, por qué puerto, y hasta la **roseta** (*optical wall outlet*), la cajita en la pared de la casa donde termina la fibra.

Ese trazado sirve para diagnosticar. Cada elemento del camino le quita un poco de luz a la señal: los splitters, mucho; los empalmes y los conectores, poco; la fibra, un poco por kilómetro. Sumando esas pérdidas se calcula el **presupuesto óptico** (*optical power budget*): cuánta luz debería llegarle a la ONT. Si la ONT mide bastante menos que lo calculado, hay algo dañado en el camino, y el trazado dice dónde buscar.

> **Laboratorio interactivo: Sigue la fibra**
>
> Elige un cliente y sigue su camino de luz desde la OLT, por cada splitter y cada empalme, hasta su casa. La tabla suma la pérdida de cada tramo y compara la luz que debería llegar con la que mide la ONT. Activa una falla para ver cómo el trazado ayuda a encontrarla.
>
> Valores de ejemplo, redondeados de hojas de datos públicas: transmisor de la OLT +4 dBm; fibra 0,3 dB por kilómetro; empalme por fusión 0,05 dB; conector 0,5 dB; splitter 1:4, 7,3 dB; splitter 1:8, 10,5 dB (los mismos valores de hoja de datos del capítulo 17). La ONT deja de funcionar por debajo de unos −28 dBm. El dBm mide potencia: cada 3 dB menos es la mitad de luz.
>
> Se usa en la página: https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html#37-lab-6

## Impacto de un corte: qué clientes quedan sin servicio

La misma información, recorrida al revés, responde la pregunta más urgente del NOC: si se corta este cable aquí, **¿a quién afecta?** El GIS sigue todas las fibras que pasan por el punto del corte, todos los splitters que alimentan y todas las cajas terminales que cuelgan de ellos, hasta llegar a la lista de clientes.

Con esa lista, el NOC hace tres cosas a la vez: despacha a la **cuadrilla** (*field crew*), el equipo de técnicos, al punto exacto, avisa a atención al cliente para que responda «hay una falla en tu zona» antes de que lleguen las llamadas, y prioriza a los clientes empresa con acuerdos de servicio (**SLA**, *Service Level Agreements*, acuerdos de nivel de servicio), que fijan tiempos máximos de reparación. El capítulo 45 recorre ese proceso completo.

> **Laboratorio interactivo: ¿Quién se queda sin servicio?**
>
> Marca un corte en cualquier tramo de la red del barrio. El mapa ilumina los clientes afectados y cuenta cuántos son. Prueba cortar el cable troncal, un cable de distribución y una sola acometida.
>
> También puedes tocar un tramo del mapa o una casa para cortar su acometida. La casa de borde grueso es un cliente empresa.
>
> Se usa en la página: https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html#37-lab-5

## Proyectar la red: diseño de nuevas zonas y cálculo de materiales

El GIS no solo documenta lo que existe; también es la mesa de dibujo de lo que se va a construir. Para llevar fibra a un barrio nuevo, el ingeniero dibuja sobre el mapa base: por qué postes irá el cable, dónde van las cajas de empalme y las terminales, qué relación de splitter usar y cuántos hogares quedarán cubiertos (los **hogares pasados**, *homes passed*, una métrica clave del negocio).

Del dibujo salen dos cosas automáticamente. Una es la **lista de materiales** (*bill of materials*): metros de cable de cada tipo, cantidad de cajas, splitters, herrajes y empalmes, que se convierte en presupuesto y en pedido de compra. La otra es el **presupuesto óptico** de cada camino, para comprobar antes de construir que la luz alcanzará al cliente más lejano. El capítulo 39 cuenta el proceso completo de construir una zona.

### Práctica (en el navegador): Dibuja un tramo de red y calcula sus materiales

Abre [geojson.io](https://geojson.io/), un editor de mapas en el navegador que no pide registro, y busca una avenida de tu ciudad.

1. Con la herramienta de **línea**, dibuja un cable troncal de unas cinco cuadras siguiendo la avenida. Selecciónalo y anota su largo (*Length*), que la herramienta calcula sola.
2. Con la herramienta de **punto**, marca tres cajas terminales a lo largo del cable. A cada una agrégale propiedades inventadas: `tipo` = `CTO`, `puertos` = `8`, `ocupados` = `3`.
3. Mira el panel de texto: el dibujo se convirtió en **GeoJSON**, un formato abierto para guardar objetos de mapa con sus datos.
4. Haz la lista de materiales: los metros de cable más un 10 % de reserva, tres cajas y un juego de herrajes por cada **vano** (*span*, el tramo entre dos postes), suponiendo un poste cada 40 metros (la cifra es de ejemplo).

**Qué observar:** con un dibujo y unas pocas propiedades ya tienes el germen de una lista de materiales y de un mapa que se puede consultar: «¿qué caja tiene puertos libres?» es una pregunta a esas propiedades. Un GIS de planta hace lo mismo con miles de objetos conectados entre sí. Lo que dibujes se queda en tu navegador; no cargues datos de ninguna red real.

## Ejemplos de herramientas: OZMap y otros GIS de planta, NetBox para el inventario lógico y las direcciones IP

Hay varias familias de herramientas, y cada una cubre una parte del inventario:

- **GIS de planta para fibra**: OZMap es un ejemplo del mercado, muy usado por proveedores de Internet (**ISP**, *Internet Service Providers*) de América Latina; dibuja postes, cables, cajas y fusiones sobre el mapa, calcula viabilidad y presupuesto óptico, y tiene una app para técnicos. Hay otras alternativas comerciales con enfoques parecidos, y también quien construye la suya sobre un GIS general como QGIS, un programa de mapas de **código abierto** (*open source*), con el código publicado y libre de usar.
- **Inventario lógico y de centro de datos** (*data center*): NetBox es una herramienta de código abierto muy difundida para documentar equipos, **racks** (bastidores donde se montan los equipos), **interfaces** (los puertos de red de cada equipo), conexiones, **VLAN** (*Virtual LAN*, red local virtual), que separan el tráfico por servicio, y, sobre todo, la administración de **direcciones IP** (*Internet Protocol address*, dirección del protocolo de Internet), el número que identifica a cada equipo en la red (lo que se llama **IPAM**, *IP Address Management*, gestión de direcciones IP). No dibuja la planta externa sobre el mapa, pero es una buena **fuente de verdad** (*source of truth*), el sistema que manda cuando dos datos no coinciden, para la parte lógica.
- **Módulos de mapa en plataformas de gestión para ISP**: algunas de las plataformas del capítulo 34 incluyen un mapa básico con cajas y clientes, suficiente para empezar.

*Diagrama: **Qué guarda cada tipo de herramienta.** Las filas son los datos del inventario y las columnas, tres tipos de herramienta. Un cuadro verde indica que esa herramienta es una buena fuente de verdad para ese dato; uno ámbar, que lo cubre a medias; uno punteado, que no lo cubre. La lección es que ninguna cubre todo: hay que decidir cuál manda en cada dato e integrarlas.* ([ver el diagrama](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html#37-diagrama-9))

## Integración con ventas, gestor de OLT, órdenes de trabajo y NOC

El mapa vale por las preguntas que responde a otros sistemas. Las integraciones típicas son cuatro:

- **Ventas y CRM** consultan la viabilidad y reservan el puerto al cerrar la venta.
- **Órdenes de trabajo** llevan el puerto reservado a la app del técnico y traen de vuelta la confirmación, las fotos y la potencia medida.
- **El gestor de la OLT** aporta lo que está vivo: qué ONT están en línea en cada puerto PON y con cuánta luz. Cruzarlo con el mapa detecta diferencias entre lo dibujado y lo conectado.
- **El NOC** recibe la lista de clientes afectados por un corte y la ubicación del tramo.

*Diagrama: **El GIS en el centro.** El inventario de planta en el medio y, alrededor, los cuatro sistemas que lo consultan o lo alimentan. Cada flecha dice qué viaja en cada sentido: ventas pregunta por viabilidad y recibe un puerto; la orden de trabajo lleva el puerto y trae la confirmación; el gestor de la OLT aporta las ONT en línea; el NOC recibe los clientes afectados.* ([ver el diagrama](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html#37-diagrama-10))

## Cuando el mapa no coincide con la calle: la deuda de documentación

Todo lo anterior supone que el mapa dice la verdad. En la práctica, casi ningún operador tiene su planta documentada al cien por ciento. Hay redes construidas a las apuradas que nunca se dibujaron, reparaciones de emergencia que cambiaron empalmes sin registrarlos, instalaciones donde el técnico usó otro puerto y no lo anotó, y bajas que liberaron puertos que el mapa sigue dando por ocupados. A esa diferencia acumulada se le llama **deuda de documentación** (*documentation debt*).

Como toda deuda, cobra intereses: ventas que no se pueden instalar, visitas fallidas, cortes que tardan más en localizarse y ampliaciones que se construyen donde no hacían falta. Pagarla requiere dos cosas. Primero, **levantamientos** en campo para recorrer zonas y corregir el mapa. Segundo, y más importante, **no seguir endeudándose**: que ninguna orden de trabajo se cierre sin confirmar el puerto, que las reparaciones de emergencia se documenten después, y que la **conciliación** (*reconciliation*), la comparación registro por registro, entre el mapa y las ONT en línea corra todos los días.

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región tenía una tasa alta de instalaciones fallidas: el técnico llegaba y no había puerto, o la caja estaba demasiado lejos. El problema venía de vender con un mapa de cobertura por zonas, que decía «hay fibra en este barrio» sin mirar cajas ni puertos. El cambio fue obligar a que cada venta pasara por la consulta de viabilidad en el GIS, con la dirección geocodificada, la caja y el puerto concretos, y reservar ese puerto en el mismo momento. Al principio la consulta rechazó ventas que antes se aceptaban, y eso generó quejas en el área comercial. Pero las instalaciones fallidas bajaron, las que quedaban apuntaban a errores del mapa que se corrigieron uno por uno, y los rechazos se convirtieron en una lista de lugares donde valía la pena ampliar la red.

> **En la práctica.** El mapa de la planta une a tres áreas que rara vez se sientan juntas: ventas vende donde hay puertos, instalaciones conecta en el puerto correcto y el NOC sabe al instante a quién avisar ante un corte. Cualquiera que toque la red (un técnico que cambia un puerto, un vendedor que fuerza una venta, un ingeniero que repara de urgencia) puede sumar deuda de documentación o ayudar a pagarla. Mantener el mapa al día no es burocracia: es lo que permite vender, instalar y reparar sin adivinar.

### Pruébate

- **¿Qué es un GIS de planta y qué guarda?**
  Respuesta: Un mapa digital de la red física: postes, ductos, cables, fibras, cajas de empalme, splitters, cajas terminales y clientes, cada uno con sus datos y sus conexiones.
- **¿Por qué se reserva el puerto al vender?**
  Respuesta: Para que nadie más lo venda antes de la instalación. La reserva lo saca de los disponibles hasta que se instala o se cancela.
- **¿Para qué sirve registrar cada fusión en las cajas de empalme?**
  Respuesta: Para poder trazar el camino de la luz hilo por hilo, calcular el presupuesto óptico y saber qué clientes cuelgan de cada fibra.
- **Se corta un cable de distribución. ¿Cómo sabe el NOC a quién afecta?**
  Respuesta: El GIS sigue las fibras de ese cable hasta los splitters y las cajas terminales que alimentan, y de ahí a los clientes conectados en cada puerto.
- **¿Qué diferencia a NetBox de un GIS de planta como OZMap?**
  Respuesta: NetBox documenta sobre todo el inventario lógico y de equipos (interfaces, VLAN, direcciones IP); un GIS de planta dibuja la red física externa sobre el mapa, con cables, cajas y fusiones.
- **¿Qué es la deuda de documentación y cómo se evita que crezca?**
  Respuesta: La diferencia acumulada entre el mapa y la red real. Se evita confirmando el puerto en cada instalación, documentando las reparaciones y conciliando a diario el mapa con las ONT en línea.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué norma fija el orden de colores de las fibras (azul, naranja, verde…) y por qué en algunos países se usa otro orden?
   Pista: busca «TIA-598 código de colores fibra óptica».
2. ¿Por qué la pérdida de un splitter crece con 10·log10 de la división, y cuánto pierden un 1:32 y un 1:64?
   Pista: busca «pérdida de inserción de un splitter óptico» y «decibelio».
3. ¿Qué es un empalme mecánico y en qué casos se usa en lugar de la fusión?
4. ¿Qué son la latitud y la longitud, y qué es el sistema de referencia WGS 84 que usan el GPS y casi todos los mapas digitales?
   Pista: busca también «proyección Mercator».
5. ¿Cómo se regula en tu país el uso de los postes de la empresa eléctrica por parte de los operadores de telecomunicaciones?
   Pista: busca «compartición de infraestructura» y el nombre de tu regulador.

### Para saber más

- [OSS: los sistemas que operan la red, el curso que lo lleva a fondo](https://aaramirez.github.io/oss/temario.html) · curso
- [GPON: la red óptica pasiva, el curso que lo lleva a fondo](https://aaramirez.github.io/gpon/temario.html) · curso
- [Sistema de información geográfica (Wikipedia)](https://es.wikipedia.org/wiki/Sistema_de_informaci%C3%B3n_geogr%C3%A1fica) · lectura
- [OZMap, sitio del producto, en portugués](https://ozmap.com.br/) · lectura
- [Documentación de NetBox, en inglés](https://netboxlabs.com/docs/netbox/) · lectura
- [Passive optical network, en inglés (Wikipedia)](https://en.wikipedia.org/wiki/Passive_optical_network) · lectura
