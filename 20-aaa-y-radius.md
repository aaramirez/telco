---
titulo: "AAA y RADIUS: quién eres, qué puedes, cuánto usaste"
curso: "Cómo funciona un telco"
posicion: "Capítulo 20 de 49"
url: https://aaramirez.github.io/telco/20-aaa-y-radius.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# AAA y RADIUS: quién eres, qué puedes, cuánto usaste

*Un servidor (RADIUS) responde tres preguntas sobre cada cliente (autenticación, autorización y contabilidad), y gracias a él la velocidad, la suspensión por mora o el cambio de plan se aplican en segundos y sin visitas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/20-aaa-y-radius.html.

En el capítulo anterior vimos que el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha) es la caseta de vigilancia de la red: el primer equipo que sabe quién es cada cliente. Pero el BNG no guarda la lista de clientes. No sabe por sí solo quién pagó, qué plan compró cada uno ni quién está suspendido. Cada vez que alguien se conecta, el BNG **pregunta**. Y quien responde es un **servidor** (*server*) llamado **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por marcación).

Esa pregunta, que dura milésimas de segundo, es el punto donde la red se encuentra con el negocio. Por ahí pasan el plan que vendió el área comercial, la mora que detectó cobranza y la reconexión que pidió el cliente al pagar.

> **Imagínalo así.** El portero de una discoteca con lista: comprueba tu nombre, te pone la pulsera que dice a qué zonas entras y anota a qué hora llegaste y te fuiste.

*Diagrama: **Dónde estamos.** Este capítulo se queda en el BNG, el portero de la red, y en el servidor que le dice qué hacer con cada cliente. RADIUS es un **protocolo** (*protocol*, un conjunto de reglas para conversar) de la **capa de aplicación** (*application layer*); lo que decide termina aplicándose en la **capa de red** (*network layer*): qué dirección recibe el cliente y a qué velocidad pasan sus **paquetes** (*packets*, los bloques en que viajan los datos).* ([ver el diagrama](https://aaramirez.github.io/telco/20-aaa-y-radius.html#20-diagrama-1))

## Autenticación, autorización y contabilidad

**AAA** (*Authentication, Authorization and Accounting*) es la sigla de las tres preguntas que el portero responde sobre cada persona que llega:

- **Autenticación** (*authentication*): ¿eres quien dices ser? El portero busca tu nombre en la lista y revisa tu documento. En la red, el cliente presenta un usuario y una clave, o el **puerto** (*port*) de la red por el que se conecta, y el servidor comprueba que coincidan con un cliente real.
- **Autorización** (*authorization*): ¿qué puedes hacer? El portero te pone la pulsera: zona general o zona VIP. En la red, el servidor le dice al BNG qué plan tiene el cliente, qué **dirección IP** (*Internet Protocol address*, dirección del protocolo de Internet: el número que lo identifica en la red) darle y si navega normal o solo puede ver la página de pago.
- **Contabilidad** (*accounting*): ¿cuánto usaste? El portero anota a qué hora entraste y a qué hora saliste. En la red, el BNG informa cuándo empezó y terminó cada **sesión** (*session*), el periodo en que el cliente está conectado, y cuántos datos se movieron.

**RADIUS** es el protocolo más usado para esta conversación en redes fijas. Nació en los años noventa para los módems telefónicos, de ahí el *dial-in* («marcación») del nombre, y sigue vigente porque es simple y rápido. En las redes móviles se usa un sucesor llamado **Diameter** («diámetro», un juego de palabras con *radius*, «radio»), y para controlar quién entra a administrar los propios equipos de red se suele usar otro protocolo, **TACACS+** (*Terminal Access Controller Access-Control System Plus*, sistema de control de acceso del controlador de terminales). La idea de las tres A es la misma en todos.

Al servidor RADIUS se le suele llamar por el nombre del protocolo. Detrás de él hay una **base de suscriptores** (*subscriber database*) con un registro por cliente, que alimentan los sistemas del negocio: el que vende, el que factura y el que cobra.

*Diagrama: **La arquitectura AAA.** A la izquierda, los sistemas del negocio (venta, facturación y cobranza) escriben en la base de suscriptores a través del orquestador (*orchestrator*), el sistema que reparte las órdenes entre los demás. En el medio, dos servidores RADIUS leen esa base y responden al BNG. A la derecha, el BNG atiende las sesiones de los clientes y, si alguno está suspendido, lo manda al portal de pago. Abajo, los números de puerto por los que RADIUS y el BNG conversan, que se explican en la sección siguiente.* ([ver el diagrama](https://aaramirez.github.io/telco/20-aaa-y-radius.html#20-diagrama-5))

## Cómo pregunta el BNG y cómo responde RADIUS

La conversación entre el BNG y RADIUS es corta. En la jerga del protocolo, el BNG es el **cliente RADIUS** (o NAS, *Network Access Server*, servidor de acceso a la red) y el servidor RADIUS es el que decide. Usan **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario), el transporte rápido y sin saludo previo del capítulo 7, en el puerto 1812 para autenticar y el 1813 para la contabilidad (aquí «puerto» es un número que identifica el servicio dentro del servidor, no una conexión física).

1. El cliente se conecta, como vimos en el capítulo 19, de una de dos maneras. Con **PPPoE** (*PPP over Ethernet*, PPP sobre Ethernet) se identifica con usuario y clave: lleva el **PPP** (*Point-to-Point Protocol*, protocolo punto a punto) dentro de tramas **Ethernet**, la norma de las redes locales cableadas IEEE 802.3. Con **IPoE** (*IP over Ethernet*, IP sobre Ethernet) no hay clave: se le identifica por el puerto de la red por el que entra.
2. El BNG arma un **Access-Request** («pedido de acceso») con lo que sabe: el usuario, la clave (protegida), por qué puerto entró y qué BNG pregunta.
3. RADIUS busca al cliente en la base y responde con uno de dos mensajes: **Access-Accept** («aceptado»), con la pulsera puesta, o **Access-Reject** («rechazado»), si el usuario no existe o la clave no coincide.
4. Si fue aceptado, el BNG abre la sesión, le da la dirección al cliente y manda un **Accounting-Request** («pedido de contabilidad») de inicio. RADIUS responde que lo anotó.
5. Mientras dura la sesión, el BNG manda actualizaciones periódicas, y cuando termina, un aviso de fin.

Cada mensaje lleva su información en **atributos** (*attributes*), pares de nombre y valor: `User-Name = cliente123`, `Framed-IP-Address = 100.64.12.34`. El estándar define unos doscientos atributos, y cada fabricante de BNG agrega los suyos, llamados **atributos de fabricante** (VSA, *Vendor-Specific Attributes*), para cosas propias de su equipo, como el nombre de un perfil de velocidad.

El BNG y el servidor comparten un **secreto** (*shared secret*, secreto compartido), una clave que nunca viaja por la red y con la que se protegen la clave del cliente y la integridad de cada respuesta. Si alguien configura mal ese secreto en un BNG nuevo, todas las respuestas parecen falsas y nadie entra.

### Práctica (en la terminal): Encuentra los puertos de RADIUS en tu propia computadora

Todos los sistemas traen un archivo de texto llamado `services` con los números de puerto conocidos de cada servicio. Busca RADIUS en el tuyo:

```
# Windows (PowerShell o Símbolo del sistema)
cd C:\Windows\System32\drivers\etc
findstr /i radius services

# macOS y Linux
grep -i radius /etc/services
```

1. Anota los números que aparecen junto a `radius` y `radacct` (o `radius-acct`) y si dicen `udp`.
2. En macOS y Linux, repite la búsqueda con `tacacs`; según el sistema, puede aparecer o no.

**Qué observar:** aparecen el 1812 para autenticar y el 1813 para la contabilidad, sobre UDP, los mismos del texto. El archivo es solo una lista de referencia: leerlo no abre ningún puerto ni se conecta con nadie. Así sabe tu sistema qué nombre ponerle a cada número cuando un programa le pregunta.

*Diagrama: **El intercambio de RADIUS, paso a paso.** El cliente se conecta y el BNG pregunta (Access-Request). RADIUS responde con el perfil (Access-Accept). Con la sesión arriba, el BNG avisa el inicio (Accounting Start), manda una actualización cada tanto (Interim-Update) y, cuando el cliente se desconecta, el cierre con el tiempo y los datos usados (Stop). Cada aviso de contabilidad recibe su confirmación. En verde, lo que pasa entre el BNG y la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de la casa; en rosa, la conversación con RADIUS.* ([ver el diagrama](https://aaramirez.github.io/telco/20-aaa-y-radius.html#20-diagrama-3))

## Perfiles de velocidad

La pulsera que pone RADIUS es, sobre todo, un **perfil** (*profile*): el conjunto de reglas que el BNG le aplica al cliente durante toda la sesión. Lo más visible es la velocidad. El BNG tiene, para cada sesión, un limitador (*rate limiter*) que deja pasar como máximo la velocidad del plan, en bajada y en subida.

Hay dos formas de mandar el perfil. La primera es mandar los números: «bajada 200 Mbps, subida 100 Mbps» (megabits por segundo). La segunda, más común, es mandar un **nombre**: «plan-200». El BNG tiene definidos de antemano los perfiles con esos nombres y sabe qué hacer con cada uno. Así, cambiar la definición de un plan para todos los clientes es cambiarla en el BNG, sin tocar a cada cliente.

Algunos atributos típicos de una respuesta Access-Accept:

| Atributo | Qué le dice al BNG | Ejemplo |
|---|---|---|
| `Framed-IP-Address` | Qué dirección darle al cliente | `100.64.12.34` |
| Perfil de servicio (VSA) | Qué reglas aplicarle | `plan-200` |
| `Session-Timeout` | Cuánto puede durar la sesión antes de reautenticarse | `86400` segundos |
| `Acct-Interim-Interval` | Cada cuánto mandar actualizaciones de contabilidad | `900` segundos |

### Práctica (en el navegador): Busca los atributos de RADIUS en el registro oficial

La **IANA** (*Internet Assigned Numbers Authority*, autoridad de números asignados de Internet) lleva la lista oficial de los números que usa cada protocolo. Abre su [registro de tipos de RADIUS](https://www.iana.org/assignments/radius-types).

1. En la tabla «RADIUS Attribute Types», busca el número de `User-Name`, `Framed-IP-Address`, `Session-Timeout` y `Acct-Interim-Interval` (usa Ctrl+F o Cmd+F).
2. Busca el atributo 26, `Vendor-Specific`: es la caja dentro de la cual cada fabricante mete sus VSA.
3. Baja hasta la tabla «RADIUS Packet Type Codes» y busca los códigos de Access-Request, Access-Accept y CoA-Request (CoA, cambio de autorización, que se explica más adelante).

**Qué observar:** en la red cada atributo viaja como un número, no como un nombre: `User-Name` es el 1, `Framed-IP-Address` el 8, `Session-Timeout` el 27 y `Acct-Interim-Interval` el 85. Los nombres son para las personas; el BNG y el servidor solo intercambian números y valores. Verás también cientos de atributos más, agregados con los años por nuevos **RFC** (*Request for Comments*, solicitud de comentarios), los documentos donde se publican las normas de Internet.

¿Y si el tope de velocidad estuviera en más de un equipo? Piensa en una clienta que sube de 200 a 500 Mbps. RADIUS manda el perfil nuevo y el BNG abre la llave, pero meses atrás alguien había puesto también un tope de 200 en la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de fibra de la central, y nadie se acordó de él. La clienta paga 500, su prueba de velocidad sigue marcando 200 y soporte busca la falla donde no está. Por eso la mayoría de los operadores deja el tope de cada plan solo en el BNG, y a la OLT y la ONT les da márgenes amplios que no recortan ningún plan.

## Contabilidad: sesiones, inicios y fines

La tercera A parece la menos importante y es la que más preguntas responde. Cada sesión deja tres tipos de registros:

- **Start**: la sesión empezó, a tal hora, con tal dirección, en tal BNG y tal puerto.
- **Interim-Update**: la sesión sigue viva y lleva tantos bytes de subida y de bajada. Se manda cada cierto tiempo, por ejemplo cada 15 minutos.
- **Stop**: la sesión terminó, a tal hora, por tal motivo (el cliente se desconectó, se cortó la luz, el operador la cerró), con el total de tiempo y de datos.

Con esos registros se responden preguntas de todas las áreas. Soporte puede ver que un cliente que dice «se me cae a cada rato» tiene veinte sesiones cortas en un día, señal de un problema de luz o de equipo. Un área de producto puede medir cuánto consume cada plan. Y el área legal puede responder a una autoridad que pregunta quién tenía cierta dirección a cierta hora, algo que el capítulo 19 mostró como obligatorio con **CGNAT** (*Carrier-Grade NAT*, traducción de direcciones de nivel de operador), la técnica que hace que muchos clientes compartan una misma dirección pública.

En planes con límite de consumo, como algunos planes inalámbricos o móviles, la contabilidad es además la base del cobro. En los planes fijos ilimitados, que son la mayoría, sirve para operar y no para facturar.

## CoA: cambiar las reglas sin cortar la sesión

El RADIUS original tenía una limitación: solo respondía cuando el BNG preguntaba, y el BNG solo preguntaba al abrir una sesión. Si el cliente cambiaba de plan, había que esperar a que se desconectara o cortarle la sesión para que volviera a entrar con el plan nuevo. Para el cliente, eso es un corte.

La solución llegó con una extensión del protocolo, publicada en el [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176): **CoA**, *Change of Authorization*, «cambio de autorización». Con CoA la conversación se invierte: es el servidor el que le habla al BNG, sin que nadie pregunte, para decirle «cambia la pulsera de esta sesión». El BNG aplica el perfil nuevo al vuelo y responde **CoA-ACK** (de *acknowledgement*, confirmación) si pudo o **CoA-NAK** (de *negative acknowledgement*, rechazo) si no. La sesión no se corta: el cliente sigue navegando, ahora con otras reglas.

La misma extensión define el **Disconnect-Request** («pedido de desconexión»), para pedirle al BNG que cierre una sesión. Se usa como plan B: si el BNG no pudo aplicar el cambio, se cierra la sesión y el cliente vuelve a entrar, en segundos, con el perfil nuevo.

Con CoA, un cambio de plan vendido en una tienda o en la aplicación se aplica en segundos, y el cliente no tiene que hacer nada. Lo mismo vale para la suspensión por mora y para la reconexión.

*Diagrama: **Un cambio de plan con CoA.** El sistema del negocio registra el cambio en la base de RADIUS (en el ejemplo, de 200 a 500 Mbps); RADIUS le manda al BNG un CoA-Request con el perfil nuevo para esa sesión; el BNG lo aplica sin cortar y responde CoA-ACK; y la confirmación vuelve al sistema que lo pidió. Abajo, el plan B: si el BNG responde CoA-NAK, se cierra la sesión con un Disconnect-Request y el cliente vuelve a entrar con el plan nuevo.* ([ver el diagrama](https://aaramirez.github.io/telco/20-aaa-y-radius.html#20-diagrama-4))

> **Laboratorio interactivo: El portero RADIUS**
>
> Enciende la ONT de cada cliente y mira qué responde RADIUS. Después actúa como el área de cobranza o de ventas: registra una mora, un pago o un cambio de plan, y mira cómo CoA cambia la sesión sin cortarla.
>
> Lo que pasa en la red, del más nuevo al más viejo (rosa: RADIUS; verde: sesión del cliente; naranja: sistemas del negocio):
>
> Se usa en la página: https://aaramirez.github.io/telco/20-aaa-y-radius.html#20-lab-2

## Walled garden: cuando solo se puede pagar

¿Qué hacer con un cliente que no pagó? La opción brusca es cortarle todo, por ejemplo apagando su ONT desde la OLT. La opción que usan la mayoría de los operadores es más fina: un **walled garden**, «jardín amurallado».

El cliente suspendido sigue conectado, pero su perfil cambia: el BNG solo lo deja llegar a unos pocos destinos, como el portal de pago del operador, la aplicación del banco y los servidores **DNS** (*Domain Name System*, sistema de nombres de dominio), que traducen nombres de sitios a direcciones IP. Cualquier otra página que intente abrir la redirige al portal, con un mensaje del tipo «tu servicio está suspendido; paga aquí y se reactiva al instante».

¿Cómo se hace esa redirección? El BNG no deja que el pedido llegue al sitio que el cliente quería ver. Lo intercepta y responde él mismo, haciéndose pasar por ese sitio, con un **302**, el código de la web que significa «lo que buscas está en otra dirección». El navegador obedece solo y abre el portal, que sí está en la lista de destinos permitidos. El truco funciona con las páginas que no van cifradas; con las cifradas, el navegador detecta que quien responde no es el sitio verdadero y muestra un error. Por eso los celulares hacen su propia prueba con una página sin cifrar, como verás en la práctica de esta sección.

*Diagrama: **La redirección del walled garden, paso a paso.** Cuatro participantes: el navegador del cliente suspendido, el BNG, el sitio que el cliente quería visitar y el portal de pago. El cliente pide una página (①); el BNG la retiene, porque ese destino no está permitido, y responde en nombre del sitio con un 302 que apunta al portal (②). El sitio pedido nunca se entera. El navegador sigue la redirección (③) y esta vez el BNG lo deja pasar: el portal está en la lista. El portal devuelve la página de pago (④). Al final, el pago y el CoA devuelven el perfil normal, y el mismo pedido del principio llega a su destino (⑤ y ⑥).* ([ver el diagrama](https://aaramirez.github.io/telco/20-aaa-y-radius.html#20-diagrama-6))

Comparado con apagar la ONT, el walled garden gana por tres lados:

- **Para el cliente**: paga desde su casa y con su propia conexión, sin ir a una oficina ni pedirle el Internet a un vecino.
- **Para cobranza**: la reactivación no necesita a nadie. Cuando el pago entra al sistema, un CoA devuelve el perfil normal y el cliente navega en segundos.
- **Para soporte**: la ONT nunca deja de responder. Si algo falla después, se diagnostica a distancia, y nadie confunde una ONT apagada a propósito con una avería.

Muchos operadores dejan pasar también algunos servicios mínimos durante la suspensión, como las llamadas de emergencia, por regulación o por política propia. El capítulo 44 recorre el proceso completo de corte y reconexión.

### Práctica (en la terminal): Haz la misma pregunta que hace tu celular para detectar un portal

Los celulares y las computadoras descubren que están en un walled garden, o en el **portal cautivo** (*captive portal*) del **Wi-Fi** de un hotel (Wi-Fi es el nombre comercial de las redes locales inalámbricas IEEE 802.11), pidiendo una página de prueba cuya respuesta conocen de antemano. Pídela tú:

```
# Windows (en PowerShell escribe curl.exe)
curl.exe -i http://connectivitycheck.gstatic.com/generate_204

# macOS y Linux
curl -i http://connectivitycheck.gstatic.com/generate_204
```

1. Mira la primera línea de la respuesta: el código **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto: el protocolo de la web).
2. Si alguna vez te conectas al Wi-Fi de un hotel, un aeropuerto o un café, repite la prueba antes de aceptar sus condiciones.

**Qué observar:** con Internet normal la respuesta es `HTTP/1.1 204 No Content`, una página vacía a propósito. Detrás de un walled garden o de un portal llega otra cosa: una redirección (un código 302) o la página del portal. Al ver esa diferencia, el celular abre solo la ventana para pagar o iniciar sesión. Es la misma señal que recibe el cliente suspendido.

## Alta disponibilidad: si RADIUS cae, nadie entra

RADIUS es un punto delicado: si no responde, ningún cliente nuevo puede abrir sesión. Los que ya estaban conectados siguen navegando, pero basta un corte de luz en un barrio para que cientos de ONT se reinicien a la vez y ninguna pueda volver a entrar.

Por eso RADIUS nunca está solo:

- Hay **al menos dos servidores**, a menudo en **centros de datos** (*data centers*) distintos, con la base de suscriptores replicada entre ellos.
- El BNG tiene configurados los dos. Si el primero no responde en unos segundos, reintenta y luego pasa al segundo.
- Los avisos de contabilidad que no pudieron entregarse se **guardan y se reenvían** cuando el servidor vuelve, para no perder registros.
- Algunos BNG tienen un perfil de **emergencia**: si ningún servidor responde, dejan entrar a los clientes con un perfil básico, para no dejar a toda una ciudad sin servicio por una falla de sistemas.

También hay que cuidar el efecto avalancha: cuando vuelve la luz después de un apagón, miles de ONT piden sesión al mismo tiempo. Los servidores tienen que soportar ese pico, que puede ser cien veces el tráfico normal.

> **Así lo hace un operador.** Un operador **FTTH** (*fiber to the home*, fibra hasta el hogar) de la región recibía cada lunes una ola de llamadas con la misma queja: «pagué el sábado y sigo sin Internet». Quienes pagaban en el portal se reactivaban enseguida, pero muchos clientes pagaban en efectivo en bancos y agencias de cobro, y esos pagos llegaban a facturación en un archivo que se procesaba una vez al día, solo en días hábiles. Hasta que el archivo entraba, la cuenta seguía en mora para RADIUS y el cliente seguía viendo el portal. Mandar un técnico no servía de nada: la ONT estaba perfecta. El operador pidió a los recaudadores que avisaran cada pago en el momento en que ocurría, y el CoA de reconexión empezó a salir minutos después del pago. Las llamadas de los lunes casi desaparecieron, y los agentes aprendieron a preguntar primero dónde y cuándo pagó el cliente.

> **En la práctica.** El corte y la reconexión no son una tarea de los técnicos: son una orden que los sistemas del negocio le dan a RADIUS. Por eso un error en facturación (un pago que no se registró, un plan mal cargado) se convierte en minutos en un cliente sin servicio o navegando a otra velocidad. Y por eso, cuando un cliente pagó y sigue suspendido, el camino es revisar si el pago llegó a la base de RADIUS y si el CoA se aplicó, no mandar un técnico.

### Pruébate

- **¿Qué significan las tres A de AAA?**
  Respuesta: Autenticación (¿eres quien dices ser?), autorización (¿qué puedes hacer?, por ejemplo qué plan y qué dirección) y contabilidad (¿cuánto usaste?, cuándo empezó y terminó la sesión y cuántos datos se movieron).
- **¿Qué responde RADIUS si la clave que presenta la ONT no coincide?**
  Respuesta: Un Access-Reject. El BNG no abre la sesión y el cliente no navega, aunque la luz esté perfecta.
- **¿Para qué sirve CoA?**
  Respuesta: Para que el servidor le pida al BNG cambiar las reglas de una sesión que ya está abierta (un plan nuevo, una suspensión o una reconexión) sin cortarla.
- **¿Por qué conviene suspender con walled garden en lugar de apagar la ONT?**
  Respuesta: Porque el cliente paga desde su casa, la reactivación se hace sola con un CoA y soporte puede seguir diagnosticando la ONT a distancia.
- **Si los dos servidores RADIUS se caen, ¿qué clientes se quedan sin servicio?**
  Respuesta: Los que intenten abrir una sesión nueva, por ejemplo después de reiniciar la ONT o de un corte de luz. Los que ya estaban conectados siguen navegando.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo protege RADIUS la clave del cliente con el secreto compartido, y por qué hoy ese método se considera débil? ¿Qué es RadSec?
   Pista: busca «RADIUS User-Password MD5» y «RADIUS sobre TLS».
2. ¿Por qué los primeros RADIUS usaban los puertos 1645 y 1646, y por qué se cambiaron al 1812 y al 1813?
   Pista: busca la nota sobre el número de puerto en el [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865).
3. ¿Qué mejora Diameter frente a RADIUS y por qué viaja sobre TCP o SCTP en lugar de UDP?
4. ¿En qué se diferencia TACACS+ de RADIUS y por qué se prefiere para controlar a los técnicos que entran a configurar los equipos de red?
5. ¿Quién escribe los RFC y cómo pasa un documento de propuesta a norma de Internet?
   Pista: busca «IETF proceso de estandarización».

### Para saber más

- [BNG: la puerta de banda ancha, el curso que lo lleva a fondo](https://aaramirez.github.io/bng/temario.html) · curso
- [RFC 2865: RADIUS](https://www.rfc-editor.org/rfc/rfc2865) · norma
- [RFC 5176: extensiones de autorización dinámica (CoA)](https://www.rfc-editor.org/rfc/rfc5176) · norma
- [RADIUS (Wikipedia)](https://es.wikipedia.org/wiki/RADIUS) · lectura
- [FreeRADIUS: servidor RADIUS de código abierto](https://www.freeradius.org/) · herramienta
