---
titulo: "Energía y respaldo: la red también necesita electricidad"
curso: "Cómo funciona un telco"
posicion: "Capítulo 15 de 49"
url: https://aaramirez.github.io/telco/15-energia-y-respaldo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Energía y respaldo: la red también necesita electricidad

*Una red de fibra es pasiva en la calle, pero los nodos, las OLT, los routers y el equipo de la casa necesitan electricidad, y la disponibilidad del servicio depende tanto de rectificadores, baterías y generadores como de la fibra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/15-energia-y-respaldo.html.

Se habla mucho de la fibra, de la velocidad y de los **routers** (enrutadores, los equipos que deciden hacia dónde mandar cada mensaje), pero casi nunca de lo más básico: todos esos equipos funcionan con electricidad. Si se va la luz en la **central** (*central office*) y nadie lo previó, da igual que la fibra esté perfecta. La red se apaga.

Por eso un operador dedica tanto esfuerzo a la energía como a la red misma. **Rectificadores** (*rectifiers*), **bancos de baterías** (*battery banks*), **generadores** (*generators*), aire acondicionado y alarmas forman una segunda red, menos visible, que sostiene a la primera. Este capítulo la recorre: dónde hace falta energía, cómo se guarda, cuánto dura y cómo se sabe, desde el **NOC** (*Network Operations Center*, centro de operaciones de red), si un cliente se cayó por un corte de luz o por un corte de fibra.

> **Imagínalo así.** Un hospital: la red eléctrica pública lo alimenta, pero tiene baterías que aguantan el primer corte, un generador que arranca solo y alguien que revisa que haya combustible. Nadie en el quirófano nota el apagón. Un nodo de telecomunicaciones bien diseñado funciona igual: el cliente no se entera de que en su zona se fue la luz.

*Diagrama: **Dónde estamos.** Este capítulo vive debajo de la **capa física** (*physical layer*): no trata de cómo viaja la información, sino de la electricidad que mantiene encendidos los equipos que la mueven. Se encienden las estaciones activas del viaje del clic: la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de la casa), la **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central que atiende la fibra de una zona), el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha, que autoriza a cada cliente) y el **core** (núcleo de la red); la fibra y el **splitter** (divisor óptico) no consumen energía.* ([ver el diagrama](https://aaramirez.github.io/telco/15-energia-y-respaldo.html#15-diagrama-1))

## Dónde hace falta energía: nodos, central, gabinetes y la casa del cliente

En el capítulo 1 seguimos el viaje de un clic por más de una docena de equipos. Si los miramos con el ojo de un electricista, se dividen en dos grupos: los que **consumen energía** y los que no.

Los que no consumen son la fibra, los **empalmes** (*splices*, uniones de dos fibras), los conectores y los splitters. Por eso la red de fibra en la calle se llama **pasiva** (*passive*): un corte de luz en el barrio no la afecta. Es una de sus grandes ventajas frente a las redes de cobre o de **cable coaxial** (*coaxial cable*, el de la televisión por cable), que necesitan **amplificadores** (*amplifiers*) energizados en los postes.

Los que sí consumen están en cuatro lugares:

- **La central o el data center** (centro de datos): el core, los BNG, los **servidores** (*servers*) de **DNS** (*Domain Name System*, sistema de nombres de dominio) y **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios, el que valida a cada cliente) y los sistemas del negocio. Pocos lugares, pero con mucho consumo y mucha importancia: si uno cae, cae una ciudad.
- **Los nodos** (*nodes*) **o cabeceras de zona** (*headends*): cuartos de equipos donde viven las OLT y los **switches** (conmutadores) de **agregación** (*aggregation*, el tramo que junta el tráfico de muchos clientes). Cada uno atiende a miles de clientes.
- **Los gabinetes de calle** (*street cabinets*), cuando el diseño pone equipos activos fuera de un edificio (un switch, una OLT pequeña o un **radioenlace**, *radio link*, una conexión por microondas entre dos antenas). Son los más expuestos al calor, la lluvia y el robo.
- **La casa del cliente**: la ONT y el router **Wi-Fi** (el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11). Consumen poco, unos 10 a 20 vatios (*watts*), pero los paga y los enchufa el cliente, y el operador no controla esa electricidad.

Cada lugar tiene una estrategia de respaldo distinta, porque su importancia y su costo son distintos. Un nodo que sirve a cinco mil casas merece baterías y generador; una ONT, en principio, depende de la luz de la casa.

## Corriente alterna y continua: por qué los equipos de telecomunicaciones usan −48 V

La electricidad que llega por los postes es **corriente alterna** (**AC**, *Alternating Current*): completa 50 o 60 ciclos por segundo (50 o 60 **hercios**, *hertz*, Hz; en cada ciclo cambia de sentido dos veces) y llega a 110, 220 o más voltios. Es fácil de transportar a larga distancia, pero no se puede guardar. Una batería, en cambio, solo entrega **corriente continua** (**DC**, *Direct Current*), que va siempre en el mismo sentido.

Las centrales telefónicas resolvieron este problema hace más de un siglo de una forma que sigue vigente: los equipos funcionan directamente con la corriente continua de las baterías, a **−48 voltios**. Hay tres razones:

1. **Las baterías se conectan directo, sin conversión.** Las baterías están siempre enchufadas a la misma **barra de distribución** (*busbar*), el conductor común del que se alimentan todos los equipos. Si se va la luz, no hay que «pasar» a batería: ya estaban ahí. No hay ni un milisegundo de corte.
2. **Es un voltaje seguro.** 48 voltios es lo bastante bajo para que un técnico trabaje con poco riesgo, y lo bastante alto para que los cables no tengan que ser enormes.
3. **El signo menos protege los cables.** Se conecta a tierra el polo positivo y se deja negativo el otro. Así, la humedad corroe menos los conductores, algo que importaba mucho en los cables de cobre enterrados de la telefonía.

La norma europea ETSI EN 300 132-2 (del **ETSI**, *European Telecommunications Standards Institute*, Instituto Europeo de Normas de Telecomunicaciones) fija cómo debe ser esa entrada de −48 V y entre qué márgenes debe funcionar un equipo. En la práctica, la barra trabaja cerca de −54 V con las baterías llenas y los equipos aguantan hasta unos −40 V cuando las baterías se vacían. En los data centers modernos también se usa corriente continua de alrededor de 400 V, descrita en la recomendación ITU-T L.1200 (del **ITU-T**, el sector de normalización de la Unión Internacional de Telecomunicaciones, *International Telecommunication Union*), para perder menos energía en conversiones.

*Diagrama: **La energía de un nodo.** De izquierda a derecha: la red eléctrica pública y el generador entran al tablero de transferencia automática (**ATS**, *Automatic Transfer Switch*), que elige una de las dos fuentes. Los rectificadores convierten esa corriente alterna en −48 V continua y la vuelcan a la barra, de la que cuelgan a la vez las baterías y los equipos. Si las dos fuentes de alterna fallan, las baterías siguen alimentando la barra sin ningún corte. Abajo, las alarmas que la **controladora** (*controller*) manda al NOC.* ([ver el diagrama](https://aaramirez.github.io/telco/15-energia-y-respaldo.html#15-diagrama-2))

## Rectificadores y bancos de baterías

El **rectificador** (*rectifier*) es la pieza que convierte la corriente alterna de la calle en la corriente continua de los equipos. En un nodo no hay uno solo: hay un armario con varios **módulos rectificadores** (*rectifier modules*) iguales que se reparten la carga. Si el nodo necesita tres módulos, se instalan cuatro; así, si uno se daña, los demás siguen sin que nadie lo note. A eso se le llama **redundancia** (*redundancy*) **N+1**. Los módulos se cambian **en caliente** (*hot swap*), sin apagar nada.

El rectificador hace dos trabajos a la vez: alimenta a los equipos y mantiene las baterías cargadas al tope con una corriente pequeña y constante, la **carga de flotación** (*float charge*). La controladora vigila todo: el voltaje de la barra, la temperatura, la corriente de cada módulo y el estado de las baterías.

Las **baterías** se agrupan en **cadenas** (o *strings*): cuatro bloques de 12 V en serie suman 48 V. Para tener más autonomía se ponen varias cadenas en paralelo. Su capacidad se mide en **amperios-hora** (Ah, *ampere-hours*): una cadena de 100 Ah entrega, en teoría, 100 amperios durante una hora o 10 amperios durante diez horas.

Durante décadas se usaron baterías de **plomo-ácido selladas** (**VRLA**, *Valve-Regulated Lead-Acid*, plomo-ácido regulada por válvula), las mismas de un auto pero diseñadas para estar años en flotación. Hoy avanzan las de **litio-ferrofosfato** (*lithium iron phosphate*, de fórmula química LiFePO4): pesan menos, duran más ciclos, toleran mejor el calor y traen su propia electrónica de control. Cuestan más al comprarlas, pero a lo largo de su vida suelen salir más baratas.

Hay una pieza de seguridad que conviene conocer: el **desconectador por bajo voltaje** (**LVD**, *Low Voltage Disconnect*). Cuando las baterías bajan hasta un límite, el sistema corta la carga para no dañarlas por descarga profunda. Ese es el momento en que el nodo se apaga de verdad.

## Autonomía: cuántas horas aguanta un nodo sin luz

La **autonomía** (*backup time*) es el tiempo que un nodo funciona solo con baterías. La cuenta básica es sencilla: la energía guardada dividida entre lo que consumen los equipos.

La energía guardada es el voltaje por los amperios-hora: dos cadenas de 100 Ah a 48 V guardan 2 × 100 × 48 = 9.600 vatios-hora (9,6 kWh). Si los equipos del nodo consumen 1.200 vatios, la cuenta ingenua da ocho horas.

La realidad da menos, por tres motivos:

- **No se puede vaciar la batería del todo.** Para no destruirla, el LVD corta antes; en plomo-ácido se suele usar entre el 50 % y el 80 % de la capacidad.
- **Las baterías envejecen.** Una batería de cinco años puede guardar el 70 % de lo que guardaba nueva. Y el calor la envejece más rápido: como regla práctica, cada 10 °C por encima de 25 °C la vida de una batería de plomo se reduce a la mitad.
- **La conversión tiene pérdidas** y, cuando la descarga es rápida, la batería entrega menos de su **capacidad nominal** (*rated capacity*, la que declara el fabricante).

En la práctica hay más factores, pero la idea es esta: la autonomía real puede ser la mitad de la teórica. Por eso los operadores definen una **autonomía objetivo** por tipo de sitio (por ejemplo, unas horas para un nodo de barrio con generador y más para uno sin él) y prueban las baterías periódicamente con descargas controladas. Haz tu propia cuenta en el laboratorio.

> **Laboratorio interactivo: Calculadora de autonomía**
>
> Mueve el consumo de los equipos, la capacidad y el número de cadenas de baterías, cuánto se permite descargarlas y su edad. La lectura muestra cuántas horas aguanta el nodo sin luz y qué te estás comiendo de la cuenta teórica.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/15-energia-y-respaldo.html#15-lab-4

### Práctica (en la terminal): Mira cuánto envejeció la batería de tu laptop

Las laptops sufren lo mismo que los bancos de baterías de un nodo: con los años guardan menos energía. Si tu computadora es portátil, puedes ver su capacidad original y la de hoy.

```
# Windows (PowerShell o Símbolo del sistema)
powercfg /batteryreport
start battery-report.html

# macOS
system_profiler SPPowerDataType

# Linux
upower -i $(upower -e | grep BAT)
```

1. En Windows, el informe se abre en el navegador: busca **DESIGN CAPACITY** (capacidad de diseño), **FULL CHARGE CAPACITY** (capacidad de carga completa) y **CYCLE COUNT** (número de ciclos).
2. En macOS busca *Cycle Count*, *Condition* y *Maximum Capacity*; en Linux, `energy-full-design` y `energy-full`.
3. Divide la capacidad de hoy entre la de diseño y multiplica por 100.

**Qué observar:** una batería nueva da cerca del 100 %; con unos años y cientos de ciclos baja al 80 % o menos. Es la misma pérdida que esta sección resta de la autonomía teórica de un nodo. Las capacidades salen en **milivatios-hora** (*milliwatt-hours*, mWh), la milésima parte de un vatio-hora. En una computadora de escritorio no hay batería y el comando avisa que no la encuentra.

## Generadores y transferencia automática

Las baterías ganan tiempo; el **generador** resuelve los cortes largos. Es un motor diésel o a gas que mueve un **alternador** (*alternator*) y produce corriente alterna, como una pequeña central eléctrica propia.

Entre la red pública, el generador y los rectificadores está el ATS, el tablero de transferencia automática. Su trabajo es decidir de dónde sale la corriente alterna:

1. Detecta que la red pública falló y espera unos segundos para confirmar que no es un parpadeo.
2. Le da al generador la orden de arrancar.
3. Espera a que el generador estabilice su voltaje y su frecuencia, normalmente menos de un minuto.
4. Conmuta la carga al generador. Los rectificadores vuelven a trabajar y recargan las baterías.
5. Cuando vuelve la luz, espera varios minutos para asegurarse de que la red pública está estable, devuelve la carga y deja el generador girando en vacío un rato para que se enfríe antes de apagarse.

Durante todo ese baile los equipos no sienten nada, porque las baterías sostienen la barra de −48 V. Sin baterías, cada arranque del generador sería un corte.

*Diagrama: **Un corte de luz, paso a paso.** Cada flecha es un aviso o una orden entre las piezas del sistema, y el tiempo corre hacia abajo. La red pública falla; las baterías toman la carga al instante y la controladora avisa al NOC; el ATS arranca el generador y le pasa la carga; cuando vuelve la luz, la carga regresa a la red pública y el generador se apaga. A la derecha, cuánto dura cada fase.* ([ver el diagrama](https://aaramirez.github.io/telco/15-energia-y-respaldo.html#15-diagrama-3))

El generador tiene su propio talón de Aquiles: el **combustible**. Un tanque dura horas o días según su tamaño, y en un apagón largo alguien tiene que llevar más. Por eso los generadores se prueban con carga cada cierto tiempo, se vigila el nivel del tanque desde el NOC y se planifica la logística de reabastecimiento antes de la temporada de tormentas, no durante.

## UPS y respaldo en la casa del cliente: por qué sin luz en casa no hay Internet

Del lado del cliente la historia es más simple y más frustrante. La ONT y el router Wi-Fi se enchufan a la luz de la casa. Si se va la luz en la casa, se apagan, aunque el nodo del operador siga encendido con sus baterías y la fibra esté intacta. Para el cliente, «no hay Internet»; para la red, simplemente esa ONT dejó de existir.

Hay tres opciones, de menor a mayor protección:

- **Sin respaldo.** Es lo más común. El servicio se cae con la luz de la casa y vuelve solo cuando vuelve la luz.
- **Una UPS pequeña** (*Uninterruptible Power Supply*, sistema de alimentación ininterrumpida). Es una batería con electrónica que se pone entre el enchufe y la ONT. Como la ONT y el router consumen poco, una UPS doméstica básica los mantiene una o varias horas.
- **Equipos con batería integrada o fuentes de 12 V con respaldo.** Algunos modelos de ONT, sobre todo los pensados para telefonía, aceptan una batería que mantiene viva al menos la línea de voz.

Una trampa común: la UPS mantiene encendidos los equipos de la casa, pero si el apagón también tumbó un nodo sin respaldo, el cliente seguirá sin servicio. El respaldo tiene que existir en toda la cadena.

*Diagrama: **Tres formas de respaldar al cliente.** Cada columna es una opción y cada fila, una pregunta: cuánto aguanta, cuánto cuesta y qué sigue funcionando durante un apagón en la casa. Las barras de autonomía son orientativas: dependen del consumo de los equipos y de la batería elegida.* ([ver el diagrama](https://aaramirez.github.io/telco/15-energia-y-respaldo.html#15-diagrama-6))

### Práctica (en el navegador): Calcula cuánto aguantaría tu Internet con una UPS

Necesitas mirar la etiqueta del **adaptador de corriente** (*power adapter*) de tu ONT y de tu router (solo mirar: no los desenchufes) y una hoja de cálculo en línea o la calculadora de tu computadora.

1. En cada etiqueta, busca la salida (*output*): por ejemplo `12V 1A`. Multiplica voltios por amperios para obtener los vatios máximos de cada equipo (12 × 1 = 12 W).
2. Suma los dos equipos. Los adaptadores indican el máximo; el consumo real suele ser cerca de la mitad.
3. Busca en una tienda en línea una UPS doméstica básica y anota su batería en vatios-hora (Wh) o en voltios y amperios-hora (multiplica los dos para obtener Wh).
4. Divide los Wh de la UPS entre los vatios de tus equipos y multiplica por 0,6 para descontar las pérdidas y lo que la batería no entrega.

**Qué observar:** como la ONT y el router consumen unos pocos vatios, una UPS pequeña los mantiene una o varias horas, tal como dice esta sección. Es la misma cuenta de la autonomía de un nodo, a escala de una casa. Recuerda la trampa: si el nodo del barrio también se queda sin energía, la UPS de la casa no sirve.

## Climatización: el calor también tumba equipos

Toda la energía que consumen los equipos termina convertida en calor. Una OLT grande, unos routers y unos rectificadores en un cuarto cerrado lo calientan en minutos. Si la temperatura sube demasiado, los equipos reducen su velocidad para protegerse, empiezan a fallar o se apagan solos.

Por eso los nodos tienen **aire acondicionado**, idealmente dos equipos que se turnan (otra vez N+1). Muchos usan además **enfriamiento libre** (*free cooling*): cuando afuera hace fresco, ventilan con aire exterior filtrado en vez de encender el compresor, lo que ahorra mucha energía. En los gabinetes de calle se usan ventiladores e **intercambiadores de calor** (*heat exchangers*), porque al sol una caja metálica puede superar los 60 °C por dentro.

Hay una relación peligrosa que conviene recordar: en un apagón, el aire acondicionado no suele ir conectado a las baterías, porque las vaciaría en minutos. Así que, si el generador no arranca, el nodo empieza a calentarse mientras gasta sus baterías. Y una batería caliente rinde menos y envejece más rápido. El calor y la energía se vigilan juntos.

## Monitorear la energía: alarmas de red eléctrica, batería baja y puerta abierta

Nadie puede ir a mirar cientos de nodos todos los días. Por eso la controladora de energía, el generador y los sensores del cuarto mandan **alarmas** al sistema de monitoreo del NOC, por **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red, que verás en el capítulo 27) o mediante **contactos secos** (*dry contacts*), que son simples interruptores que se abren o se cierran. Las más importantes son:

| Alarma | Qué quiere decir | Qué tan urgente es |
|---|---|---|
| Falla de red eléctrica | El nodo está sin luz pública y vive de baterías o del generador | Media: empieza a correr el reloj de la autonomía |
| Generador en marcha / falla de arranque | El generador tomó la carga, o debía y no lo hizo | Alta si no arrancó |
| Combustible bajo | Al generador le quedan pocas horas | Alta en apagones largos |
| Falla de rectificador | Un módulo se dañó; los demás cubren | Baja si hay N+1 |
| Batería baja / descarga profunda | Se acerca el corte por bajo voltaje | Crítica: el nodo se apagará pronto |
| Temperatura alta | El cuarto se calienta | Alta: puede tumbar equipos |
| Puerta abierta | Alguien entró al nodo o al gabinete | Alta si no hay trabajo programado |

La alarma de **puerta abierta** parece menor, pero cruzada con el calendario de trabajos es la primera pista de una intrusión. Y la combinación «falla de red eléctrica» más «batería baja» es la cuenta regresiva más clara que tiene un NOC.

## Corte de energía o corte de fibra: cómo distinguirlos

Cuando muchos clientes se caen a la vez, la primera pregunta del NOC es: ¿fue la luz o fue la fibra? La respuesta cambia todo: si es la fibra, hay que mandar una cuadrilla con equipo de empalme; si es la luz pública, no hay nada que reparar en la red y basta con esperar o informar.

La pista más valiosa la da la propia ONT. Cuando una ONT se queda sin energía, usa la última carga de sus **condensadores** (*capacitors*) para mandar un mensaje de despedida a la OLT: el **dying gasp** («último aliento»). La OLT lo registra como «la ONT se apagó». En cambio, si la fibra se corta, la ONT no alcanza a decir nada: la OLT simplemente deja de recibir su luz y registra una **pérdida de señal** (LOS, por *loss of signal*).

*Diagrama: **Dying gasp o LOS: dos fallas, dos mensajes.** Arriba, un corte de energía en la casa: ① la ONT gasta su última carga en avisarle a la OLT que se apaga, ② la OLT pasa la alarma al NOC y ③ el NOC sabe que la fibra está bien. Abajo, después de la línea punteada, un corte de fibra: ④ la luz de la ONT ya no pasa del corte, ⑤ la OLT nota que dejó de recibirla sin haber recibido ninguna despedida y registra una LOS, ⑥ avisa al NOC y ⑦ el NOC manda una cuadrilla. La diferencia está en el paso ①: en un corte de energía la ONT alcanza a hablar; en uno de fibra, no.* ([ver el diagrama](https://aaramirez.github.io/telco/15-energia-y-respaldo.html#15-diagrama-7))

Con eso, el patrón se lee así:

- **Muchos dying gasp repartidos por varios splitters de una misma zona**: apagón en el barrio. La fibra está bien.
- **Muchas LOS a la vez, todas detrás del mismo splitter o del mismo puerto de la OLT**: corte de fibra en el tramo común.
- **Una OLT completa que deja de responder, precedida de «falla de red eléctrica» y «batería baja» en ese nodo**: se agotó el respaldo del nodo.
- **Una sola ONT con LOS**: problema de esa **acometida** (*drop*, el cable que entra a la casa) o de ese conector, no de la red.

El capítulo 45 cuenta cómo se automatiza esta lectura. Practícala en el laboratorio.

> **Laboratorio interactivo: ¿Luz o fibra?**
>
> Lee las alarmas de cada caso y decide si el origen es un corte de energía o un corte de fibra. La explicación te dice qué pista era la decisiva.
>
> Se usa en la página: https://aaramirez.github.io/telco/15-energia-y-respaldo.html#15-lab-5

## Robo de baterías, cables y combustible

La energía tiene un problema que la fibra casi no tiene: **vale dinero en el mercado negro**. Las baterías de plomo se venden por el metal, los cables de cobre de las acometidas eléctricas y de las **puestas a tierra** (*grounding*) también, y el diésel de los generadores se puede revender. En muchas ciudades de la región el robo es una de las principales causas de caídas de nodos.

Un robo de baterías es especialmente traicionero, porque no se nota hasta el siguiente corte de luz: el nodo funciona perfecto con la red pública y se apaga de golpe al primer apagón, sin autonomía alguna.

Las defensas combinan varias capas: alarmas de puerta y de movimiento, cámaras, gabinetes reforzados y jaulas, tornillería especial, baterías de litio que se bloquean si se desconectan de su sistema, marcas para rastrear los equipos y, sobre todo, la alarma que avisa en cuanto una cadena de baterías deja de estar conectada. También ayuda que la fibra en sí no tenga valor de reventa, algo que conviene que los vecinos sepan.

## Energía solar y eficiencia: costo y sostenibilidad

La electricidad es uno de los mayores gastos de operación de un telco, después del personal. Por eso cada vatio cuenta, y por dos motivos: costo y **huella de carbono** (*carbon footprint*).

Del lado de la **eficiencia**, las palancas más comunes son rectificadores de alta eficiencia, que pierden apenas un par de por ciento en la conversión; equipos de red nuevos, que mueven más datos con menos energía; modos de ahorro que apagan puertos sin uso; y el enfriamiento libre. En los data centers se mide la **PUE** (*Power Usage Effectiveness*, eficacia en el uso de la energía): la energía total del sitio dividida entre la que consumen los equipos de tecnología. Una PUE de 1,5 quiere decir que por cada vatio útil se gasta medio vatio más en clima, conversiones e iluminación.

Del lado de la **generación**, los paneles solares tienen cada vez más sentido. En sitios aislados, sin red eléctrica confiable, un sistema solar con baterías de litio puede alimentar un nodo pequeño o un radioenlace sin depender del generador. En sitios urbanos se usan como sistema **híbrido** (*hybrid*): el sol aporta de día, reduce la factura y alarga la autonomía, y la red pública y el generador cubren el resto. La inversión inicial es alta, pero en zonas con mucho sol y luz cara se recupera en pocos años.

### Práctica (en el navegador): Mira cuánto sol recibe tu ciudad

El [Global Solar Atlas](https://globalsolaratlas.info/) es un mapa gratuito del Banco Mundial que estima cuánta energía produciría un panel solar en cualquier lugar del planeta.

1. Busca tu ciudad o haz clic en el mapa.
2. En el panel lateral, anota la **producción fotovoltaica** (*PVOUT*), en kWh por kWp al día o al año. Un **kWp** (*kilowatt peak*, kilovatio pico) es la potencia que da un panel con sol pleno.
3. Compara con una ciudad muy al norte, por ejemplo Oslo, y con un desierto, como Atacama.

**Qué observar:** buena parte de América Latina recibe mucho sol, a menudo más de 4 kWh por kWp al día. Con ese dato se calcula cuántos paneles harían falta para un nodo: un nodo que consume 1.200 W gasta unos 29 kWh al día, y con 4,5 kWh por kWp necesitaría más de 6 kWp de paneles, sin contar las nubes ni las noches.

> **Así lo hace un operador.** Después de un apagón en una zona, un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región ve caer decenas de clientes en pocos segundos, todos con dying gasp y repartidos por varios splitters: la fibra está intacta y el nodo de la zona sigue funcionando con sus baterías. Esos clientes se recuperan solos cuando vuelve la luz a sus casas. El riesgo grande está en el nodo: si el apagón se alarga más que la autonomía y no hay generador, se caen miles de clientes de golpe, incluidos los que tienen UPS en casa. Por eso el operador prioriza: los nodos que atienden a más clientes, a clientes empresariales con acuerdos de disponibilidad o a hospitales, y los de zonas con apagones frecuentes, reciben generador, más horas de baterías y prioridad de combustible; los sitios pequeños se respaldan con baterías y un plan para llevar un generador portátil.

> **En la práctica.** Muchas caídas masivas no son fallas de la red sino de la electricidad, y por eso lo primero que pregunta el NOC es si hay luz en la zona. Saber leer el patrón de alarmas evita mandar una cuadrilla a buscar un corte de fibra que no existe, y permite que atención al cliente dé una respuesta cierta: «hay un apagón en su sector; el servicio volverá cuando vuelva la luz». También explica por qué la disponibilidad cuesta dinero: cada hora extra de autonomía en cada nodo es una inversión en baterías, generadores, combustible, mantenimiento y vigilancia.

### Pruébate

- **¿Por qué un corte de luz en el barrio no afecta a la fibra ni a los splitters de la calle?**
  Respuesta: Porque son pasivos: no usan electricidad. Solo los equipos activos (OLT, routers, ONT) necesitan energía.
- **¿Qué ventaja tiene alimentar los equipos con −48 V de corriente continua?**
  Respuesta: Las baterías están conectadas siempre a la misma barra que los equipos, así que cuando se va la luz toman la carga sin ningún corte. Además es un voltaje seguro y el signo negativo reduce la corrosión.
- **Un nodo tiene 9,6 kWh de baterías y consume 1.200 W. ¿Aguantará ocho horas?**
  Respuesta: Probablemente no: no se puede descargar la batería del todo, envejece con el tiempo y el calor, y hay pérdidas. La autonomía real puede ser cerca de la mitad de la teórica.
- **¿Para qué sirven las baterías si el nodo ya tiene generador?**
  Respuesta: Para cubrir los segundos o minutos que tarda el generador en arrancar y tomar la carga, y para sostener el nodo si el generador falla.
- **Cincuenta ONT de distintos splitters de un barrio se caen a la vez con dying gasp. ¿Hay que mandar una cuadrilla de fibra?**
  Respuesta: No. El dying gasp indica que las ONT se quedaron sin energía; repartidas en varios splitters apuntan a un apagón en la zona, no a un corte de fibra.
- **¿Por qué un robo de baterías puede pasar inadvertido durante semanas?**
  Respuesta: Porque mientras hay luz pública el nodo funciona normal; el problema aparece en el siguiente apagón, cuando no queda autonomía. Por eso se alarma la desconexión de las baterías.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué unos países usan 50 Hz y otros 60 Hz?
   Pista: busca «frecuencia de la red eléctrica por país».
2. ¿Qué hace un diodo y por qué al aparato que convierte la corriente alterna en continua se le llama «rectificador»?
   Pista: busca «puente rectificador de diodos».
3. ¿Por qué una batería entrega menos amperios-hora cuando se descarga rápido?
   Pista: busca «ley de Peukert» y «régimen de descarga C10».
4. ¿Por qué los generadores y las UPS se venden en kVA y no en kW, y qué es el factor de potencia (*power factor*)?
5. ¿Qué es la fuga térmica (*thermal runaway*) de las baterías de litio y por qué se dice que el litio-ferrofosfato es más seguro?
   Pista: compara LiFePO4 con las baterías de los celulares.

### Para saber más

- [Sistema de alimentación ininterrumpida (Wikipedia)](https://es.wikipedia.org/wiki/Sistema_de_alimentaci%C3%B3n_ininterrumpida) · lectura
- [Batería de plomo y ácido (Wikipedia)](https://es.wikipedia.org/wiki/Bater%C3%ADa_de_plomo_y_%C3%A1cido) · lectura
- [Interruptor de transferencia (Wikipedia, en inglés)](https://en.wikipedia.org/wiki/Transfer_switch) · lectura
- [Power usage effectiveness, PUE (Wikipedia)](https://es.wikipedia.org/wiki/Power_usage_effectiveness) · lectura
