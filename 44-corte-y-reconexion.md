---
titulo: "Corte y reconexión: cómo se cobra el servicio (prepago y postpago)"
curso: "Cómo funciona un telco"
posicion: "Capítulo 44 de 49"
url: https://aaramirez.github.io/telco/44-corte-y-reconexion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Corte y reconexión: cómo se cobra el servicio (prepago y postpago)

*Cobrar un servicio de Internet es un ciclo completo (facturar o recargar, recordar, esperar, suspender, cobrar y reconectar) que une a finanzas, cobranza, atención y red; el modelo de cobro (prepago, postpago o mixto) y la forma de cortar deciden cuánto se recupera, cuántas llamadas llegan y cuántos clientes se pierden.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/44-corte-y-reconexion.html.

Un operador puede tener la mejor red del país y aun así quebrar si no cobra bien. Cobrar parece sencillo (mandar la factura y esperar el pago), pero en un servicio que se usa todos los días hay una decisión delicada en el medio: qué hacer cuando el pago no llega. Si se corta demasiado pronto o de mala manera, el cliente se enoja, llama y se va con la competencia. Si se corta demasiado tarde, o nunca, la deuda crece y el que paga a tiempo termina subsidiando al que no.

Este capítulo recorre el ciclo completo, de la factura a la reconexión, y muestra por qué la forma de suspender es tanto una decisión técnica como una decisión de negocio.

> **Imagínalo así.** Un gimnasio. Con membresía mensual (postpago) entras todo el mes y pagas después; con pase por días (prepago) pagas antes de entrar. Si el pago no llega, el gimnasio puede cerrarle la puerta al socio o dejarlo pasar solo hasta la recepción, donde puede pagar en un minuto y seguir a entrenar. La segunda opción recupera muchos más socios.

*Diagrama: **Dónde estamos.** El cobro empieza en el **BSS** (*Business Support Systems*, sistemas de soporte al negocio: factura, saldo y cobro), llega al cliente por los canales (app, mensajes, portal de pago), pasa por la **capa de integración** (*integration layer*), el software que convierte «suspender» o «reconectar» en órdenes técnicas y termina en la red. En la **cadena de valor** (*value chain*, la secuencia de actividades con que el operador crea y entrega el servicio) une **facturación** (*billing*), **cobranza** (*collections*, la gestión de las deudas) y **retención** (*retention*, el esfuerzo por conservar a los clientes).* ([ver el diagrama](https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-diagrama-1))

## El ciclo de cobro de punta a punta: facturar, avisar, vencer, suspender, cobrar y reconectar

Todo modelo de cobro, por distinto que parezca, recorre las mismas seis estaciones:

1. **Facturar o recargar.** El sistema de facturación emite la factura del mes o el cliente compra días de servicio.
2. **Avisar.** El cliente recibe recordatorios antes de que venza el plazo.
3. **Vencer.** Llega la fecha límite. Si no hay pago, la cuenta entra en **mora** (*delinquency*), es decir, queda con una deuda vencida.
4. **Suspender.** Pasado el plazo de tolerancia, se restringe el servicio.
5. **Cobrar.** El cliente paga por algún canal y el pago se registra en su cuenta.
6. **Reconectar.** El servicio vuelve, idealmente solo y en segundos.

Cada estación tiene un dueño distinto: finanzas define precios y plazos, cobranza diseña los avisos y las etapas, atención recibe las llamadas, la red ejecuta el corte y la reconexión, y sistemas mantiene la cadena que une todo. Un error en cualquiera se nota en todas las demás.

*Diagrama: **El ciclo de cobro.** Seis estaciones en rueda, cada una con el área o el sistema que la ejecuta. El ciclo se cierra cuando el cliente reconectado recibe su siguiente factura o hace su siguiente recarga. El objetivo del operador es que la mayoría de los clientes vaya directo de «avisar» a «cobrar» sin pasar nunca por «suspender».* ([ver el diagrama](https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-diagrama-9))

## Postpago: ciclos de facturación, fecha de corte, días de gracia y mora

En el **postpago** (*postpaid*) el cliente usa el servicio y paga después, como la luz o el agua. El año se divide en **ciclos de facturación** (*billing cycles*), normalmente mensuales. Muchos operadores reparten a sus clientes en varios ciclos (los que facturan el día 1, los del día 10, los del día 20) para no concentrar todo el trabajo y todo el ingreso en una misma fecha.

Un mes típico, con plazos de ejemplo:

- **Día 1:** se emite la factura del ciclo.
- **Día 12:** recordatorio amable: «tu factura vence el 15».
- **Día 15:** **fecha de vencimiento** (*due date*). Si no hay pago, la cuenta entra en mora.
- **Días 16 a 20:** **días de gracia** (*grace period*). El servicio sigue funcionando mientras llegan más avisos. La gracia absorbe olvidos, fines de semana y pagos que tardan en acreditarse.
- **Día 20:** **fecha de suspensión** (*suspension date*; algunos operadores la llaman «fecha de corte»). Si el pago no llegó, se restringe el servicio.

Una aclaración de vocabulario: en muchos países, «fecha de corte» significa el **cierre del ciclo de facturación**, no el día en que se suspende el servicio. Conviene que todos en la empresa usen las palabras igual, sobre todo frente al cliente.

*Diagrama: **El ciclo postpago, paso a paso.** El tiempo corre hacia abajo y a la izquierda están los días de ejemplo. La facturación emite la factura y los recordatorios; al vencer empieza la gracia; si no hay pago, el BSS le pide al **orquestador** (*orchestrator*, el programa que coordina las órdenes entre sistemas) que suspenda y la red redirige al cliente al portal de pago. Cuando el cliente paga, el servicio que procesa el pago lo confirma, el BSS lo asocia a la cuenta correcta y el orquestador reconecta en segundos.* ([ver el diagrama](https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-diagrama-2))

## Prepago: recargas, saldo, vigencia por días y corte al vencer

En el **prepago** (*prepaid*) el cliente paga antes de usar: compra 7, 15 o 30 días de servicio. El sistema guarda una **vigencia** (*validity period*), la fecha y hora en que se acaban los días comprados. No hay facturas que perseguir ni mora: cuando la vigencia vence, el servicio se restringe; cuando el cliente **recarga** (*top-up*, compra más días), vuelve.

Para el operador, el prepago tiene ventajas claras: **cobra por adelantado**, no tiene **deuda incobrable** (*bad debt*) y atiende a clientes que no podrían o no querrían firmar un contrato. Su desventaja es que el cliente puede irse con la misma facilidad: no hay **permanencia** (*minimum term*, un plazo mínimo de contrato), y cada vencimiento es una oportunidad de cambiarse de operador.

Por eso, en prepago, la cobranza se convierte en **recordar y facilitar la recarga**: avisar tres días antes, el día anterior y el mismo día; tener puntos de recarga en todas partes; y que la recarga reactive el servicio al instante.

*Diagrama: **El ciclo prepago.** El cliente recarga en un canal (app, comercio, banca); el BSS suma los días a su vigencia y el orquestador activa el **perfil** (*profile*, el conjunto de reglas de velocidad y acceso que la red aplica a la conexión del cliente) normal. Tres días antes del vencimiento llega el aviso. Al vencer, el orquestador cambia al cliente al portal de recarga; en cuanto recarga, vuelve el perfil normal, sin intervención humana.* ([ver el diagrama](https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-diagrama-3))

## Modelos mixtos: plan base con recargas, pago por días o por semana y planes flexibles

Entre el postpago puro y el prepago puro hay muchas combinaciones, y cada vez son más comunes:

| Modelo | Cómo funciona | Para quién sirve |
|---|---|---|
| Plan base con recargas | Un plan mensual barato y paquetes extra (más velocidad, más días) que se pagan por adelantado | Clientes que quieren controlar el gasto |
| Pago por días o por semana | Vigencias cortas a precio proporcional | Ingresos diarios o semanales, trabajadores independientes |
| Postpago con límite | Contrato mensual, pero con suspensión automática al llegar a cierta deuda | Clientes nuevos sin historial de pago |
| Prepago con renovación automática | El cliente deja una tarjeta o un débito y la recarga se hace sola | Quien quiere la comodidad del postpago sin contrato |

Técnicamente, todos se apoyan en las mismas piezas: un saldo o una vigencia en el BSS, reglas que deciden cuándo suspender y un mecanismo de corte y reconexión rápido. La diferencia está en el **catálogo de productos** (*product catalog*) y en la comunicación, no en la red.

## Avisar antes de cortar: SMS, WhatsApp, correo, notificación en la app y en el navegador

La forma más barata de cobrar es que el cliente pague **antes** de que haya que suspender. Buena parte de la mora no es falta de voluntad, sino olvido o fricción: una tarjeta vencida, un débito rechazado o una fecha que se pasó. Un buen aviso resuelve ese tipo de mora sin costo.

| Canal | A favor | Cuidado |
|---|---|---|
| **SMS** (*Short Message Service*, servicio de mensajes cortos) | Llega a cualquier celular | Poco espacio; los enlaces despiertan desconfianza por las estafas |
| Mensajería (por ejemplo WhatsApp) | Se lee mucho y permite pagar desde la conversación | Requiere consentimiento y plantillas aprobadas |
| Correo | Puede llevar la factura completa | Se pierde entre promociones |
| Notificación en la app | Lleva directo al botón de pago | Solo para quien instaló la app |
| Aviso en el navegador | Lo ve quien está usando el servicio en ese momento | Debe ser breve y no bloquear la navegación |

El **aviso en el navegador** es exclusivo de un operador de Internet: el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que controla la navegación de cada cliente, puede mostrar una página de aviso una vez («tu factura vence mañana») y después dejar navegar normalmente. Los mejores avisos dicen **cuánto**, **hasta cuándo** y **cómo pagar en un toque**, y salen de un remitente que el cliente reconoce.

## Formas de suspender: reducir la velocidad, portal cautivo o corte total

Llegó la fecha de suspensión y no hay pago. Hay tres formas de restringir el servicio, de la más suave a la más dura:

- **Reducir la velocidad.** El cliente sigue navegando, pero a una velocidad mínima: alcanza para mensajes y para pagar, no para ver video. Es una advertencia que se siente, pero no deja a nadie incomunicado.
- **Portal cautivo** (*captive portal*). El cliente solo puede entrar a una lista corta de sitios permitidos, lo que en inglés se llama *walled garden* («jardín amurallado»): el portal de pago, la app del operador y, a veces, servicios de emergencia. Cualquier otra página lo redirige a una pantalla que explica el motivo y ofrece pagar ahí mismo.
- **Corte total.** No pasa nada: ni navegación, ni aviso, ni pago desde la casa.

La diferencia entre la segunda y la tercera es enorme para el cliente. Con el portal **sabe qué pasó** y puede resolverlo en un minuto desde su propio sofá. Con el corte total ve exactamente lo mismo que si se hubiera cortado la **fibra** (*fiber*): no hay Internet y no sabe por qué. Muchos llaman a reportar una avería, otros se enojan y algunos se van.

*Diagrama: **Tres formas de suspender.** Cada columna es una forma de suspender y cada fila, un efecto. Los bloques verdes indican un resultado favorable y los anaranjados, uno desfavorable; cuantos más bloques, más fuerte el efecto. El portal cautivo suele dar la mejor combinación: recupera más pagos, genera menos llamadas y pierde menos clientes. Las tendencias son ilustrativas, no datos de un operador concreto.* ([ver el diagrama](https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-diagrama-5))

### Práctica (en la terminal): Mira cómo tu equipo detecta un portal cautivo

Celulares y computadoras revisan, cada vez que se conectan a una red, si hay un portal cautivo en el medio. Lo hacen pidiendo una página de prueba por **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), sin cifrar. Haz tú la misma pregunta:

```
# Windows (PowerShell): escribe curl.exe, no curl
curl.exe -sI http://connectivitycheck.gstatic.com/generate_204
curl.exe -s http://www.msftconnecttest.com/connecttest.txt

# macOS y Linux
curl -sI http://connectivitycheck.gstatic.com/generate_204
curl -s http://captive.apple.com/hotspot-detect.html
```

1. En la primera respuesta, mira la primera línea: el **código de estado** (*status code*, el número con que responde el servidor). Desde tu casa debería ser `204 No Content`.
2. La segunda debería devolver un texto fijo: `Microsoft Connect Test` en Windows o una página con la palabra `Success` en macOS y Linux.
3. Si alguna vez te conectas al Wi-Fi de un hotel, un aeropuerto o un café que pide aceptar condiciones, repite los comandos antes de aceptarlas y compara.

**Qué observar:** sin portal, recibes justo la respuesta esperada. Detrás de un portal la respuesta cambia: un código `302` o `307` con una línea `Location:` que apunta a otra dirección, o una página distinta. Es la misma **redirección** (*redirect*, el aviso de «lo que buscas está en otra dirección») que usa el operador para llevar al cliente moroso al portal de pago, y por eso el celular abre solo la pantalla del portal.

## Dónde se corta: en la sesión (RADIUS y BNG) o en la fibra (gestor de OLT), y qué cambia

Además de **cómo** suspender, hay que decidir **dónde**. Hay dos lugares posibles en la red, y el cliente vive cosas muy distintas en cada uno.

**En la sesión.** Aquí la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo del operador en la casa) ni se entera de que hubo un corte: sigue encendida, con luz y conectada. El orquestador anota la suspensión en **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), y RADIUS se la comunica al **BNG** con un **CoA** (*Change of Authorization*, cambio de autorización: el mismo cambio en caliente del capítulo 43) que trae un perfil de suspensión, sea la velocidad mínima o el portal cautivo. Como el BNG decide qué tráfico pasa y cuál no, el operador elige qué dejar disponible: el portal de pago siempre y, si quiere, también la telefonía o su propia app. Y como el equipo sigue en línea, el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) puede seguir hablándole, y el diagnóstico del capítulo 42 funciona igual que con cualquier otro cliente.

**En la fibra.** Aquí el corte es físico. El orquestador le ordena al **gestor de OLT** (*OLT manager*: el sistema que administra las **OLT**, *Optical Line Terminal* o terminales de línea óptica, a veces una plataforma en la nube) que **deshabilite la ONT**, y la OLT le indica al equipo de la casa que deje de transmitir. Para el cliente, la casa queda a oscuras: sin Internet, sin televisión, sin teléfono y sin una sola palabra que explique por qué. Para el operador, el equipo desaparece del ACS y del monitoreo. La vuelta también es más lenta: cuando el cliente paga, hay que reactivar la ONT, esperar a que se sincronice otra vez con la OLT y a que abra una sesión nueva, y eso lleva varios minutos aun si nada falla. A gran escala la distancia crece: el BNG procesa los CoA en lote, mientras que el gestor de OLT suele aplicar las órdenes en fila, equipo por equipo, así que una suspensión masiva puede ocupar buena parte del día.

*Diagrama: **El corte en la fibra y su reconexión.** El tiempo corre hacia abajo. Arriba, el corte: el BSS pide suspender, el orquestador se lo encarga al gestor de OLT, este le da la orden a la OLT y la OLT apaga la transmisión de la ONT; en la casa se cae todo y no aparece ningún aviso. Abajo, el pago: la misma cadena pide habilitar la ONT, la ONT vuelve a registrarse y sincronizarse con la OLT y solo después le pide al BNG una sesión nueva. Compárala con el corte en la sesión de más adelante, donde la ONT nunca se apaga.* ([ver el diagrama](https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-diagrama-12))

Entonces, ¿para qué existe el corte en la fibra? Para cuando la relación con el cliente ya terminó o nunca fue legítima: un contrato cerrado (la **baja definitiva**, *disconnection*), una conexión conseguida con engaño (**fraude**, *fraud*) o un equipo del operador que nunca volvió a sus manos. En esos casos no hay nada que avisar ni una reconexión que apurar. También es el último escalón cuando una deuda envejece sin respuesta, y el único recurso de una red cuyo BNG todavía no acepta CoA: sin esa pieza, la OLT es el único lugar donde se puede apagar el servicio.

> **Laboratorio interactivo: Suspensión**
>
> Elige dónde y cómo suspender a un cliente moroso y cuántos clientes se suspenden hoy. Mira qué ve el cliente, qué servicios pierde, si el operador sigue viendo su equipo, cuántas llamadas llegan y cuánto tarda en volver el servicio cuando paga.
>
> Modelo ilustrativo: las llamadas y los tiempos muestran tendencias típicas, no datos de un operador concreto.
>
> Se usa en la página: https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-lab-7

## El esquema por etapas de mora

Las formas de suspender no compiten entre sí: se **encadenan**. Un buen esquema empieza suave y endurece la medida a medida que la deuda envejece. Un ejemplo con plazos ilustrativos:

1. **Antes del vencimiento:** recordatorios por los canales del cliente.
2. **Días 1 a 3 de mora:** gracia con avisos y un mensaje en el navegador.
3. **Desde el día 4:** velocidad reducida, en la sesión.
4. **Desde el día 8:** portal cautivo, en la sesión. Solo se puede pagar.
5. **Desde el día 25:** corte en la fibra, desde el gestor de OLT.
6. **Desde el día 60:** baja del servicio, retiro del equipo y gestión de la deuda por otras vías.

En cualquier etapa, si el cliente paga, vuelve al servicio normal automáticamente. Lo que cambia según la etapa es **cuánto tarda**: segundos mientras la suspensión vive en la sesión, minutos si ya se cortó en la fibra, y un trámite completo después de la baja.

*Diagrama: **El esquema por etapas de mora.** De izquierda a derecha, los días desde el vencimiento. Cada etapa dice qué se hace y dónde (BSS, sesión en RADIUS y BNG, gestor de OLT o logística). Las flechas de arriba muestran que pagar en cualquier etapa devuelve el servicio, y la línea indica cuánto tarda esa reconexión. Los plazos son de ejemplo; cada operador y cada regulación fijan los suyos.* ([ver el diagrama](https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-diagrama-6))

## Reconectar al pagar: pasarelas, conciliación automática y reconexión en segundos

El cliente pagó. Ahora empieza la carrera más importante del capítulo: que el servicio vuelva **antes** de que el cliente se canse de esperar. Para eso, tres piezas tienen que funcionar en cadena:

- **La pasarela de pago** (*payment gateway*): el servicio que procesa la tarjeta, la transferencia o la **billetera digital** (*digital wallet*), y que avisa al instante al BSS cuando un pago se aprueba.
- **La conciliación** (*reconciliation*): asociar cada pago a la cuenta correcta. Con pagos en línea es inmediata, porque el pago trae el número de cliente. Con depósitos bancarios o pagos en comercios puede tardar horas, y ahí nacen muchos problemas.
- **La orden de reconexión**: el BSS ve la cuenta al día, el orquestador marca al cliente como activo en RADIUS y RADIUS le manda al BNG un CoA con el perfil normal.

Si el corte fue en la sesión, todo esto dura **segundos**: el cliente paga en el portal cautivo, la página le dice «listo» y ya está navegando. Ninguna persona del operador intervino.

*Diagrama: **El corte y la reconexión por dentro.** Arriba, el corte: el BSS pide suspender, el orquestador marca al cliente en RADIUS, RADIUS manda un CoA al BNG y el BNG redirige al cliente al portal de pago. Abajo, la reconexión: el portal confirma el pago al BSS y la misma cadena devuelve el perfil normal. La ONT nunca se apagó, por eso todo dura segundos.* ([ver el diagrama](https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-diagrama-4))

## Promesa de pago y reconexión de confianza

No todos los clientes en mora pueden pagar hoy, pero muchos sí pueden pagar el viernes. La **promesa de pago** (*promise to pay*) reconoce eso: el cliente se compromete a pagar en una fecha cercana y, a cambio, recibe una **reconexión de confianza**, que le devuelve el servicio por unos días antes de pagar.

Bien diseñada, la promesa de pago es **autoservicio** (*self-service*): un botón en el portal cautivo o en la app («pagaré el viernes»), con reglas simples. Una promesa por período, un plazo máximo de pocos días y, si se incumple, vuelta automática a la suspensión, sin nueva promesa por un tiempo. Mal diseñada, se vuelve un hábito: el cliente aprende que siempre puede patear la deuda.

*Diagrama: **La promesa de pago.** El cliente suspendido promete pagar en cinco días y recibe una reconexión de confianza. Si paga dentro del plazo, sigue normal. Si no, el sistema lo vuelve a suspender automáticamente y no le ofrece otra promesa durante un tiempo.* ([ver el diagrama](https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-diagrama-10))

## Cargos por reconexión, suspensión voluntaria y baja del servicio

Tres situaciones cercanas al corte merecen reglas claras:

- **Cargo por reconexión.** Algunos operadores cobran por reconectar. Tiene sentido cuando la reconexión cuesta, por ejemplo, una visita después de una baja. Si la reconexión es un CoA automático, el cargo es más una penalidad que un costo, y conviene evaluar si espanta al cliente justo cuando estaba por volver.
- **Suspensión voluntaria.** El cliente se va tres meses de viaje y pide pausar el servicio. Técnicamente es la misma suspensión en la sesión, pero comercialmente es lo opuesto: un cliente que quiere quedarse. Ofrecerla evita bajas.
- **Baja del servicio.** Cuando la mora se vuelve definitiva o el cliente se va, se cierra la cuenta, se corta en la fibra, se libera el **puerto** (*port*) de la caja para otro cliente y se gestiona la devolución del equipo. Una baja mal cerrada deja puertos ocupados por clientes que ya no existen.

## Errores que cuestan caro: pagos no conciliados, cortes equivocados y reconexiones que no llegan

Los peores reclamos del área de cobranza no vienen de los clientes que no pagan, sino de los que **sí pagaron**:

- **Pagos no conciliados.** El cliente depositó, pero el pago no se asoció a su cuenta (referencia equivocada, pago en un comercio que reporta al día siguiente). Para el sistema, sigue debiendo.
- **Cortes equivocados.** El proceso de suspensión masiva corrió antes de que terminara la conciliación de la noche y suspendió a cientos de clientes que habían pagado. O suspendió a quien tenía una promesa de pago vigente o un reclamo abierto.
- **Reconexiones que no llegan.** El pago se registró, pero la orden se perdió en el orquestador, el CoA fue rechazado o la ONT cortada en la fibra no volvió. El cliente pagó y sigue sin servicio: es la llamada más enojada que recibe un **centro de atención** (*contact center*).

La defensa es la misma de siempre en este libro: procesos automáticos **con verificación**. Suspender solo después de conciliar, confirmar cada reconexión con su respuesta de la red y comparar cada día la lista de clientes al día con la lista de clientes suspendidos. Cualquier cliente que esté en las dos es un error que hay que corregir antes de que llame.

*Diagrama: **Dónde se rompe la cadena.** De izquierda a derecha, el camino de un pago hasta la reconexión. Los números marcan los puntos donde suelen nacer los errores caros: el pago sin referencia que no se concilia, el lote de suspensión que corre antes de conciliar, la orden que se pierde y el CoA que nadie confirma. Abajo, el control que atrapa cada uno.* ([ver el diagrama](https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-diagrama-11))

## Reglas y regulación: avisos previos, plazos y servicios que no se cortan

Cortar un servicio de comunicaciones no es solo una decisión comercial. En casi toda la región la regulación de telecomunicaciones o de protección al consumidor fija condiciones, que varían de país en país. Las más comunes son:

- **Aviso previo** obligatorio antes de suspender, con un plazo mínimo y, a veces, por un medio determinado.
- **Plazos mínimos de mora** antes de suspender o dar de baja.
- **Reconexión en un plazo máximo** después del pago.
- **Servicios que no se cortan**: el acceso a números de emergencia, y en algunos casos ciertos servicios esenciales, aun con la cuenta suspendida.
- **Reclamos en curso**: muchas reglas impiden suspender por un monto que el cliente está disputando.

El capítulo 47 trata la regulación en detalle. Aquí basta una idea práctica: las reglas de suspensión deben estar **escritas en el sistema**, no en la memoria de las personas, y revisarse cada vez que cambia la norma.

## Ideas para cobrar mejor: débito automático, descuento por pronto pago, recargas por apps y comercios, pago desde el portal de corte, recordatorios inteligentes y predecir quién no va a pagar

Cobrar mejor no es cortar más rápido: es lograr que menos clientes lleguen al corte. Las ideas que mejor funcionan:

- **Débito automático** (*direct debit*) **o tarjeta guardada**, con un pequeño incentivo para adherirse. Elimina la mora por olvido.
- **Descuento por pronto pago** (*early payment discount*): pagar antes del vencimiento cuesta un poco menos.
- **Más lugares para pagar o recargar**: apps bancarias, billeteras digitales, comercios de barrio. Cada canal que falta es un cliente que no encuentra cómo pagar.
- **Pagar desde el portal de corte**, sin contraseñas: el portal ya sabe quién es el cliente por su conexión.
- **Recordatorios inteligentes**: no a todos igual. El cliente que siempre paga el día 14 no necesita tres mensajes; el que se atrasó dos veces, sí.
- **Predecir quién no va a pagar**: con el historial de pagos, los reclamos y el uso, un modelo de datos puede señalar a los clientes con más riesgo antes del vencimiento, para ofrecerles una facilidad de pago o un recordatorio personal en lugar de esperar al corte.

> **Laboratorio interactivo: Diseña tu cobranza**
>
> Elige el modelo de pago, los días de gracia, los avisos, la forma de suspender y la forma de reconectar. Mira cómo cambian el porcentaje que se recupera, las llamadas al centro de atención y los clientes que se pierden. Es un modelo didáctico: muestra tendencias, no datos de un operador real.
>
> Modelo didáctico: los números muestran tendencias que la industria describe, no datos de ningún operador.
>
> Se usa en la página: https://aaramirez.github.io/telco/44-corte-y-reconexion.html#44-lab-8

## Indicadores: morosidad, recuperación, reconexiones por día, llamadas por corte y bajas después de un corte

Lo que no se mide no mejora. Estos son los **indicadores** (*KPI*, *Key Performance Indicators*, indicadores clave de desempeño) que mejor resumen la salud del ciclo de cobro:

| Indicador | Qué mide | Qué conviene |
|---|---|---|
| **Morosidad** (*delinquency rate*) | Porcentaje de lo facturado que está vencido, por antigüedad (30, 60, 90 días) | Que baje, sobre todo en los tramos largos |
| **Recuperación** (*recovery rate*) | De los clientes suspendidos, cuántos pagan y en cuántos días | Que suba y que sea rápida |
| **Días para cobrar** (*DSO*, *Days Sales Outstanding*) | Cuántos días pasan en promedio entre facturar y cobrar | Que bajen |
| Reconexiones por día y tiempo de reconexión | Cuántos clientes vuelven y cuánto tardan desde que pagan | Segundos, no horas |
| Llamadas por corte | Cuántas llamadas genera cada suspensión | Que bajen: indica avisos claros y portal útil |
| **Bajas después de un corte** (*churn*, la pérdida de clientes) | Cuántos suspendidos terminan yéndose | Que bajen: es el costo oculto de cortar mal |
| Cortes equivocados | Clientes suspendidos que ya habían pagado | Cero |

Mirados juntos, cuentan una historia. Si la morosidad baja pero las bajas después del corte suben, se está cobrando a costa de perder clientes. Si la recuperación es alta pero las llamadas por corte también, el portal o los avisos no se entienden.

### Práctica (en el navegador): Calcula la morosidad y la recuperación en una hoja de cálculo

Abre una hoja de cálculo en línea (Google Sheets o Excel para la web) o la que tengas en la computadora. Vas a usar datos inventados de un mes de cobranza.

1. Escribe lo facturado en el mes: 100.000 dólares. Debajo, lo vencido por antigüedad: 30 días, 6.000; 60 días, 2.500; 90 días o más, 1.500.
2. Divide cada monto vencido entre lo facturado y dale formato de porcentaje. Suma los tres: la morosidad total debería dar 10 %.
3. Supón que el mes pasado se suspendieron 400 clientes, que 260 pagaron en la primera semana y 50 más en el resto del mes. Calcula la recuperación en una semana (260 entre 400) y en el mes (310 entre 400).
4. Cambia los números: ¿cómo queda la recuperación si un portal cautivo claro hace que 320 paguen en la primera semana?

**Qué observar:** la morosidad total esconde lo importante: los tramos largos, de 60 y 90 días, son la deuda que menos se recupera. La recuperación rápida, medida en días, es la que mejor dice si el portal y los avisos funcionan. Los números son inventados; los de un operador real cambian según el país y el tipo de cliente.

> **Así lo hace un operador.** Imagina dos operadores **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región, del mismo tamaño y con la misma cantidad de clientes en mora. El primero suspende desde la plataforma que administra sus OLT: deshabilita la ONT. El cliente se queda sin señal y sin aviso, y para él es idéntico a una avería. Los días de corte, el centro de atención se llena de llamadas para reportar «fallas» que son suspensiones, a veces sale un técnico a revisar una casa que solo debía una factura, y quien paga espera minutos, o más, a que la ONT vuelva a activarse. El segundo suspende en la sesión: RADIUS le manda un CoA al BNG con un perfil de portal cautivo que explica el motivo y permite pagar ahí mismo, y la reconexión ocurre sola en segundos; el corte desde la OLT queda reservado para contratos terminados y casos de fraude. Lo que la industria observa en casos así es consistente: el segundo recupera más pagos en los primeros días, recibe muchas menos llamadas por cada suspensión y nunca pierde de vista el equipo del cliente.

> **En la práctica.** Este capítulo une a cobranza, finanzas, atención al cliente y red alrededor de una decisión con impacto directo en ingresos, llamadas y fidelidad. Si trabajas en finanzas, la forma de cortar cambia cuánto y cuándo entra el dinero. Si trabajas en atención, un portal claro es la diferencia entre un día de corte tranquilo y uno desbordado. Si trabajas en red o en sistemas, eres responsable de que quien paga vuelva en segundos y de que nadie que pagó sea cortado.

### Pruébate

- **¿Qué diferencia hay entre la fecha de vencimiento y la fecha de suspensión en postpago?**
  Respuesta: La de vencimiento es el último día para pagar sin estar en mora; la de suspensión llega después de los días de gracia, cuando se restringe el servicio si el pago no llegó.
- **¿Por qué el portal cautivo recupera más pagos que el corte total?**
  Respuesta: Porque el cliente entiende qué pasó y puede pagar en el momento desde su propia conexión; con el corte total cree que hay una avería, llama y no tiene cómo pagar desde casa.
- **¿Qué cambia si se suspende en la sesión (RADIUS y BNG) en lugar de en la fibra (gestor de OLT)?**
  Respuesta: En la sesión la ONT sigue conectada y visible, se puede mostrar un aviso y dejar abiertos el pago o la voz, y la reconexión toma segundos. En la fibra se cae todo, no hay aviso, se pierde la gestión y reconectar toma minutos.
- **¿Para qué casos sí conviene cortar en la fibra?**
  Respuesta: Cuando la relación con el cliente terminó o es ilegítima (contrato cerrado, conexión fraudulenta, equipo que no se devolvió), como último escalón de una deuda que no se paga y en redes cuyo BNG no admite CoA.
- **Un cliente pagó en un comercio y lo suspendieron igual. ¿Qué falló y cómo se evita?**
  Respuesta: El pago no se concilió a tiempo y el lote de suspensión corrió antes. Se evita suspendiendo solo después de conciliar y comparando cada día la lista de pagos con la de suspendidos.
- **¿Qué indicador muestra el costo oculto de cortar mal?**
  Respuesta: Las bajas después de un corte: clientes que, en vez de pagar y volver, se van con otro operador.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *Disconnect-Message* de RADIUS y en qué se diferencia del CoA que el capítulo usa para suspender?
   Pista: lee la introducción del [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176), enlazado abajo.
2. ¿Por qué un portal cautivo puede redirigir una página `http://` pero no una `https://` sin que el navegador muestre un error de seguridad?
   Pista: busca «portal cautivo HTTPS» y el [RFC 8910](https://www.rfc-editor.org/rfc/rfc8910).
3. ¿Cómo sabe el portal de corte quién es el cliente sin pedirle una contraseña?
   Pista: busca qué registra el *accounting* de RADIUS de cada sesión.
4. ¿Cómo se calcula el DSO a partir de las cuentas por cobrar y de lo facturado?
   Pista: busca «días de ventas pendientes de cobro fórmula».
5. ¿Qué es la provisión por deudas incobrables y cuándo da una empresa por perdida una factura?
   Pista: busca «provisión de cuentas incobrables» y «castigo de cartera».
6. ¿Qué aviso previo, qué plazo de reconexión y qué servicios protegidos fija la norma de tu país para suspender por falta de pago?
   Pista: busca en el sitio del regulador de telecomunicaciones o de la autoridad de protección al consumidor.

### Para saber más

- [RFC 5176: autorización dinámica en RADIUS, la base del CoA (IETF)](https://www.rfc-editor.org/rfc/rfc5176) · lectura
- [Portal cautivo (Wikipedia)](https://es.wikipedia.org/wiki/Portal_cautivo) · lectura
- [Morosidad: qué es y cómo se mide (Wikipedia)](https://es.wikipedia.org/wiki/Morosidad) · lectura
