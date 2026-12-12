---
titulo: "Cuando se corta la fibra: alarmas y monitoreo proactivo"
curso: "Cómo funciona un telco"
posicion: "Capítulo 45 de 49"
url: https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cuando se corta la fibra: alarmas y monitoreo proactivo

*La red avisa de sus fallas antes que los clientes, y leer bien esos avisos permite saber dónde está el corte, cuántos clientes afecta y avisarles antes de que llamen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html.

Son las tres de la madrugada. Un camión demasiado alto engancha un cable de **fibra óptica** (*optical fiber*, hilos de vidrio por donde viaja la luz) colgado entre dos postes y lo arranca. En ese mismo segundo, decenas de casas se quedan sin Internet. Casi todos duermen; nadie va a llamar hasta las siete.

La red, en cambio, sí se entera al instante. La **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central, nota que dejó de recibir luz de muchas **ONT** (*Optical Network Terminal*, terminal de red óptica), los equipos de las casas, a la vez y lo reporta. Si el operador lee bien esos avisos, a las tres y cinco ya sabe qué tramo se cortó, a qué clientes afecta y a qué distancia está el daño. A las siete, cuando los clientes despiertan, puede que la **cuadrilla** (*field crew*, el equipo de técnicos de calle) ya esté reparando y que cada uno tenga un mensaje en el celular. Este capítulo cuenta cómo se logra.

> **Imagínalo así.** Los detectores de humo conectados de un edificio. Si suena uno solo, alguien quemó una tostada en su apartamento. Si suenan todos los del tercer piso a la vez, el problema es del piso, y no tiene sentido tocar puerta por puerta: hay que ir al pasillo. Y si un detector avisa «me estoy quedando sin batería», no hay fuego: hay que cambiar la pila.

*Diagrama: **Dónde estamos.** Este capítulo vive en el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), la parte que vigila la red y gestiona sus fallas, y en la propia red, que genera las **alarmas** (*alarms*), los avisos automáticos de falla. Termina en los canales, cuando se avisa al cliente. En la **cadena de valor** (*value chain*, la secuencia de actividades con que el operador crea y entrega el servicio) es operación y soporte.* ([ver el diagrama](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html#45-diagrama-1))

## Último aliento (dying gasp) frente a pérdida de señal

En el capítulo 42 vimos que cuando una ONT deja de responder, la OLT anota la causa. Para el **monitoreo** (*monitoring*, la vigilancia continua de la red), esa causa es la primera gran bifurcación, porque separa dos mundos con soluciones muy distintas:

- **Último aliento** (*dying gasp*). La ONT detectó que se quedaba sin electricidad y, con la poca energía que le queda, mandó un último mensaje a la OLT: «me apago». La fibra está bien. Si es un solo cliente, alguien desenchufó el equipo. Si son muchos de la misma zona a la vez, se fue la luz en el barrio: hay que avisar, pero no hay nada que reparar en la fibra.
- **Pérdida de señal** (*LOS*, *loss of signal*). La OLT dejó de recibir la luz de la ONT, sin aviso previo. La ONT puede seguir encendida, pero no hay camino de vidrio entre las dos. Es la firma de un **corte de fibra**.

Hay otras alarmas que completan el cuadro: la ONT que recibe luz pero no logra entenderla (**pérdida de trama**, *loss of frame*), la que transmite cuando no le toca y molesta a sus vecinas, o la potencia que cruza un **umbral** (*threshold*, un valor límite fijado de antemano). Pero la pareja último aliento y pérdida de señal es la que responde la pregunta más urgente: **¿es electricidad o es fibra?**

*Diagrama: **Dos maneras de desaparecer.** A la izquierda, la ONT se queda sin energía y alcanza a mandar su último aliento: la OLT sabe que es un problema eléctrico. A la derecha, la fibra se corta: la luz deja de llegar y la OLT solo sabe que la perdió. Abajo, qué significa cada una si le pasa a un cliente o a muchos al mismo tiempo.* ([ver el diagrama](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html#45-diagrama-6))

## Correlacionar por puerto y por caja

Una alarma sola dice poco. Cincuenta alarmas juntas dicen mucho, si se ordenan bien. **Correlacionar** (*correlate*) es justamente eso: agrupar alarmas que tienen algo en común para encontrar la causa que comparten.

La clave está en la forma de la red. Como vimos en los capítulos 17 y 18, un **puerto PON** (*PON port*; **PON** es *Passive Optical Network*, red óptica pasiva) de la OLT alimenta una **fibra troncal** (*feeder fiber*); esa fibra llega a un **splitter primario** (divisor óptico de primer nivel) y se divide en **ramales** (*branches*); cada ramal llega a una **caja** (*distribution box*) en un poste o en una pared, con otro splitter, y de cada caja salen las **acometidas** (*drops*), el cable que entra a cada casa. Es un árbol.

Entonces, cuando caen varias ONT con pérdida de señal **en el mismo minuto**, la pregunta es: ¿cuál es el tramo más bajo del árbol que comparten todas?

- Si caen **todas las ONT de un puerto**, el problema está en lo que tienen todas en común: la troncal, entre la OLT y el splitter primario (o el propio puerto de la OLT).
- Si caen **todas las ONT de una caja** y las de las otras cajas siguen bien, el corte está en el ramal que llega a esa caja, o en su splitter.
- Si cae **una sola ONT**, el problema es su acometida, sus conectores o el equipo.

Para hacer esta cuenta, el sistema de monitoreo necesita saber de qué caja y de qué puerto cuelga cada cliente. Ese dato vive en el **inventario de red** (*network inventory*) y en el mapa (capítulo 37). Un inventario desactualizado es un monitoreo ciego: el sistema ve cincuenta alarmas sueltas en lugar de un corte.

*Diagrama: **Alarmas agrupadas por puerto y por caja.** El árbol de un puerto PON: la troncal, el splitter primario, cuatro cajas y sus clientes. En anaranjado, las ONT con pérdida de señal en el mismo minuto: todas las de la caja B y ninguna de las demás. El tramo más bajo que comparten es el ramal hacia la caja B, y ahí apunta la búsqueda.* ([ver el diagrama](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html#45-diagrama-5))

> **Laboratorio interactivo: Mapa de alarmas**
>
> Elige un escenario. Mira qué ONT se cayeron, a qué hora y por qué causa, y decide qué tramo falló: la troncal, el ramal a una caja, la acometida de un solo cliente o la energía del barrio.
>
> Se usa en la página: https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html#45-lab-2

## Ubicar el corte (OTDR)

La correlación dice **qué tramo** se cortó, pero un tramo puede medir varios kilómetros. Para saber **en qué punto exacto**, se usa un **OTDR** (*Optical Time-Domain Reflectometer*, reflectómetro óptico en el dominio del tiempo). El nombre asusta, pero la idea es la de un eco.

El OTDR se conecta a un extremo de la fibra y dispara pulsos de luz muy cortos. A medida que el pulso avanza, una pequeña parte de la luz rebota y vuelve. El equipo mide cuánta luz vuelve y cuánto tarda. Como sabe a qué velocidad viaja la luz en el vidrio, convierte el tiempo en distancia. Cada **empalme** (*splice*, la unión de dos fibras), cada **conector** (*connector*) y cada splitter deja una marca en la curva. Y donde la fibra está cortada aparece un **reflejo fuerte seguido de nada**: ahí se acaba el vidrio.

*Diagrama: **Lo que muestra un OTDR.** El eje horizontal es la distancia desde la central y el vertical, cuánta luz vuelve. La línea baja poco a poco porque la fibra pierde un poco de luz por kilómetro; los escalones son empalmes y el splitter, y el pico seguido de caída es el final de la fibra. Si la fibra debería medir 5,0 km y se acaba a los 3,2 km, el corte está a 3,2 km de la central.* ([ver el diagrama](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html#45-diagrama-7))

Con esa distancia, el técnico va al **mapa de la red**: «3,2 km por esta ruta» se traduce en un tramo concreto de calle, entre dos postes. Hay un detalle práctico: la fibra no va en línea recta. Tiene curvas, sube y baja por los postes y guarda **reservas** (*slack loops*), rollos de cable de sobra que se dejan para futuras reparaciones. Por eso los mapas bien hechos registran esas reservas: sin ellas, el punto calculado puede quedar a decenas de metros del real.

Muchos operadores ya no esperan a que un técnico llegue con el OTDR: instalan **monitoreo de fibra permanente** (*remote fiber monitoring*), equipos en la central que vigilan las troncales todo el tiempo y calculan la distancia al corte en cuanto ocurre.

### Práctica (en la terminal): Convierte tiempo en distancia, como un OTDR

El OTDR mide cuánto tarda en volver la luz. Puedes hacer algo parecido con `ping`, que mide cuánto tarda un paquete en ir hasta un servidor y volver. Usa `scanme.nmap.org`, un servidor de prueba público que está en California, Estados Unidos.

```
# Windows
ping -n 4 scanme.nmap.org

# macOS y Linux
ping -c 4 scanme.nmap.org
```

1. Anota el tiempo medio de ida y vuelta: en Windows es «Media» (*Average*); en macOS y Linux, el segundo número de `min/avg/max`.
2. Divídelo entre dos: es el tiempo de ida.
3. Multiplícalo por 200. La luz recorre unos 200 km por milisegundo dentro de la fibra, dos tercios de lo que recorre en el vacío. El resultado es el máximo de fibra que podría haber entre tú y el servidor.
4. Compara con la distancia en línea recta desde tu ciudad hasta California en un mapa.

**Qué observar:** el número suele salir bastante mayor que la distancia del mapa, porque la fibra no va en línea recta y cada equipo del camino suma un poco de demora. Es el mismo problema del OTDR con las curvas y las reservas del cable: el tiempo da la distancia **por el vidrio**, no por la calle. Desde una ciudad de Latinoamérica es normal ver entre 60 y 200 ms; el valor cambia según tu país y tu operador.

## Ticket masivo y lista de afectados

Con el corte identificado, empieza la gestión del **incidente** (*incident*). La regla de oro es que **un corte es un solo problema**, aunque afecte a cien clientes. Por eso se abre un **ticket masivo** (o ticket padre, *parent ticket*; un **ticket** es un caso registrado en el sistema): un solo caso que representa la falla, con su causa, su ubicación y su prioridad.

De ese ticket se desprende la **lista de afectados**: el sistema cruza el puerto y las cajas involucradas con el inventario y obtiene cada cliente que cuelga de ese tramo, incluidos los que todavía no notaron nada. Esa lista sirve para todo lo que sigue:

- El **centro de atención** (*contact center*) la ve en pantalla: cuando un afectado llama, su caso se **asocia** al ticket masivo en lugar de abrir uno nuevo, y el agente ya sabe qué decir.
- La respuesta automática del teléfono puede avisar del corte en la zona antes de que la persona hable con alguien.
- Se calcula el **impacto**: cuántos clientes, cuántos son empresas, cuántos tienen contratos con tiempos de reparación garantizados. Con eso se decide la prioridad.
- Al cerrar, se sabe exactamente a quién confirmar que el servicio volvió y, si corresponde, a quién compensar.

*Diagrama: **Del corte al cierre del incidente.** El tiempo corre hacia abajo. Las ONT pierden la luz; la OLT avisa al sistema de monitoreo; el monitoreo correlaciona y le pasa una sola falla al **NOC** (*Network Operations Center*, centro de operaciones de red); el NOC abre el ticket masivo, obtiene la lista de afectados, avisa a los clientes y despacha la cuadrilla. Cuando la fibra se repara, las ONT vuelven solas, el monitoreo lo confirma y el incidente se cierra con un último aviso. La franja de abajo es la variante eléctrica: si lo que llega son últimos alientos, la fibra está bien y no sale ninguna cuadrilla.* ([ver el diagrama](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html#45-diagrama-4))

## Avisar al cliente de forma proactiva

Avisar antes de que el cliente llame cambia por completo la experiencia de una falla. Quien recibe «Detectamos un corte de fibra en tu zona. Ya estamos trabajando. Estimamos restablecer el servicio a las 11:00» no necesita llamar, y no siente que tuvo que descubrir el problema por su cuenta.

Un buen aviso proactivo cumple algunas reglas:

- **Llega rápido**, idealmente antes de que el cliente note la falla o en los primeros minutos.
- **Llega por un canal que funciona sin el servicio caído**: un **SMS** (*Short Message Service*, servicio de mensajes cortos) o la app usando los datos móviles, no un correo que el cliente no puede abrir sin Internet.
- **Dice qué, dónde y hasta cuándo**, con una hora estimada realista. Prometer de menos y cumplir antes vale más que lo contrario.
- **Se actualiza** si la reparación se demora y **cierra** con un mensaje cuando el servicio vuelve.
- **No molesta a quien no está afectado**: por eso importa que la lista salga del inventario y no de una zona aproximada del mapa.

Y no todos los eventos merecen un aviso: el último aliento de una casa es un enchufe, no un incidente. Avisar de más enseña a ignorar los avisos.

### Práctica (en el navegador): Lee cómo avisa una empresa grande de sus incidentes

Muchas empresas de Internet publican una **página de estado** (*status page*) con sus fallas y cómo las fueron resolviendo. Abre el historial de [cloudflarestatus.com](https://www.cloudflarestatus.com/history) o de [githubstatus.com](https://www.githubstatus.com/history) y elige un incidente reciente.

1. Mira las etapas del incidente. Suelen ser *Investigating* (investigando), *Identified* (causa identificada), *Monitoring* (en observación) y *Resolved* (resuelto). Anota la hora de cada una.
2. Calcula cuánto tiempo pasó entre el primer aviso y el cierre.
3. Revisa cada actualización con las reglas de esta sección: ¿dice qué, dónde y hasta cuándo? ¿Se actualizó cuando hubo novedades? ¿Cerró con un mensaje claro?

**Qué observar:** un buen aviso es corto, dice a quién afecta y se actualiza aunque todavía no haya solución. Fíjate también en que la página de estado vive fuera del servicio que se cayó: es la misma idea del SMS que llega aunque la fibra de la casa esté cortada. Si quieres ver análisis posteriores completos, el blog de Cloudflare publica los suyos con la etiqueta [post-mortem](https://blog.cloudflare.com/tag/post-mortem/).

## Detectar la degradación antes de la caída

Los cortes por un camión o una excavadora son instantáneos. Pero muchas fallas avisan con semanas de anticipación: un conector que se ensucia, una fibra doblada que empeora con el calor, un empalme en el que entra humedad. En esos casos la potencia de luz que recibe la ONT **baja poco a poco**, mucho antes de que el cliente note nada.

La OLT y el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración, que administra a distancia los equipos de la casa) pueden reportar la potencia de cada ONT de forma periódica. Guardada en el tiempo, esa medición forma una **tendencia**, y la tendencia permite tres tipos de alerta:

- **Por umbral**: la potencia cruzó un valor de alerta, por ejemplo −25 **dBm** (*decibel-milliwatts*, decibelios referidos a un milivatio, la unidad de potencia óptica), aunque el servicio todavía funcione.
- **Por cambio**: la potencia bajó varios decibelios en pocos días, aunque todavía esté lejos del umbral. Suele delatar un golpe o una curva nueva.
- **Por grupo**: todas las ONT de una caja se degradan juntas. El problema no es de ningún cliente, sino de la caja o de su splitter.

Cada alerta así se convierte en una visita de **mantenimiento preventivo** (*preventive maintenance*), agendada en horario normal, en lugar de una reparación de urgencia con el cliente enojado. El desafío es calibrar: umbrales muy estrictos llenan la agenda de falsas alarmas; umbrales muy flojos avisan tarde.

> **Laboratorio interactivo: Tendencias de potencia óptica**
>
> Elige una ONT y mira su potencia durante 60 días. Mueve el umbral de alerta y activa la alerta por cambio brusco. ¿Con cuántos días de anticipación te enteras de que va a fallar? ¿Cuántas falsas alarmas genera tu umbral?
>
> Se usa en la página: https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html#45-lab-3

## Aprender de cada incidente

Cuando el servicio vuelve, el incidente no termina: falta entender qué pasó para que no vuelva a pasar, o para que la próxima vez se resuelva más rápido. Por eso los incidentes importantes se cierran con un **análisis posterior** (*postmortem*): una revisión sin buscar culpables que reconstruye la línea de tiempo y responde preguntas concretas.

- ¿Cuánto tardamos en **detectar** la falla, y quién se enteró primero, la red o un cliente?
- ¿Cuánto tardamos en **ubicarla** y en llegar? ¿El mapa y las reservas estaban bien documentados?
- ¿Cuánto tardamos en **repararla**? A ese tiempo, promediado entre incidentes, se le llama **tiempo medio de reparación** (*MTTR*, *Mean Time To Repair*).
- ¿A cuántos clientes avisamos antes de que llamaran?
- ¿Cuál fue la **causa raíz** (*root cause*) y qué cambiamos? Una ruta aérea que cruza una avenida con camiones altos se puede elevar o pasar por debajo de la calle. Un tramo que se corta seguido justifica un camino alternativo.

Con el tiempo, estos análisis convierten incidentes sueltos en decisiones de inversión: qué rutas reforzar, dónde poner monitoreo de fibra permanente, cuántas cuadrillas de guardia hacen falta de noche.

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región recibe, un martes a las 3:12, 41 alarmas de pérdida de señal en el mismo minuto, todas del mismo puerto PON de una OLT. El sistema de monitoreo las correlaciona: las cuatro cajas del puerto están afectadas, así que el problema está antes del splitter primario, en la troncal. Ninguna alarma es de último aliento: no es un apagón. El NOC abre un solo ticket masivo, la lista de afectados sale del inventario (41 clientes, dos de ellos empresas) y a las 3:20 sale un SMS con una hora estimada. La medición con OTDR desde la central ubica el corte a unos 2,7 km, y el mapa lo traduce a un cruce de avenida. La cuadrilla de guardia encuentra el cable arrancado por un camión, lo empalma y a las 6:40 las 41 ONT vuelven solas. A las 7:00, cuando la mayoría despierta, el servicio ya funciona y el mensaje de cierre está en su celular. El análisis posterior recomienda pasar ese cruce por debajo de la calle.

> **En la práctica.** Este capítulo explica los avisos masivos, los tiempos de reparación y por qué un incidente se cierra con un análisis. Si atiendes clientes, el ticket masivo te dice en segundos si quien llama está dentro de un corte conocido. Si trabajas en comunicación o experiencia del cliente, el aviso proactivo es tu mejor herramienta durante una falla. Y si decides inversiones, los análisis de incidentes te dicen dónde una ruta nueva o un monitor de fibra ahorran más de lo que cuestan.

### Pruébate

- **¿Qué diferencia hay entre una alarma de último aliento y una de pérdida de señal?**
  Respuesta: El último aliento es el aviso que manda la ONT al quedarse sin electricidad: es un problema de energía. La pérdida de señal significa que dejó de llegar luz sin aviso: suele ser un corte de fibra.
- **Caen con pérdida de señal todas las ONT de una caja, pero ninguna de las otras cajas del mismo puerto. ¿Dónde buscas?**
  Respuesta: En el ramal que llega a esa caja o en su splitter: es el tramo más bajo que comparten todas las afectadas.
- **¿Cómo sabe un OTDR a qué distancia está el corte?**
  Respuesta: Mide cuánto tarda en volver el reflejo del pulso de luz; como conoce la velocidad de la luz en la fibra, convierte ese tiempo en distancia.
- **¿Por qué se abre un solo ticket masivo en lugar de uno por cliente?**
  Respuesta: Porque es una sola falla: el ticket masivo concentra la causa y la reparación, y los reclamos de los afectados se asocian a él sin duplicar trabajo.
- **¿Por qué el aviso proactivo de un corte conviene mandarlo por SMS o por la app y no por correo?**
  Respuesta: Porque el cliente afectado no tiene Internet en su casa; el aviso debe llegar por un canal que funcione sin el servicio caído.
- **¿Qué permite la tendencia de potencia óptica?**
  Respuesta: Detectar fibras y conectores que se degradan semanas antes de la caída y repararlos con una visita preventiva, antes del reclamo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿De dónde saca la ONT la energía para mandar su último aliento si ya se quedó sin electricidad?
   Pista: busca «dying gasp ONT condensador».
2. ¿Cómo llegan las alarmas de la OLT al sistema de monitoreo? ¿Qué son las *traps* de SNMP y el *syslog*?
   Pista: busca «SNMP trap» y «syslog».
3. ¿Qué es el índice de refracción de una fibra y por qué hay que configurarlo bien en el OTDR? ¿Qué es la «zona muerta» (*dead zone*) de un OTDR?
4. ¿Por qué tiene sentido un umbral de alerta como −25 dBm? ¿Qué es la sensibilidad del receptor y qué potencia mínima admite una ONT GPON de clase B+?
   Pista: busca «presupuesto óptico GPON clase B+».
5. ¿Qué miden el MTBF y el MTTD, y cómo se combinan con el MTTR para calcular la disponibilidad de un servicio?
   Pista: busca «MTBF MTTR disponibilidad».

### Para saber más

- [Reflectómetro óptico en el dominio del tiempo (Wikipedia)](https://es.wikipedia.org/wiki/OTDR) · lectura
- [G.984.3: la capa de convergencia de GPON, donde se definen sus alarmas (UIT-T)](https://www.itu.int/rec/T-REC-G.984.3) · lectura
- [Gestión de incidentes y análisis posteriores (Atlassian)](https://www.atlassian.com/es/incident-management/postmortem) · lectura
