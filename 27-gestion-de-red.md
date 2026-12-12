---
titulo: "Gestión de red: vigilar, configurar y medir miles de equipos"
curso: "Cómo funciona un telco"
posicion: "Capítulo 27 de 49"
url: https://aaramirez.github.io/telco/27-gestion-de-red.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Gestión de red: vigilar, configurar y medir miles de equipos

*Una red con miles de equipos solo se puede operar si cada equipo se deja vigilar y configurar a distancia, y la industria ordenó esa tarea en cinco áreas: fallas, configuración, contabilidad, rendimiento y seguridad (FCAPS).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/27-gestion-de-red.html.

Un operador mediano tiene decenas de **OLT** (*Optical Line Terminal*, terminal de línea óptica), los equipos de la central que atienden a las casas de una zona; cientos de **switches** (conmutadores) y **routers** (enrutadores), los equipos que mueven el tráfico dentro de la red; y decenas de miles de **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo del operador en cada casa. Repartidos por una ciudad entera, en centrales, gabinetes en la calle y postes. Nadie puede ir a mirar cada uno. Y aun así, cuando se corta una fibra a las tres de la mañana, alguien en el **centro de operaciones de red** (**NOC**, *Network Operations Center*) lo sabe en segundos, sabe qué equipo se quedó mudo y cuántos clientes quedaron sin servicio.

Eso es la **gestión de red** (*network management*), y es posible porque cada equipo de la red **se deja vigilar y configurar a distancia**: cuenta cómo está, avisa cuando algo se rompe, guarda un diario de lo que le pasa y acepta órdenes. Este capítulo explica cómo se hace, con qué protocolos y en qué sistemas termina toda esa información.

> **Imagínalo así.** El tablero de un avión y la torre de control. El tablero tiene indicadores que se leen todo el tiempo (altitud, combustible), luces que se encienden solas cuando algo falla y mandos para corregir. La caja negra guarda un registro de todo lo que pasó. Y la torre de control ve a todos los aviones a la vez en una sola pantalla. La gestión de red es eso, para miles de equipos.

*Diagrama: **Dónde estamos.** La gestión no es una capa más del viaje del clic: es lo que permite vigilar y configurar los equipos de todas las capas, de la ONT al **core** (núcleo de la red del operador) y a los **servidores** (*servers*), las computadoras que dan servicios como el de nombres o el de acceso. Sus protocolos viajan como cualquier aplicación, pero su tema es la red misma.* ([ver el diagrama](https://aaramirez.github.io/telco/27-gestion-de-red.html#27-diagrama-1))

## FCAPS en palabras simples

En los años ochenta y noventa, los organismos de normas de telecomunicaciones (la **ISO** u Organización Internacional de Normalización, en inglés *International Organization for Standardization*, y la **UIT** o Unión Internacional de Telecomunicaciones, en inglés *International Telecommunication Union*, ITU) ordenaron todo lo que hay que hacer para administrar una red en cinco áreas. Sus iniciales en inglés forman la palabra **FCAPS**, y se sigue usando para repartir tareas, comprar sistemas y organizar equipos de trabajo:

- **F de fallas** (*Fault*): detectar que algo se rompió, avisar, encontrar la causa y seguirla hasta que se arregle.
- **C de configuración** (*Configuration*): cambiar cómo está armado un equipo, llevar el registro de esos cambios y poder volver atrás.
- **A de contabilidad** (*Accounting*): medir cuánto usó cada cliente o servicio, para cobrar o para planificar.
- **P de rendimiento** (*Performance*): medir qué tan bien funciona la red con el tiempo: ocupación, latencia, errores.
- **S de seguridad** (*Security*): controlar quién puede entrar a cada equipo, qué puede hacer y dejar registro de lo que hizo.

*Diagrama: **FCAPS con un ejemplo de cada área.** Cada columna es un área de la gestión. Arriba, la pregunta que responde; en el medio, un ejemplo de todos los días en un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar); abajo, de dónde sale normalmente el dato. Las cinco áreas usan muchas veces los mismos protocolos, pero con propósitos distintos. Un **ticket** (caso o incidencia) es la ficha de un problema, que se sigue hasta cerrarlo. **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) es el servidor que deja entrar a cada cliente y anota cuánto usa (capítulo 20). El servidor de acceso **AAA** (*Authentication, Authorization and Accounting*, autenticación, autorización y contabilidad) decide qué técnico puede entrar a cada equipo y anota qué hizo.* ([ver el diagrama](https://aaramirez.github.io/telco/27-gestion-de-red.html#27-diagrama-4))

Con FCAPS en mente es más fácil leer el resto del capítulo: cada protocolo que veremos sirve sobre todo a una o dos de estas áreas.

## SNMP: el gestor, el agente y la MIB

El protocolo más antiguo y más extendido para vigilar equipos se llama **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red). Nació a fines de los ochenta y hoy lo habla casi cualquier equipo de red: routers, switches, OLT, servidores, impresoras y hasta los sistemas de energía de una central.

SNMP tiene tres piezas:

- **El gestor** (*manager*): el programa central que pregunta. Vive en el sistema de monitoreo del operador.
- **El agente** (*agent*): un pequeño programa dentro de cada equipo que contesta las preguntas y avisa cuando algo pasa.
- **La MIB** (*Management Information Base*, base de información de gestión): el catálogo de todo lo que el agente sabe contar. Es como el índice de un libro: dice qué datos existen, cómo se llaman, de qué tipo son y si solo se pueden leer o también cambiar.

El gestor y el agente se hablan con mensajes cortos sobre **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario), que manda sin confirmar. El agente escucha en el **puerto** (*port*), el número que identifica a qué programa va un mensaje, 161 y el gestor recibe los avisos en el 162. UDP no garantiza la entrega, y eso fue a propósito: cuando la red está fallando, un protocolo liviano tiene más chances de pasar que uno que necesita una conversación completa.

## SNMP: identificadores (OID) y contadores

Cada dato de la MIB tiene un nombre legible y un número único llamado **OID** (*Object Identifier*, identificador de objeto). Los OID forman un árbol gigante y mundial, como las direcciones postales: país, ciudad, calle, número. Por ejemplo, el nombre de un equipo es:

`1.3.6.1.2.1.1.5.0` → `sysName`

Leído de izquierda a derecha: organización internacional (1), organizaciones reconocidas (3), defensa de Estados Unidos, donde nació Internet (6), Internet (1), gestión (2), la MIB estándar (1), datos del sistema (1), nombre (5) y una sola instancia (0). Todos los equipos del mundo usan ese mismo número para su nombre. Por eso un sistema de monitoreo puede preguntar lo mismo a equipos de marcas distintas.

Además de la parte estándar, cada fabricante tiene su propia rama, debajo de `1.3.6.1.4.1`, donde publica lo que es solo suyo: la potencia óptica de cada ONT, la temperatura de una tarjeta, el estado de un puerto **PON** (*Passive Optical Network*, red óptica pasiva), la red de fibra y divisores que llega a las casas. Para leerla, el sistema de gestión necesita el archivo de la MIB del fabricante.

### Contadores: el cuentakilómetros de cada puerto

Muchos datos de la MIB son **contadores** (*counters*): números que solo suben. El más usado es el de **bytes** (en inglés igual: grupos de ocho **bits**, *binary digits*, dígitos binarios que valen 0 o 1) que entraron y salieron por cada puerto (`ifHCInOctets` y `ifHCOutOctets`). El agente no sabe cuál es el tráfico «ahora»: solo cuenta bytes desde que se encendió, como el cuentakilómetros de un auto.

El tráfico se calcula leyendo el contador **dos veces** y dividiendo:

**tráfico = (lectura 2 − lectura 1) × 8 ÷ segundos entre lecturas**

Si un puerto pasó de 1.000.000.000 a 1.750.000.000 bytes en 300 segundos, transmitió 750 millones de bytes, que son 6.000 millones de bits, en 300 segundos: 20 **Mbps** (*megabits per second*, megabits por segundo: millones de bits por segundo) en promedio. Por eso los gráficos de tráfico de un operador muestran promedios de cinco minutos: es el intervalo más común entre lecturas. Un pico de diez segundos queda escondido dentro del promedio.

Hay una trampa histórica. Los contadores originales eran de 32 bits y dan la vuelta, como un cuentakilómetros viejo, al llegar a 4.294.967.295. En un puerto de 1 **Gbps** (*gigabit per second*, gigabit por segundo: mil millones de bits por segundo) lleno eso ocurre cada 34 segundos, así que dos lecturas separadas por cinco minutos no sirven. Por eso se usan los contadores de 64 bits, los que llevan *HC* (*High Capacity*, alta capacidad) en el nombre.

### Práctica (en la terminal): Calcula el tráfico de tu computadora con dos lecturas de contador

Tu computadora también cuenta los bytes que entran y salen, como el agente de un router. Vas a leer ese contador dos veces y aplicar la fórmula.

```
# Windows
netstat -e

# macOS
netstat -ib

# Linux
cat /proc/net/dev
```

1. Pon a reproducir un video y ejecuta el comando. Anota los bytes recibidos: en Windows, la fila «Bytes», columna de recibidos; en macOS, la columna `Ibytes` de tu interfaz (suele ser `en0`); en Linux, la primera columna de *Receive* de tu interfaz.
2. Espera exactamente 60 segundos con el video andando y vuelve a ejecutarlo.
3. Aplica la fórmula: (lectura 2 − lectura 1) × 8 ÷ 60. El resultado está en bits por segundo; divídelo por un millón para pasarlo a Mbps.

**Qué observar:** el contador es enorme porque acumula desde que encendiste la computadora; solo la diferencia dice algo. El resultado es un promedio de un minuto: si el video cargó un pedazo grande en los primeros segundos y después nada, el promedio lo aplana, igual que los gráficos de cinco minutos del NOC. Un video en alta definición suele dar unos pocos Mbps.

## SNMP: GET, GETNEXT, SET y los avisos (TRAP e INFORM)

SNMP tiene pocas operaciones, y cada una cuenta una parte de la gestión:

- **GET**: el gestor pide el valor de un OID concreto y el agente responde. «¿Cuántos bytes entraron por el puerto 5?»
- **GETNEXT**: el gestor pide «el siguiente OID después de este». Repitiéndolo se recorre una tabla entera sin conocer de antemano cuántas filas tiene. A ese recorrido se le llama **walk** (recorrido). La versión 2 agregó **GETBULK**, que trae muchas filas de una vez.
- **SET**: el gestor cambia un valor, por ejemplo apagar un puerto. Se usa poco: la mayoría de los operadores solo permite leer por SNMP y configura por otros caminos.
- **TRAP**: el agente avisa **sin que le pregunten**: «se cayó el puerto 3», «la temperatura pasó el límite». No espera respuesta, así que si el aviso se pierde nadie se entera.
- **INFORM**: es un aviso igual al TRAP, pero el gestor debe confirmar que lo recibió. Si no llega la confirmación, el agente lo repite.

*Diagrama: **Una conversación SNMP.** A la izquierda el gestor, a la derecha el agente dentro de una OLT; el tiempo corre hacia abajo. Primero el gestor pregunta (GET) y recorre una tabla (GETNEXT); después cambia un valor (SET). Abajo, el agente toma la iniciativa: un TRAP que nadie confirma y un INFORM que el gestor sí confirma.* ([ver el diagrama](https://aaramirez.github.io/telco/27-gestion-de-red.html#27-diagrama-2))

La combinación de las dos direcciones es la clave del monitoreo. El **sondeo** (*polling*: el gestor pregunta cada cierto tiempo) da los números de rendimiento y detecta que un equipo dejó de contestar. Los **avisos** (*notifications*: el agente informa por su cuenta) llegan en el momento en que algo pasa, sin esperar la próxima ronda. Un sistema de monitoreo bien armado usa las dos cosas, porque cada una cubre lo que la otra no ve: un equipo que se apagó de golpe no manda ningún aviso.

> **Laboratorio interactivo: Habla SNMP con una OLT**
>
> Primero recorre la MIB: elige un dato y pídelo con GET, o usa GETNEXT para avanzar al siguiente. Después elige un puerto y un tipo de contador, toma dos lecturas y mira cómo se calcula el tráfico, y qué pasa con un contador de 32 bits en un puerto rápido.
>
> Se usa en la página: https://aaramirez.github.io/telco/27-gestion-de-red.html#27-lab-3

### Práctica (en la terminal): Haz tu primer GET y tu primer walk por SNMP

Vas a consultar `demo.pysnmp.com`, un agente SNMP público que el proyecto de **código abierto** (*open source*: su código se puede leer, usar y modificar libremente) PySNMP mantiene para hacer pruebas. Usarás la versión 2c de SNMP (la opción `-v2c`) y la **comunidad** (*community*) `public`, una palabra que viaja en cada mensaje y hace de contraseña (`-c public`). Necesitas las herramientas de Net-SNMP: en macOS ya vienen; en Linux, instálalas con `sudo apt install snmp` o el gestor de tu distribución; en Windows, úsalas dentro de **WSL** (*Windows Subsystem for Linux*, subsistema de Windows para Linux) con Ubuntu.

```
# GET: el tiempo encendido (sysUpTime)
snmpget -v2c -c public demo.pysnmp.com 1.3.6.1.2.1.1.3.0
# Walk: toda la rama de datos del sistema
snmpwalk -v2c -c public demo.pysnmp.com 1.3.6.1.2.1.1
```

1. Ejecuta el GET dos veces, con unos segundos de diferencia, y compara los valores.
2. Ejecuta el walk y cuenta cuántos datos devuelve. Busca el que termina en `1.5.0`, el nombre del equipo.
3. Fíjate cómo se escriben los OID en la respuesta: con nombres (`SNMPv2-MIB::sysDescr.0`) si tu sistema tiene los archivos de la MIB, o con números (`iso.3.6.1.2.1.1.1.0`) si no los tiene.

**Qué observar:** el GET trae un solo dato, y el walk recorre la rama con GETNEXT, uno tras otro, hasta salirse de ella. El tiempo encendido es un contador en centésimas de segundo que sube entre una consulta y la siguiente. La comunidad viaja sin cifrar dentro de cada mensaje: es la debilidad de v2c de la sección siguiente. Consulta solo este agente de prueba: preguntar por SNMP a equipos ajenos no está permitido.

## SNMP v2c frente a v3: comunidades frente a usuarios con cifrado

SNMP tiene tres versiones en uso, y la diferencia importa para la seguridad:

- **v1 y v2c** se protegen con la comunidad, la palabra que el gestor incluye en cada mensaje. El problema es que viaja **sin cifrar** (*unencrypted*), es decir, sin convertirla en un código ilegible para terceros: cualquiera que pueda ver el tráfico la lee. Y muchos equipos salen de fábrica con la comunidad `public` para leer y `private` para escribir.
- **v3** reemplaza la comunidad por **usuarios**, con dos protecciones opcionales: **autenticación** (*authentication*: cada mensaje lleva una firma que prueba quién lo mandó y que no fue alterado) y **privacidad** (*privacy*: el contenido viaja cifrado). El nivel más alto, que usa las dos, se llama *authPriv* (autenticación y privacidad).

En la práctica todavía se ve mucho v2c, porque es más simple y casi todos los equipos lo soportan bien. Las reglas mínimas son cambiar las comunidades de fábrica, permitir SNMP solo desde las direcciones del sistema de gestión, no habilitar escritura por v2c y usar v3 donde se pueda. El capítulo 32 vuelve sobre esto.

## Syslog: el diario de cada equipo

SNMP cuenta números. Pero muchas cosas que pasan en un equipo se explican mejor con una frase: «el usuario admin entró desde 192.0.2.15», «el router vecino 198.51.100.1 dejó de intercambiar rutas», «la ONT 12 del puerto 0/3 perdió la señal». Para eso existe **Syslog** (de *system log*, registro del sistema), el protocolo de registro de eventos: cada equipo escribe un diario de eventos y manda cada línea a un servidor central.

Cada línea lleva la hora, el equipo que la escribió y una **severidad** (*severity*) de 0 a 7: de 0 (emergencia: el equipo no funciona) a 7 (depuración: detalles para los técnicos), pasando por 3 (error), 4 (advertencia) y 6 (informativo). Los sistemas centrales filtran por severidad para no ahogarse: un operador recibe millones de líneas por día y solo unas pocas merecen que alguien las mire.

Syslog sirve a casi todas las áreas de FCAPS: fallas (qué pasó y cuándo), configuración (quién cambió qué) y seguridad (quién entró a dónde). Y tiene un requisito que parece menor pero no lo es: **todos los relojes de la red tienen que estar sincronizados** (con **NTP**, *Network Time Protocol*, protocolo de tiempo de red, capítulo 8). Sin eso, reconstruir el orden de lo que pasó en diez equipos distintos es imposible.

*Diagrama: **Syslog, de la hora al diario.** A la izquierda el servidor de hora, en el medio una OLT y a la derecha el servidor que guarda los registros; el tiempo corre hacia abajo. Primero la OLT pone su reloj en hora con NTP. Después, cada vez que algo pasa, manda una línea con su severidad, su hora y el texto, y nadie le contesta. El servidor guarda todo y muestra al NOC solo lo grave.* ([ver el diagrama](https://aaramirez.github.io/telco/27-gestion-de-red.html#27-diagrama-9))

### Práctica (en la terminal): Lee el diario de eventos de tu computadora

Tu computadora lleva un diario muy parecido al Syslog de un router, con hora, origen y nivel de gravedad. Solo vas a leerlo.

```
# Windows (PowerShell)
Get-WinEvent -LogName System -MaxEvents 20

# macOS
log show --last 5m --style syslog | tail -n 20

# Linux
journalctl -p warning -n 20
```

1. Mira las piezas de cada línea: la hora, el programa o componente que la escribió y el nivel.
2. Busca la línea más grave que aparezca: crítica, error o advertencia.
3. En Linux, prueba también `journalctl -p err -n 20`, que muestra solo los errores y lo más grave.

**Qué observar:** cada línea tiene las mismas piezas que una línea de Syslog. Linux usa exactamente las severidades de 0 a 7 del texto: `-p warning` pide la 4 y todo lo más grave. Windows usa su propia escala (crítico, error, advertencia, información), pero la idea es la misma: filtrar por nivel para no ahogarse en miles de líneas informativas. Y si el reloj de tu computadora estuviera desfasado, las horas de este diario no se podrían comparar con las de otro equipo.

*Diagrama: **Cinco formas de hablar con un equipo.** Cada fila es un mecanismo de gestión. Las columnas dicen quién inicia la conversación, para qué se usa sobre todo y cómo viaja. Los dos primeros son los más antiguos y universales; los de abajo, los más modernos. Los números son puertos: en UDP, que manda sin confirmar, o en **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión), que confirma cada entrega; la consola remota cifrada (SSH, de la sección siguiente) usa el puerto TCP 22. **HTTPS** es la versión cifrada de **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), el idioma de la web.* ([ver el diagrama](https://aaramirez.github.io/telco/27-gestion-de-red.html#27-diagrama-6))

## Configurar a distancia: de la consola a los programas

Para **configurar**, el camino de siempre es la **CLI** (*Command Line Interface*, interfaz de línea de comandos), la consola donde se escriben órdenes: un técnico se conecta al equipo por **SSH** (*Secure Shell*, intérprete de comandos seguro), una conexión cifrada, y escribe órdenes una por una. Es directo y cada fabricante tiene la suya, con sus propios comandos. Funciona bien para un equipo; para quinientos es lento y propenso a errores, porque cada consola devuelve texto pensado para personas, no para programas.

**NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red) nació para resolver eso. Es un protocolo de configuración que viaja sobre SSH y habla en un formato estructurado, **XML** (*Extensible Markup Language*, lenguaje de marcado extensible), que un programa puede leer sin adivinar. Sus ideas clave son tres: la configuración se describe con un **modelo de datos** (*data model*) escrito en un lenguaje llamado **YANG** (*Yet Another Next Generation*, nombre informal: «otra nueva generación más»), se pueden preparar cambios en una configuración «candidata» y aplicarlos todos juntos o ninguno, y se puede volver a la versión anterior si algo sale mal. **RESTCONF**, un protocolo hermano de NETCONF, ofrece lo mismo con el estilo de las **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) web: puertas para que otros programas pidan datos o den órdenes (capítulo 9).

*Diagrama: **Un cambio por NETCONF, con red de seguridad.** A la izquierda el programa de gestión, a la derecha el router; el tiempo corre hacia abajo. Se saludan y cada uno dice qué sabe hacer (`hello`). El cambio se escribe primero en la configuración candidata (`edit-config`), se revisa (`validate`) y se aplica todo junto (`commit`). Si el programa no confirma a tiempo, el equipo vuelve solo a la versión anterior (*rollback*, vuelta atrás).* ([ver el diagrama](https://aaramirez.github.io/telco/27-gestion-de-red.html#27-diagrama-7))

Muchos equipos y plataformas modernas ofrecen además su propia API. Es lo que permite que un sistema de gestión autorice una ONT, que un **orquestador** (*orchestrator*), el sistema que coordina pasos en varios sistemas, cambie un plan o que un **script** (guion), un pequeño programa que automatiza tareas, cambie un parámetro en mil equipos. El capítulo 30 se dedica a esa automatización.

## Telemetría en tiempo real

El sondeo SNMP tiene un límite: el gestor pregunta cada cinco minutos y, entre pregunta y pregunta, no sabe nada. Con miles de equipos y millones de contadores, preguntar más seguido sobrecarga a los dos lados.

La **telemetría** (*telemetry*) invierte la conversación: el gestor se suscribe una vez a los datos que le interesan y el equipo se los **manda solo**, de forma continua, cada pocos segundos o cada vez que cambian. Se usan formatos binarios eficientes y protocolos como **gNMI** (*gRPC Network Management Interface*, interfaz de gestión de red sobre gRPC), pensados para mover mucho dato con poco esfuerzo.

*Diagrama: **Una suscripción de telemetría con gNMI.** A la izquierda el colector, a la derecha un router del core; el tiempo corre hacia abajo. El colector pide una sola vez lo que quiere (`Subscribe`). El router le manda una foto inicial, avisa que terminó (`sync_response`) y desde ahí empuja actualizaciones (`Update`): unas cada 10 segundos y otras en el instante en que algo cambia. El colector no vuelve a preguntar.* ([ver el diagrama](https://aaramirez.github.io/telco/27-gestion-de-red.html#27-diagrama-8))

La diferencia es la de leer el diario una vez por día frente a tener las noticias en vivo: con telemetría se ven los picos de diez segundos que el promedio de cinco minutos escondía, y se detecta antes un enlace que empieza a llenarse. A cambio, exige equipos modernos y sistemas capaces de guardar y analizar volúmenes enormes de datos. Por eso en muchos operadores conviven: telemetría en el core y SNMP en el resto.

## Sistemas de gestión del fabricante (NMS) y plataformas multimarca

Todo lo anterior son protocolos. Lo que ve una persona del NOC es un **NMS** (*Network Management System*, sistema de gestión de red): la aplicación que habla esos protocolos con todos los equipos y muestra el resultado en mapas, alarmas, gráficos y listas.

Hay dos grandes familias:

- **Los del fabricante.** Cada marca de OLT o de routers vende su propio sistema, que conoce a fondo sus equipos: todas las alarmas, todas las tarjetas, todos los parámetros. Su límite es que solo ve su marca.
- **Los multimarca** (*multivendor*). Plataformas que hablan los protocolos estándar con equipos de cualquier fabricante y los muestran juntos. Ganan en visión de conjunto y pierden en detalle: lo que no está en la MIB estándar o en un modelo publicado, tienen que aprenderlo equipo por equipo.

En la mayoría de los operadores conviven las dos: el sistema del fabricante para configurar y diagnosticar a fondo, y una plataforma multimarca para ver toda la red en una sola pantalla. El capítulo 29 recorre ejemplos concretos del mercado.

*Diagrama: **Arquitectura de gestión.** Abajo, los equipos de la red del operador; en el medio, los colectores que reciben sus datos por cada protocolo; arriba, los sistemas que los guardan, los comparan con **umbrales** (*thresholds*), los límites a partir de los cuales algo es un problema, y los muestran. La información sube; las órdenes de configuración bajan por el camino de la izquierda. Todo viaja por una red de gestión separada del tráfico de los clientes. Entre los servidores de abajo están el **DNS** (*Domain Name System*, sistema de nombres de dominio), que traduce nombres a direcciones, y el RADIUS; «Tickets» es el sistema donde se registran y siguen los incidentes.* ([ver el diagrama](https://aaramirez.github.io/telco/27-gestion-de-red.html#27-diagrama-5))

> **Así lo hace un operador.** Un operador FTTH de la región que crece suele pasar por tres etapas. Al principio, con una sola marca de OLT, le alcanza con el sistema de gestión que vende el fabricante. Cuando compra equipos de una segunda marca, el NOC termina con dos sistemas abiertos a la vez y compara alarmas a mano. Ahí aparecen las opciones: instalar una plataforma multimarca en sus propios servidores, contratarla como servicio por suscripción o armar la suya con herramientas de código abierto que hablen SNMP y las API de cada marca. Ninguna jubila del todo al sistema del fabricante, porque las novedades de cada marca y los diagnósticos más profundos suelen aparecer primero ahí. Lo habitual es repartir: el trabajo diario (altas, alarmas, estado de un cliente) pasa por la herramienta común, los especialistas usan el sistema de cada marca para los casos difíciles y la consola de cada equipo queda como último recurso.

## Inventario: saber qué hay y dónde

Ninguna de las áreas de FCAPS funciona sin una respuesta previa: **qué equipos hay, dónde están y cómo se conectan**. Esa es la tarea del **inventario de red** (*network inventory*).

Un buen inventario registra cada equipo con su modelo, su número de serie, su versión de software, su ubicación y su dirección de gestión; cada tarjeta y cada puerto; y las conexiones entre ellos: qué puerto PON alimenta qué **splitter** (divisor óptico), qué splitter llega a qué calle, qué ONT es de qué cliente. Con eso, cuando se cae un puerto, el sistema puede decir al instante qué clientes están afectados.

Hay dos formas de llenarlo, y se necesitan las dos. El **descubrimiento automático** (*auto-discovery*) le pregunta a la red qué hay (por SNMP, por las tablas de vecinos de cada equipo) y siempre está al día, pero solo ve lo que tiene electricidad: no ve un splitter ni una fibra. El **registro manual** de la **planta pasiva** (*passive plant*), la fibra y los divisores que no usan electricidad, lo hacen los equipos de diseño y de campo, normalmente sobre un mapa (capítulo 37). El problema clásico es que los dos se desincronicen: un técnico cambia una ONT de puerto y nadie lo actualiza. Por eso los operadores comparan periódicamente lo que dice el inventario con lo que dice la red.

> **En la práctica.** Cada número de un **tablero** (*dashboard*) de red salió de algún lado: un contador leído por SNMP cada cinco minutos, un aviso que mandó el equipo, una línea de Syslog o un dato que alguien cargó en el inventario. Si un tablero «no muestra» algo, la primera pregunta es si el equipo lo reporta: una ONT apagada no manda nada, un dato que el fabricante no publica en su MIB no aparece, y un gráfico de cinco minutos no puede mostrar un corte de diez segundos. Saber de dónde viene cada dato evita pedir imposibles y ayuda a elegir el sistema correcto para cada pregunta.

### Pruébate

- **¿Qué significan las letras de FCAPS?**
  Respuesta: Fallas, configuración, contabilidad (accounting), rendimiento (performance) y seguridad: las cinco áreas de la gestión de red.
- **En SNMP, ¿quién es el gestor y quién el agente?**
  Respuesta: El gestor es el sistema central que pregunta; el agente es el programa dentro de cada equipo que responde y manda avisos.
- **¿Por qué hay que leer un contador dos veces para saber el tráfico?**
  Respuesta: Porque el contador solo acumula bytes desde que el equipo arrancó; el tráfico es la diferencia entre dos lecturas dividida por el tiempo entre ellas.
- **¿Qué diferencia hay entre un TRAP y un INFORM?**
  Respuesta: Los dos son avisos que el agente manda por su cuenta, pero el INFORM exige que el gestor confirme que lo recibió; el TRAP no.
- **¿Cuál es el problema de seguridad de SNMP v2c?**
  Respuesta: La comunidad, que funciona como contraseña, viaja sin cifrar. SNMP v3 usa usuarios con autenticación y cifrado.
- **¿Qué ventaja tiene la telemetría frente al sondeo SNMP?**
  Respuesta: El equipo manda los datos solo y de forma continua, cada pocos segundos, así que se ven picos y cambios que un sondeo cada cinco minutos esconde.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién reparte las ramas de los fabricantes debajo de `1.3.6.1.4.1` y cómo se busca el número de una marca?
   Pista: busca «IANA Private Enterprise Numbers».
2. ¿En qué lenguaje se escriben los archivos de la MIB que entrega cada fabricante?
   Pista: busca «SMIv2» y «ASN.1».
3. Un contador de 32 bits da la vuelta cada 34 segundos en un puerto lleno de 1 Gbps. ¿Cada cuánto daría la vuelta un contador de 64 bits en un puerto lleno de 100 Gbps?
4. Además de la severidad, cada línea de Syslog lleva una «facilidad» (*facility*). ¿Qué es y para qué sirve?
   Pista: lee la sección sobre la prioridad (PRI) del [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424).
5. ¿Qué son gRPC y los *Protocol Buffers*, sobre los que funciona gNMI?
6. FCAPS forma parte de un modelo más grande de la UIT llamado TMN. ¿Qué es y qué capas propone?
   Pista: busca «Telecommunications Management Network M.3010».

### Para saber más

- [NMS: la gestión de red, el curso que lo lleva a fondo](https://aaramirez.github.io/nms/temario.html) · curso
- [OSS: los sistemas que operan la red, el curso que lo lleva a fondo](https://aaramirez.github.io/oss/temario.html) · curso
- [Simple Network Management Protocol (Wikipedia)](https://es.wikipedia.org/wiki/Simple_Network_Management_Protocol) · lectura
- [FCAPS (Wikipedia, inglés)](https://en.wikipedia.org/wiki/FCAPS) · lectura
- [RFC 5424: el protocolo Syslog (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc5424) · lectura
- [RFC 6241: NETCONF (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc6241) · lectura
