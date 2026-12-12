---
titulo: "Hacia dónde va: redes programables, nuevas fibras, datos e IA"
curso: "Cómo funciona un telco"
posicion: "Capítulo 49 de 49"
url: https://aaramirez.github.io/telco/49-hacia-donde-va.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Hacia dónde va: redes programables, nuevas fibras, datos e IA

*La red del futuro se programa como software, la misma fibra admite velocidades diez veces mayores cambiando solo los extremos, y los datos con IA permiten anticipar fallas y bajas antes de que ocurran.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/49-hacia-donde-va.html.

Todo lo que vimos en el libro funciona hoy, y la mayor parte va a seguir funcionando muchos años. Pero cada pieza está cambiando: los equipos de la red se vuelven software, la **fibra** (*fiber*, el cable de vidrio que lleva la luz) que ya está enterrada se prepara para velocidades que hoy parecen exageradas, el **Wi-Fi** de la casa (el nombre comercial de las redes inalámbricas IEEE 802.11) da otro salto y los datos que el telco junta desde hace años empiezan a usarse para anticipar lo que va a pasar.

Este último capítulo recorre esos cambios sin futurología: solo tecnologías que ya están estandarizadas o en uso en algún operador del mundo. Al final, una mirada a lo que no cambia.

> **Imagínalo así.** Pasar del teléfono fijo al smartphone: el mismo «aparato» hace cosas nuevas porque cambia el software.

*Diagrama: **Dónde estamos.** Este capítulo mira hacia adelante en tres frentes: la red y su **capa de integración** (*integration layer*, el software que conecta los sistemas entre sí y con la red) (redes programables y nuevas fibras), el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación) que la gestiona en tiempo real y los datos que permiten anticipar fallas y bajas. Por eso enciende la red, el OSS y la integración, y los eslabones de red, operación, soporte, retención y datos. También aparecen el **BSS** (*Business Support Systems*, sistemas de soporte al negocio, donde viven ventas y facturación) y el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), que usan esos datos para retener clientes.* ([ver el diagrama](https://aaramirez.github.io/telco/49-hacia-donde-va.html#49-diagrama-1))

## SDN y NFV: la red como software

Durante décadas, cada equipo de la red fue una caja cerrada: un **router** (enrutador) con su propio sistema, que se configuraba entrando a él, línea por línea, como vimos en el capítulo 27. Para cambiar algo en cien routers había que entrar a cien routers. Dos ideas están cambiando eso.

La primera es **SDN** (*software-defined networking*, red definida por software). Separa el **cerebro** de la red de sus **músculos**. Los equipos siguen moviendo **paquetes** (*packets*, los pedacitos en que viaja la información), pero las decisiones de cómo moverlos las toma un **controlador** (*controller*) central que ve toda la red a la vez. Ese controlador habla hacia abajo con los equipos por interfaces estándar, como **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red) con modelos de datos **YANG** (un lenguaje estándar para describir la configuración de los equipos), y hacia arriba ofrece una **API** (*Application Programming Interface*, interfaz de programación): los sistemas del negocio piden «una **VPN** (*Virtual Private Network*, red privada virtual) entre estas dos sedes del cliente» y el controlador calcula y configura cada equipo. Es la automatización del capítulo 30 llevada a toda la red.

La segunda es **NFV** (*network functions virtualization*, virtualización de funciones de red). Muchas funciones que antes eran un aparato dedicado, como el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha, el equipo que reconoce a cada cliente), el **firewall** (cortafuegos) o el **servidor de políticas** (*policy server*, el que decide qué velocidad y qué reglas aplica a cada cliente), pueden correr como programas en servidores comunes, igual que las aplicaciones del capítulo 11. Un **BNG virtual** (*virtual BNG*, vBNG) se instala, se duplica o se actualiza como cualquier software, sin esperar a que llegue una caja nueva. El organismo europeo de normas **ETSI** (*European Telecommunications Standards Institute*, Instituto Europeo de Normas de Telecomunicaciones) definió en 2012 el marco de referencia, con un **orquestador** (*orchestrator*) llamado **MANO** (*Management and Orchestration*, gestión y orquestación) que decide dónde corre cada función y cuántas copias hacen falta.

*Diagrama: **SDN y NFV en un operador.** Arriba, los sistemas del negocio y el orquestador, que piden servicios por la **API norte** (*northbound API*, la que mira hacia arriba, a los sistemas que piden). En el medio, el controlador SDN, que traduce esos pedidos en configuración y la envía a la red por la **API sur** (*southbound API*, la que mira hacia abajo, a los equipos), y el orquestador NFV, que arranca funciones virtuales en los servidores. Abajo, la red del operador: los equipos físicos que mueven los paquetes, entre ellos la **agregación** (*aggregation*, los equipos que juntan el tráfico de muchas OLT antes del core), y el **centro de datos** (*data center*) donde corren como software el vBNG, el **vFirewall** (firewall virtual), el **AAA** (*Authentication, Authorization and Accounting*, autenticación, autorización y contabilidad: quién es el cliente, qué puede usar y cuánto usó) y el **DNS** (*Domain Name System*, el sistema que traduce nombres en direcciones). A la izquierda, la casa del cliente, que no nota el cambio.* ([ver el diagrama](https://aaramirez.github.io/telco/49-hacia-donde-va.html#49-diagrama-5))

Así se ve el relevo cuando un cliente empresarial pide un servicio nuevo.

*Diagrama: **Un pedido con el que la red se configura sola.** El tiempo corre hacia abajo. Un cliente empresarial compra una VPN entre dos sedes con un firewall propio. Los sistemas del negocio le pasan el pedido al orquestador de servicios (①), que primero pide al orquestador NFV la función virtual: este arranca un firewall virtual en los servidores del centro de datos y avisa que está listo (② a ④). Después le pide la VPN al controlador SDN (⑤), que calcula el camino, configura cada equipo por NETCONF (⑥) y confirma (⑦). Al final, el orquestador avisa a los sistemas del negocio que el servicio está activo y puede facturarse (⑧). Nadie entró a un equipo a mano, y un BNG virtual se arranca por el mismo camino.* ([ver el diagrama](https://aaramirez.github.io/telco/49-hacia-donde-va.html#49-diagrama-6))

Ninguna de las dos ideas elimina los equipos físicos: la fibra, la **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central) y la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de la casa) siguen siendo **hardware** (equipos físicos). Lo que cambia es cómo se gobiernan. Y la adopción es gradual: los operadores suelen virtualizar primero lo que menos riesgo tiene y dejan el corazón de la red para cuando ya dominan la operación del software.

## USP y la gestión en tiempo real

En el capítulo 28 vimos cómo el operador gestiona la ONT y el router de la casa con **TR-069** (*Technical Report 069*, un informe técnico del Broadband Forum): el equipo llama al servidor de gestión (el **ACS**, *Auto Configuration Server*, servidor de autoconfiguración) cada cierto tiempo, pregunta si hay algo para él y se desconecta. Funciona, pero es lento: si el agente de soporte quiere ver el Wi-Fi del cliente ahora mismo, tiene que pedirle al equipo que llame y esperar.

El reemplazo se llama **USP** (*User Services Platform*, plataforma de servicios de usuario), publicado por el Broadband Forum como **TR-369** (*Technical Report 369*) en 2018. Sus diferencias clave:

- **Conexión permanente.** El equipo queda conectado al controlador por protocolos de mensajería modernos, como **MQTT** (un protocolo de mensajería liviano, pensado para dispositivos conectados) o **WebSocket** (un canal web que queda abierto en ambos sentidos), y cualquier pedido llega en segundos.
- **Eventos.** El equipo no espera a que le pregunten: avisa cuando algo pasa, como un dispositivo nuevo en el Wi-Fi, una caída de la señal o un reinicio.
- **Varios controladores.** El operador gestiona la red, pero una aplicación autorizada, por ejemplo la del propio cliente para administrar su Wi-Fi, puede hablar con el mismo equipo con permisos limitados.
- **Modelo de datos común.** Usa el mismo diccionario de parámetros que TR-069 (**TR-181**, el modelo de datos de dispositivos del Broadband Forum), lo que permite migrar sin rehacer todo.

El flujo de un pedido con USP, mensaje por mensaje y comparado con TR-069, está en el capítulo 41.

En la práctica, USP vuelve posible lo que el capítulo 41 mostraba como autogestión: el cliente ve en su app qué dispositivos tiene conectados y cómo llega la señal a cada habitación, y el agente de soporte diagnostica en vivo durante la llamada.

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región decidió migrar su flota de ONT de TR-069 a USP. No lo hizo de golpe: primero exigió que todas las ONT nuevas soportaran USP y TR-069 a la vez; después actualizó el **firmware** (el software interno del equipo) de los modelos que lo permitían, por tandas y empezando por un barrio piloto, como vimos en el capítulo 41; y dejó los modelos más viejos en TR-069 hasta su reemplazo natural. El mayor trabajo no fue técnico sino de datos: unificar los nombres de los parámetros, decidir qué eventos guardar y armar **tableros** (*dashboards*) para que soporte viera el Wi-Fi del cliente en vivo. Al cabo de un año, una parte creciente de los diagnósticos de Wi-Fi se resolvía en la primera llamada, sin visita.

## 25G y 50G-PON sobre la misma fibra

En el capítulo 18 vimos que **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabit) reparte 2,5 **Gbps** (*gigabits per second*, gigabits por segundo; un gigabit son mil megabits, y los **Mbps**, *megabits per second*, son megabits por segundo) de bajada y 1,25 Gbps de subida entre todos los clientes de un puerto, y que **XGS-PON** (*10-Gigabit-capable Symmetric Passive Optical Network*, red óptica pasiva simétrica de 10 gigabits) sube eso a 10 Gbps en ambos sentidos. La noticia importante para el negocio es cómo se pasó de una a otra: **sin tocar la fibra**.

Cada generación de **PON** (*Passive Optical Network*, red óptica pasiva) usa su propio «color» de luz, su **longitud de onda** (*wavelength*): GPON baja en 1490 **nanómetros** (*nanometers*, nm: millonésimas de milímetro) y sube en 1310; XGS-PON baja en 1577 y sube en 1270. Como los colores no se mezclan, las dos pueden viajar a la vez por la misma fibra y el mismo **splitter** (divisor óptico). En la central se instala un **filtro de coexistencia** (*coexistence element*) que junta las luces de las dos OLT en una sola fibra; en cada casa, la ONT solo escucha su color. Para mejorar a un cliente basta con cambiar su ONT y conectarlo al puerto nuevo.

Las siguientes generaciones siguen el mismo camino:

- **25GS-PON**, de 25 Gbps, nació de un acuerdo entre fabricantes y operadores, no de la **UIT** (Unión Internacional de Telecomunicaciones; en inglés, *ITU*), para tener un paso intermedio disponible pronto.
- **50G-PON**, estandarizada por la UIT (serie G.9804), llega a 50 Gbps de bajada con su propia longitud de onda.

*Diagrama: **Varias generaciones de PON sobre la misma red.** En la central, una OLT por generación. El filtro de coexistencia junta sus luces en una sola fibra, que pasa por el mismo splitter de siempre. En las casas, cada ONT escucha solo su longitud de onda (cada color de línea es una): un vecino puede seguir en GPON mientras otro estrena 50G-PON. Lo que cambia son los extremos; la **planta** (*outside plant*, los cables y cajas de la calle), que es lo más caro, se queda.* ([ver el diagrama](https://aaramirez.github.io/telco/49-hacia-donde-va.html#49-diagrama-3))

Para la economía del capítulo 46 esto es decisivo. La fibra y su **obra civil** (*civil works*) son la mayor parte del **CAPEX** (*capital expenditure*, gasto de capital: la inversión en red) y duran décadas; la electrónica de los extremos dura unos años y se cambia por partes, donde hay demanda. Una red de fibra bien construida hoy es una inversión que se puede mejorar diez o veinte veces sin volver a abrir la calle.

### Práctica (en el navegador): Calcula cuánto le toca a cada cliente en cada generación de PON

Abre una hoja de cálculo en línea (Google Sheets o Excel para la web) o la que tengas en la computadora.

1. En la columna A escribe las generaciones, desde la fila 2: GPON, XGS-PON, 25GS-PON y 50G-PON. En la B, su velocidad de bajada en Gbps: 2,5, 10, 25 y 50.
2. En la C, cuántos clientes comparten el puerto: 64 en todas las filas.
3. En la D, cuánto le toca a cada uno si todos usan la red a la vez, en Mbps: `=B2*1000/C2`. Copia la fórmula hacia abajo.
4. Cambia el número de clientes a 32 o a 128 y mira cómo cambia la columna D.

**Qué observar:** con GPON y 64 clientes a la vez tocan unos 39 Mbps por cliente; con 50G-PON, unos 780. En la práctica nunca usan todos la red al mismo tiempo, y por eso un operador puede vender planes más rápidos que esa cuenta; la tabla muestra por qué un puerto lleno de planes de un gigabit pide pasar a la generación siguiente. Y todo sin tocar la fibra: solo cambian la OLT y la ONT.

## Wi-Fi 7 y la casa conectada

De poco sirven 10 Gbps en la fibra si el último tramo, el Wi-Fi de la casa, se queda corto. El capítulo 25 recorrió la evolución hasta **Wi-Fi 7** (IEEE 802.11be), certificado en 2024. Sus novedades principales:

- **Canales** (*channels*) **de 320 MHz** en la **banda** (*band*, rango de frecuencias) de 6 GHz, el doble de ancho que en Wi-Fi 6E: más carriles para los datos. Las frecuencias se miden en **hercios** (*hertz*, Hz, oscilaciones por segundo): un **MHz** (megahercio) es un millón y un **GHz** (gigahercio), mil millones.
- **4096-QAM** (*Quadrature Amplitude Modulation*, modulación de amplitud en cuadratura), una forma de empaquetar más bits en cada señal cuando el equipo está cerca y la señal es limpia.
- **MLO** (*multi-link operation*, operación multienlace): un mismo dispositivo usa varias bandas a la vez, por ejemplo 5 y 6 GHz, y si una se congestiona sigue por la otra.

El resultado es más velocidad, pero sobre todo menos espera en casas llenas de dispositivos: televisores, consolas, cámaras, parlantes, enchufes inteligentes. Para el operador, la casa conectada es a la vez un problema de soporte (más equipos, más cosas que pueden fallar) y una oportunidad de negocio: Wi-Fi en malla (*mesh*), seguridad del hogar o control parental, gestionados con USP. Una advertencia: la banda de 6 GHz solo se puede usar donde el regulador la habilitó, como vimos en el capítulo 47.

### Práctica (en la terminal): Descubre qué generaciones de Wi-Fi admite tu computadora

Abre una terminal y escribe el comando de tu sistema:

```
# Windows
netsh wlan show drivers
netsh wlan show interfaces

# macOS
system_profiler SPAirPortDataType

# Linux
iw list
```

1. En Windows, busca la línea «Tipos de radio admitidos» (*Radio types supported*); en macOS, «Supported PHY Modes». En Linux, busca las siglas HE (*High Efficiency*, alta eficiencia) y EHT (*Extremely High Throughput*, rendimiento extremadamente alto).
2. Traduce los nombres técnicos: 802.11n es Wi-Fi 4, 802.11ac es Wi-Fi 5, 802.11ax es Wi-Fi 6 (6E si usa 6 GHz) y 802.11be es Wi-Fi 7. En Linux, HE corresponde a Wi-Fi 6 y EHT a Wi-Fi 7.
3. En Windows, el segundo comando (`netsh wlan show interfaces`) te dice además qué banda y qué tipo de radio estás usando ahora.

**Qué observar:** la mayoría de las computadoras de los últimos años llega hasta 802.11ax (Wi-Fi 6); 802.11be aparece solo en equipos recientes. Para aprovechar Wi-Fi 7 hacen falta el router **y** el dispositivo, y además que tu país haya habilitado la banda de 6 GHz. Por eso cada generación nueva se adopta de a poco, casa por casa.

## Datos e IA en el telco: predecir fallas, bajas y demanda

Un telco genera una cantidad enorme de datos: la **potencia óptica** (*optical power*, cuánta luz recibe) de cada ONT cada pocos minutos, las alarmas de la red, cada llamada a atención, cada factura y cada pago. Durante años esos datos se usaron sobre todo para mirar hacia atrás: ¿cuántas fallas hubo el mes pasado? La novedad es usarlos para mirar hacia adelante, con **IA** (inteligencia artificial, *artificial intelligence*).

Tres usos ya son comunes en la industria:

- **Predecir fallas.** Una ONT cuya potencia óptica baja poco a poco suele anunciar un conector sucio o una fibra doblada. Un modelo que detecta esa tendencia permite mandar al técnico antes de que el cliente se quede sin servicio.
- **Predecir bajas.** Los clientes que se van suelen dar señales: reclamos repetidos, **microcortes** (*micro-outages*, caídas de segundos), velocidad medida por debajo del plan, atrasos en el pago, menos uso. Un modelo de riesgo ordena a los clientes según su probabilidad de irse para que **retención** (*retention*, el área que trata de conservar a los clientes) llame primero a quien más lo necesita.
- **Predecir demanda.** Qué zonas van a crecer, qué puertos se van a llenar y cuándo, cuántos técnicos hará falta tener cada semana.

Un modelo no acierta siempre. Si marca a muchos clientes como «en riesgo», se gasta en ofertas para gente que se iba a quedar igual; si marca a pocos, se escapan bajas. Ajustar ese equilibrio es una decisión de negocio, no solo técnica. Pruébalo.

> **Laboratorio interactivo: Predice la baja**
>
> Doce clientes, cada uno con sus señales de los últimos tres meses. Ajusta cuánto pesa cada señal y desde qué puntaje se llama al cliente con una oferta de retención. Después mira quién se fue de verdad y cuánto ganaste o perdiste con tu modelo.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/49-hacia-donde-va.html#49-lab-2

## Agentes y automatización en la operación

La **IA generativa** (*generative AI*), la que entiende y escribe texto, se volvió masiva desde 2022. En un telco ya se usa para tareas concretas: resumir un **ticket** (un caso registrado con número) largo para el siguiente agente, sugerir la respuesta mientras el cliente escribe, clasificar los reclamos que llegan por correo o explicar una alarma en palabras simples.

El paso siguiente son los **agentes** (*AI agents*): programas de IA que no solo responden, sino que **actúan** usando herramientas. Un agente de soporte puede consultar el estado de la ONT del cliente, revisar la señal y el Wi-Fi, comparar con los vecinos de la misma caja y proponer o ejecutar el arreglo, todo en la misma conversación. En el **NOC** (*Network Operations Center*, centro de operaciones de red), un agente puede **correlacionar** (*correlate*, agrupar por causa común) cien alarmas y escribir el primer borrador del informe del **incidente** (*incident*).

Para que eso funcione sin sustos, los operadores aplican tres reglas que vienen de la seguridad del capítulo 32:

1. **Permisos mínimos** (*least privilege*). El agente solo puede usar las herramientas que necesita: consultar no es lo mismo que cambiar la configuración.
2. **Personas en el circuito** (*human in the loop*). Las acciones con impacto, como cortar un servicio, cambiar una red o devolver dinero, las aprueba una persona.
3. **Registro de todo.** Cada consulta y cada acción del agente queda registrada para auditarla, igual que las de un empleado.

La automatización no reemplaza al conocimiento: lo necesita. Un agente que diagnostica Wi-Fi es tan bueno como el procedimiento que alguien escribió para enseñarle, y alguien tiene que entender por qué se equivocó cuando se equivoca.

Con todos los frentes recorridos, una vista de conjunto: qué llegó cuándo en las cuatro líneas que más están cambiando.

*Diagrama: **Veinticinco años de evolución en cuatro carriles.** Cada carril es una línea de tecnología: la fibra, el Wi-Fi, la gestión y la red programable, y los datos con IA. Cada punto es un hito, ubicado en el año aproximado en que se estandarizó o se volvió masivo; casi todos los vimos en este capítulo. En el carril de datos aparecen dos más: el **big data** (datos masivos: las técnicas para guardar y procesar volúmenes de datos que no caben en una base de datos común) y el **aprendizaje profundo** (*deep learning*, modelos de IA con muchas capas que aprenden solos a reconocer patrones en imágenes, voz o texto), la base de la IA generativa. La línea vertical marca hoy. Fíjate en que los carriles no avanzan juntos: el Wi-Fi cambia de generación cada pocos años, la fibra cada diez y la IA se aceleró de golpe en el último tramo.* ([ver el diagrama](https://aaramirez.github.io/telco/49-hacia-donde-va.html#49-diagrama-4))

## Lo que no cambia

Entre tantas novedades conviene recordar lo que se queda.

**La física.** La luz en la fibra seguirá tardando lo mismo en cruzar un océano, y la señal del Wi-Fi seguirá debilitándose con cada pared. Ninguna generación nueva cambia el cronómetro del capítulo 1.

**Las capas** (*layers*). SDN, USP y Wi-Fi 7 son nuevas piezas dentro del mismo modelo del capítulo 3. Quien entiende las capas entiende dónde encaja cada novedad.

**La cadena de valor** (*value chain*, la secuencia de actividades con que el operador crea y entrega el servicio). Los dieciséis eslabones del capítulo 48 siguen ahí. Las tecnologías nuevas los hacen más rápidos o más baratos, pero sigue habiendo que elegir zonas, vender, instalar, activar, operar, cobrar y retener.

**El cliente.** Quiere que funcione, que le resuelvan rápido cuando no funciona y que la factura sea clara. Todo lo demás es el medio.

> **En la práctica.** Las inversiones que vienen en un telco se pueden leer con este capítulo: OLT y ONT de nueva generación donde la demanda lo pide, plataformas de gestión en tiempo real, Wi-Fi más moderno en las casas, automatización de la red y proyectos de datos. Las habilidades que más van a valer son las que cruzan mundos: entender la red y saber programar, conocer el negocio y saber leer datos, atender clientes y saber trabajar con herramientas de IA. Y la que nunca pierde valor: entender cómo funciona todo junto, que es justamente lo que este libro intentó darte.

### Pruébate

- **¿Qué separa SDN que antes estaba junto en cada equipo?**
  Respuesta: El control de la red (las decisiones de cómo mover el tráfico), que pasa a un controlador central, de la parte que mueve los paquetes, que sigue en los equipos.
- **¿Qué diferencia principal tiene USP frente a TR-069?**
  Respuesta: El equipo queda conectado de forma permanente y avisa con eventos, así que los pedidos y diagnósticos ocurren en segundos; con TR-069 el equipo llama cada cierto tiempo y hay que esperar.
- **¿Por qué se puede pasar de GPON a XGS-PON o a 50G-PON sin cambiar la fibra?**
  Respuesta: Porque cada generación usa su propia longitud de onda; con un filtro de coexistencia en la central, todas viajan por la misma fibra y el mismo splitter, y solo se cambian la OLT y la ONT.
- **¿Qué es MLO en Wi-Fi 7?**
  Respuesta: La operación multienlace: un dispositivo usa varias bandas a la vez, por ejemplo 5 y 6 GHz, para ganar velocidad y no depender de una sola si se congestiona.
- **Un modelo de bajas marca a casi todos los clientes como «en riesgo». ¿Cuál es el problema?**
  Respuesta: Se gastan ofertas de retención en muchos clientes que se iban a quedar igual; el costo de las falsas alarmas puede superar lo que se salva.
- **¿Qué tres reglas protegen a un telco que usa agentes de IA en la operación?**
  Respuesta: Permisos mínimos para el agente, aprobación de una persona para las acciones con impacto y registro de todo lo que el agente consulta y hace.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué fue OpenFlow y por qué se considera el punto de partida de SDN?
   Pista: busca «OpenFlow Stanford».
2. ¿Qué son los contenedores y Kubernetes, y por qué se habla de funciones de red «nativas de la nube» (CNF) en lugar de máquinas virtuales?
   Pista: busca «CNF frente a VNF».
3. ¿Qué longitudes de onda usan 25GS-PON y 50G-PON, y por qué se eligieron esas?
   Pista: busca la recomendación UIT-T G.9804 y el «25GS-PON MSA».
4. En un modelo que predice bajas, ¿qué son la precisión (*precision*) y la exhaustividad (*recall*), y qué muestra la curva ROC?
   Pista: busca «matriz de confusión» y «curva ROC».
5. ¿Qué son el modo de baja potencia en interiores (LPI) y la coordinación automática de frecuencias (AFC) en la banda de 6 GHz?
   Pista: busca «6 GHz LPI AFC Wi-Fi».

### Para saber más

- [USP, User Services Platform (sitio del Broadband Forum)](https://usp.technology/) · lectura
- [Red definida por software (Wikipedia)](https://es.wikipedia.org/wiki/Redes_definidas_por_software) · lectura
- [Wi-Fi 7 (Wi-Fi Alliance, en inglés)](https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-7) · lectura
- [Virtualización de funciones de red (Wikipedia)](https://es.wikipedia.org/wiki/Virtualizaci%C3%B3n_de_funciones_de_red) · lectura
