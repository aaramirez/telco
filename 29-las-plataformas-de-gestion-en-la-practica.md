---
titulo: "Las plataformas de gestión en la práctica: gestor de OLT, ACS y NMS"
curso: "Cómo funciona un telco"
posicion: "Capítulo 29 de 49"
url: https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Las plataformas de gestión en la práctica: gestor de OLT, ACS y NMS

*Los conceptos de gestión se vuelven pantallas y flujos de trabajo: un gestor de OLT (como SmartOLT o el sistema del fabricante) autoriza y vigila las ONT, un ACS (como GenieACS o una plataforma comercial) configura el equipo de la casa y un NMS de monitoreo (como Zabbix o LibreNMS) vigila toda la red; cada uno tiene su flujo típico y juntos se integran con RADIUS y con los sistemas del negocio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html.

Los capítulos 27 y 28 explicaron los protocolos: **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red), para vigilar equipos; **Syslog** (de *system log*, registro del sistema), el diario de eventos de cada equipo; **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU; **ONU**, *Optical Network Unit*, unidad de red óptica, es el nombre técnico de la ONT), el canal de gestión dentro de la fibra; y **TR-069** (*Technical Report 069*, informe técnico 069 del **Broadband Forum**, el consorcio de la industria que publica las normas de banda ancha), con el que un **servidor** (*server*), una computadora que da un servicio a otras, configura el equipo de la casa. Pero nadie en un operador trabaja «en SNMP». Trabaja en pantallas: una lista de **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo del operador en la casa, pendientes de autorizar; la ficha de un equipo con su señal óptica; un **tablero** (*dashboard*) con **alarmas** (*alarms*), los avisos de falla, en rojo. Este capítulo baja los conceptos a esas pantallas y a los flujos de trabajo que soporte, el **NOC** (*Network Operations Center*, centro de operaciones de red) y los técnicos de campo repiten todos los días.

Las herramientas que se nombran aquí son **ejemplos del mercado**, elegidos porque son conocidos y tienen documentación pública. Cada una tiene alternativas, y lo que importa es entender qué problema resuelve cada familia.

> **Imagínalo así.** La central de una flota de taxis. Una oficina da de alta cada auto nuevo, le asigna placa y zona y sabe si está en servicio: así trabaja la herramienta que administra los equipos de la fibra. Un mecánico ajusta a distancia la radio, el GPS y el taxímetro de cada taxi, y les instala las actualizaciones: así trabaja el servidor que configura el equipo de la casa. Y una pantalla grande muestra en un mapa dónde está cada auto y avisa si alguno se detuvo demasiado tiempo: así trabaja el sistema de monitoreo.

*Diagrama: **Dónde estamos.** Las plataformas de este capítulo vigilan y configuran casi todo el viaje: una, la red de fibra y los equipos que la terminan en cada casa; otra, el equipo de la casa y su red inalámbrica; la tercera, los equipos de la central, la entrada y el centro de la red del operador, y los servidores. Todas son aplicaciones que le hablan a la red desde los sistemas del operador.* ([ver el diagrama](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html#29-diagrama-1))

## Tres familias de herramientas y qué resuelve cada una

En la gestión diaria de una red **FTTH** (*Fiber To The Home*, fibra hasta el hogar) aparecen tres familias de plataformas: el **gestor de OLT** (*OLT manager*), que administra las **OLT** (*Optical Line Terminal*, terminal de línea óptica), los equipos de la central que atienden a las ONT de una zona; el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), que configura el equipo de la casa; y el **NMS** (*Network Management System*, sistema de gestión de red) de monitoreo. Cada una mira la red desde un ángulo distinto:

| Familia | Qué resuelve | Habla con | Ejemplos del mercado |
|---|---|---|---|
| Gestor de OLT | Autorizar ONT, asignar perfiles y **VLAN** (*Virtual LAN*, red local virtual), ver la señal óptica y las caídas | Las OLT (y, por OMCI, las ONT) | SmartOLT, los sistemas de cada fabricante de OLT |
| ACS | Configurar el equipo de la casa: **Wi-Fi** (la red inalámbrica de la casa, norma IEEE 802.11), conexión, **firmware** (el software interno del equipo), diagnósticos | Las ONT y **routers** (enrutadores), por TR-069 o **USP** (*User Services Platform*, plataforma de servicios de usuario, el sucesor de TR-069) | GenieACS (**código abierto**, *open source*: su código es público y gratuito), plataformas comerciales |
| NMS de monitoreo | Vigilar toda la red, guardar históricos, alarmar y avisar | Todo lo que hable SNMP, Syslog o una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) | Zabbix, LibreNMS, PRTG, con tableros en Grafana |

Se solapan un poco: el gestor de OLT también alarma, el NMS también puede leer la potencia de una ONT, y algunos ACS muestran la señal óptica. Pero cada uno es el mejor en su tarea, y la mayoría de los operadores termina usando los tres.

## El gestor de OLT: SmartOLT y los sistemas de cada fabricante

Cada fabricante de OLT ofrece su propio sistema de gestión. Conoce a fondo sus equipos: todas las tarjetas, todos los modelos de ONT de la marca, todas las alarmas. Suele instalarse en servidores del operador y se paga por licencia, a menudo según la cantidad de puertos o de ONT.

Junto a ellos existen gestores **multimarca** (*multivendor*), que hablan con OLT de varios fabricantes y presentan todo con la misma pantalla. Un ejemplo conocido es **SmartOLT**, un servicio en la **nube** (*cloud*), es decir, que corre en servidores del proveedor a los que se llega por Internet: el operador no instala nada, conecta sus OLT a la plataforma y gestiona desde el navegador. Hay otras opciones comerciales y desarrollos propios de algunos operadores que hacen lo mismo con las APIs de cada fabricante.

Lo que un gestor de OLT hace, cualquiera sea, se resume en cuatro tareas: **autorizar** ONT nuevas con su perfil y su VLAN; **mostrar el estado** de cada ONT (en línea, sin señal, sin energía); **medir** la potencia óptica y el tráfico; y **actuar** sobre una ONT puntual: reiniciarla, cambiarle el plan, desautorizarla cuando el cliente se da de baja.

## Flujo de autorización de una ONT: aparece sin configurar, se identifica, recibe perfil y VLAN y queda en línea

Es el flujo más repetido en la vida de una red FTTH: ocurre en cada instalación. El técnico conecta la ONT en la casa del cliente y la enciende. La ONT se presenta a la OLT con su **número de serie** (*serial number*), pero la OLT no la deja trabajar hasta que alguien la autorice: es una medida de seguridad, para que nadie conecte un equipo cualquiera a la red.

1. La OLT detecta la ONT nueva en un puerto **PON** (*Passive Optical Network*, red óptica pasiva), la red de fibra y divisores que llega a las casas, y la anota como «sin configurar».
2. El gestor de OLT lee esa lista y la muestra: número de serie, OLT, puerto y modelo.
3. Alguien de soporte, o el propio técnico desde una aplicación, elige la ONT y completa los datos: el cliente, el tipo de equipo, el perfil de velocidad y la **VLAN** de cada servicio.
4. El gestor traduce eso a órdenes para esa marca de OLT (por consola, SNMP o su API) y se las manda.
5. La OLT configura la ONT por OMCI: le crea sus contenedores, sus puertos y sus VLAN.
6. La ONT queda **en línea**. El gestor muestra su potencia óptica y el técnico confirma que está en rango antes de irse.

*Diagrama: **Autorizar una ONT.** Cuatro participantes: la persona de soporte, el gestor de OLT, la OLT y la ONT; el tiempo corre hacia abajo. La ONT se presenta, la OLT la reporta como pendiente, la persona elige perfil y VLAN, el gestor le da la orden a la OLT, la OLT configura la ONT por OMCI y el gestor confirma que quedó en línea con buena señal.* ([ver el diagrama](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html#29-diagrama-2))

Desde ahí siguen otros dos flujos automáticos que el gestor de OLT no controla: la ONT llama al ACS para recibir su configuración (más abajo) y abre su **sesión** (*session*) con el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), que pregunta a **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) si ese cliente existe y qué plan tiene (capítulo 20). Si la VLAN quedó mal elegida, la ONT aparece en línea en el gestor de OLT, con buena señal, y aun así el cliente no navega: su tráfico sale por una VLAN que no llega a su BNG.

> **Laboratorio interactivo: Autoriza la ONT**
>
> Elige una ONT de la lista de pendientes, completa el perfil, el plan y la VLAN, y autorízala. Mira los pasos que se disparan y el estado final. Prueba a elegir una VLAN que no corresponde a la zona de la OLT.
>
> Se usa en la página: https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html#29-lab-6

## Lo que muestra el gestor de OLT: señal óptica, estado, última caída y tráfico por puerto PON

La ficha de una ONT en un gestor de OLT tiene casi siempre los mismos datos, y conviene saber leerlos:

- **Estado**: en línea, fuera de línea, sin autorizar.
- **Potencia óptica recibida** (Rx, de *receive*, recepción), en **dBm** (*decibel-milliwatts*, decibelios referidos a un milivatio). Es la medida estrella. Una ONT **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits) suele trabajar bien entre −8 y −27 dBm; cerca de −28 empieza a fallar. Un valor que empeora de a poco anuncia una fibra doblada o un conector sucio.
- **Última caída y su causa**. Las dos más comunes se distinguen bien: *LOS* (*Loss of Signal*, pérdida de señal) quiere decir que la luz dejó de llegar, un problema de fibra; *dying gasp* («último suspiro») quiere decir que la ONT avisó que se quedaba sin energía, normalmente un corte de luz en la casa o alguien que la desenchufó.
- **Tiempo en línea**, versión de firmware y modelo.
- **Tráfico** de la ONT y del puerto PON completo, para ver si un puerto se está llenando.

Una lectura útil: si una sola ONT de un puerto cae con *dying gasp*, es un tema de esa casa. Si caen veinte ONT del mismo puerto con *LOS* al mismo tiempo, se cortó una fibra que las alimenta a todas. Es el tipo de razonamiento que el NOC automatiza (capítulo 31).

## El ACS en la práctica: GenieACS y plataformas comerciales

El ACS es el servidor TR-069 del capítulo 28 convertido en herramienta de trabajo. **GenieACS** es un ejemplo de código abierto muy difundido: gratuito, con una interfaz web para buscar equipos y ver sus parámetros, una API para que otros sistemas le pidan tareas y un mecanismo de reglas para configurar equipos automáticamente. Del lado comercial hay varias plataformas de distintos proveedores, algunas de los mismos fabricantes de equipos, que agregan soporte, paneles de análisis del Wi-Fi, módulos para la aplicación del cliente y soporte de USP.

Las funciones que un operador usa a diario son parecidas en todos:

- **Buscar** un equipo por número de serie, cliente o **dirección IP** (*Internet Protocol address*, dirección del protocolo de Internet) y ver su ficha: modelo, firmware, última vez que llamó.
- **Leer y cambiar** parámetros: nombre y clave del Wi-Fi, canal, clientes conectados.
- **Acciones** con un botón: reiniciar, volver a valores de fábrica, **ping** (la prueba que mide si un equipo responde y cuánto tarda) o prueba de velocidad desde el equipo.
- **Firmware**: cargar una versión y programar su instalación en un grupo de equipos.
- **Reglas automáticas**: «a todo equipo nuevo de este modelo, aplícale esta configuración».

En GenieACS esas reglas se llaman **presets** (ajustes predefinidos): una condición (qué equipo, qué evento) y lo que hay que hacer cuando se cumple. Las plataformas comerciales usan otros nombres, como perfiles o políticas, para la misma idea.

## Flujo del ACS: el equipo se presenta, recibe su configuración inicial y queda con tareas programadas

Cuando una ONT nueva queda en línea, llama al ACS por primera vez. Lo que sigue es la «instalación sin tocar nada» del capítulo 40, vista desde el ACS:

1. La ONT manda un **Inform**, el mensaje con que el equipo se presenta en TR-069, con el evento **BOOTSTRAP** (arranque inicial): «nunca hablé contigo». Incluye su número de serie, modelo y firmware.
2. El ACS busca qué reglas aplican a ese modelo y a ese evento.
3. Si hace falta, el ACS consulta a otro sistema a qué cliente pertenece ese número de serie, para saber su usuario de conexión y el nombre del Wi-Fi que eligió.
4. El ACS le manda la configuración inicial: la cuenta de conexión, el Wi-Fi, el intervalo de aviso periódico.
5. Si el firmware es viejo, le ordena descargar el nuevo. La ONT lo instala, se reinicia y vuelve a llamar.
6. A partir de ahí, la ONT llama sola cada cierto tiempo. En esas llamadas el ACS lee los datos que interesan (potencia, clientes del Wi-Fi) y ejecuta las tareas que se hayan programado.

*Diagrama: **El ACS configura un equipo nuevo.** Tres participantes: la ONT, el ACS y el sistema que sabe de quién es cada equipo. Arriba, la primera llamada con BOOTSTRAP y la configuración inicial; en el medio, la actualización de firmware; abajo, la rutina de cada hora, que el ACS aprovecha para leer datos y ejecutar tareas programadas. El tercer participante puede ser un **orquestador** (*orchestrator*), el sistema que coordina los pasos entre varios sistemas, o el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), los que llevan el inventario y las órdenes técnicas. El usuario **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet) es la cuenta con que el equipo abre su conexión a Internet. El «POST vacío» es el pedido sin contenido con que el equipo pregunta si hay órdenes, y «HTTP 204» («sin contenido») es la respuesta con que el ACS cierra la sesión.* ([ver el diagrama](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html#29-diagrama-3))

## El NMS de monitoreo: Zabbix, LibreNMS, PRTG y tableros en Grafana

El NMS de monitoreo es la pantalla grande de la analogía. No configura: **vigila**. Consulta cada equipo de la red cada pocos minutos, guarda los valores en una base histórica, los compara con **umbrales** (*thresholds*), los límites a partir de los cuales algo es un problema, y avisa cuando algo se sale de lo normal.

Algunos ejemplos del mercado:

- **Zabbix**: de código abierto, muy flexible. Se organiza en **plantillas** (*templates*) por tipo de equipo, con datos a recolectar (*items*), condiciones de alarma (*triggers*) y acciones (avisar, abrir un **ticket**, el registro de un caso en el sistema de incidentes).
- **LibreNMS**: de código abierto, pensado para redes. Descubre solo los equipos y sus puertos por SNMP, dibuja gráficos de tráfico sin configurar casi nada y trae reglas de alerta listas.
- **PRTG**: comercial, con una interfaz muy amigable. Se organiza en «sensores» (*sensors*), cada uno un dato vigilado, y se licencia por cantidad de sensores.
- **Grafana**: no recolecta datos; los **muestra**. Se conecta a la base de datos del NMS (o a otras) y arma tableros a medida. Muchos operadores usan Grafana como la cara visible del monitoreo, en las pantallas del NOC.

## Flujo de monitoreo: descubrir equipos, consultar por SNMP, comparar con umbrales, alarmar, avisar y abrir un ticket

El flujo de un NMS es un ciclo que no se detiene:

1. **Descubrir**: el NMS recorre un rango de direcciones de gestión, encuentra los equipos que responden y aprende sus puertos.
2. **Consultar**: cada pocos minutos, lee por SNMP los contadores y estados de cada equipo; además recibe los avisos que los equipos mandan solos.
3. **Comparar**: cada valor se compara con su umbral. ¿El puerto está caído? ¿La ocupación pasa del 80 %? ¿La potencia de las ONT de un puerto bajó de −27 dBm?
4. **Alarmar**: si se cruza un umbral, se abre un **problema** con su **severidad** (*severity*), qué tan grave es.
5. **Avisar**: el NMS manda un mensaje al NOC por correo o mensajería, y por una API abre un **ticket** en el sistema de incidentes.
6. **Recuperar**: cuando el valor vuelve a la normalidad, el NMS cierra el problema y actualiza el ticket.

*Diagrama: **De una medida a un ticket.** Participantes: la OLT, el NMS, la mensajería del NOC y el sistema de tickets; el tiempo corre hacia abajo. El NMS consulta, compara con el umbral, abre un problema, avisa y crea el ticket. Más abajo, cuando la medida vuelve a la normalidad, el mismo ciclo cierra el problema y actualiza el ticket.* ([ver el diagrama](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html#29-diagrama-4))

El arte está en los umbrales. Muy estrictos, y el NOC recibe cientos de alarmas que nadie mira; muy laxos, y el problema se descubre cuando llama el cliente. Pruébalo en el tablero.

> **Laboratorio interactivo: Tablero del NOC**
>
> Mueve el umbral de alarma de señal óptica y mira qué ONT se encienden en rojo. Activa la agrupación por puerto PON para ver cuándo muchas alarmas son, en realidad, un solo problema.
>
> Se usa en la página: https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html#29-lab-7

### Práctica (en el navegador): Lee un tablero con umbrales en Grafana

Abre el [ejemplo de umbrales del sitio de demostración de Grafana](https://play.grafana.org/d/000000167/threshold-example), un tablero público con datos de prueba. No necesitas cuenta. Otras herramientas, como los tableros de Zabbix o Kibana (una herramienta de código abierto para buscar en registros y dibujar gráficos), muestran lo mismo de otra forma.

1. Mira el gráfico: las líneas y franjas de color son los umbrales. Anota en qué valores empiezan el naranja y el rojo, por abajo y por arriba.
2. Pasa el mouse por la línea y anota qué puntos caen en zona roja: serían alarmas.
3. Piensa cómo pondrías esas franjas para la potencia óptica de una ONT GPON, con los valores de este capítulo.

**Qué observar:** el tablero no recolecta nada: dibuja datos que vienen de otra fuente y los compara con los umbrales, como hace Grafana sobre un NMS. Este ejemplo tiene umbrales por los dos lados, porque a veces un valor es malo tanto si baja como si sube; la potencia óptica es un caso, con una ventana de trabajo entre −8 y −27 dBm. Si las franjas estuvieran más cerca del centro, más puntos serían alarma: es el dilema de los umbrales estrictos y laxos del texto.

## Respaldos de configuración y registros centralizados (Oxidized, Graylog)

Dos herramientas más completan la caja: una que guarda **cómo estaba configurado** cada equipo y otra que junta **lo que dijo** cada equipo.

Para los **respaldos** (*backups*), un ejemplo conocido de código abierto es **Oxidized**: se conecta cada cierto tiempo a cada router, **switch** (conmutador) y OLT, descarga su configuración y la guarda en un **repositorio** (*repository*), un archivo con historial de versiones. Si un equipo se daña, la configuración está a mano para cargarla en el reemplazo. Y si algo dejó de funcionar después de un cambio, se puede comparar línea por línea la configuración de hoy con la de ayer y ver exactamente qué cambió y cuándo. RANCID es una alternativa más antigua con la misma idea.

Para los **registros** (*logs*), herramientas como **Graylog**, o la familia Elasticsearch y OpenSearch, motores de búsqueda para grandes volúmenes de texto, reciben el Syslog de todos los equipos (capítulo 27), lo guardan, permiten buscarlo y disparan alertas: «avísame si alguien entra a una OLT fuera de horario», «avísame si un **vecino de ruteo** (*routing neighbor*), otro router con el que intercambia rutas, se cae». En una investigación, poder buscar en un solo lugar lo que dijeron cien equipos en la misma hora ahorra horas de trabajo.

## Cómo se integran: APIs entre gestor de OLT, ACS, NMS, RADIUS y los sistemas del negocio

Usadas por separado, estas plataformas obligan a una persona a copiar datos de una pantalla a otra: el número de serie del sistema de órdenes al gestor de OLT, el usuario de conexión al ACS, el cliente a RADIUS. Cada copia es una oportunidad de error. Por eso la meta es **integrarlas** con APIs, de modo que un sistema le pida al otro lo que necesita.

El caso típico es el alta de un cliente: la venta queda en el sistema comercial (**BSS**, *Business Support Systems*, sistemas de soporte al negocio), que genera una orden; el orquestador (capítulo 38) toma la orden y, por API, le pide al gestor de OLT que autorice la ONT, a RADIUS que cree el usuario con su plan y al ACS que deje lista la configuración del Wi-Fi. Del lado contrario, el NMS abre tickets en el sistema de incidentes y el gestor de OLT le informa al sistema de atención qué clientes están afectados por una caída.

*Diagrama: **El alta de un cliente, sin copiar datos a mano.** Cinco participantes: el sistema comercial, el orquestador, el gestor de OLT, RADIUS y el ACS; el tiempo corre hacia abajo. La venta genera una orden y el orquestador la reparte: pide autorizar la ONT, crear el usuario con su plan y dejar preparada la configuración del Wi-Fi. Cuando todos confirman, avisa al sistema comercial que el alta está lista. La configuración del equipo llega después, cuando la ONT llama al ACS por primera vez.* ([ver el diagrama](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html#29-diagrama-6))

*Diagrama: **Cómo se conectan las plataformas.** Arriba, los sistemas del negocio; en el medio, el orquestador, que reparte cada orden; abajo, las plataformas de gestión y la red que gestionan. Cada línea es una API. El **CRM** (*Customer Relationship Management*, gestión de la relación con los clientes) es el sistema donde ventas y atención registran a cada cliente, y **SSH** (*Secure Shell*, intérprete de comandos seguro) es la consola remota cifrada con que los respaldos leen la configuración de cada equipo. Las flechas ① a ④ siguen el alta de un cliente, de la venta a la configuración de la ONT; ⑤ y ⑥, el camino de una alarma hasta atención al cliente.* ([ver el diagrama](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html#29-diagrama-5))

### Práctica (en la terminal): Pídele datos a un sistema de monitoreo por su API

**Prometheus**, otro sistema de monitoreo de código abierto que suele usarse con Grafana, tiene un servidor de demostración público. Vas a preguntarle por su API, como lo haría un orquestador o un sistema de tickets. Las respuestas llegan en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un texto con pares de nombre y valor que cualquier programa puede leer.

```
# Windows (PowerShell)
curl.exe -s "https://prometheus.demo.prometheus.io/api/v1/alerts"
curl.exe -s "https://prometheus.demo.prometheus.io/api/v1/query?query=node_network_receive_bytes_total"

# macOS y Linux
curl -s "https://prometheus.demo.prometheus.io/api/v1/alerts"
curl -s "https://prometheus.demo.prometheus.io/api/v1/query?query=node_network_receive_bytes_total"
```

1. En la respuesta de `alerts`, busca el nombre de cada alarma (`alertname`), su severidad (`severity`) y su estado (`state`).
2. En la de `query`, busca la interfaz `ens4` (el nombre que Linux le da a la tarjeta de red de ese servidor) y anota los dos números de `value`: la hora de la lectura, en segundos, y el contador de bytes recibidos.
3. Espera un minuto, repite la última consulta y calcula el tráfico con la fórmula del capítulo 27: diferencia de bytes × 8 ÷ diferencia de segundos.

**Qué observar:** casi siempre verás una alarma llamada `Watchdog` encendida a propósito: sirve para comprobar que la cadena de avisos funciona, y si un día deja de llegar es que se rompió el propio monitoreo. El contador es el mismo cuentakilómetros que lee SNMP, solo que aquí lo entrega una API web, lista para que otro sistema lo use sin que nadie copie datos a mano. El servidor de demostración tiene poco tráfico, así que el resultado será de unos pocos kilobits por segundo.

> **Así lo hace un operador.** Un operador regional de fibra combina tres piezas. Un gestor de OLT en la nube, que usan soporte para autorizar ONT y los técnicos de campo, desde el celular, para confirmar la señal antes de cerrar una instalación. Un ACS, que usa atención al cliente para cambiar claves, reiniciar equipos y medir la velocidad desde la ONT, y que alimenta la aplicación del cliente. Y un NMS de código abierto con tableros en Grafana, que usa el NOC para vigilar las OLT, los enlaces y el **core** (núcleo de la red), y que abre tickets solo. Cada área sabe a cuál ir: la potencia óptica se mira en el gestor de OLT, el Wi-Fi en el ACS y la salud de la red en el NMS. El trabajo pendiente, como en casi todos los operadores, es la integración: que la orden de instalación llegue sola a las tres plataformas sin que nadie copie un número de serie a mano.

## Comprar, usar en la nube o código abierto: costos y riesgos

Para cada familia hay tres caminos, y ninguno es gratis:

| Camino | Ventajas | Costos y riesgos |
|---|---|---|
| Sistema del fabricante | Conoce a fondo sus equipos; soporte del fabricante | Licencias; solo ve su marca; amarra al proveedor (*vendor lock-in*) |
| Servicio en la nube (**SaaS**, *Software as a Service*, software como servicio) | Se usa rápido, sin servidores propios; multimarca | Pago mensual por equipo; los datos viven afuera; depende de Internet y del proveedor |
| Código abierto | Sin licencias; se adapta a todo; comunidad grande | Exige personas que lo instalen, lo actualicen y lo aseguren; el soporte es propio o contratado |

La decisión depende del tamaño del operador y de su equipo técnico. Un operador pequeño suele empezar con servicios en la nube y herramientas abiertas fáciles de instalar. Uno grande tiende a combinar los sistemas de los fabricantes con plataformas abiertas a las que dedica un equipo propio. En todos los casos conviene mirar tres cosas antes de elegir: que tenga **API**, que se pueda **sacar la información** si un día se cambia de herramienta, y qué pasa con la operación si la plataforma **deja de estar disponible** una hora.

> **En la práctica.** Cada área usa su pantalla, y saber cuál evita vueltas. Soporte y campo: el gestor de OLT para autorizar, ver la señal óptica y la causa de la última caída. Atención al cliente: el ACS para el Wi-Fi, los reinicios, el firmware y la prueba de velocidad desde la ONT. NOC: el NMS y sus tableros para la salud de toda la red, los registros centralizados para investigar y los respaldos para volver atrás. Cuando un dato no aparece donde se lo busca, la pregunta es qué plataforma lo recolecta y si esa plataforma habla con ese equipo.

### Pruébate

- **¿Qué hace un gestor de OLT que no hace un ACS?**
  Respuesta: Autoriza las ONT en la PON, les asigna perfil y VLAN y muestra su señal óptica y sus caídas; el ACS configura la parte de router del equipo (Wi-Fi, conexión, firmware).
- **Una ONT aparece en línea con buena señal, pero el cliente no navega. ¿Qué dato de la autorización conviene revisar?**
  Respuesta: La VLAN de Internet: si no es la de la zona, el tráfico no llega al BNG correcto.
- **¿Qué diferencia una caída por LOS de una por dying gasp?**
  Respuesta: LOS es pérdida de la luz (un problema de fibra); dying gasp es el aviso de la ONT de que se quedó sin energía.
- **¿Para qué sirve un preset en GenieACS?**
  Respuesta: Para aplicar automáticamente una configuración a los equipos que cumplen una condición, por ejemplo a cada equipo nuevo que llama con BOOTSTRAP.
- **¿Qué aporta Grafana si ya hay un NMS como Zabbix?**
  Respuesta: Tableros a medida: Grafana no recolecta datos, los muestra, tomándolos del NMS o de otras bases.
- **¿Por qué integrar las plataformas con APIs?**
  Respuesta: Para que los datos pasen de un sistema a otro sin copiarlos a mano, lo que ahorra tiempo y evita errores como una serie o una VLAN mal escritas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué una ONT GPON trabaja bien entre −8 y −27 dBm? ¿Qué es el presupuesto óptico y qué significan las clases B+ y C+?
   Pista: busca «presupuesto de potencia GPON clase B+».
2. Los NMS guardan sus medidas en bases de datos de **series de tiempo** (*time series*). ¿Qué tienen de distinto frente a una base de datos común?
3. ¿Qué es Git, el sistema de control de versiones donde Oxidized guarda las configuraciones, y cómo muestra las diferencias entre dos versiones?
   Pista: busca «git diff».
4. ¿Qué es una API REST, y por qué JSON desplazó a XML como formato de respuesta de casi todas?
5. GenieACS, Zabbix y LibreNMS son de código abierto, pero con licencias distintas, como la GPL y la AGPL. ¿Qué le exige cada una a quien las usa o las modifica?
   Pista: busca «diferencia entre GPL y AGPL».

### Para saber más

- [NMS: la gestión de red, el curso que lo lleva a fondo](https://aaramirez.github.io/nms/temario.html) · curso
- [Gestión remota de equipos (ACS), el curso que lo lleva a fondo](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html) · curso
- [Documentación de GenieACS (inglés)](https://docs.genieacs.com/en/latest/) · lectura
- [Manual de Zabbix (español)](https://www.zabbix.com/documentation/current/es/manual) · lectura
- [Documentación de LibreNMS (inglés)](https://docs.librenms.org/) · lectura
- [Oxidized: respaldos de configuración (GitHub, inglés)](https://github.com/ytti/oxidized) · lectura
