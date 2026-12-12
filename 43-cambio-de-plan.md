---
titulo: "Cambio de plan: la velocidad en caliente"
curso: "Cómo funciona un telco"
posicion: "Capítulo 43 de 49"
url: https://aaramirez.github.io/telco/43-cambio-de-plan.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cambio de plan: la velocidad en caliente

*Subir o bajar de plan, agregar un servicio o activar una promoción se aplica a la sesión del cliente en segundos y sin cortarla, siempre que la velocidad viva en un solo lugar y los sistemas del negocio y de la red estén de acuerdo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/43-cambio-de-plan.html.

Un cliente abre la app del operador un martes por la noche, ve que el plan de 500 **Mbps** (*megabits per second*, megabits por segundo, la unidad en que se mide la velocidad) está en oferta y toca «Mejorar mi plan». ¿Qué tiene que pasar para que, un minuto después, su **prueba de velocidad** (*speed test*) marque más del doble y su próxima factura cobre lo justo?

La respuesta junta tres mundos que en muchos operadores trabajan separados: el que vende (el **catálogo de productos**, *product catalog*, con los planes y sus precios, y el **CRM**, *Customer Relationship Management*, gestión de la relación con el cliente), el que cobra (la **facturación**, *billing*) y el que entrega (la red). Cuando los tres se coordinan, el cambio ocurre en segundos, sin que la conexión se corte y sin que nadie escriba un comando. Cuando no, el cliente paga 500 y sigue navegando a 200.

> **Imagínalo así.** La pulsera de un hotel todo incluido. El color de la pulsera dice a qué tienes derecho: el bar, el restaurante a la carta, el spa. Si mejoras tu paquete, en la recepción te cambian la pulsera y ya está: nadie te saca de la piscina ni te pide que hagas el registro otra vez. Eso sí, todos los bares del hotel tienen que reconocer el color nuevo.

*Diagrama: **Dónde estamos.** Un cambio de plan nace en el **BSS** (*Business Support Systems*, sistemas de soporte al negocio: el catálogo, el CRM y la facturación), pasa por la **capa de integración** (*integration layer*), el software que lo traduce a órdenes técnicas, y termina en la red, en el equipo que controla la velocidad. En la **cadena de valor** (*value chain*, la secuencia de actividades con que el operador crea y entrega el servicio) toca la venta, la activación y la facturación a la vez.* ([ver el diagrama](https://aaramirez.github.io/telco/43-cambio-de-plan.html#43-diagrama-1))

## Cambio de plan en caliente

En el capítulo 19 vimos que, cuando la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo del operador en la casa) del cliente se conecta, el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha, el portero de la red) le pregunta a **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) quién es y qué plan tiene. RADIUS responde con un **perfil** (*profile*): un nombre o un conjunto de valores que dice «este cliente navega a 200 Mbps de bajada y 100 de subida». El BNG aplica ese perfil durante toda la **sesión** (*session*), la conexión abierta del cliente, que puede durar días o semanas sin interrumpirse.

¿Qué pasa si el plan cambia en medio de esa sesión? Hay tres maneras de hacerlo, de peor a mejor:

1. **Esperar.** Se cambia el plan en RADIUS y se espera a que el cliente se reconecte solo: cuando reinicie el equipo, se vaya la luz o pase la noche. Puede tardar días, y mientras tanto el cliente ya paga el plan nuevo.
2. **Cortar y reconectar.** Se cambia el plan y se cierra la sesión a la fuerza. El equipo se vuelve a conectar en unos segundos y esta vez RADIUS le da el perfil nuevo. Funciona, pero el cliente sufre un corte: se le cae la videollamada, el juego en línea o la película.
3. **Cambiar en caliente** (*on the fly*). Se le pide al BNG que cambie el perfil **de la sesión que ya está abierta**, sin cerrarla. Es la pulsera nueva sin salir de la piscina.

La tercera forma usa un mensaje de RADIUS pensado justo para esto: el **CoA** (*Change of Authorization*, «cambio de autorización»), definido en el estándar [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176) (los **RFC**, *Request for Comments*, solicitud de comentarios, son los documentos que publican los estándares de Internet). Lo normal en RADIUS es que el BNG pregunte y RADIUS responda. Con CoA es al revés: el sistema le **avisa** al BNG, por iniciativa propia, que algo cambió en una sesión. El BNG aplica el perfil nuevo y contesta **CoA-ACK** (*acknowledgement*, confirmación: «hecho») o **CoA-NAK** (*negative acknowledgement*, rechazo: «no pude»).

*Diagrama: **El cambio de plan con CoA, paso a paso.** El tiempo corre hacia abajo. El BSS registra la venta y se la pasa al **orquestador** (*orchestrator*, el programa que coordina a los demás sistemas; capítulo 38); el orquestador actualiza el perfil del cliente en la base de RADIUS; RADIUS le manda un CoA al BNG con el perfil nuevo; el BNG lo aplica a la sesión abierta y confirma. Solo entonces el orquestador avisa al BSS que el plan quedó aplicado. Todo ocurre en segundos y la sesión no se corta.* ([ver el diagrama](https://aaramirez.github.io/telco/43-cambio-de-plan.html#43-diagrama-2))

Fíjate en un detalle: el orquestador es el que coordina. El BSS no le habla directamente al BNG; le dice «este cliente ahora tiene el plan de 500» y el orquestador sabe en qué sistemas hay que reflejarlo y en qué orden. Si mañana cambia la marca del BNG, se adapta el orquestador y el BSS ni se entera.

## Un solo lugar para la velocidad

El CoA funciona de maravilla con una condición: que la velocidad del cliente se controle **en un solo lugar**. Parece obvio, pero en muchas redes no lo es, porque hay varios equipos capaces de limitar la velocidad:

- El **BSS** no limita nada, pero define el plan: «Hogar 500, 500 Mbps de bajada».
- **RADIUS** guarda el perfil técnico de cada cliente y se lo entrega al BNG.
- El **BNG** aplica el límite real, paquete por paquete, a cada sesión.
- La **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central que atiende a las ONT) también puede limitar: reparte el turno de cada ONT para hablar en la fibra y puede asignarle un máximo de capacidad (en **GPON**, *Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabit, se configura con **perfiles de tráfico**, *traffic profiles*, como el **T-CONT**, *Transmission Container*, contenedor de transmisión, del capítulo 18).
- Incluso la **ONT** puede traer un límite configurado.

Si la velocidad se limita en el BNG **y** en la OLT, cada cambio de plan exige dos operaciones en dos sistemas distintos. Basta que una falle para que el cliente quede atrapado en el límite más bajo. La regla de oro es la siguiente: **la velocidad vive en el BNG**, que la cambia en caliente con CoA. La OLT se configura con un perfil amplio, igual para todos, que no estorba a ningún plan.

*Diagrama: **Dónde vive el perfil de velocidad.** De izquierda a derecha, el camino de una orden: el BSS define el plan, el orquestador lo traduce, RADIUS guarda el perfil y el BNG lo aplica. Abajo, el camino del tráfico: la ONT, la OLT y el BNG. Lo recomendable es que el límite real esté solo en el BNG (recuadro lleno) y que la OLT tenga un perfil amplio igual para todos (recuadro punteado). Si el límite también vive en la OLT, cada cambio de plan exige dos operaciones.* ([ver el diagrama](https://aaramirez.github.io/telco/43-cambio-de-plan.html#43-diagrama-3))

### Práctica (en la terminal): Encuentra el techo de tu velocidad

Descarga un archivo de prueba de 100 **MB** (*megabytes*, megabytes; cada byte son 8 bits) desde la terminal y mira a qué velocidad llega. No se guarda nada en tu disco; si estás con datos móviles, consume 100 MB de tu plan.

```
# Windows (PowerShell)
curl.exe -o NUL "speed.cloudflare.com/__down?bytes=100000000"

# macOS y Linux
curl -o /dev/null "speed.cloudflare.com/__down?bytes=100000000"
```

1. Mientras descarga, mira la columna de velocidad actual del indicador de avance. Viene en MB por segundo (*megabytes per second*; es la `M`): multiplícala por 8 para pasarla a Mbps.
2. Anota la velocidad promedio del final y compárala con tu plan.
3. Repite con la computadora conectada por cable al router, si puedes.

**Qué observar:** la velocidad sube en los primeros segundos y después se queda plana, como contra un techo. Por cable, ese techo suele estar cerca de los Mbps del plan: es el perfil que aplica el BNG a tu sesión. Por Wi-Fi, el techo puede ser el propio Wi-Fi. El resultado varía según la hora, tu equipo y el servidor de prueba más cercano.

## Subir y bajar de plan: prorrateo en la factura

La red cambió en segundos. Ahora le toca a la factura, que tiene su propio reloj: el **ciclo de facturación** (*billing cycle*), normalmente un mes. Si el cliente cambia de plan el día 10 de un ciclo de 30 días, ¿qué se cobra?

Lo más justo es el **prorrateo** (*proration*): cobrar cada plan solo por los días que se usó. Un ejemplo con números redondos, en una moneda cualquiera:

- El plan de 200 Mbps cuesta 30 al mes y el de 500 Mbps, 45.
- El cliente ya pagó el ciclo completo del plan de 200. Le quedan 20 de 30 días.
- Se le devuelve lo que no va a usar del plan viejo: 20/30 × 30 = **20 de crédito**.
- Se le cobra lo que va a usar del plan nuevo: 20/30 × 45 = **30 de cargo**.
- Diferencia: **10** que aparecen en la próxima factura como un ajuste.

Al **bajar** de plan, la cuenta da al revés: crédito a favor del cliente. Por eso muchos operadores aplican las bajadas **al inicio del ciclo siguiente**: evitan devolver dinero, y el cliente sigue con la velocidad alta hasta fin de mes. Las subidas, en cambio, se aplican en el acto: el cliente quiere la velocidad ya, y el operador quiere cobrarla desde hoy.

*Diagrama: **Prorrateo al subir y al bajar de plan a mitad de ciclo.** Cada barra es un ciclo de 30 días. Arriba, una subida el día 10: diez días del plan viejo más veinte del nuevo, con un ajuste de 10 a cobrar. Abajo, dos formas de manejar una bajada: prorratear en el acto (crédito de 10 para el cliente) o esperar al ciclo siguiente (sin crédito, y el cliente conserva la velocidad alta hasta el cierre).* ([ver el diagrama](https://aaramirez.github.io/telco/43-cambio-de-plan.html#43-diagrama-5))

Las reglas exactas las define el catálogo de productos: si hay prorrateo, si las bajadas esperan, si hay **permanencia mínima** (*minimum term*, el tiempo que el cliente se compromete a quedarse), si una promoción se pierde al cambiar. Lo importante es que el sistema que cobra y el que cambia la velocidad usen **la misma fecha**: la del CoA confirmado, no la del clic en la app.

### Práctica (en el navegador): Arma tu calculadora de prorrateo

En una hoja de cálculo (Google Sheets, Excel o LibreOffice Calc), escribe en la columna B los datos del ejemplo del capítulo, con sus nombres en la columna A: en B1, los días del ciclo (30); en B2, el día del cambio (10); en B3, el precio del plan viejo (30); en B4, el del plan nuevo (45).

1. En B5 calcula los días que quedan: `=B1-B2`.
2. En B6 calcula el crédito del plan viejo, `=B5/B1*B3`, y en B7 el cargo del plan nuevo, `=B5/B1*B4`.
3. En B8 calcula el ajuste, `=B7-B6`. Debería darte 10, como en el capítulo.
4. Cambia el día del cambio a 25 y después a 2. Por último, prueba una bajada: plan nuevo de 20.

**Qué observar:** cuanto más tarde en el ciclo se hace la subida, menor es el ajuste (2,5 el día 25; 14 el día 2). En una bajada el ajuste sale negativo: es dinero a favor del cliente, y por eso muchos operadores prefieren esperar al ciclo siguiente. Si la fecha que usa la factura no es la del CoA confirmado, la hoja calcula sobre días equivocados.

## Servicios adicionales: IP pública, TV, mesh y telefonía

No todo lo que se vende es velocidad. Cada servicio adicional toca un lugar distinto de la red, y no todos se pueden activar en caliente:

| Servicio | Qué se configura y dónde | ¿En caliente? |
|---|---|---|
| **IP pública fija** (*static public IP*) | RADIUS le asigna al cliente una **dirección IP** (*IP address*, el número que lo identifica en Internet) propia, siempre la misma, en lugar de una compartida | No del todo: la dirección cambia, así que hace falta reconectar la sesión (unos segundos) |
| **Televisión por IP** (*IPTV*, *Internet Protocol Television*) | La OLT y la ONT habilitan el canal de la TV; el **decodificador** (*set-top box*) se configura desde el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) | Sí, salvo que haya que entregar el decodificador |
| **Wi-Fi mesh** (red en malla: varios equipos que reparten la red inalámbrica Wi-Fi, norma IEEE 802.11) | Se entrega el equipo y el ACS lo enlaza con el **router** (enrutador) de la casa | Requiere entregar el equipo; la configuración es remota |
| Telefonía | El ACS carga en la ONT la cuenta de voz (capítulo 22) y la central de voz la registra | Sí, en minutos |

La lección es la misma que con la velocidad: cada servicio tiene **un dueño técnico**, y el orquestador tiene que conocer el mapa. Vender una IP fija sin avisar que la conexión se va a reiniciar unos segundos es una llamada al **centro de atención** (*contact center*) esperando a ocurrir. Por dentro, activar la IP fija sigue el mismo camino que el plan B de la última sección: cerrar la sesión y dejar que el equipo se reconecte para recibir sus datos nuevos.

## Promociones temporales y velocidades de prueba

El CoA también abre la puerta a productos que antes eran imposibles: **velocidad de prueba** («prueba 900 Mbps gratis por 7 días»), **turbo por horas** («el doble de velocidad esta noche para el estreno»), o una velocidad extra mientras dure una promoción.

Todos funcionan igual: un CoA para subir, un tiempo de espera y otro CoA para volver. La parte difícil no es la red, sino **acordarse de volver**. Si el sistema olvida el segundo CoA, el operador regala velocidad indefinidamente. Si lo manda antes de tiempo, el cliente siente que lo engañaron. Por eso la fecha de fin vive en el BSS, junto al contrato, y el orquestador la ejecuta como cualquier otra orden, con su confirmación y su registro.

*Diagrama: **La vida de una velocidad de prueba.** La línea es la velocidad del cliente a lo largo de diez días. El día 2 un CoA la sube de 200 a 900 Mbps; el día 9 otro CoA la devuelve a 200, salvo que el cliente haya decidido quedarse con el plan mayor. La sesión nunca se corta. Lo que puede salir mal está marcado abajo: un regreso que nunca llega o uno que llega antes de tiempo.* ([ver el diagrama](https://aaramirez.github.io/telco/43-cambio-de-plan.html#43-diagrama-6))

Hay un beneficio comercial claro: la velocidad de prueba **se vende sola**. El cliente que probó 900 Mbps durante una semana y vuelve a 200 nota la diferencia, y la app le ofrece quedarse con un solo toque.

## Qué pasa si el cambio falla a mitad de camino

Un cambio de plan pasa por cuatro sistemas. Cualquiera puede fallar, y el peor resultado no es que el cambio no ocurra: es que ocurra **a medias**. Los casos típicos:

- **Llega un CoA-NAK.** El [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176) permite que el rechazo traiga un atributo **Error-Cause** (causa del error) con un código numérico. En un cambio de plan se ven sobre todo tres: el 503, «sesión no encontrada» (*Session Context Not Found*), si el cliente se desconectó entre la venta y el mensaje o el CoA identificó mal su sesión; el 401, «atributo no soportado» (*Unsupported Attribute*), si el mensaje trae un dato que ese modelo de BNG no sabe cambiar en caliente, y el 407, «valor de atributo inválido» (*Invalid Attribute Value*), si el nombre de plan que se pide no corresponde a nada configurado en el equipo.
- **El CoA no tiene respuesta.** El BNG no contestó a tiempo: congestión, un equipo reiniciándose o un problema de red entre RADIUS y el BNG.
- **El perfil está en dos lugares.** El BNG aceptó el cambio, pero la OLT sigue limitando a la velocidad vieja. Todos los sistemas dicen «500»; el cliente mide 200.

Un buen orquestador trata el cambio como una **transacción** (*transaction*), que se completa entera o no se hace. Nunca confirma al BSS sin el CoA-ACK en la mano, y si el mensaje se quedó sin respuesta, lo vuelve a enviar. Si lo que llegó es un rechazo, primero lee el código. Cuando el BNG conoce el plan pero no puede cambiarlo en una sesión abierta, entra el plan B: un **Disconnect-Request** (solicitud de desconexión), otro mensaje del mismo [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176), cierra la sesión. El equipo de la casa se vuelve a conectar solo, el BNG le pregunta otra vez a RADIUS con un **Access-Request** (solicitud de acceso) y esta vez recibe el perfil nuevo. Cuesta un corte de segundos, pero deja a todos los sistemas de acuerdo. Ojo: si el plan no existe en el BNG, reconectar no arregla nada y deja al cliente sin servicio; el laboratorio lo muestra.

*Diagrama: **El plan B: desconectar para reconectar con el perfil nuevo.** El tiempo corre hacia abajo. Arriba, el intento normal: RADIUS manda el CoA y el BNG lo rechaza con un código de error. En el medio, el orquestador pide cerrar la sesión y el BNG lo confirma; ahí está el único corte, de unos segundos. Abajo, el equipo de la casa se reconecta como si fuera la primera vez: el BNG pregunta a RADIUS con un Access-Request y recibe en el Access-Accept el perfil nuevo. Así se activa también una IP fija, que llega en ese mismo Access-Accept.* ([ver el diagrama](https://aaramirez.github.io/telco/43-cambio-de-plan.html#43-diagrama-7))

Y siempre hace falta una red de seguridad: un proceso nocturno que **concilia** (*reconciles*), es decir, compara lo que dice el BSS, lo que guarda RADIUS y lo que aplica de verdad el BNG en cada sesión, y levanta una alerta por cada diferencia. Pruébalo en el laboratorio.

> **Laboratorio interactivo: Sube de plan**
>
> El cliente navega a 200 Mbps. Elige el plan nuevo y cómo se aplica el cambio, y mira qué pasa con la velocidad y con la sesión. Después enciende las fallas: el perfil repetido en la OLT o un plan que el BNG todavía no tiene configurado.
>
> Se usa en la página: https://aaramirez.github.io/telco/43-cambio-de-plan.html#43-lab-4

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región recibía todos los meses reclamos del mismo tipo: clientes que habían subido de plan, pagaban el plan nuevo y seguían midiendo la velocidad vieja. RADIUS y el BNG mostraban el perfil correcto, así que el centro de atención no encontraba nada raro. La causa estaba más abajo: cuando la red se construyó, la velocidad se había configurado también en la OLT, en el perfil de tráfico de cada ONT. El CoA cambiaba el límite del BNG, pero el de la OLT seguía en el valor del plan anterior y mandaba el más bajo de los dos. La solución tuvo dos partes: un perfil amplio igual para todas las ONT en la OLT, para que la velocidad viviera solo en el BNG, y un proceso que compara cada noche el plan facturado con la velocidad medida desde el equipo del cliente.

> **En la práctica.** Este capítulo une ventas, facturación y red: lo que se vende debe verse en la velocidad y en la factura el mismo día. Si trabajas en producto, cada promoción que diseñes necesita un perfil en la red y una fecha de regreso. Si trabajas en facturación, la fecha que importa es la del cambio confirmado. Y si atiendes clientes, «subí de plan y sigo igual» casi nunca es el Wi-Fi: es un cambio que quedó a medias entre dos sistemas.

### Pruébate

- **¿Qué hace un mensaje CoA?**
  Respuesta: Le pide al BNG que cambie el perfil de una sesión que ya está abierta, por ejemplo la velocidad, sin cortarla. El BNG responde CoA-ACK si lo aplicó o CoA-NAK si no pudo.
- **¿Por qué conviene que la velocidad viva solo en el BNG?**
  Respuesta: Porque así cada cambio de plan es una sola operación en caliente. Si la OLT también limita, hay que cambiar dos sistemas y, si uno falla, el cliente queda atrapado en el límite más bajo.
- **Un cliente sube de un plan de 30 a uno de 45 el día 10 de un ciclo de 30 días. ¿Cuánto es el ajuste?**
  Respuesta: Crédito de 20 (20/30 de 30) y cargo de 30 (20/30 de 45): un ajuste de 10 a cobrar.
- **¿Por qué muchos operadores aplican las bajadas de plan al ciclo siguiente?**
  Respuesta: Para no devolver dinero a mitad de ciclo; el cliente conserva la velocidad alta hasta el cierre y el cambio entra limpio en la factura siguiente.
- **El BNG responde CoA-NAK una y otra vez. ¿Qué puede hacer el orquestador?**
  Respuesta: Leer el código de error del rechazo. Si el BNG conoce el plan pero no puede cambiarlo en caliente, cerrar la sesión con un Disconnect-Request: el equipo se reconecta y RADIUS le entrega el perfil nuevo. Si el plan no está configurado en el BNG, primero hay que crearlo en la red.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el CoA usa el puerto UDP 3799, distinto de los puertos 1812 y 1813 del resto de RADIUS?
   Pista: busca en el [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176) y en el [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865).
2. ¿Qué diferencia hay entre limitar la velocidad con *policing* y con *shaping*, y cuál de las dos nota más el cliente?
3. ¿Por qué una prueba de velocidad casi nunca marca exactamente los Mbps del plan, aunque la red esté perfecta?
   Pista: busca «overhead de TCP/IP y Ethernet».
4. ¿Cómo prorratean los sistemas de facturación los meses de 28 o 31 días: por días reales o por un mes «comercial» de 30?
5. ¿Qué tipos de T-CONT (del 1 al 5) define GPON y cómo los usa la asignación dinámica de ancho de banda (DBA, *Dynamic Bandwidth Allocation*)?

### Para saber más

- [RFC 5176: extensiones de autorización dinámica para RADIUS (IETF)](https://www.rfc-editor.org/rfc/rfc5176) · lectura
- [RADIUS: el protocolo de autenticación y contabilidad (Wikipedia)](https://es.wikipedia.org/wiki/RADIUS) · lectura
- [Prorrateo de suscripciones al cambiar de plan (Stripe)](https://docs.stripe.com/billing/subscriptions/prorations) · lectura
