---
titulo: "«No tengo Internet»: el diagnóstico por capas"
curso: "Cómo funciona un telco"
posicion: "Capítulo 42 de 49"
url: https://aaramirez.github.io/telco/42-no-tengo-internet.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# «No tengo Internet»: el diagnóstico por capas

*Un buen diagnóstico pregunta en orden a cada capa (luz, sesión, servicio, Wi-Fi) y casi siempre encuentra la causa en segundos y sin visita.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/42-no-tengo-internet.html.

«No tengo Internet» es la frase que más se repite en el **centro de atención** (*contact center*) de un operador, el equipo que recibe las llamadas y los chats de los clientes. Puede querer decir cosas muy distintas: que se cortó la **fibra** (*fiber*, el hilo de vidrio por donde viaja la luz) de todo el barrio, que se fue la luz en la casa, que la factura venció, que el **router** (enrutador), el equipo que reparte la conexión en la casa, está lejos o que una sola página no abre. El cliente no tiene cómo saberlo, y no tiene por qué. El que tiene que saberlo es el operador.

La buena noticia es que la red guarda casi todas las pistas. Si se hacen las preguntas correctas, en el orden correcto, la causa aparece en segundos y muchas veces se resuelve sin mandar a nadie a la casa. Este capítulo recorre esas preguntas.

> **Imagínalo así.** El médico que revisa signos vitales en orden antes de pedir exámenes caros. Primero el pulso y la respiración, después la presión, después la temperatura. Recién si todo eso está bien pide una resonancia. Nadie empieza por la resonancia: es cara, tarda y casi nunca hace falta.

*Diagrama: **Dónde estamos.** El diagnóstico empieza en los **canales de atención** (*customer service channels*: la llamada, el chat, la app), pasa por la **capa de integración** (*integration layer*), el software que consulta a los sistemas, y termina preguntándole a la propia red. En la **cadena de valor** (*value chain*, la secuencia de actividades con que el operador crea y entrega el servicio), es el eslabón de soporte apoyado en la operación de la red.* ([ver el diagrama](https://aaramirez.github.io/telco/42-no-tengo-internet.html#42-diagrama-1))

## Las preguntas en orden

El viaje de un clic del capítulo 1 tenía tramos: el **Wi-Fi** de la casa (el nombre comercial de las redes inalámbricas IEEE 802.11), la **ONT** (*Optical Network Terminal*, terminal de red óptica), que es el equipo del operador en la casa, la fibra, la **OLT** (*Optical Line Terminal*, terminal de línea óptica), que atiende a todas las ONT de una zona, el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), que reconoce al cliente, y la salida a Internet. Cada tramo depende del anterior. Si no llega luz a la ONT, no importa qué tan bien esté configurado el Wi-Fi: nada va a funcionar. Por eso el diagnóstico va **de abajo hacia arriba**, como el médico:

1. **¿La ONT está en línea?** ¿Llega luz y el equipo está encendido?
2. **¿La potencia de la luz está en rango?** ¿Llega suficiente, o llega débil?
3. **¿Hay sesión?** ¿El BNG reconoce al cliente y le dejó navegar? ¿Está suspendido por falta de pago?
4. **¿La velocidad medida desde el propio equipo está bien?** ¿La red entrega lo que el cliente contrató?
5. **¿Es el Wi-Fi o el dispositivo?** Si todo lo anterior está bien, el problema vive dentro de la casa.

Cada pregunta la responde un sistema distinto. La primera y la segunda, la **OLT**, a través del sistema que la gestiona. La tercera, **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), el sistema que lleva la cuenta de quién está conectado (el capítulo 20 lo explica). La cuarta y la quinta, el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), el servidor que administra a distancia los equipos de la casa con el protocolo **TR-069** (*Technical Report 069*, un informe técnico del Broadband Forum; capítulo 28).

Antes, el agente de atención tenía que abrir tres pantallas y hacer las preguntas una por una. Hoy un **orquestador** (*orchestrator*, capítulo 38), un programa que sabe a quién preguntar qué, lanza las tres consultas a la vez y en segundos devuelve un resumen con la causa probable y la acción sugerida.

*Diagrama: **Tres preguntas a la vez.** El agente pide el diagnóstico con el número del cliente. El orquestador consulta en paralelo a la OLT (capa física y de enlace, *physical* y *data link layers*: ¿hay luz, cuánta?), a RADIUS y el BNG (capa de red, *network layer*: ¿hay sesión, está suspendido?) y al ACS (capa de aplicación, *application layer*, y la casa: ¿qué mide el propio equipo, cómo está el Wi-Fi?). Las tres respuestas vuelven juntas en un solo resumen.* ([ver el diagrama](https://aaramirez.github.io/telco/42-no-tengo-internet.html#42-diagrama-3))

El orden de las preguntas se puede dibujar como un **árbol de decisión** (*decision tree*): cada respuesta descarta una rama entera y lleva a la siguiente pregunta o a una conclusión.

*Diagrama: **El árbol de decisión del diagnóstico.** Se lee de arriba hacia abajo. Cada óvalo es una pregunta y cada flecha, una respuesta. Las cajas anaranjadas son problemas de la red del operador que suelen necesitar un técnico o al **NOC** (*Network Operations Center*, centro de operaciones de red, que vigila la red a toda hora); las verdes se resuelven casi siempre por teléfono, en la app o en **cobranza** (*collections*, el área que gestiona las deudas). Cuanto más abajo termina el recorrido, más cerca del cliente está la causa.* ([ver el diagrama](https://aaramirez.github.io/telco/42-no-tengo-internet.html#42-diagrama-4))

### Práctica (en la terminal): Diagnostica tu propia conexión de abajo hacia arriba

Tú no puedes preguntarle a la OLT ni a RADIUS, pero sí puedes recorrer las capas desde tu computadora, en el mismo orden. Hazlo ahora, con la conexión funcionando, para conocer los valores normales.

```
# Windows (PowerShell o Símbolo del sistema)
ipconfig
ping 192.168.1.1
ping 1.1.1.1
nslookup example.com
ping example.com

# macOS (dirección y puerta de enlace)
ipconfig getifaddr en0
netstat -rn
ping -c 4 192.168.1.1
ping -c 4 1.1.1.1
nslookup example.com
ping -c 4 example.com

# Linux (dirección y puerta de enlace)
ip route
ping -c 4 192.168.1.1
ping -c 4 1.1.1.1
nslookup example.com
ping -c 4 example.com
```

1. Con `ipconfig` (o `netstat -rn`, `ip route`), busca tu **dirección IPv4** (*IPv4 address*, el número que identifica a tu equipo en la red, en la versión 4 del protocolo de Internet) y la **puerta de enlace predeterminada** (*default gateway*): la dirección del router de tu casa. Si tu dirección empieza con 169.254, tu equipo no consiguió dirección del router.
2. Haz `ping` (prueba de eco, que mide cuánto tarda un paquete en ir y volver) a esa puerta de enlace (cambia `192.168.1.1` por la tuya). Si responde, el tramo de tu casa, por Wi-Fi o por cable, funciona.
3. Haz `ping` a 1.1.1.1, un servidor público que se conoce por su número. Si responde, sales a Internet.
4. Con `nslookup` pide la dirección de example.com. Si contesta con una dirección, el **DNS** (*Domain Name System*, sistema de nombres de dominio), que traduce nombres a direcciones, funciona.
5. Termina con `ping example.com`, que usa todo lo anterior a la vez.

**Qué observar:** cada paso depende del anterior, como en el árbol del capítulo. Si el router no responde, no tiene sentido mirar el DNS; si el router responde y 1.1.1.1 no, el problema está entre tu casa e Internet, justo donde el operador mira con la OLT y RADIUS. Si 1.1.1.1 responde y `nslookup` no, el problema es solo de nombres. Algunos routers no contestan el ping por configuración; si es tu caso, sigue con el paso 3.

## ¿La ONT está en línea? Luz y causa de la última caída

La primera pregunta es la más importante: **¿la OLT ve a la ONT del cliente?** La OLT conversa todo el tiempo con cada ONT de su zona. Si una deja de contestar, la OLT lo registra en el acto y anota **por qué** dejó de contestar. Esa causa es oro para el diagnóstico.

Las dos causas más comunes suenan técnicas, pero son fáciles de entender:

- **Último aliento** (*dying gasp*). Cuando la ONT se queda sin electricidad, le alcanza la energía de sus condensadores para mandar un último mensaje: «me estoy apagando». Si la OLT recibió ese mensaje, el problema es **eléctrico**: se fue la luz en la casa, alguien desenchufó el equipo o el adaptador se dañó. No hace falta un técnico de fibra.
- **Pérdida de señal** (*LOS*, por *loss of signal*). La ONT dejó de recibir luz sin avisar. Eso apunta a la **fibra**: un cable cortado, un conector suelto o un problema en la caja del poste.

Hay un tercer caso que conviene descartar rápido: que la ONT esté **deshabilitada a propósito**, porque alguien la desactivó en la OLT (por mora, por una baja o por error). El capítulo 44 cuenta por qué ese método de corte confunde tanto al diagnóstico.

Una pista más: **¿y los vecinos?** Si la OLT ve que otras 30 ONT del mismo **puerto** (*port*, cada salida de la OLT que atiende a un grupo de casas) también perdieron la señal en el mismo minuto, no es un problema de este cliente: es un **corte masivo** (*mass outage*). El agente no abre un caso individual, sino que asocia al cliente a la falla general ya abierta. El capítulo 45 cuenta cómo se detectan esos cortes.

## ¿La potencia está en rango?

Que la ONT esté en línea no garantiza que esté bien. La luz puede llegar **débil**, y una señal débil produce el síntoma más traicionero: Internet que va y viene, que se corta de noche o cuando llueve, que funciona «a ratos».

La **potencia óptica** (*optical power*), la cantidad de luz que llega, se mide en **dBm** (*decibel-milliwatts*, decibelios referidos a un milivatio). Es una escala rara para quien no es técnico, porque en fibra casi siempre da números **negativos**: −18 dBm es más luz que −25 dBm. La regla práctica es que cada 3 dB menos es la mitad de luz.

En una red **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabit) típica, de **clase óptica** B+ (*optical class*, la categoría que fija cuánta pérdida de luz tolera el enlace), la ONT funciona bien si recibe aproximadamente **entre −8 y −27 dBm**. Entre −24 y −27, la señal es marginal y cualquier problema extra la tumba. Por debajo de −27, la ONT enseguida deja de entender la luz. Y por encima de −8, aunque parezca raro, también falla: tanta luz encandila al receptor. Cada operador ajusta este rango a los equipos que usa.

*Diagrama: **La escala de potencia óptica.** La barra va de mucha luz (izquierda) a nada de luz (derecha). La zona verde es la normal; la ámbar, la marginal, donde el servicio funciona pero se corta con facilidad; las rojizas de los extremos, donde la ONT no puede trabajar. Los valores son de ejemplo para GPON clase B+; cada operador fija los suyos.* ([ver el diagrama](https://aaramirez.github.io/telco/42-no-tengo-internet.html#42-diagrama-6))

Si la potencia está fuera de rango, la causa casi siempre es física y está cerca del cliente: un **conector** (*connector*) sucio (una mota de polvo en la punta de una fibra bloquea mucha luz), una **curva demasiado cerrada** en el cable dentro de la casa, un **empalme** (*splice*, la unión de dos fibras) mal hecho o un **splitter** (divisor óptico) dañado. Aquí sí suele hacer falta un técnico, pero ya sabe qué buscar y lleva lo necesario.

## ¿Hay sesión? ¿Está suspendido?

La luz está bien. La siguiente pregunta sube a la capa de red: **¿el cliente tiene sesión?** Para navegar, el equipo de la casa tiene que identificarse ante el **BNG**, el portero de la red, que le pregunta a **RADIUS** si ese cliente existe, si está al día y a qué velocidad puede ir. Si todo está en orden, el BNG le da una dirección IP y abre la **sesión** (*session*), la conexión registrada de ese cliente. RADIUS lleva la **contabilidad** (*accounting*) de cada sesión: cuándo empezó, qué dirección tiene y con qué **perfil de velocidad** (*speed profile*), el conjunto de límites que define el plan. El capítulo 20 cuenta ese alta de sesión paso a paso.

Si no hay sesión, hay dos caminos:

- **Está suspendido.** La cuenta tiene una deuda y el sistema de cobro pidió suspenderla. No es una avería: es un asunto de cobranza. El agente lo dice con claridad, ofrece las formas de pago y, en cuanto el pago se registra, la reconexión es automática (capítulo 44).
- **No está suspendido, pero igual no entra.** Entonces algo falla en la identificación: una clave mal escrita en el equipo, un perfil que no existe en el BNG, un equipo que no logra presentarse. Los registros de RADIUS cuentan qué pasó en cada intento («clave incorrecta», «usuario desconocido») y casi siempre se corrige a distancia.

Una sesión que existe pero que **se reinicia cada pocos minutos** también es una pista: suele delatar un problema eléctrico (el equipo se reinicia) o una luz marginal que va y viene.

## ¿La prueba de velocidad desde el equipo está bien?

Hay sesión y el cliente navega, pero dice que «va lento». Aquí aparece la prueba más útil de todas: **medir la velocidad desde la propia ONT**, no desde el celular del cliente.

El ACS puede pedirle al equipo de la casa que haga una **prueba de velocidad** (*speed test*) y un ping contra un servidor del operador, con un procedimiento estándar llamado **TR-143** (*Technical Report 143* del Broadband Forum). El equipo descarga y sube un archivo de prueba, mide cuánto tardó y le manda el resultado al ACS. Todo sin que el cliente toque nada.

¿Por qué es tan útil? Porque esa medición **parte el problema en dos**. La prueba desde la ONT recorre solo la red del operador; la prueba desde el celular suma, además, el Wi-Fi de la casa.

*Diagrama: **Medir desde la ONT parte el problema en dos.** La prueba que hace el celular (abajo) recorre el Wi-Fi y la red del operador, así que no dice cuál de los dos falla. La prueba que el ACS le pide a la ONT (arriba) recorre solo la red del operador. Si la de arriba está bien y la de abajo mal, el problema está en la casa.* ([ver el diagrama](https://aaramirez.github.io/telco/42-no-tengo-internet.html#42-diagrama-7))

- Si la prueba desde la ONT da **mucho menos** de lo contratado, el problema está del lado del operador: un enlace saturado entre la OLT y el BNG, un BNG sobrecargado en la **hora pico** (*peak hour*, el momento del día con más tráfico) o un perfil de velocidad equivocado (el capítulo 43 cuenta el caso clásico del perfil configurado en dos lugares).
- Si la prueba desde la ONT da lo contratado, la red del operador **cumple**, y el problema está más arriba en el árbol: dentro de la casa.

## Es el Wi-Fi o el dispositivo

Cuando la red entrega lo que debe, el «no tengo Internet» o el «va lento» casi siempre vive en los últimos metros. El ACS sabe mucho de esos metros, porque el equipo de la casa le informa:

- **Cuántos dispositivos** hay conectados y en qué **banda** (*band*, el rango de frecuencias de radio: 2,4 o 5 **GHz**, *gigahertz*, gigahercios, es decir, miles de millones de oscilaciones por segundo).
- **Con qué intensidad** recibe cada uno la señal Wi-Fi (se llama **RSSI**, *Received Signal Strength Indicator*, indicador de intensidad de la señal recibida: cuanto más negativo, más débil).
- **Qué canal** (*channel*, la porción de la banda que ocupa) usa el Wi-Fi y cuántas redes vecinas compiten en ese mismo canal.

Con esos datos el agente puede actuar en el momento: cambiar el canal Wi-Fi a uno menos congestionado, separar las bandas, sugerir mover el router de un rincón o recomendar un equipo **mesh** (red en malla: varios equipos que reparten el Wi-Fi por la casa) si la casa es grande. Y si un solo dispositivo falla mientras los demás andan bien, el problema es ese dispositivo, no la red.

### Práctica (en la terminal): Mira tu Wi-Fi como lo ve el ACS

Con la computadora conectada por Wi-Fi, mira los mismos datos que el equipo de la casa le informa al ACS:

```
# Windows (PowerShell o Símbolo del sistema)
netsh wlan show interfaces
netsh wlan show networks mode=bssid
ping -n 20 192.168.1.1

# macOS
system_profiler SPAirPortDataType
ping -c 20 192.168.1.1

# Linux
nmcli dev wifi
ping -c 20 192.168.1.1
```

1. Con el primer comando, anota la banda, el canal y la señal (en Windows, «Señal» en porcentaje y «Rssi» en dBm; en macOS, «Signal / Noise»).
2. Con el segundo, cuenta cuántas redes vecinas ves y cuántas usan tu mismo canal. En macOS aparecen en «Other Local Wi-Fi Networks».
3. Con el último comando (cambia 192.168.1.1 por tu puerta de enlace), haz 20 pings al router, primero junto al router y después en el rincón más lejano de la casa. Compara el tiempo máximo y los paquetes perdidos.

**Qué observar:** lejos del router el RSSI se vuelve más negativo y el ping al router se hace irregular, aunque la red del operador no cambió nada: el problema está en los últimos metros. Si tu canal está lleno de vecinos, la competencia también sube los tiempos. En Windows 11, el segundo comando puede pedirte que actives el permiso de ubicación.

Queda un último sospechoso que se descarta rápido: que el problema no sea del cliente ni del operador, sino del **sitio** al que quiere entrar. Si una aplicación de video no carga para nadie en todo el país, el problema está en esa aplicación. Un ping o una prueba de DNS desde la ONT lo confirma en segundos.

### Práctica (en la terminal): ¿Es el sitio o es tu conexión?

Cuando una página no abre, estas dos pruebas dicen si el problema está en tu DNS, en el camino o en el sitio:

```
# Windows (PowerShell o Símbolo del sistema)
nslookup example.com 1.1.1.1
tracert example.com

# macOS y Linux
nslookup example.com 1.1.1.1
traceroute example.com
```

1. Al agregar 1.1.1.1 al final de `nslookup`, le preguntas el nombre a ese DNS público en lugar del que te asignó tu red. Si este responde y el tuyo no, el problema está en el DNS que usas, no en el sitio.
2. Con `tracert` (o `traceroute`) ves los **saltos** (*hops*), los routers por los que pasa tu paquete hasta el sitio, con el tiempo de cada uno. Busca en qué salto el camino deja la red de tu operador.
3. Prueba la misma página desde el celular con datos móviles, fuera de tu Wi-Fi.

**Qué observar:** algunos saltos muestran asteriscos (`*`): muchos routers no contestan estas pruebas por diseño, y no es una falla si los saltos siguientes responden. Si el camino llega hasta el final, tu conexión funciona y el problema está en el sitio. Si se corta siempre en el mismo salto, ese es el tramo que hay que mirar. Algunas **VPN** (*Virtual Private Network*, red privada virtual, un túnel cifrado hacia otra red) y redes de oficina bloquean los DNS externos: si `nslookup` a 1.1.1.1 no contesta, prueba desde otra red.

> **Laboratorio interactivo: Árbol de diagnóstico**
>
> Elige un caso. Mira lo que responden la OLT, RADIUS y el ACS, recorre el árbol paso a paso y decide la causa y la acción. El laboratorio te dice si acertaste y por qué.
>
> Se usa en la página: https://aaramirez.github.io/telco/42-no-tengo-internet.html#42-lab-2

## Resolver a distancia o enviar una visita

El objetivo del diagnóstico no es solo encontrar la causa: es **elegir la acción más barata que de verdad resuelve**. Una **visita técnica** (*truck roll*, como se le dice en la industria) cuesta tiempo de un técnico, un vehículo, una cita que el cliente tiene que esperar y, muchas veces, un día sin servicio. Una solución remota toma minutos.

Mirando el árbol, la mayoría de las ramas terminan sin visita:

- **Sin electricidad** (último aliento): se guía al cliente para revisar el enchufe o el adaptador.
- **Suspendido**: se lo pasa a cobranza o se le explica cómo pagar.
- **Problema de clave o de perfil**: se corrige desde los sistemas.
- **Wi-Fi o dispositivo**: se cambia el canal, se reinicia a distancia o se orienta al cliente.
- **Corte masivo**: se asocia al cliente al **incidente** (*incident*, la falla general registrada) ya abierto y se le dice cuándo se espera la reparación.

Solo dos ramas necesitan, casi siempre, a alguien en la calle: la **pérdida de señal individual** (fibra cortada o conector suelto de ese cliente) y la **potencia fuera de rango**. Y aun en esos casos el diagnóstico ahorra: el técnico llega sabiendo si debe revisar la casa, la **acometida** (*drop*, el tramo de fibra del poste a la casa) o la caja del poste.

*Diagrama: **De la llamada a la solución o a la visita.** El tiempo corre hacia abajo. El cliente llama; el agente pide el diagnóstico; el orquestador consulta a la vez a la OLT, a RADIUS y al ACS, y este le pide al equipo una prueba de velocidad. Con el resumen en pantalla, el agente resuelve en línea o agenda una visita con la causa ya escrita en la orden.* ([ver el diagrama](https://aaramirez.github.io/telco/42-no-tengo-internet.html#42-diagrama-5))

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región, antes de mandar a un técnico, hace siempre la misma batería de pruebas remotas desde su centro de operaciones: revisa en la OLT si la ONT está en línea, la causa de la última caída y la potencia que recibe; consulta en RADIUS si hay sesión y desde cuándo; le pide al equipo de la casa, a través del ACS, un ping y una prueba de velocidad contra un servidor propio, y, si el cliente se queja de un sitio en particular, un **traceroute** (rastreo de ruta) para ver en qué salto se pierde el camino. Con esas cuatro respuestas, la mayoría de los reclamos se cierran en la primera llamada, y las visitas que quedan salen con la causa probable escrita en la **orden de trabajo** (*work order*).

> **En la práctica.** Este es el capítulo más útil para atención al cliente: convierte una queja vaga en una causa y una acción. Un agente que entiende el orden de las preguntas no promete una visita para un problema de Wi-Fi, no manda a un técnico a una casa sin electricidad y no abre cincuenta casos para un mismo corte de fibra. Y quien diseña los procesos sabe que cada pregunta que se responde sola, sin intervención humana, es una llamada más corta y una visita menos.

### Pruébate

- **¿Por qué el diagnóstico empieza por la luz y no por el Wi-Fi?**
  Respuesta: Porque cada capa depende de la de abajo: si no llega luz a la ONT, nada de lo que está arriba puede funcionar, así que revisar primero lo de abajo descarta ramas enteras.
- **La OLT dice que la ONT se desconectó con un «último aliento» (dying gasp). ¿Hay que mandar un técnico de fibra?**
  Respuesta: No. El último aliento es el aviso de que el equipo se quedó sin electricidad; hay que revisar el enchufe o el adaptador con el cliente.
- **Una ONT recibe −29 dBm. ¿Qué pasa y qué se hace?**
  Respuesta: La luz llega demasiado débil, por debajo del rango de trabajo; hay que buscar un conector sucio, una curva cerrada o un empalme dañado, normalmente con una visita.
- **La ONT está en línea con buena potencia, pero no hay sesión y la cuenta está suspendida. ¿Quién lo resuelve?**
  Respuesta: Cobranza: no es una avería. Al registrarse el pago, la reconexión es automática.
- **La prueba de velocidad desde la ONT da lo contratado, pero el celular del cliente mide la mitad. ¿Dónde está el problema?**
  Respuesta: Dentro de la casa: el Wi-Fi (distancia, paredes, canal congestionado) o el propio dispositivo. La red del operador está cumpliendo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué otras clases ópticas existen en GPON además de la B+ (por ejemplo, la C+) y cuánta pérdida tolera cada una?
   Pista: busca «GPON clase B+ C+ presupuesto óptico».
2. ¿Qué otras alarmas puede registrar una OLT además del último aliento y la pérdida de señal, como LOF o LOSi?
3. ¿Qué protocolo usa `ping` y por qué algunos equipos no le responden aunque funcionen bien?
   Pista: busca «ICMP».
4. ¿Cómo funciona traceroute por dentro y qué tiene que ver el campo TTL de cada paquete?
5. ¿Por qué en la banda de 2,4 GHz se recomiendan solo los canales 1, 6 y 11?
6. ¿Qué diferencia hay entre el RSSI y la relación señal-ruido (SNR), y por qué una señal fuerte puede funcionar mal?

### Para saber más

- [TR-143: pruebas de rendimiento desde el equipo del cliente (Broadband Forum)](https://www.broadband-forum.org/pdfs/tr-143-1-1-0.pdf) · lectura
- [G.984.2: capa física de GPON y clases ópticas (UIT-T)](https://www.itu.int/rec/T-REC-G.984.2) · lectura
- [Traceroute: cómo se sigue el camino de un paquete (Wikipedia)](https://es.wikipedia.org/wiki/Traceroute) · lectura
