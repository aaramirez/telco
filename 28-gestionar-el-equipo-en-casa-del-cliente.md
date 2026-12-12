---
titulo: "Gestionar el equipo en casa del cliente: OMCI, TR-069 y el ACS"
curso: "Cómo funciona un telco"
posicion: "Capítulo 28 de 49"
url: https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Gestionar el equipo en casa del cliente: OMCI, TR-069 y el ACS

*El equipo de la casa se gestiona por dos caminos complementarios: la OLT configura la parte óptica (OMCI) y un servidor de autoconfiguración (ACS) configura el Wi-Fi, la sesión, el firmware y los diagnósticos (TR-069), sin que nadie vaya a la casa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html.

Un cliente llama porque olvidó la clave del **Wi-Fi**, la red inalámbrica de la casa que sigue la norma IEEE 802.11. Hace quince años eso significaba una visita técnica o una larga explicación para entrar a la configuración del **router** (enrutador), el equipo que reparte la conexión en la casa. Hoy el agente de atención cambia la clave desde su pantalla, o el cliente lo hace desde la aplicación del operador, y diez segundos después el equipo de la casa ya tiene la clave nueva. Nadie fue a la casa.

Detrás de ese gesto hay dos sistemas que hablan con el equipo del cliente por caminos distintos, y una familia de normas que hacen posible que un operador gestione decenas de miles de equipos de varias marcas desde un solo lugar. De eso trata este capítulo.

> **Imagínalo así.** Un auto con dos talleres. Uno se ocupa de la carrocería y el motor: lo que hace que el auto ande. El otro, del sistema de entretenimiento, la navegación y los ajustes del conductor. En el equipo de la casa pasa lo mismo: un equipo de la central, por un canal que va dentro de la fibra, se ocupa de la parte óptica, la que hace que la fibra funcione; un servidor de gestión, que le habla como cualquier aplicación, se ocupa del Wi-Fi, la conexión a Internet, el software y los diagnósticos.

*Diagrama: **Dónde estamos.** Este capítulo se ocupa del equipo de la casa: la caja donde termina la fibra y su Wi-Fi. Lo gestionan dos sistemas del operador por dos caminos: el equipo de la central, por dentro de la fibra, en la capa de enlace, y un servidor de gestión que le habla como cualquier aplicación, por Internet.* ([ver el diagrama](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html#28-diagrama-1))

## Quién configura qué: OLT, ACS y RADIUS

El equipo que el operador deja en la casa suele ser una sola caja que hace varias cosas: termina la fibra (la parte **ONT**, *Optical Network Terminal*, terminal de red óptica), hace de router y da Wi-Fi. Cada parte la configura un sistema distinto, y conocer el reparto ahorra muchas llamadas mal derivadas:

- **La OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a las ONT de una zona, por un canal llamado **OMCI**, configura todo lo que tiene que ver con la **PON** (*Passive Optical Network*, red óptica pasiva), la red de fibra y divisores que llega a las casas: autoriza a la ONT a usar la fibra, le asigna sus turnos para transmitir, le dice qué servicio va en qué **VLAN** (*Virtual LAN*, red local virtual) y lee su **potencia óptica** (*optical power*), cuánta luz le llega, y sus **alarmas** (*alarms*), los avisos de falla.
- **El ACS** (*Auto Configuration Server*, servidor de autoconfiguración), por el protocolo **TR-069** (*Technical Report 069*, informe técnico 069), configura lo que el cliente usa: el nombre y la clave del Wi-Fi, el usuario de la conexión a Internet, la línea de voz, el **firmware** (el software interno del equipo), y corre diagnósticos a pedido.
- **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) **y el BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha) (capítulo 20) no tocan el equipo: deciden qué pasa con la **sesión** (*session*) del cliente, su conexión abierta, cuando sale a Internet. Validan su usuario, le dan una **dirección IP** (*Internet Protocol address*, dirección del protocolo de Internet), le aplican la velocidad del plan y lo suspenden si no pagó.

*Diagrama: **Quién configura qué.** Tres columnas, tres sistemas. Cada recuadro es algo que ese sistema decide sobre el servicio del cliente; los punteados son tareas que a veces hace, según el fabricante o el diseño de la red. Abajo, por dónde llega cada uno al equipo de la casa. Un **ping** es la prueba que mide si un equipo responde y cuánto tarda. El usuario **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet) es el usuario y la clave con que el equipo abre su conexión a Internet, y la cuenta **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión) es la que registra la línea de voz ante la central telefónica del operador (capítulo 22).* ([ver el diagrama](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html#28-diagrama-4))

Las zonas grises existen. Algunos fabricantes permiten configurar el Wi-Fi por OMCI, y algunos operadores cargan el usuario de Internet desde la OLT. Pero el reparto de arriba es el más común en una red **FTTH** (*Fiber To The Home*, fibra hasta el hogar) moderna, y responde a una lógica: lo óptico es asunto de la OLT; lo que se parece a un router, del ACS; y lo comercial, de RADIUS.

## OMCI: gestión dentro de la fibra, sin IP

**OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU) es el idioma con que la OLT administra a cada ONT; **ONU** (*Optical Network Unit*, unidad de red óptica) es el nombre que la norma le da a la ONT. Lo define la norma G.988 de la **UIT** (Unión Internacional de Telecomunicaciones, en inglés *International Telecommunication Union*, ITU). Su rasgo más importante es que **no usa IP**: viaja por un canal reservado dentro de la propia PON, uno por cada ONT, que existe desde el momento en que la ONT se conecta a la fibra. No necesita dirección, ni router, ni que la conexión a Internet esté funcionando.

Eso lo hace ideal para el arranque. La secuencia típica es así: la ONT se enciende y se presenta a la OLT con su número de serie; si el operador la autorizó, la OLT le abre el canal OMCI y, por ahí, le crea sus contenedores de subida, sus puertos lógicos y sus VLAN (las piezas del capítulo 18). Recién entonces pasa tráfico.

OMCI describe el equipo como un conjunto de **entidades administradas** (*managed entities*): una para cada puerto, cada contenedor, cada VLAN, cada sensor. La OLT las crea, las modifica y las consulta con mensajes cortos. También por ahí la ONT avisa muchas de sus alarmas, como la falla de un puerto o de un sensor. Dos avisos famosos van por otro camino: el «me quedé sin energía» (el *dying gasp*, el último aviso antes de apagarse) viaja por **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física), el canal de mantenimiento de la PON; y la **pérdida de señal** (*loss of signal*) la detecta la OLT, porque una ONT sin luz ya no puede avisar nada.

*Diagrama: **Los dos caminos de gestión.** Arriba, el gestor de la OLT le da órdenes a la OLT y esta configura la parte óptica de la ONT por OMCI, dentro de la fibra. Abajo, el ACS habla con la parte de router de la misma ONT por TR-069, sobre IP, en una VLAN de gestión separada de la navegación del cliente. La flecha punteada muestra el enlace entre los dos: OMCI le entrega a la ONT la dirección del ACS. El gestor de la OLT suele ser el **NMS** (*Network Management System*, sistema de gestión de red) del fabricante, que da sus órdenes por consola, por una API o por **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red), el protocolo de configuración del capítulo 27.* ([ver el diagrama](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html#28-diagrama-6))

Los dos caminos no compiten: se encadenan. Una norma del **Broadband Forum**, un consorcio de la industria de banda ancha, la **TR-142**, describe cómo: por OMCI, la OLT le crea a la ONT una conexión IP de gestión y le dice la dirección del ACS. Con eso, la ONT ya puede llamar al ACS por su cuenta.

*Diagrama: **El arranque de una ONT, de la fibra al primer Inform.** Tres participantes: la ONT recién conectada, la OLT y el ACS; el tiempo corre hacia abajo. Primero la OLT descubre a la ONT por el canal de mantenimiento (PLOAM), revisa que esté autorizada y le da un número. Después, por OMCI, le arma sus contenedores y VLAN y, siguiendo la TR-142, su conexión de gestión con la dirección del ACS. Al final la ONT llama al ACS por TR-069 con su primer Inform. Los pasos ① a ⑦ ocurren dentro de la fibra, sin IP.* ([ver el diagrama](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html#28-diagrama-7))

## TR-069: el equipo llama al servidor

**TR-069** es una norma del Broadband Forum. Su nombre oficial es **CWMP** (*CPE WAN Management Protocol*, protocolo de gestión del equipo del cliente desde la red), donde **CPE** (*Customer Premises Equipment*) es el equipo en casa del cliente y **WAN** (*Wide Area Network*, red de área amplia), la red del operador. Hoy lo habla la gran mayoría de los routers y ONT residenciales del mundo.

Su idea central es contraintuitiva: **la conversación siempre la empieza el equipo**, no el servidor. El equipo de la casa conoce la dirección del ACS y lo llama: cuando arranca, cuando cambia algo importante y cada cierto tiempo, por ejemplo una vez por hora, solo para reportarse. El ACS aprovecha esas llamadas para darle las órdenes que tenga pendientes.

¿Por qué al revés? Porque el equipo del cliente suele estar detrás de **NAT** (*Network Address Translation*, traducción de direcciones de red), que comparte una dirección pública entre varios equipos, o de un **cortafuegos** (*firewall*), que bloquea las conexiones que llegan desde afuera, y no tiene una dirección fija a la que el servidor pueda llamar. En cambio, el equipo siempre puede salir hacia el ACS, igual que un navegador sale hacia una página web. De hecho, TR-069 usa la misma tecnología que la web: mensajes **HTTPS** (*Hypertext Transfer Protocol Secure*, protocolo seguro de transferencia de hipertexto) que llevan adentro un texto estructurado en **XML** (*Extensible Markup Language*, lenguaje de marcado extensible), con el formato **SOAP** (*Simple Object Access Protocol*, protocolo simple de acceso a objetos).

Lo que se puede hacer por TR-069 se organiza en unas pocas órdenes, llamadas RPC (*Remote Procedure Call*, llamada a procedimiento remoto):

| Orden | Para qué |
|---|---|
| `GetParameterValues` | Leer valores: versión de firmware, clientes conectados, potencia del Wi-Fi |
| `SetParameterValues` | Cambiar valores: nombre del Wi-Fi, clave, canal |
| `AddObject` / `DeleteObject` | Crear o borrar instancias: una red Wi-Fi de invitados, una regla de puertos |
| `Download` | Descargar un archivo: firmware nuevo o una configuración completa |
| `Reboot` / `FactoryReset` | Reiniciar o volver a valores de fábrica |

### Práctica (en la terminal): Comprueba si tu computadora está detrás de NAT

Vas a comparar la dirección IP que tiene tu computadora con la que ve Internet cuando sales. `api.ipify.org` es un servicio público que solo responde con la dirección desde la que le llegó el pedido.

```
# Windows (PowerShell)
ipconfig
curl.exe https://api.ipify.org

# macOS (en0 suele ser el Wi-Fi)
ipconfig getifaddr en0
curl https://api.ipify.org

# Linux
ip -4 addr
curl https://api.ipify.org
```

1. Anota tu dirección local (en Windows, la línea «Dirección IPv4» de tu adaptador; **IPv4** es la versión 4 del protocolo IP, la de las direcciones de cuatro números separados por puntos).
2. Anota la dirección que devuelve `api.ipify.org`.
3. Compara las dos.

**Qué observar:** casi siempre son distintas. La local empieza con `192.168.`, con `10.` o entre `172.16.` y `172.31.`: es una dirección privada que el router de la casa traduce por NAT. Desde afuera nadie puede llamar directamente a tu computadora, y por eso en TR-069 es el equipo el que llama al ACS. Algunos operadores agregan un segundo NAT propio, y entonces ni siquiera el router de la casa tiene una dirección pública. No publiques tu dirección pública en sitios abiertos.

## Inform, órdenes y el «despertador» (Connection Request)

Cada sesión TR-069 sigue el mismo guion:

1. **El aviso (Inform).** El equipo abre una conexión HTTPS al ACS y le manda un **Inform**: quién es (fabricante, modelo y número de serie), por qué llama (el evento) y algunos valores clave (versión de firmware, dirección IP).
2. **La respuesta.** El ACS contesta *InformResponse*: «te escuché».
3. **«¿Tienes órdenes?»** El equipo manda un mensaje vacío, que quiere decir «no tengo más que contarte; ¿qué necesitas?».
4. **Las órdenes.** El ACS manda una orden, el equipo la ejecuta y responde con el resultado; y así, una tras otra.
5. **El cierre.** Cuando el ACS no tiene más órdenes, contesta con una respuesta vacía y la sesión termina.

El **evento** del Inform dice mucho. Los más comunes son `0 BOOTSTRAP` (primera vez que este equipo habla con este ACS: hay que darle su configuración inicial), `1 BOOT` (se reinició), `2 PERIODIC` (el aviso de rutina), `4 VALUE CHANGE` (cambió algo que el ACS pidió vigilar, por ejemplo la dirección IP) y `7 TRANSFER COMPLETE` (terminó de bajar el firmware que le mandaron).

Queda un problema: si el agente de atención quiere cambiar la clave **ahora**, no puede esperar al próximo aviso de rutina, que podría llegar dentro de una hora. Para eso existe el **Connection Request** (pedido de conexión), el «despertador»: el ACS hace un pedido HTTP muy corto a una dirección especial del equipo, con usuario y clave, que significa «llámame». El equipo no recibe ninguna orden por ahí: solo abre, como siempre, una sesión hacia el ACS, con el evento `6 CONNECTION REQUEST`. Así se mantiene la regla de que es el equipo el que llama.

*Diagrama: **Una sesión TR-069 completa.** Tres participantes: quien pide el cambio (un agente o la aplicación del cliente), el ACS y el equipo de la casa; el tiempo corre hacia abajo. El ACS despierta al equipo, el equipo se presenta con un Inform, pide órdenes con un mensaje vacío, recibe el cambio de Wi-Fi, lo confirma y el ACS cierra la sesión. Sin despertador, la sesión empieza directamente en el paso 3. El mensaje vacío del paso 5 es un `POST` de HTTP (el pedido que envía datos) sin contenido, y el cierre es una respuesta `204` de HTTP, que significa «sin contenido».* ([ver el diagrama](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html#28-diagrama-5))

El despertador necesita que el ACS pueda llegar al equipo. Por eso los operadores ponen la gestión en una VLAN y un rango de direcciones propios, separados de la navegación del cliente: así el ACS alcanza a todos los equipos aunque el cliente esté detrás de NAT compartida. Cuando eso no es posible, hay extensiones de la norma para atravesar el NAT.

> **Laboratorio interactivo: Sesión TR-069 paso a paso**
>
> Elige cómo empieza la sesión y escribe un nombre nuevo para el Wi-Fi. Avanza mensaje por mensaje: el Inform, el pedido de órdenes, el cambio de nombre y el cierre. Prueba también con un nombre de más de 32 caracteres.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html#28-lab-2

## TR-181: el árbol de parámetros del equipo

TR-069 dice **cómo** se hablan el ACS y el equipo. Falta decir **de qué** hablan: cómo se llama el dato «nombre del Wi-Fi» para que cualquier ACS lo encuentre en cualquier equipo. Esa es la tarea del **modelo de datos** (*data model*), y el actual se llama **TR-181** (o *Device:2*).

TR-181 organiza todo lo que se puede leer o cambiar en un equipo como un **árbol de nombres** (*name tree*) separados por puntos, parecido al árbol de la **MIB** (*Management Information Base*, base de información de gestión) del capítulo 27 pero con palabras en lugar de números:

`Device.WiFi.SSID.1.SSID` → el nombre (**SSID**, *Service Set Identifier*, identificador del conjunto de servicios) de la primera red Wi-Fi

Cada hoja del árbol es un **parámetro** (*parameter*), con un tipo (texto, número, sí o no), un permiso (solo lectura o lectura y escritura) y un significado definido en la norma. Los números del medio (`SSID.1`, `SSID.2`) son **instancias** (*instances*), copias de una misma rama: un equipo con dos bandas tiene dos redes. Algunas ramas típicas son `Device.DeviceInfo` (modelo, número de serie, firmware), `Device.WiFi`, `Device.PPP` (la conexión a Internet por **PPP**, *Point-to-Point Protocol*, protocolo punto a punto), `Device.IP`, `Device.Optical` (la potencia de la fibra) y `Device.Hosts` (los dispositivos conectados en la casa).

Antes de TR-181 existía otro modelo, el TR-098, con la raíz `InternetGatewayDevice.` y pensado para los **módems** (*modems*, moduladores-demoduladores) de cobre de una sola conexión. Muchos equipos todavía lo usan, y por eso un ACS tiene que saber qué modelo habla cada uno: el mismo nombre del Wi-Fi vive en rutas distintas. Y casi todos los fabricantes agregan ramas propias, que empiezan con `X_` y el nombre de la marca, para lo que la norma no cubre.

> **Laboratorio interactivo: Explorador del árbol TR-181**
>
> Abre las ramas del árbol de un equipo de ejemplo y toca cualquier parámetro para ver su tipo, si se puede cambiar, un valor de ejemplo y cómo se llamaba el mismo dato en el modelo antiguo TR-098.
>
> Se usa en la página: https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html#28-lab-3

### Práctica (en el navegador): Busca el nombre del Wi-Fi en la norma TR-181

Abre en la computadora el [modelo de datos TR-181 que publica el Broadband Forum](https://usp-data-models.broadband-forum.org/tr-181-2-17-0-usp.html). Es una página muy larga: dale unos segundos para que cargue.

1. Con Ctrl+F (Cmd+F en macOS), busca `Device.WiFi.SSID.{i}.` y baja hasta el parámetro `SSID`. Anota su tipo (*Type*) y su permiso (*Write*: `W` es lectura y escritura; `R`, solo lectura).
2. Busca `KeyPassphrase` dentro de `Device.WiFi.AccessPoint.{i}.Security.` y anota su tipo.
3. Busca `Device.WiFi.Radio.{i}.` y mira el parámetro `Channel`.

**Qué observar:** el nombre del Wi-Fi es `string(:32)`, un texto de hasta 32 caracteres que el ACS puede cambiar; por eso el laboratorio rechaza nombres más largos. La clave es `string(8:63)`: entre 8 y 63 caracteres, la misma regla que pide la pantalla de cualquier router. Las llaves `{i}` marcan las instancias: en un equipo real se reemplazan por 1, 2, 3. Cada parámetro dice además desde qué versión de la norma existe (*Version*).

## TR-369 (USP): lo que viene

TR-069 nació en 2004, cuando un operador quería configurar un módem de vez en cuando. Hoy se le pide mucho más: ver en tiempo real cómo anda el Wi-Fi, que la aplicación del cliente cambie cosas al instante, gestionar los equipos **de malla** (*mesh*), varios puntos Wi-Fi que trabajan como una sola red, y los aparatos inteligentes de la casa. Para eso, el Broadband Forum publicó en 2018 su sucesor: **TR-369**, llamado **USP** (*User Services Platform*, plataforma de servicios de usuario).

Las diferencias principales:

- **Conversación en las dos direcciones, siempre abierta.** En lugar de sesiones que se abren y se cierran, el equipo mantiene una conexión permanente sobre protocolos de mensajería como **MQTT** (*Message Queuing Telemetry Transport*, transporte de telemetría por colas de mensajes), un protocolo liviano de publicación de mensajes, o **WebSocket**, una conexión web que queda abierta en las dos direcciones. El servidor no necesita despertador.
- **Varios controladores** (*controllers*). El ACS del operador, la aplicación del cliente y un servicio de un tercero pueden hablar con el mismo equipo, cada uno con sus permisos.
- **Avisos en tiempo real.** El equipo puede notificar al instante cuando un dispositivo se conecta o cuando la señal del Wi-Fi cae.
- **El mismo árbol.** USP usa el modelo TR-181. Un operador con equipos que ya hablan TR-181 tiene la mitad del camino recorrido; uno con equipos TR-098 tiene que migrar primero.

La transición es lenta: hay cientos de millones de equipos con TR-069 funcionando, y por años convivirán los dos protocolos. Muchos equipos nuevos ya traen ambos.

## El catálogo de normas TR que importan

Las normas del Broadband Forum se llaman *Technical Reports* (informes técnicos) y se identifican con un número. Estas son las que más aparecen en una red FTTH con gestión remota del equipo de la casa:

| Norma | Qué define | Para qué importa |
|---|---|---|
| TR-069 | El protocolo de gestión (CWMP) | Es el idioma entre el ACS y el equipo |
| TR-181 | El modelo de datos actual (`Device.`) | Qué se puede leer y cambiar, con nombres comunes |
| TR-098 | El modelo de datos antiguo | Equipos viejos; el ACS tiene que traducir |
| TR-369 | USP, el sucesor de TR-069 | Gestión en tiempo real y con varios controladores |
| TR-142 | Cómo se reparten OMCI y TR-069 en una ONT | Que la OLT le entregue a la ONT la dirección del ACS |
| TR-104 | Modelo de datos de la voz | Configurar la línea telefónica del equipo |
| TR-143 | Pruebas de rendimiento desde el equipo | Pruebas de velocidad sin el Wi-Fi de por medio (capítulo 26) |
| TR-111 | Llegar a equipos detrás de NAT | Que el despertador funcione aunque haya NAT |

Para quien compra equipos, el catálogo tiene una consecuencia práctica: no basta con pedir «soporte TR-069». Hay que pedir TR-069 **con modelo TR-181**, la lista de parámetros que el equipo realmente soporta y, de preferencia, un plan para USP.

> **Así lo hace un operador.** En un operador FTTH de la región, el ACS termina siendo un punto de encuentro de varias áreas. Instalaciones deja de cargar configuraciones a mano: el técnico conecta el equipo, este se reporta solo con el evento BOOTSTRAP y recibe el perfil de su plan. Atención al cliente, en vez de dictar pasos por teléfono, mira el estado del equipo en pantalla y corrige un ajuste mal puesto mientras la persona sigue en la línea. Ingeniería usa el mismo sistema para saber cuántos equipos tienen cada versión de software y planificar las actualizaciones. La lección que suelen sacar estos operadores es que el valor no está solo en el servidor sino en el orden: plantillas por modelo de equipo, permisos distintos para cada área y un registro de quién cambió qué. Sin ese orden, la herramienta que ahorra visitas puede dejar sin servicio a miles de casas con un solo clic.

> **En la práctica.** Antes de mandar a un técnico, conviene preguntar qué se puede resolver a distancia. Por el ACS: el nombre y la clave del Wi-Fi, el canal, un reinicio, volver a valores de fábrica, actualizar el firmware, ver qué dispositivos están conectados y medir la velocidad desde el equipo. Por el gestor de la OLT: ver si la ONT está en línea, su potencia óptica y si avisó que se quedó sin energía. Exigen visita: una fibra cortada o doblada, una potencia óptica fuera de rango, un equipo que no enciende o que no responde por ningún camino, y mover el equipo o cablear otra habitación.

### Pruébate

- **¿Qué configura la OLT por OMCI y qué configura el ACS por TR-069?**
  Respuesta: La OLT configura la parte óptica: autorización en la PON, contenedores, puertos y VLAN, y lee alarmas y potencia. El ACS configura lo que usa el cliente: Wi-Fi, conexión a Internet, voz, firmware y diagnósticos.
- **¿Por qué OMCI funciona aunque la ONT no tenga dirección IP?**
  Respuesta: Porque viaja por un canal propio dentro de la PON, entre la OLT y cada ONT, sin usar IP.
- **En TR-069, ¿quién empieza siempre la conversación?**
  Respuesta: El equipo de la casa. El ACS solo puede pedirle que llame, con el Connection Request.
- **¿Qué significa un Inform con el evento 0 BOOTSTRAP?**
  Respuesta: Que el equipo habla por primera vez con ese ACS, así que hay que darle su configuración inicial.
- **¿Qué diferencia hay entre TR-069 y TR-181?**
  Respuesta: TR-069 es el protocolo, cómo se hablan el ACS y el equipo; TR-181 es el modelo de datos, el árbol de parámetros del que hablan.
- **¿Qué ventaja principal trae TR-369 (USP)?**
  Respuesta: Una conexión permanente en las dos direcciones, en tiempo real y con varios controladores, como el ACS y la aplicación del cliente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se ve por dentro un mensaje Inform, y por qué TR-069 eligió XML con SOAP en 2004?
   Pista: busca «TR-069 Inform example».
2. ¿Qué es STUN, la técnica que usa TR-111 para que el despertador atraviese el NAT?
   Pista: busca «TR-111 STUN Connection Request».
3. ¿Qué puerto usan muchos equipos para recibir el Connection Request, y por qué ese puerto fue blanco de ataques masivos en 2016?
   Pista: busca «puerto 7547».
4. ¿Cómo se llama el canal reservado por donde viaja OMCI dentro de la PON y qué tiene que ver con los puertos GEM?
   Pista: busca «OMCC GPON».
5. MQTT funciona con un modelo de «publicar y suscribirse» y un intermediario (*broker*). ¿Cómo funciona y por qué le sirve a USP?
6. En rigor, el SSID admite hasta 32 bytes. ¿Por qué un nombre con eñes, tildes o emojis puede quedarse sin espacio antes de los 32 caracteres?
   Pista: busca «UTF-8 bytes por carácter».

### Para saber más

- [Gestión remota de equipos (ACS), el curso que lo lleva a fondo](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html) · curso
- [ONT: el equipo en casa del cliente, el curso que lo lleva a fondo](https://aaramirez.github.io/ont/temario.html) · curso
- [TR-069 (Wikipedia)](https://es.wikipedia.org/wiki/TR-069) · lectura
- [TR-069: CPE WAN Management Protocol (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma
- [Modelo de datos TR-181 Device:2 (Broadband Forum, inglés)](https://usp-data-models.broadband-forum.org/tr-181-2-17-0-usp.html) · referencia
- [USP, TR-369 (Broadband Forum, inglés)](https://usp.technology/) · lectura
