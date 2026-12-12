---
titulo: "Autogestión del Wi-Fi y actualizaciones de firmware"
curso: "Cómo funciona un telco"
posicion: "Capítulo 41 de 49"
url: https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Autogestión del Wi-Fi y actualizaciones de firmware

*Cuando el cliente cambia su clave Wi-Fi desde la app o el operador actualiza el software de miles de equipos de noche, la misma maquinaria de gestión remota trabaja sin visitas ni llamadas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html.

Hace no tanto, cambiar la clave del **Wi-Fi** de la casa, la red local inalámbrica (Wi-Fi es el nombre comercial de las redes que siguen la norma IEEE 802.11), era un pequeño drama. Había que conectar una computadora al **router** (enrutador), el equipo que reparte la conexión en la casa, escribir una dirección rara en el **navegador** (*browser*), adivinar la contraseña de administrador que venía pegada debajo del equipo y navegar por menús en inglés. La mayoría de los clientes terminaba llamando al operador, y muchas veces el operador terminaba mandando un técnico.

Hoy el cliente abre la app, escribe el nombre y la clave nuevos, toca «Guardar» y en unos segundos su red cambió. Esa misma noche, sin que nadie lo note, el operador puede estar actualizando el software de diez mil equipos iguales al suyo. Las dos cosas usan la misma maquinaria: el servidor de gestión remota de equipos que conociste en el capítulo 28, el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), y su sucesor, el controlador **USP** (*User Services Platform*, plataforma de servicios de usuario). Este capítulo sigue esas dos operaciones de punta a punta.

> **Imagínalo así.** Las actualizaciones automáticas del celular: llegan de noche, mientras cargas el teléfono; no le llegan a todo el mundo el mismo día, sino por tandas; y si la versión nueva no arranca, el teléfono vuelve solo a la anterior. Con el router de tu casa pasa lo mismo, solo que quien decide las tandas es el operador.

*Diagrama: **Dónde estamos.** Este capítulo pasa por los canales (la app del cliente), la capa de integración (el orquestador), el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación; aquí, el ACS o el controlador USP) y el equipo de la casa. En la cadena de valor está en la operación del día a día y en el soporte: son cosas que, si no se automatizan, terminan en una llamada o en una visita.* ([ver el diagrama](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html#41-diagrama-1))

## Cambiar SSID y clave desde la app

El nombre de la red Wi-Fi se llama **SSID** (del inglés *service set identifier*, el identificador de la red). Es lo que ves en la lista de redes del celular. La clave es la contraseña que protege esa red. Los dos datos viven dentro de la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de la casa, o del router Wi-Fi del cliente, en su memoria de configuración.

Cuando el cliente toca «Guardar» en la app, el pedido hace este camino:

1. La **app** valida lo que se escribió antes de mandar nada: que la clave tenga al menos 8 caracteres, como exige la seguridad **WPA2** (*Wi-Fi Protected Access 2*, acceso protegido Wi-Fi, versión 2), el cifrado de la red, y que el nombre no tenga caracteres que el equipo no acepte. Rechazar aquí cuesta cero; rechazar en el equipo cuesta una sesión de gestión.
2. La app manda el pedido al **orquestador** (*orchestrator*, capítulo 38), que sabe qué equipo tiene ese cliente: busca el **número de serie** (*serial number*) de su ONT.
3. El orquestador le pide al **ACS** que cree una tarea: «en el equipo con esta serie, cambia estos dos parámetros».
4. El ACS **despierta** a la ONT, abre una sesión de gestión con ella y le escribe los valores nuevos.
5. La ONT los aplica, reinicia su radio Wi-Fi y confirma.
6. La confirmación sube por el mismo camino hasta la app, que le dice al cliente «listo».

Los valores no se mandan como «nombre» y «clave» a secas. El protocolo **TR-069**, la norma con la que el ACS gestiona los equipos, publicada por el Broadband Forum (la organización de la industria que escribe las normas de banda ancha), usa un **modelo de datos** (*data model*), una especie de árbol de carpetas donde cada dato del equipo tiene una ruta fija. En el modelo moderno, el TR-181 (TR es *Technical Report*, informe técnico; el 181 describe los datos de los equipos de la casa), el nombre de la red es `Device.WiFi.SSID.1.SSID` y la clave es el dato `KeyPassphrase` dentro de `Device.WiFi.AccessPoint.1.Security`. Como esas rutas son estándar, el mismo pedido sirve para equipos de fabricantes distintos. Si la casa tiene dos bandas (2,4 y 5 **GHz**, gigahercios, *gigahertz*, las frecuencias de radio del Wi-Fi) con el mismo nombre, el pedido cambia las dos.

Hay un detalle que conviene que el cliente sepa, y que la app debería decirle: al cambiar la clave, **todos sus dispositivos se desconectan** y tienen que volver a conectarse con la clave nueva. El televisor inteligente, la impresora y la cámara de la entrada no se enteran solos. Muchas llamadas de «cambié la clave y se me cayó todo» son exactamente eso.

*Diagrama: **Cambio de clave Wi-Fi con TR-069, paso a paso.** El pedido nace en la app (①), entra al orquestador por su **API** (*Application Programming Interface*, interfaz de programación, la puerta por donde un sistema le pide cosas a otro) (②) y llega al ACS como una tarea (③). El ACS no puede escribirle al equipo cuando quiere: primero le manda un **Connection Request** (pedido de conexión), un toque que solo dice «conéctate conmigo» (④), y es la ONT la que abre la sesión con un **Inform**, el mensaje con que el equipo se presenta (⑤). El ACS contesta (⑥) y, dentro de esa sesión, escribe los dos parámetros con **SetParameterValues**, el mensaje de TR-069 para cambiar valores en el equipo (⑦); la ONT confirma (⑧) y cierra la sesión (⑨). La sección «Por qué tarda unos segundos» explica por qué hace falta el toque. Todas las flechas son de capa de aplicación.* ([ver el diagrama](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html#41-diagrama-4))

### Práctica (en la terminal): Mira la seguridad de tu Wi-Fi y las redes que recuerda tu computadora

Con la computadora conectada por Wi-Fi, escribe los comandos de tu sistema:

```
# Windows (PowerShell o Símbolo del sistema)
netsh wlan show interfaces
netsh wlan show profiles

# macOS
system_profiler SPAirPortDataType
networksetup -listpreferredwirelessnetworks en0

# Linux
nmcli -f SSID,SECURITY dev wifi
nmcli connection show
```

1. Busca el SSID de tu red y el tipo de seguridad: «WPA2-Personal» o «WPA3-Personal» (**WPA3**, *Wi-Fi Protected Access 3*, la versión más nueva) y, en Windows, el cifrado: «CCMP» (*Counter Mode CBC-MAC Protocol*, el método de cifrado que usa WPA2, basado en **AES**, *Advanced Encryption Standard*, estándar de cifrado avanzado).
2. Mira la lista de **perfiles** (*profiles*): las redes que la computadora recuerda, cada una con su clave guardada.
3. Cuenta cuántos aparatos de tu casa tienen guardada la clave del Wi-Fi: celulares, televisor, impresora, consola.

**Qué observar:** cada dispositivo guarda la clave en su propio perfil. Cuando la app cambia la clave en la ONT, nadie actualiza esos perfiles: por eso todos se desconectan y hay que escribir la clave nueva en cada uno. Si en lugar de WPA2 o WPA3 ves una red «abierta» o con **WEP** (*Wired Equivalent Privacy*, privacidad equivalente al cable, el primer cifrado del Wi-Fi, que hoy se rompe en minutos), esa red no está protegida de verdad.

## Control parental: pausas, horarios y bloqueo de dispositivos

La segunda función más pedida en las apps de los operadores es el **control parental** (*parental control*): que los padres decidan cuándo y cómo se conectan los dispositivos de la casa. Las opciones típicas son tres:

- **Pausar** Internet a un dispositivo con un botón: «la tablet de Sofía, sin Internet hasta que termine la tarea».
- **Horarios**: «de lunes a viernes, los celulares de los chicos sin Internet de 22:00 a 6:00».
- **Bloquear** un dispositivo desconocido que apareció conectado a la red.

Para ofrecer esto, la app primero tiene que mostrar **quién está conectado**. El ACS le pregunta a la ONT la lista de dispositivos (en TR-181 está en `Device.Hosts.Host`), con el nombre que cada uno anuncia, su dirección física, que se llama **MAC** (*Media Access Control*, control de acceso al medio), y desde cuándo está conectado. Después, cada pausa u horario se traduce en una regla que el ACS escribe en el equipo: «a esta MAC, no la dejes salir a Internet en este horario». Como en el cambio de clave, se trata de escribir parámetros, solo que otros.

Hay una trampa moderna que conviene conocer. Los celulares actuales, para proteger la privacidad, usan una **MAC aleatoria** (*randomized MAC*) distinta en cada red, y algunos la cambian cada cierto tiempo. Si el teléfono de un chico cambia de MAC, la regla deja de aplicarse y el control parental «no funciona». La solución está en el teléfono, no en la red: desactivar la dirección privada para la red de la casa. Saberlo ahorra muchas llamadas.

Otros operadores hacen el **filtrado de contenido** (*content filtering*: bloquear categorías de sitios) en la red, a través del **DNS** (*Domain Name System*, sistema de nombres de dominio), el servicio que traduce nombres de sitios a direcciones, en lugar de hacerlo en el equipo. Las dos formas conviven: la pausa por dispositivo vive en la ONT; el filtro por tipo de sitio suele vivir en el DNS del operador o en un servicio aparte.

### Práctica (en la terminal): ¿Tu computadora usa una MAC aleatoria?

Mira la dirección MAC de tu placa Wi-Fi:

```
# Windows (PowerShell o Símbolo del sistema)
getmac /v

# macOS
ifconfig en0 | grep ether

# Linux
ip link
```

1. Anota la dirección de la placa Wi-Fi.
2. Mira el **segundo carácter**: si es 2, 6, A o E, la dirección es **administrada localmente** (*locally administered*): la inventó el sistema y no viene de fábrica. Es la marca típica de una MAC aleatoria.
3. Busca la opción en la configuración, solo para mirarla: en Windows, «Direcciones de hardware aleatorias», en la configuración de Wi-Fi; en el iPhone, «Dirección Wi-Fi privada», en los detalles de la red; en Android, «Privacidad» o «MAC aleatoria», también en los detalles de la red.

**Qué observar:** con la MAC aleatoria activada, el router de tu casa ve una dirección distinta de la que ven otras redes, y algunos sistemas la cambian con el tiempo. Una regla de control parental atada a la dirección vieja deja de aplicarse: es la trampa que cuenta esta sección.

## Por qué tarda unos segundos (y cómo USP lo hace instantáneo)

En TR-069 hay una regla que explica casi todos los tiempos de espera: **la sesión siempre la abre el equipo**, nunca el ACS. La ONT se reporta sola cada cierto tiempo (el **Inform periódico**, típicamente cada pocas horas) y en esa visita el ACS aprovecha para pedirle lo que tenga pendiente. Si el ACS quiere algo *ya*, tiene que tocarle la puerta con un **Connection Request**: un pequeño mensaje que le dice «conéctate conmigo ahora». La ONT verifica que el toque es legítimo, abre la sesión con un Inform y recién ahí el ACS le pide el cambio.

Eso funciona bien si el ACS puede llegar a la ONT. El problema aparece cuando la ONT está detrás de una traducción de direcciones (**NAT**, *Network Address Translation*), como el **CGNAT** (*Carrier-Grade NAT*, NAT de nivel de operador) que muchos operadores usan para compartir **direcciones IP** (*Internet Protocol address*, dirección del protocolo de Internet) públicas (capítulo 19): desde afuera no hay forma directa de tocarle la puerta. Para eso existen salidas, como **STUN** (*Session Traversal Utilities for NAT*, utilidades para atravesar el NAT; en este uso, la norma TR-111), que mantiene un pequeño canal abierto a través del NAT, o una **red de gestión** (*management network*) aparte donde cada ONT tiene una dirección alcanzable. Si nada de eso está configurado, el cambio queda en la cola del ACS hasta el próximo Inform periódico, y el cliente puede esperar horas a que su clave nueva aparezca.

**USP** (el estándar TR-369 del Broadband Forum) cambia la regla. El equipo mantiene una **conexión siempre abierta** hacia un **intermediario de mensajes** (*message broker*; por ejemplo, un servidor **MQTT** (*Message Queuing Telemetry Transport*, transporte de telemetría por colas de mensajes), un protocolo de mensajería liviano, el mismo tipo de mensajería que usan muchas aplicaciones de **Internet de las cosas**, *Internet of Things*, los aparatos conectados de la casa) y está suscrito a su propio buzón. Cuando el controlador USP quiere cambiar la clave, deja el mensaje en ese buzón y el equipo lo recibe al instante. No hay toque de puerta, no hay sesión que abrir y el NAT deja de ser un problema, porque la conexión la abrió el equipo desde adentro. Además, el equipo puede **avisar** por su cuenta: «se conectó un dispositivo nuevo», «la señal Wi-Fi bajó».

*Diagrama: **El mismo cambio con USP.** Tres columnas: el controlador USP, el intermediario de mensajes y la ONT, que en USP lleva dentro un **agente** (*agent*), la parte del equipo que recibe y contesta los mensajes. Arriba, lo que pasa una sola vez, al encender: la ONT abre su conexión con el intermediario y se suscribe a su buzón (①), y el controlador hace lo mismo con el suyo (②). La línea gruesa es esa conexión, que queda abierta. En el medio, el cambio: el controlador deja un mensaje **Set** (cambiar valores) en el buzón de la ONT (③), el intermediario se lo entrega de inmediato (④) y la respuesta **SetResp** hace el camino inverso (⑤ y ⑥). Son cuatro entregas, sin toque de puerta ni sesión que abrir, contra los seis mensajes de TR-069 (④ a ⑨ en la figura anterior). Abajo, la flecha punteada ⑦: un **Notify** (aviso) que el equipo manda por su cuenta. La norma que fija estos mensajes es el TR-369.* ([ver el diagrama](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html#41-diagrama-7))

En la práctica, buena parte del tiempo que el cliente espera es el propio equipo aplicando el cambio y reiniciando su radio Wi-Fi, y eso no lo acelera ningún protocolo. Lo que USP elimina es la espera para *llegar* al equipo. Pruébalo en el laboratorio.

> **Laboratorio interactivo: Cambia tu Wi-Fi**
>
> Escribe un nombre y una clave nuevos, elige el protocolo y la situación de la ONT, y toca «Guardar». Mira el camino del pedido, cuánto tarda cada tramo y por qué con TR-069 detrás de un NAT la espera puede ser de horas.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html#41-lab-2

## Campañas de firmware: piloto, lotes y ventanas

El **firmware** (programa interno) es el software de fábrica de la ONT: su sistema operativo. Los fabricantes publican versiones nuevas para cerrar agujeros de seguridad, corregir fallas (el Wi-Fi que se cae cada tantos días, la llamada de voz que se corta) o agregar funciones (una banda nueva, compatibilidad con USP). Un operador con cien mil equipos no puede mandar un técnico a cada casa, así que actualiza a distancia, con el ACS, en lo que se llama una **campaña** (*campaign*).

Una campaña bien hecha se parece mucho a un lanzamiento de vacuna: primero se prueba en pocos, se mira con lupa, y solo después se extiende.

1. **Laboratorio.** Ingeniería instala la versión nueva en equipos de prueba y verifica lo básico: navega, el Wi-Fi funciona, la voz funciona, el ACS lo sigue gestionando.
2. **Piloto** (*pilot*). Se actualiza un grupo pequeño de clientes reales, a menudo casas de empleados o un 1 % del **parque** (*installed base*), el total de equipos instalados, elegidos con variedad de zonas y usos.
3. **Lotes crecientes** (*batches*). Si el piloto sale bien, se sigue con lotes cada vez más grandes: 5 %, 20 %, el resto. Entre lote y lote se miran los números.
4. **Ventana nocturna** (*maintenance window*). Cada lote se ejecuta en la madrugada, por ejemplo entre la 1 y las 5, cuando casi nadie navega. El equipo se reinicia y el cliente se queda sin servicio unos minutos; mejor que sea mientras duerme.
5. **Regla de parada.** Antes de empezar se fija un **umbral** (*threshold*): si en un lote fallan más de, digamos, el 2 % de los equipos, la campaña se **detiene sola** y nadie sigue hasta entender qué pasó.

Dentro de la ventana, el ACS recorre el lote equipo por equipo. Le manda un pedido **Download** con la dirección de la **imagen** (*image*, el archivo con el firmware) nueva; la ONT la descarga de un servidor de archivos, verifica que la imagen esté **firmada** (*signed*) digitalmente por el fabricante, la graba y se reinicia. Al volver, se reporta con un Inform que avisa «arranqué de nuevo» y «terminé la transferencia», y un mensaje **TransferComplete** con el resultado. Un buen ACS además evita molestar: si el equipo tiene una llamada de voz en curso o mucho tráfico, lo deja para más tarde.

*Diagrama: **Una campaña de firmware por lotes.** Ingeniería define la campaña en el ACS (①). Dentro de la ventana nocturna, y para cada ONT del lote (recuadro), el ACS la despierta (②), le ordena descargar la imagen (④), la ONT la baja del servidor de firmware (⑤ y ⑥), la graba en su banco inactivo y reinicia, y al volver avisa cómo le fue (⑦ y ⑧). Al final del lote, el ACS entrega el reporte (⑨) y la regla de parada decide si sigue el próximo lote.* ([ver el diagrama](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html#41-diagrama-5))

### Práctica (en la terminal): Comprueba la huella de un archivo

Antes de grabar una imagen, la ONT comprueba que no fue alterada. La base de esa comprobación es la **huella digital** (*hash*): un número que se calcula a partir de cada byte del archivo. Los comandos usan **SHA-256** (*Secure Hash Algorithm*, algoritmo de huella segura, de 256 bits), la receta de huella más usada hoy. Pruébalo con un archivo cualquiera.

```
# Windows (PowerShell o Símbolo del sistema)
certutil -hashfile firmware.txt SHA256

# macOS
shasum -a 256 firmware.txt

# Linux
sha256sum firmware.txt
```

1. Con el Bloc de notas o cualquier editor, crea un archivo llamado `firmware.txt` con una sola línea, por ejemplo «version 4.1». Abre la terminal en esa carpeta.
2. Calcula su huella y anota los primeros ocho caracteres.
3. Cambia un solo carácter («version 4.2»), guarda y vuelve a calcular.

**Qué observar:** un cambio mínimo produce una huella completamente distinta. El fabricante calcula la huella de cada imagen y la firma con su clave privada; la ONT recalcula la huella de lo que descargó y comprueba esa firma. Si no coinciden, la imagen se descarta antes de tocar el banco de memoria.

## Dos bancos de memoria: el seguro contra fallas

¿Qué pasa si se corta la luz justo mientras la ONT está grabando el firmware nuevo? ¿O si la versión nueva tiene un error y el equipo no arranca? Si la ONT tuviera un solo lugar para su software, quedaría convertida en un ladrillo (*brick*, como se dice en la jerga) y alguien tendría que ir a cambiarla.

Por eso casi todas las ONT tienen **dos bancos de memoria** (*memory banks*) para el firmware, que suelen llamarse A y B. Uno es el **activo** (*active*), con el que el equipo está funcionando; el otro, el **inactivo** (*inactive*), guarda una versión de reserva. La actualización nunca toca el banco activo:

1. La imagen nueva se graba en el banco **inactivo**. Si algo se corta en ese momento, no pasa nada: el equipo sigue funcionando con el activo.
2. El equipo se reinicia **desde el banco nuevo**, como prueba.
3. Si arranca bien y se comunica con la red, la versión nueva queda **confirmada** como la predeterminada. En **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT), el protocolo con que la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central, gestiona la ONT, este paso se llama literalmente *commit*.
4. Si no arranca, o arranca pero no logra volver a reportarse, un vigilante interno del equipo (*watchdog*) lo **reinicia desde el banco anterior**. El cliente vuelve a la versión vieja y sigue navegando; en el reporte de la campaña ese equipo figura como **revertido** (*rolled back*).

*Diagrama: **Los dos bancos de la ONT.** A la izquierda, el estado antes de actualizar: el banco A funciona con la versión 4.0 y el B guarda una versión vieja. En el centro, la versión 4.1 se graba en el banco B y el equipo arranca desde él. A la derecha, los dos finales posibles: si arranca bien, B queda confirmado; si no, el equipo vuelve solo al banco A y el cliente no pierde el servicio.* ([ver el diagrama](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html#41-diagrama-6))

Los dos bancos son el motivo por el que una campaña bien hecha casi nunca deja equipos inservibles. No hacen innecesario el piloto: una versión que arranca bien pero tiene un error sutil (el Wi-Fi de 5 GHz que se cae cada dos días) no se revierte sola. Para eso están los lotes y la regla de parada.

## Medir el éxito de una campaña

«La campaña terminó» no quiere decir que salió bien. Al cierre de cada lote, y de la campaña completa, se miran varios números:

- **Tasa de éxito** (*success rate*): equipos que quedaron con la versión nueva, sobre los que se intentó.
- **Revertidos**: equipos que probaron la versión nueva y volvieron solos a la anterior. Un número alto indica un problema serio con la versión o con un modelo de hardware.
- **No alcanzados**: equipos apagados, desconectados o sin gestión durante la ventana. No fallaron; quedan para la próxima noche.
- **Inservibles**: equipos que no volvieron a funcionar y necesitan visita. Con dos bancos debería ser casi cero.
- **Efecto en el cliente**: llamadas al centro de atención y reclamos del día siguiente en las zonas actualizadas, reinicios espontáneos y calidad del Wi-Fi en la semana posterior, comparados con la semana anterior.

El último punto es el más importante y el que más se olvida. Una versión puede instalarse al 100 % y, aun así, empeorar la experiencia. Si las llamadas de una zona suben el día después de un lote, hay que mirar primero la campaña. Juega con estos números en el laboratorio.

> **Laboratorio interactivo: Campaña de firmware**
>
> Ajusta el tamaño del piloto, cómo crecen los lotes, la tasa de fallas que de verdad tiene la versión nueva y el umbral de parada. Mira noche a noche cuántos equipos quedan actualizados, cuántos se revierten y en qué lote se detiene la campaña. Después quita los dos bancos de memoria y compara.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html#41-lab-3

> **Así lo hace un operador.** Los ACS que se ofrecen en el mercado a los operadores **FTTH** (*Fiber To The Home*, fibra hasta el hogar) suelen cubrir con una sola plataforma las dos caras de este capítulo. Hacia el cliente exponen una API que la app del operador usa para las funciones de autogestión; hacia ingeniería, una consola para elegir equipos por algún criterio común y lanzar sobre ellos campañas y cambios por lotes. Lo que más distingue a un producto de otro no es la lista de funciones, que se parece bastante entre marcas, sino cuántos modelos de ONT de distintos fabricantes maneja bien, si ya habla USP además de TR-069 y qué tan fácil es reconstruir después qué se le hizo a un equipo cuando un cliente reclama. Hay opciones comerciales de varios fabricantes y alternativas de **código abierto** (*open source*), con el código publicado y libre de usar, como GenieACS para TR-069.

> **En la práctica.** Cada cambio que el cliente hace solo desde la app es una llamada menos al centro de atención y, muchas veces, una visita menos. Si un cliente dice que cambió la clave y «no pasó nada», pregunta cuánto esperó y si su equipo está en línea: con TR-069 y sin forma de despertarlo, el cambio puede estar en cola hasta el próximo reporte del equipo. Si dice que «se le cayó todo», recuérdale que cada dispositivo debe reconectarse con la clave nueva. Y si al día siguiente de una madrugada tranquila llegan muchas llamadas de la misma zona, pregunta a ingeniería si hubo una campaña de firmware.

### Pruébate

- **¿Por qué, con TR-069, el ACS tiene que mandar un Connection Request antes de cambiar la clave?**
  Respuesta: Porque en TR-069 la sesión siempre la abre el equipo. El Connection Request le pide a la ONT que abra una sesión ahora, sin esperar su próximo Inform periódico.
- **¿Qué cambia USP para que el pedido llegue casi al instante?**
  Respuesta: El equipo mantiene una conexión siempre abierta hacia un intermediario de mensajes, abierta desde adentro, así que el controlador le entrega el pedido de inmediato aunque esté detrás de un NAT.
- **Un cliente activó el horario de control parental para el celular de su hijo y no funciona. ¿Qué es lo primero que revisarías?**
  Respuesta: Si el celular usa una dirección MAC aleatoria o privada para esa red: si cambia de MAC, la regla deja de reconocerlo.
- **¿Para qué sirve el lote piloto si la ONT tiene dos bancos de memoria?**
  Respuesta: Los dos bancos protegen de una versión que no arranca, pero no de una que arranca con un error sutil. El piloto y la regla de parada detectan ese error antes de que llegue a todo el parque.
- **¿Por qué las campañas de firmware se hacen de madrugada?**
  Respuesta: Porque el equipo se reinicia y el cliente queda sin servicio unos minutos; de madrugada casi nadie lo nota.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué WPA2 exige una clave de 8 a 63 caracteres, y cómo se convierte esa clave en la llave que cifra el tráfico?
   Pista: busca «WPA2 PSK PBKDF2».
2. ¿Qué cambia WPA3 respecto de WPA2 y por qué muchas redes siguen usando WPA2?
   Pista: busca «WPA3 SAE».
3. ¿Qué era el modelo de datos TR-098 y por qué lo reemplazó el TR-181?
4. En MQTT, ¿qué es un tópico (*topic*), cómo se nombra, y qué son los tres niveles de calidad de servicio (*QoS*) de un mensaje?
   Pista: busca «MQTT topic wildcards» y «MQTT QoS 0 1 2».
5. ¿Cómo comprueba la ONT que un Connection Request viene de verdad de su ACS y no de un extraño?
   Pista: busca «TR-069 Connection Request autenticación digest».
6. ¿Qué es la criptografía de clave pública y cómo trabajan juntas la clave privada y la pública?
   Pista: busca «criptografía asimétrica».

### Para saber más

- [TR-069 (Wikipedia en español)](https://es.wikipedia.org/wiki/TR-069) · lectura
- [TR-069 Amendment 6, la norma completa (Broadband Forum, PDF)](https://www.broadband-forum.org/pdfs/tr-069-1-6-0.pdf) · lectura
- [USP, el protocolo TR-369 (sitio oficial)](https://usp.technology/) · lectura
- [GenieACS, un ACS de código abierto (documentación)](https://docs.genieacs.com/en/latest/) · lectura
