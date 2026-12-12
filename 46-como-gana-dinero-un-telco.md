---
titulo: "Cómo gana dinero un telco"
curso: "Cómo funciona un telco"
posicion: "Capítulo 46 de 49"
url: https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cómo gana dinero un telco

*Un telco invierte mucho por adelantado para construir la red y recupera esa inversión cobrando poco cada mes a muchos clientes durante años, así que su negocio depende de llenar la red, retener clientes y gastar poco en operarla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html.

A lo largo del libro seguimos el viaje de un clic por cables, equipos y sistemas. Este capítulo mira el mismo viaje con otros lentes: los del dinero. ¿Quién pagó la **fibra** (*fiber*, el cable de vidrio que lleva la luz) que pasa frente a tu casa? ¿Cuánto tiene que quedarse un cliente para que esa fibra se pague? ¿Por qué una **visita técnica** (*truck roll*) de más o un cliente que se va a los pocos meses pesan tanto en los números?

No hace falta saber contabilidad. Basta con cinco o seis ideas, y casi todas caben en la analogía de la autopista.

> **Imagínalo así.** Construir una autopista de peaje: se invierte todo al principio y se recupera de a poco, siempre que pasen suficientes autos y no se vayan a otra ruta.

*Diagrama: **Dónde estamos.** Este capítulo no mira un sistema en particular sino el negocio entero: cómo la inversión en red, las ventas, la factura, el cobro y la retención se convierten en dinero. Por eso enciende el **BSS** (*Business Support Systems*, sistemas de soporte al negocio), donde viven los ingresos, y los eslabones de la **cadena de valor** (*value chain*, la secuencia de actividades con que el operador crea y entrega el servicio) que más mueven los números. A su lado aparecen el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), que manejan la red, y el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), donde se registran las ventas y los contactos de cada cliente.* ([ver el diagrama](https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html#46-diagrama-1))

## Un negocio de infraestructura

Un telco se parece más a una empresa de agua o de electricidad que a una tienda. La tienda compra un producto, lo vende con un **margen** (*margin*, la diferencia entre lo que cobra y lo que le costó) y repite. El telco, en cambio, primero construye una red enorme, que cuesta mucho y tarda meses o años en estar lista, y solo después empieza a vender. Cada cliente paga una cuota pequeña comparada con lo que costó llevarle la fibra, pero la paga todos los meses durante años.

Ese orden, **gastar primero y cobrar después**, define todo lo demás:

- Al principio, el operador pierde dinero. Cada zona nueva es un hoyo que hay que llenar.
- El hoyo se llena con la cuota mensual de muchos clientes, así que importa **cuántos** se conectan en cada zona.
- También importa **cuánto tiempo** se quedan, porque un cliente que se va a los seis meses no alcanza a pagar lo que costó conectarlo.
- Y importa **cuánto cuesta atenderlos** cada mes, porque eso es lo que se resta de la cuota antes de que algo quede para pagar la red.

Por eso las palabras que más se oyen en las reuniones de resultados de un telco son ocupación, permanencia y eficiencia. Las siglas que siguen son solo los nombres técnicos de esas tres preocupaciones.

## CAPEX y OPEX

Los gastos de un telco se separan en dos cajones, y conviene tener claro cuál es cuál.

El **CAPEX** (de *capital expenditure*, gasto de capital) es lo que se compra o se construye una vez y dura años: la fibra tendida, los postes y ductos, las cajas con **splitters** (divisores ópticos), la **OLT** (*Optical Line Terminal*, terminal de línea óptica) de la central, los **routers** (enrutadores) del **core** (núcleo de la red), los **servidores** (*servers*), las **ONT** (*Optical Network Terminal*, terminal de red óptica) que se instalan en las casas. Es la autopista. En el **balance** (*balance sheet*, el estado contable que muestra lo que la empresa tiene y lo que debe) se reparte entre los años de **vida útil** (*useful life*) del equipo, lo que se llama **depreciación** (*depreciation*): una fibra puede durar veinte años o más; una ONT, cinco o seis.

El **OPEX** (de *operating expenditure*, gasto de operación) es lo que se paga todos los meses para que la autopista funcione: sueldos, alquiler de espacios en postes y centrales, electricidad, la salida a Internet que se compra a otros operadores, licencias de software, el **centro de atención** (*contact center*), los vehículos de los técnicos, las reparaciones. Es el peaje que el propio operador paga para mantener la vía abierta.

La diferencia importa porque las decisiones cambian de cajón. Comprar una OLT más potente es CAPEX; alquilar capacidad a otro operador es OPEX. Hacer una instalación bien hecha cuesta un poco más de CAPEX (mejor conector, mejor fijación del cable), pero ahorra OPEX en visitas de reparación durante años.

> **En la práctica.** Cuando oigas «esto es CAPEX» en una reunión, piensa «es algo que se compra una vez y dura años». Cuando oigas «esto sube el OPEX», piensa «es un gasto que vamos a pagar todos los meses mientras exista». Muchas discusiones de presupuesto son, en el fondo, decidir en qué cajón conviene poner el gasto.

## Pasar casas frente a conectar casas: la penetración

La inversión en red se hace por **zonas**, no por clientes. Para llevar fibra a una calle hay que tender el cable por toda la calle, aunque al principio solo una casa quiera el servicio. A cada vivienda frente a la que ya pasa la red, aunque todavía falte la **acometida** (*drop*, el cable que va de la caja a la casa) para conectarla, se le llama **hogar pasado** (*home passed*, en inglés). A la que de verdad compró el servicio y está activa, **hogar conectado** (*home connected*).

La relación entre los dos es la **penetración** o *take rate*: de cada cien hogares pasados, cuántos son clientes. Si una zona tiene 1.000 hogares pasados y 350 clientes, la penetración es del 35 %.

La penetración es el número que más influye en si una zona gana o pierde dinero, porque el costo de pasar los hogares ya se gastó, haya muchos o pocos clientes. Con pocos clientes, cada uno carga con una parte enorme de la red. Con muchos, la carga se reparte. El diagrama siguiente lo muestra con un **puerto PON** (*PON port*; **PON** es *Passive Optical Network*, red óptica pasiva), la unidad mínima de la red de fibra.

*Diagrama: **La economía de un puerto PON.** Un puerto de la OLT y su árbol de splitters cubren 64 hogares pasados. Pasarlos cuesta lo mismo con 13 clientes que con 38: lo que cambia es entre cuántos se reparte. Las tres columnas muestran cuánto cuesta, en promedio, cada cliente conectado con penetración del 20 %, del 40 % y del 60 %. La parte azul es la red repartida; la naranja, lo que cuesta conectar a cada cliente. Los montos son de ejemplo, en dólares, para ver la proporción.* ([ver el diagrama](https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html#46-diagrama-3))

Con estos números de ejemplo, pasar de 20 % a 60 % de penetración baja el costo por cliente de unos 1.700 a unos 750 dólares, sin cambiar un solo metro de fibra. Por eso, después de construir una zona, la tarea más rentable del operador es **llenarla**: vender casa por casa donde la red ya existe. Y por eso también el **análisis de demanda** (*demand analysis*, capítulo 48) es tan importante antes de construir: una zona con mucha competencia o con poco poder adquisitivo puede quedarse para siempre en el 15 %.

## ARPU, churn y costo de adquisición

Con la red construida y los clientes conectados, hay tres números que cuentan cómo va el negocio día a día.

El **ARPU** (*average revenue per user*, ingreso promedio por usuario) es cuánto paga, en promedio, cada cliente al mes. Si una base de 10.000 clientes factura 250.000 dólares al mes, el ARPU es 25 dólares. El ARPU sube cuando los clientes pasan a planes más rápidos, cuando suman servicios (televisión, telefonía, **Wi-Fi** extendido: equipos que amplían la red inalámbrica IEEE 802.11 de la casa) o cuando el precio se actualiza. Baja con descuentos, promociones eternas y guerras de precios.

El **churn** (tasa de bajas) es qué porcentaje de clientes se va cada mes. Un churn del 2 % mensual parece pequeño, pero significa que en un año se fue casi uno de cada cuatro clientes y hubo que conseguir otros tantos solo para quedar igual. Un cliente se va por precio, por mudanza, por una oferta mejor de la competencia o, muy a menudo, por cansancio: fallas repetidas, una atención que no resolvió, una factura con un cobro que no entendió.

El **CAC** (*customer acquisition cost*, costo de adquisición de cliente) es cuánto cuesta conseguir cada cliente nuevo: publicidad, comisiones de vendedores, promociones del primer mes. En un telco de fibra se le suele sumar el **costo de conexión** (*connection cost*): la ONT, el cable de acometida desde la caja hasta la casa y la mano de obra del técnico. Es el dinero que sale antes de que el cliente pague su primera factura.

El siguiente diagrama abre la cuota mensual de un cliente típico para ver a dónde va cada dólar.

*Diagrama: **A dónde va la cuota de un cliente.** Se lee de izquierda a derecha, como una cascada. La primera barra es lo que paga el cliente; cada escalón que baja es un costo que se descuenta; la última barra es lo que queda cada mes para pagar la red y la conexión de ese cliente. Entre los costos aparece el **tránsito IP** (*IP transit*, la salida a Internet que se compra a otros operadores). Los montos son de ejemplo y cambian mucho entre operadores y países.* ([ver el diagrama](https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html#46-diagrama-4))

Lo que queda al final de la cascada se llama **margen** por cliente. En el ejemplo son 10 dólares de cada 25. Con ese margen hay que devolver todo lo que se invirtió: la parte de la red que le toca y su costo de adquisición y conexión.

### Práctica (en el navegador): Encuentra el ARPU y el churn en los resultados de un operador que cotiza en bolsa

Las empresas que cotizan en bolsa publican sus resultados cada trimestre, y los telcos casi siempre incluyen el ARPU y el churn. Entra a la sección de inversionistas (*investors*) de un operador con presencia en la región que cotice en bolsa, por ejemplo [Millicom](https://www.millicom.com/investors/reports-and-presentations/) o [Telefónica](https://www.telefonica.com/es/accionistas-inversores/informacion-financiera/).

1. Abre la presentación o el informe del último trimestre (*quarterly results*, resultados trimestrales).
2. Busca con Ctrl+F (Cmd+F en Mac) las palabras «ARPU» y «churn».
3. Anota el ARPU de un servicio de hogar (*home* o *fixed*, fijo) en un país y su churn mensual. Fíjate en qué moneda está.
4. Estima cuántos meses se queda en promedio un cliente: 1 dividido entre el churn mensual. Con un churn del 2 %, son 50 meses.

**Qué observar:** el ARPU cambia mucho entre países y entre servicios fijos y móviles, y el churn mensual de un operador grande suele estar entre el 1 % y el 3 %. Unos informes dan el ARPU de toda la base y otros solo de un segmento: lee siempre la nota que explica cómo lo calculan. Son datos públicos; úsalos para aprender a leer los números, no como referencia de ningún operador en particular.

## Valor del cliente en el tiempo

Si cada cliente deja 10 dólares de margen al mes y costó 330 dólares conseguirlo y conectarlo, hacen falta 33 meses solo para recuperar ese gasto. Ese plazo se llama **período de recuperación** o *payback*. Antes de él, el cliente todavía es una deuda; después, empieza a dejar ganancia.

El **LTV** (*lifetime value*, valor del cliente en el tiempo) es todo el margen que un cliente deja mientras se queda. Una forma sencilla de estimarlo es dividir el margen mensual por el churn: con 10 dólares de margen y un churn del 1,5 % mensual, el cliente promedio se queda unos 67 meses y deja unos 670 dólares. Si el churn sube al 3 %, se queda unos 33 meses y deja apenas 330: justo lo que costó. Ese cliente no dio ganancia; solo devolvió lo que se invirtió en él.

Por eso los operadores miran la relación **LTV/CAC**. Si el valor de un cliente es tres o más veces lo que costó conseguirlo, el negocio es sano. Si se acerca a uno, cada venta nueva es un esfuerzo que no deja nada.

*Diagrama: **El dinero de un cliente, mes a mes.** Como en un diagrama de secuencia, el tiempo corre hacia abajo. Las flechas rosadas son dinero que sale del operador hacia proveedores, vendedores y técnicos; las verdes, dinero que entra del cliente. A la derecha, el saldo acumulado de ese cliente: empieza en negativo el día de la instalación, se va acercando a cero con cada cuota y recién en el mes 33 empieza a dejar ganancia. Si el cliente se va antes, la pérdida queda.* ([ver el diagrama](https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html#46-diagrama-5))

Ahora juntemos todo: una zona entera, con su red, sus clientes que llegan y se van, y su **caja acumulada** (*cumulative cash flow*, el dinero que entró menos el que salió hasta la fecha). Prueba ser el dueño de un telco pequeño.

> **Laboratorio interactivo: Mi primer telco**
>
> Elige cuántos hogares pasa tu red, cuánto cuesta pasar cada uno, el precio del plan, la penetración que alcanzas y el churn. La curva muestra la caja acumulada durante diez años: el punto donde cruza el cero es cuándo se recupera la inversión.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html#46-lab-2

Hay tres lecciones que el laboratorio enseña rápido. La primera: con la misma red, subir la penetración acorta el plazo más que casi cualquier otra cosa. La segunda: el churn alto es una trampa silenciosa, porque obliga a gastar CAC sin parar solo para reponer a los que se van. La tercera: bajar el precio para vender más rara vez compensa, a menos que de verdad suba mucho la penetración.

### Práctica (en el navegador): Arma tu propio cálculo de payback y LTV

Abre una hoja de cálculo en línea (Google Sheets o Excel para la web) o la que tengas en la computadora. Empieza con los números de ejemplo del capítulo y después cámbialos.

1. En la columna B escribe: en B1, el margen mensual (10); en B2, el costo de adquisición y conexión (330); en B3, el churn mensual (1,5 %). Pon los nombres en la columna A.
2. Calcula el payback en meses con `=B2/B1`. Debería dar 33.
3. Calcula los meses promedio que se queda un cliente con `=1/B3` y el LTV con `=B1/B3`.
4. Calcula la relación LTV/CAC con `=(B1/B3)/B2`.
5. Prueba dos mejoras por separado: bajar el churn a 1 % y, con el churn de vuelta en 1,5 %, bajar el costo de adquisición a 250.

**Qué observar:** con 1,5 % de churn, el LTV/CAC da cerca de 2: el cliente devuelve lo invertido, pero deja poca ganancia. Bajar el churn a 1 % lo lleva a 3, el umbral de un negocio sano; bajar el CAC a 250 lo deja en unos 2,7. Retener clientes suele mover más los números que conseguirlos más baratos. Todos los montos son inventados.

## Costos que no se ven: soporte, visitas, reemplazo de equipos

En la cascada de la cuota hay un escalón que parece pequeño y no lo es: el costo de atender al cliente. Cada llamada al centro de atención, cada chat, cada visita técnica y cada ONT reemplazada sale del margen. Y esos costos no son iguales para todos los clientes: la mayoría casi nunca llama, y unos pocos con problemas repetidos consumen buena parte del presupuesto de soporte.

Los costos más caros son los que mueven gente y vehículos:

- **La visita técnica.** Un técnico, una camioneta, combustible, a veces materiales y casi siempre medio día de agenda. Una sola visita puede comerse varios meses del margen de ese cliente.
- **La visita repetida.** Si la primera visita no resolvió, la segunda cuesta lo mismo, y el cliente ya está más cerca de irse.
- **El reemplazo de equipos.** Una ONT o un router que se cambia sin estar dañado, porque fue más fácil cambiarlo que diagnosticarlo, es CAPEX que se pierde.
- **La llamada que no resuelve.** Cada contacto que termina en «lo vamos a revisar» suele generar otro contacto.

*Diagrama: **Cuánto cuesta resolver el mismo problema.** Cada barra es una forma de resolver una falla de un cliente, de la más barata (que el cliente lo resuelva solo desde la app) a la más cara (una segunda visita después de una primera que no resolvió). A la derecha, a cuántos meses del margen de ese cliente equivale. Los montos son de ejemplo: lo que importa es la proporción.* ([ver el diagrama](https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html#46-diagrama-6))

Muchos capítulos del libro tratan, en el fondo, de evitar estos costos: el diagnóstico por capas del capítulo 42, la gestión remota del equipo del cliente del capítulo 28, la autogestión del Wi-Fi del capítulo 41 y el monitoreo proactivo del capítulo 45.

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región revisó por qué salían sus técnicos y encontró que una parte importante de las visitas por «Internet lento» terminaba con el técnico moviendo el router de lugar o cambiando el canal del Wi-Fi: cosas que podían resolverse a distancia. Una visita evitable cuesta el traslado, las horas del técnico y un turno de agenda que otro cliente esperaba, y suele equivaler a varios meses del margen de ese cliente. Resolver a distancia, con el diagnóstico remoto de la ONT y una guía clara para el agente, cuesta una fracción: unos minutos de atención. El operador entrenó a su **primer nivel** de soporte (*tier 1*, los agentes que reciben el primer contacto) para revisar la señal óptica y el Wi-Fi desde la plataforma de gestión antes de agendar, y las visitas por esa causa bajaron de forma notable. El cliente, además, quedó resuelto el mismo día.

## Cómo cada capítulo del libro mueve un indicador

Con estas ideas, el libro entero se puede leer como un tablero de palancas. Cada tecnología, sistema o proceso que vimos mueve al menos uno de estos **indicadores** (*KPI*, *Key Performance Indicators*, indicadores clave de desempeño):

| Indicador | Qué lo mejora | Capítulos |
|---|---|---|
| CAPEX por hogar pasado | Diseño de red, planificación en el mapa, buena elección de splitters | 17, 18, 37, 39 |
| Penetración | Saber dónde hay demanda, vender bien, instalar rápido | 34, 39, 40, 48 |
| ARPU | Planes más rápidos, cambio de plan en caliente, servicios adicionales | 22, 23, 25, 43 |
| Churn | Calidad de servicio, Wi-Fi estable, atención que resuelve | 25, 26, 35, 42, 49 |
| CAC y costo de conexión | Instalación sin tocar nada, activación automática | 36, 38, 40 |
| OPEX de soporte | Gestión remota, diagnóstico por capas, monitoreo proactivo | 28, 31, 41, 42, 45 |
| Caja (lo que realmente se cobra) | Factura correcta, cobro y corte ordenados, reconexión inmediata | 34, 44 |

Un agente de atención que resuelve en la primera llamada baja el OPEX y el churn. Un técnico que deja una instalación limpia baja las visitas futuras. Alguien de sistemas que automatiza la activación acorta el tiempo entre la venta y el cobro. Un analista que detecta una zona con buena demanda sube la penetración. Nadie en un telco está lejos de los números.

> **En la práctica.** Cuando te pregunten para qué sirve tu trabajo, busca tu fila en la tabla. Si estás en ventas, mueves penetración y CAC; en atención, churn y OPEX; en red, churn y CAPEX; en facturación y cobranza, la caja; en sistemas, casi todas a la vez. Y cuando propongas una mejora, dila en esos términos: «esto evita una visita por cada cien clientes» se entiende en cualquier gerencia.

### Pruébate

- **¿Cuál es la diferencia entre CAPEX y OPEX?**
  Respuesta: El CAPEX es lo que se compra o construye una vez y dura años, como la fibra o la OLT; el OPEX es lo que se paga todos los meses para operar, como sueldos, energía o la salida a Internet.
- **Una zona tiene 2.000 hogares pasados y 500 clientes. ¿Cuál es su penetración?**
  Respuesta: 25 %: de cada cien hogares por los que pasa la red, veinticinco compraron el servicio.
- **¿Por qué subir la penetración baja el costo por cliente aunque no se tienda más fibra?**
  Respuesta: Porque el costo de pasar los hogares ya se gastó y es el mismo con pocos o muchos clientes; con más clientes se reparte entre más personas.
- **Un cliente deja 10 dólares de margen al mes y costó 330 conseguirlo y conectarlo. Si se va en el mes 20, ¿ganó o perdió dinero el operador?**
  Respuesta: Perdió: solo devolvió 200 de los 330 invertidos. Necesitaba quedarse al menos 33 meses para recuperar la inversión.
- **¿Por qué un churn alto aumenta también el gasto en adquisición?**
  Respuesta: Porque cada cliente que se va hay que reemplazarlo con otro nuevo, y cada nuevo cuesta su CAC y su conexión.
- **¿Qué indicador mejora cuando un problema de Wi-Fi se resuelve a distancia en vez de con una visita?**
  Respuesta: Baja el OPEX de soporte (una llamada cuesta mucho menos que una visita) y suele bajar el churn, porque el cliente queda resuelto antes.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el EBITDA y qué es el margen EBITDA? ¿Por qué es el número que más citan los telcos en sus resultados?
   Pista: busca también «EBITDA menos CAPEX».
2. ¿Qué diferencia hay entre el ARPU y el ARPA (ingreso promedio por cuenta), y por qué algunos operadores reportan los dos?
3. ¿Qué diferencia hay entre el churn voluntario y el involuntario, y por qué los operadores los miden por separado?
   Pista: relaciónalo con el corte por falta de pago del capítulo 44.
4. ¿Por qué «margen dividido entre churn» es una simplificación del LTV? ¿Qué son el valor presente y la tasa de descuento?
   Pista: busca «LTV descontado».
5. ¿Cuánto cuesta pasar un hogar con fibra en distintos países y por qué cambia tanto entre una ciudad densa y una zona rural?
   Pista: busca «costo por hogar pasado FTTH».

### Para saber más

- [Ingreso promedio por usuario, ARPU (Wikipedia)](https://es.wikipedia.org/wiki/ARPU) · lectura
- [Tasa de cancelación de clientes, churn (Wikipedia)](https://es.wikipedia.org/wiki/Tasa_de_cancelaci%C3%B3n_de_clientes) · lectura
- [Valor del tiempo de vida del cliente, LTV (Wikipedia)](https://es.wikipedia.org/wiki/Valor_del_tiempo_de_vida_del_cliente) · lectura
- [UIT: estadísticas de banda ancha fija y penetración por país](https://www.itu.int/en/ITU-D/Statistics/Pages/stat/default.aspx) · lectura
