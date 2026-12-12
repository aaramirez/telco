---
titulo: "El orquestador: cómo una orden se vuelve configuración"
curso: "Cómo funciona un telco"
posicion: "Capítulo 38 de 49"
url: https://aaramirez.github.io/telco/38-el-orquestador.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El orquestador: cómo una orden se vuelve configuración

*Entre el negocio y la red hace falta un traductor que convierta «el cliente contrató 600 megas» en las órdenes exactas a cada sistema de red, en el orden correcto, y que sepa deshacer si algo falla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/38-el-orquestador.html.

Una vendedora cierra una venta: «plan de 600 megas, con Wi-Fi incluido, en la calle Los Pinos 123». Los megas son **Mbps** (*megabits per second*, megabits por segundo), la unidad de velocidad, y el **Wi-Fi** es el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11. En el sistema de ventas eso es una línea y un botón verde. En la red, en cambio, esa misma venta exige que media docena de sistemas hagan algo distinto: que el **inventario** (*inventory*) aparte un puerto en una caja de la calle, que la plataforma de la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las casas de una zona, registre el equipo que se va a instalar, que **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), el sistema que autoriza a cada cliente a navegar, cree la cuenta con la velocidad correcta, que el servidor que configura los equipos prepare el nombre y la clave del Wi-Fi. Y todo en un orden preciso, porque algunos pasos dependen de otros.

Alguien tiene que traducir la frase del negocio a esa lista de tareas técnicas, repartirlas, esperar las respuestas y decidir qué hacer cuando algo sale mal. Ese alguien es un sistema, y se llama **orquestador** (*orchestrator*). Este capítulo cuenta qué hace, por qué existe y por qué, cuando un alta «se queda pegada», casi siempre es ahí donde hay que mirar.

> **Imagínalo así.** Un director de orquesta no toca ningún instrumento. Tiene la partitura completa y le dice a cada músico qué tocar y cuándo: los violines entran primero, los vientos después, y si el oboe se equivoca, el director decide si repiten el compás o si siguen. El público solo escucha la música; el director es el único que ve la obra entera.

*Diagrama: **Dónde estamos.** El orquestador vive en la capa de integración, entre el **BSS** (*Business Support Systems*, sistemas de soporte al negocio, donde nace la orden) y el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación, los que gestionan la red) y la red (donde se ejecuta). En la cadena de valor trabaja en dos eslabones: cuando entra la orden y cuando se activa el servicio.* ([ver el diagrama](https://aaramirez.github.io/telco/38-el-orquestador.html#38-diagrama-1))

## Por qué no conectar todo con todo

Imagina un operador pequeño que está empezando. Tiene un sistema de ventas, una OLT y un servidor RADIUS. La forma más rápida de automatizar es conectar el sistema de ventas directamente con cada uno: cuando se vende un plan, el sistema de ventas le habla a la OLT y le habla a RADIUS. Funciona.

Al año, el operador agrega una app para clientes, un portal para técnicos y un sistema de cobranza que suspende a los morosos. También compra OLT de un segundo fabricante y pone un servidor para configurar los **routers** (enrutadores) de los clientes, los equipos que reparten la conexión dentro de la casa: el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración, el capítulo 28 lo explica). Si cada sistema que «pide» se conecta con cada sistema que «ejecuta», el número de conexiones se multiplica: cuatro que piden por cinco que ejecutan son veinte integraciones. Cada una se programó distinto, cada una sabe un poco de la red y ninguna sabe qué hicieron las demás.

A eso los ingenieros le dicen, con cariño, **espagueti** (*spaghetti*). Los síntomas son conocidos:

- Cambiar de fabricante de OLT obliga a tocar todos los sistemas que le hablaban a la vieja.
- Una misma regla («un plan de 600 megas lleva este perfil») está escrita en cuatro lugares, y en uno quedó desactualizada.
- Cuando algo falla, nadie sabe quién dio la orden ni en qué paso se quedó.

La salida es poner a alguien en el medio. Los que piden le hablan solo a él, con un idioma de negocio; él les habla a los que ejecutan, cada uno en su idioma técnico. Las conexiones pasan de multiplicarse a sumarse.

*Diagrama: **Todo con todo o con un director en el medio.** A la izquierda, cuatro sistemas que piden (el **CRM**, *Customer Relationship Management*, gestión de la relación con el cliente, que es el sistema con la ficha de cada cliente; la app; el portal técnico y la cobranza) conectados directamente a cinco que ejecutan: veinte integraciones que se cruzan. A la derecha, los mismos sistemas, pero todos hablan con el orquestador: nueve integraciones, y cada regla de negocio vive en un solo lugar.* ([ver el diagrama](https://aaramirez.github.io/telco/38-el-orquestador.html#38-diagrama-5))

## Órdenes de negocio frente a comandos técnicos

El sistema de ventas no debería saber qué es un **GEM port** (puerto GEM; GEM es *GPON Encapsulation Method*, el método de encapsulación de **GPON**, *Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits, la norma de fibra más usada), el canal lógico que la OLT abre para cada servicio de un cliente, ni en qué puerto de qué tarjeta de la OLT está el cliente. Lo que sabe es lo que el cliente compró. Por eso las órdenes que llegan al orquestador hablan el idioma del negocio: **alta** (*activation*), **cambio de plan** (*plan change*), **suspensión** (*suspension*), **reconexión** (*reconnection*), **baja** (*disconnection*), **cambio de equipo** (*device swap*). Cada orden trae el cliente, el producto y algunos datos, como el número de serie del equipo que se va a instalar.

El orquestador tiene un **catálogo técnico** (*technical catalog*) que dice en qué se convierte cada producto. Así, «Plan 600» no es un texto: es un perfil de velocidad en RADIUS, un perfil de tráfico en la OLT y una plantilla de configuración en el ACS. Con ese catálogo, el orquestador **descompone** (*decomposes*) la orden en tareas.

| Lo que pide el negocio | Lo que hace el orquestador |
|---|---|
| Alta del plan 600 en Los Pinos 123 | Reserva un puerto en la caja más cercana; registra la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de la casa) por su número de serie en la OLT; crea la cuenta en RADIUS con el perfil de 600 megas; deja lista en el ACS la configuración del Wi-Fi |
| Cambio a plan 1000 | Cambia el perfil en RADIUS y avisa al **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que reconoce a cada cliente, para que aplique la nueva velocidad sin cortar la sesión (el capítulo 20 muestra ese aviso paso a paso) |
| Suspensión por falta de pago | Pide a RADIUS que la sesión pase al «jardín cerrado» (*walled garden*), donde solo se ve la página de pago (el flujo completo está en el capítulo 44) |
| Baja del servicio | Borra la ONT de la OLT, la cuenta de RADIUS y la configuración del ACS, y libera el puerto en el inventario |

Fíjate en la diferencia de tamaño: una línea a la izquierda, cuatro tareas en sistemas distintos a la derecha. Esa traducción es el corazón del trabajo. La industria la estudió en documentos como el TR-131 (TR es *Technical Report*, informe técnico) del Broadband Forum, la organización de la industria que publica normas de banda ancha, que describe cómo separar lo que pide el negocio de cómo lo ejecuta la red.

## Pasos, dependencias y reintentos

Las tareas de una orden no se pueden disparar todas a la vez. Algunas dependen de otras: no tiene sentido registrar la ONT en la OLT si todavía no sabes en qué puerto de la red va a estar, y no conviene avisarle al sistema de ventas que «el servicio está activo» hasta que todos los pasos terminaron. Otras, en cambio, son independientes: la cuenta de RADIUS y la configuración del ACS pueden prepararse al mismo tiempo.

El orquestador guarda cada tipo de orden como una **receta** (en la industria, *workflow*, flujo de trabajo): una lista de pasos con sus dependencias. Algunos productos del mercado la dibujan como un diagrama de cajas y flechas; otros la escriben como código. En todos los casos el orquestador sigue la receta, marca cada paso como pendiente, en curso, terminado o fallido, y no avanza a un paso hasta que los que necesita estén listos.

Y los sistemas fallan. No siempre por algo grave: la OLT puede estar ocupada procesando otras órdenes, la **red de gestión** (*management network*), la red interna por donde se administran los equipos, puede tener un microcorte, el servidor RADIUS puede tardar más de lo normal. Por eso el orquestador distingue dos clases de error:

- **Transitorio** (*transient*): «ahora no puedo, intenta después». El orquestador **reintenta** (*retry*) el paso, esperando un poco más cada vez (un segundo, luego cinco, luego treinta) para no saturar al sistema que ya está apurado.
- **Definitivo** (*permanent*): «esto no se puede hacer». Por ejemplo, la OLT responde que ese número de serie ya está registrado para otro cliente. Reintentar no sirve; hay que parar y decidir qué hacer.

Para que reintentar sea seguro, cada paso tiene que poder repetirse sin causar daño. Si el orquestador manda «crea la cuenta del cliente 4521» dos veces porque la primera respuesta se perdió, el resultado debe ser una sola cuenta, no dos. A esa propiedad los ingenieros la llaman **idempotencia** (*idempotency*), una palabra fea para una idea simple: pedir lo mismo dos veces deja todo igual que pedirlo una.

### Práctica (en la terminal): Mira a un programa reintentar con espera creciente

`curl` es un programa que hace pedidos web desde la terminal, como los que hace el orquestador cuando le pide algo a otro sistema. El sitio público httpbin.org responde a propósito con el código de error que le pidas: sirve para ver las dos clases de error sin molestar a nadie.

```
# Windows (PowerShell)
curl.exe -o NUL --retry 3 httpbin.org/status/503
curl.exe -o NUL --retry 3 httpbin.org/status/404

# macOS y Linux
curl -o /dev/null --retry 3 httpbin.org/status/503
curl -o /dev/null --retry 3 httpbin.org/status/404
```

1. Ejecuta el primer comando. El código **503** quiere decir «servicio no disponible, intenta después». Mira los avisos `Warning` que aparecen y anota cuántos segundos espera curl antes de cada reintento.
2. Ejecuta el segundo. El código **404** quiere decir «eso no existe».
3. Compara: ¿en cuál reintentó y en cuál se rindió de inmediato?

**Qué observar:** con el 503, curl reintenta tres veces y espera 1, 2 y 4 segundos: cada vez el doble, para no apurar a un servidor que ya está en problemas. Con el 404 no reintenta, porque repetir el pedido daría el mismo resultado. Es la diferencia entre un error transitorio y uno definitivo que el orquestador tiene que saber hacer en cada paso.

> **Laboratorio interactivo: Director de orquesta**
>
> Ejecuta un alta paso a paso. Después elige un paso que falle, decide si la falla es pasajera o definitiva y si el orquestador sabe deshacer lo hecho, y mira qué queda en cada sistema y qué dice el registro de la orden.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/38-el-orquestador.html#38-lab-2

## Deshacer lo hecho (compensación)

Supón que el alta ya creó la cuenta en RADIUS y reservó el puerto en el inventario, y en el tercer paso la OLT responde con un error definitivo. ¿Qué pasa con lo que ya se hizo?

Si nadie lo deshace, quedan **huérfanos** (*orphans*): una cuenta de RADIUS sin cliente activo, un puerto reservado que nadie va a usar y que el inventario muestra como ocupado. Uno no importa. Mil, acumulados durante un año, son cajas que figuran llenas estando vacías, ventas rechazadas «por falta de cobertura» donde sí había puertos y auditorías imposibles.

En una base de datos esto se resuelve con una **transacción** (*transaction*): o se hace todo, o no se hace nada. Pero aquí cada paso ocurre en un sistema distinto, de un fabricante distinto, y no existe un botón que deshaga todos a la vez. La solución es que cada paso de la receta venga con su **paso inverso**: si «crear cuenta en RADIUS» tiene éxito y más adelante algo falla, el orquestador ejecuta «borrar cuenta en RADIUS». A eso se le llama **compensación** (*compensation*), y los pasos inversos se ejecutan en el orden contrario al original, como quien desarma un mueble empezando por la última pieza que puso.

Después de compensar, el orquestador devuelve la orden al sistema de ventas como **fallida** (*failed*), con un motivo legible («el número de serie ya está registrado en otra OLT»). Una persona corrige el dato y vuelve a lanzar la orden, que empieza desde cero sobre una red limpia.

*Diagrama: **El alta con orquestador, y la vuelta atrás.** Arriba, el camino feliz (*happy path*, el recorrido sin errores): la orden llega del CRM, el orquestador reserva el puerto en el inventario, crea la cuenta en RADIUS, registra la ONT en la OLT y deja la configuración en el ACS. Abajo, lo que pasa si la OLT rechaza el paso ④ después de un reintento: el orquestador deshace en orden inverso lo que ya había hecho (⑦ y ⑧, flechas punteadas) y devuelve la orden como fallida, con el motivo. El tiempo corre hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/telco/38-el-orquestador.html#38-diagrama-4))

No todo se puede deshacer, y el orquestador tiene que saberlo. Un correo de bienvenida ya enviado no se «des-envía»: se compensa con otro correo. Por eso los pasos que tocan al cliente, como avisarle o cobrarle, se dejan para el final, cuando todo lo técnico ya funcionó.

## APIs hacia arriba, protocolos hacia abajo

El orquestador tiene dos caras. Hacia arriba, hacia el negocio, ofrece una **API** (*Application Programming Interface*, interfaz de programación): una puerta de entrada con reglas claras, por donde el CRM, la app del cliente o el portal del técnico mandan órdenes y preguntan cómo van. Suele ser una API web (el capítulo 9 explica qué es) y muchos operadores siguen modelos publicados por la industria, como las APIs abiertas del TM Forum, la asociación internacional de operadores y proveedores que publica modelos para los sistemas de telecomunicaciones, para **órdenes de servicio** (*service orders*), para que cualquier sistema nuevo sepa cómo hablarle.

Hacia abajo, hacia la red, el orquestador habla el idioma de cada sistema:

- A la **plataforma de gestión de las OLT** le pide registrar, mover o borrar una ONT. Según el fabricante, eso es una API, **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red), un protocolo estándar para configurar equipos (capítulo 30), o los viejos comandos de texto **TL1** (*Transaction Language 1*, lenguaje de transacciones 1).
- Al **ACS** le deja la configuración del router del cliente: nombre y clave del Wi-Fi, usuario de la conexión. El ACS la aplicará con **TR-069**, la norma del Broadband Forum para gestionar equipos de cliente a distancia, o con su sucesora **USP** (*User Services Platform*, plataforma de servicios de usuario), cuando el equipo se conecte (capítulos 28 y 41).
- A **RADIUS** le crea o modifica la cuenta y el perfil de velocidad, normalmente escribiendo en su base de datos o en su API; y cuando hace falta aplicar un cambio en caliente, le pide al BNG un **CoA** (*Change of Authorization*, cambio de autorización), un mensaje que modifica una sesión ya abierta (capítulo 20).
- Al **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica), el servicio que reparte direcciones, o al gestor de direcciones le reserva una **IP fija** (*static IP*), una dirección de Internet que no cambia, si el plan la incluye (IP es *Internet Protocol*, protocolo de Internet, el que da a cada equipo su dirección).
- Al **inventario** le reserva y libera puertos, y le avisa qué quedó instalado dónde (capítulos 36 y 37).

*Diagrama: **El orquestador en el medio.** Arriba, los sistemas que piden (CRM, app, portal técnico, cobranza) entran por una sola API de órdenes. Abajo, los que ejecutan, cada uno con su idioma: la plataforma de OLT, el ACS, RADIUS con el BNG, el DHCP y el inventario. El rótulo de cada línea dice en qué protocolo habla el orquestador con ese sistema.* ([ver el diagrama](https://aaramirez.github.io/telco/38-el-orquestador.html#38-diagrama-3))

Hay una regla de diseño importante detrás de este dibujo: **el orquestador no reemplaza a los sistemas de abajo**. No sabe aplicar la configuración del Wi-Fi bit por bit; eso lo hace el ACS. No sabe cómo la OLT ordena la luz de cada casa; eso lo hace la OLT. El orquestador sabe *qué* pedir, *a quién* y *en qué orden*. Igual que el director, que no toca el violín.

### Práctica (en el navegador): Recorre una API de ejemplo

Abre [petstore.swagger.io](https://petstore.swagger.io/), una tienda de mascotas de demostración que los programadores usan para aprender cómo se documenta una API.

1. Fíjate en cómo está organizada: cada recurso (mascota, tienda, usuario) tiene operaciones con un **verbo HTTP** (*HTTP method*, el tipo de pedido; **HTTP** es *Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto, el idioma de la web): `GET` para consultar, `POST` para crear, `PUT` para modificar y `DELETE` para borrar.
2. Abre `GET /pet/findByStatus`, toca **Try it out**, elige `available` y toca **Execute**. Mira la respuesta: un código (200 si salió bien) y un texto en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto para datos ordenados.
3. Busca en la lista qué operaciones serían el «alta», el «cambio» y la «baja» de una mascota.

**Qué observar:** una API documentada así le dice a cualquier sistema nuevo cómo pedir cosas y qué va a recibir, sin saber cómo está hecho por dentro: es la cara de arriba del orquestador. Las APIs abiertas del TM Forum se publican con este mismo tipo de documentación. Usa solo las operaciones de consulta (`GET`): es un servidor de demostración que comparte mucha gente.

## Abstraer al fabricante

Un operador rara vez tiene un solo fabricante de OLT. Compra al que ofreció mejor precio ese año, hereda equipos de una empresa que adquirió o pone un modelo distinto en una zona rural. Cada fabricante tiene su propia forma de decir «registra esta ONT con este perfil»: uno con comandos de texto, otro con NETCONF, otro con su propia API.

Si el sistema de ventas tuviera que saber eso, cada fabricante nuevo sería un proyecto de meses. El orquestador lo evita con **adaptadores** (*adapters*): piezas pequeñas, una por fabricante, que traducen una orden genérica («registrar ONT, serie tal, perfil 600, puerto tal») al dialecto de cada equipo. Para el resto de la empresa, todas las OLT son iguales.

*Diagrama: **Una orden, tres dialectos.** La misma orden genérica del orquestador pasa por el adaptador de cada fabricante y sale convertida en lo que entiende cada OLT: comandos de texto escritos en su **CLI** (*Command Line Interface*, interfaz de línea de comandos, la consola donde se teclean órdenes), un documento NETCONF escrito en **XML** (*Extensible Markup Language*, lenguaje de marcado extensible, un formato de texto con etiquetas entre `< >`) o una llamada a una API. Agregar un fabricante es escribir un adaptador nuevo, no cambiar el CRM.* ([ver el diagrama](https://aaramirez.github.io/telco/38-el-orquestador.html#38-diagrama-6))

Los productos del mercado resuelven esto de distintas formas. Hay plataformas de gestión de OLT que ya hablan con varios fabricantes y ofrecen una API única hacia arriba (SmartOLT es un ejemplo conocido en la región; también hay alternativas de los propios fabricantes y de terceros). Hay orquestadores comerciales y de **código abierto** (*open source*), con el código publicado y libre de usar, y hay operadores que construyen el suyo con herramientas de flujos de trabajo de uso general. La idea es siempre la misma: el detalle del fabricante queda encerrado en un solo lugar.

## Trazabilidad de cada orden

Cuando un cliente llama porque «me instalaron ayer y no tengo Internet», la primera pregunta es: ¿la orden terminó? Para responderla en segundos, el orquestador guarda la **historia completa** de cada orden, lo que se llama **trazabilidad** (*traceability*): cuándo llegó, de quién, qué pasos ejecutó, qué le pidió a cada sistema, qué le respondieron, cuántas veces reintentó y qué deshizo.

Esa historia se ve más o menos así:

| Hora | Paso | Sistema | Resultado |
|---|---|---|---|
| 09:14:02 | Orden ORD-2291 recibida: alta plan 600 | CRM | Aceptada |
| 09:14:03 | Reservar puerto en caja CT-08 | Inventario | Listo |
| 09:14:03 | Crear cuenta con perfil 600 | RADIUS | Listo |
| 09:14:04 | Registrar ONT por número de serie | Plataforma OLT | Ocupada, reintento en 5 s |
| 09:14:09 | Registrar ONT por número de serie | Plataforma OLT | Listo |
| 09:14:10 | Dejar configuración de Wi-Fi | ACS | Listo |
| 09:14:10 | Avisar al CRM | CRM | Orden completa |

Cada pedido a otro sistema lleva el mismo **número de orden**, así que un ingeniero puede buscarlo en los registros de la OLT o de RADIUS y encontrar exactamente qué pasó. Además, el orquestador expone el estado de la orden por su API: el agente de atención ve «registrada en la OLT, esperando que el técnico conecte la fibra» en vez de un genérico «en proceso».

Y la historia sirve también para aprender. Si la mitad de las órdenes fallidas de un mes se cayeron en el mismo paso, el problema no es de los técnicos ni de los clientes: hay algo que arreglar en ese sistema o en la receta.

> **Así lo hace un operador.** Muchos operadores **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región llegan al orquestador por el mismo camino: empiezan con integraciones directas, chocan con el espagueti cuando crecen y lo ordenan por etapas. Primero pasan por el orquestador las órdenes que más se repiten, como las altas y las suspensiones; después, las demás. Mientras dura la migración conviven las dos formas, y la señal de que el cambio funcionó suele llegar el día en que hay que incorporar un equipo nuevo a la red: en vez de un proyecto que toca ventas, cobranza y la app, el trabajo se reduce a escribir y probar un adaptador.

> **En la práctica.** Cuando alguien dice «es solo un botón en el CRM», ahora sabes lo que hay detrás: una orden que el orquestador convierte en cuatro o cinco pedidos a sistemas distintos, en orden y con reintentos. Si un alta, un cambio de plan o una reconexión «no se aplicó», no adivines: busca la orden en el orquestador y mira en qué paso quedó y qué respondió ese sistema. Eso dice si hay que corregir un dato (un número de serie mal escrito), esperar (un sistema lento) o escalar (una plataforma caída).

### Pruébate

- **¿Por qué conectar cada sistema del negocio directamente con cada sistema de la red se vuelve un problema?**
  Respuesta: Porque las integraciones se multiplican (cuatro sistemas que piden y cinco que ejecutan son veinte), las reglas quedan repetidas en varios lugares y nadie ve la orden completa cuando algo falla.
- **¿Qué diferencia hay entre una orden de negocio y un comando técnico?**
  Respuesta: La orden dice lo que el cliente compró («alta del plan 600»); los comandos son lo que cada sistema de red tiene que hacer para cumplirla (perfil en RADIUS, registro en la OLT, configuración en el ACS).
- **Si la OLT responde «estoy ocupada», ¿qué hace el orquestador? ¿Y si responde «esa ONT ya pertenece a otro cliente»?**
  Respuesta: En el primer caso es una falla transitoria: reintenta esperando cada vez un poco más. En el segundo es definitiva: deja de reintentar, deshace lo hecho y devuelve la orden como fallida con el motivo.
- **¿Qué es la compensación y por qué hace falta?**
  Respuesta: Es ejecutar el paso inverso de cada paso ya hecho, en orden contrario, cuando la orden falla a mitad de camino. Sin ella quedan recursos huérfanos, como cuentas sin cliente o puertos reservados que nadie usa.
- **¿Para qué sirven los adaptadores por fabricante?**
  Respuesta: Para que una orden genérica se traduzca al dialecto de cada equipo en un solo lugar; así agregar o cambiar un fabricante no obliga a tocar el CRM ni los demás sistemas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «commit en dos fases» (*two-phase commit*) y cómo funcionan sus dos fases?
   Pista: busca el papel del «coordinador» y compáralo con el patrón Saga.
2. ¿Por qué a la espera entre reintentos se le suma un tiempo al azar (*jitter*) cuando miles de pedidos reintentan a la vez?
   Pista: busca «thundering herd».
3. ¿De dónde viene TL1, quién lo creó y por qué sigue vivo en equipos de telecomunicaciones?
   Pista: busca «Transaction Language 1 Bellcore».
4. ¿Qué es YANG y qué relación tiene con NETCONF?
5. ¿Qué número tiene la API abierta del TM Forum para órdenes de servicio y qué datos lleva una orden?
   Pista: busca «TMF641».

### Para saber más

- [OSS: los sistemas que operan la red, el curso que lo lleva a fondo](https://aaramirez.github.io/oss/temario.html) · curso
- [TR-131: requisitos de la gestión de acceso de banda ancha (Broadband Forum, PDF)](https://www.broadband-forum.org/pdfs/tr-131-1-0-0.pdf) · lectura
- [¿Qué es la orquestación? (Red Hat)](https://www.redhat.com/es/topics/automation/what-is-orchestration) · lectura
- [El patrón Saga: transacciones repartidas en varios servicios (Microsoft Learn)](https://learn.microsoft.com/es-es/azure/architecture/patterns/saga) · lectura
