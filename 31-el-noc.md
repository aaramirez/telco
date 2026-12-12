---
titulo: "El NOC: monitoreo, alarmas e incidentes"
curso: "Cómo funciona un telco"
posicion: "Capítulo 31 de 49"
url: https://aaramirez.github.io/telco/31-el-noc.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El NOC: monitoreo, alarmas e incidentes

*El centro de operaciones de red (NOC) vigila la red las 24 horas, distingue una falla aislada de una masiva correlacionando alarmas y coordina la solución antes de que los clientes llamen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/31-el-noc.html.

Son las dos y diez de la madrugada. En una sala con pantallas grandes, una de ellas se pone roja: sesenta y cuatro equipos de clientes de un mismo barrio dejaron de responder en el mismo segundo. Nadie ha llamado todavía; la mayoría de esos clientes duerme. Cuando despierten, si todo sale bien, la fibra ya estará reparada.

Esa sala es el **NOC** (*Network Operations Center*, centro de operaciones de red). Este capítulo cuenta qué mira, cómo decide y cómo se organiza para que una falla se resuelva antes de convertirse en mil llamadas.

> **Imagínalo así.** La central de bomberos: recibe muchas llamadas, decide si es un incendio o varios, despacha las unidades y avisa a los vecinos. Si diez personas llaman por el humo del mismo edificio, no salen diez camiones: sale uno, bien equipado, y alguien avisa al resto de la cuadra que ya va en camino.

*Diagrama: **Dónde estamos.** El NOC vigila todos los equipos del operador, del equipo en la casa del cliente al centro de la red. Las alarmas que más mira son de las capas bajas: la luz que no llega (física), el equipo que no responde (enlace) y el camino que se cae (red).* ([ver el diagrama](https://aaramirez.github.io/telco/31-el-noc.html#31-diagrama-1))

## Qué hace un NOC

Un NOC es un equipo de personas, con turnos que cubren las 24 horas de los 365 días, más los sistemas que les muestran el estado de la red. Su trabajo se resume en cuatro verbos:

- **Vigilar.** Mirar alarmas, gráficos de tráfico y **tableros** (*dashboards*) de todos los equipos: las **OLT** (*Optical Line Terminal*, terminal de línea óptica), que atienden a las casas de una zona; los **switches** (conmutadores); el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), que reconoce a cada cliente; los **routers** (enrutadores); los servidores de **DNS** (*Domain Name System*, sistema de nombres de dominio) y **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios); los enlaces a Internet y, también, la energía de cada **nodo** (*node*), el local del operador donde viven los equipos.
- **Diagnosticar.** Cuando algo falla, entender qué es, dónde está y a cuántos clientes afecta.
- **Coordinar.** Abrir el incidente, llamar al especialista o a la **cuadrilla** (*field crew*, el equipo de técnicos de calle) correcta, avisar a atención al cliente y seguir el caso hasta el final.
- **Mejorar.** Revisar lo que pasó para que no se repita.

El NOC no arregla todo con sus propias manos. Muchas veces su valor está en **saber a quién llamar, con qué información y en qué orden**. Una cuadrilla que sale con la ubicación aproximada del corte llega en una hora; una que sale «a ver qué pasa en el barrio» puede tardar cuatro.

En operadores medianos el NOC suele ser también el **segundo nivel** (*second level*, o *tier 2*) de soporte técnico: recibe los casos que atención al cliente no pudo resolver por teléfono. En los grandes, hay además un centro dedicado a la seguridad, el **SOC** (*Security Operations Center*, centro de operaciones de seguridad), del que habla el capítulo 32.

## Alarmas, eventos y umbrales

Conviene separar tres palabras que se usan como si fueran lo mismo:

- Un **evento** (*event*) es cualquier cosa que un equipo informa: «se reinició el puerto 3», «el ventilador gira más rápido», «un cliente inició sesión». Una red mediana genera millones por día.
- Una **alarma** (*alarm*) es un evento que pide atención porque indica un problema: «la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo del operador en la casa) dejó de recibir luz», «el enlace a Internet está al 95 %».
- Un **umbral** (*threshold*) es la línea que convierte una medición en alarma: «avisar si la señal óptica cae por debajo de −27 **dBm** (*decibel-milliwatts*, decibelios referidos a un milivatio)» o «si la temperatura del nodo pasa de 35 °C».

Las alarmas llegan al NOC por los caminos del capítulo 27: avisos que los equipos mandan por su cuenta (**traps**, avisos de **SNMP**, *Simple Network Management Protocol*, protocolo simple de gestión de red, y registros de **syslog**, de *system log*, el diario de eventos de cada equipo), consultas periódicas del sistema de monitoreo y **telemetría** (*telemetry*), datos que el equipo manda solo, en tiempo real. Cada alarma trae una **severidad** (*severity*), en general crítica, mayor, menor o advertencia, y una **marca de tiempo** (*timestamp*).

Elegir los umbrales es un arte. Muy estrictos, y la pantalla se llena de alarmas que no importan hasta que nadie las mira; a eso se le llama **fatiga de alarmas** (*alarm fatigue*). Muy laxos, y el NOC se entera por los clientes. Por eso los buenos NOC revisan sus umbrales con frecuencia y eliminan sin piedad las alarmas que nunca llevan a una acción.

### Práctica (en la terminal): Arma un monitoreo casero con un umbral

Vas a hacer lo que hace un sistema de monitoreo: medir muchas veces y decidir cuándo una medición se convierte en alarma. Usarás `ping`, que mide cuánto tarda un paquete en ir a un servidor y volver.

```
# Windows
ping -n 30 www.wikipedia.org

# macOS y Linux
ping -c 30 www.wikipedia.org
```

1. Cada respuesta es un **evento**: anota el tiempo de cada una (aparece como `tiempo=` o `time=`, en milisegundos).
2. Al final, mira el mínimo, la media y el máximo. Fija un umbral: por ejemplo, la media más 50 ms.
3. Cuenta cuántas respuestas pasaron tu umbral y cuántas se perdieron (`Tiempo de espera agotado` o `Request timeout`). Esas serían tus alarmas.
4. Prueba un umbral muy estricto, como la media más 2 ms, y vuelve a contar.

**Qué observar:** con un umbral razonable casi no hay alarmas; con uno muy estricto, casi todas las respuestas «alarman» aunque nada esté mal. Es la fatiga de alarmas en miniatura. Los tiempos dependen de tu país y de tu conexión: lo que importa es la forma, no el número.

## Correlación: de muchas alarmas a una sola causa

Cuando se corta la fibra que alimenta un puerto de la OLT, no llega **una** alarma. Llegan decenas: cada ONT de ese puerto informa que perdió la luz, el BNG informa que se cayeron otras tantas **sesiones** (*sessions*), las conexiones abiertas de los clientes, el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), que gestiona los equipos de las casas, nota que esos equipos dejaron de reportarse y el sistema de monitoreo marca a cada cliente como desconectado. Si el NOC tratara cada alarma por separado, abriría sesenta **tickets** (casos registrados, se explican más abajo) para un solo corte.

La **correlación** (*correlation*) es el trabajo de agrupar esas alarmas y encontrar la **causa raíz** (*root cause*). Se apoya en tres pistas:

- **El tiempo.** Las alarmas que llegan en el mismo segundo probablemente tienen el mismo origen.
- **La topología** (*topology*), el mapa de cómo se conectan los equipos. Si todas las ONT afectadas cuelgan del mismo **splitter** (divisor óptico), el problema está en ese splitter o antes. Para eso hace falta un inventario que sepa qué equipo cuelga de cuál (capítulo 37).
- **El tipo de alarma.** No es lo mismo que la luz deje de llegar que el equipo avise que se queda sin energía, como se ve en la sección siguiente.

Los sistemas de monitoreo modernos hacen buena parte de esta correlación solos: muestran una alarma «madre» (corte en el puerto 1/1/3) y esconden debajo las alarmas «hijas» que provoca. Pero la decisión final sigue siendo de una persona que conoce la red.

*Diagrama: **De muchas alarmas a una sola causa.** A la izquierda, lo que llega al NOC en el mismo minuto: alarmas de pérdida de luz de las ONT, sesiones caídas en el BNG y equipos que dejaron de reportar al ACS. Todas tienen algo en común: cuelgan del mismo puerto de la OLT. A la derecha, la causa que explica todo a la vez: un corte en la fibra que sale de ese puerto, antes del primer splitter.* ([ver el diagrama](https://aaramirez.github.io/telco/31-el-noc.html#31-diagrama-5))

> **Laboratorio interactivo: Sala del NOC**
>
> Elige un escenario y mira llegar las alarmas. Agrúpalas por puerto para ver el patrón y decide qué está pasando y qué hacer. Ojo con el tipo de alarma: no es lo mismo «perdí la luz» que «me quedo sin energía».
>

>
> ¿Qué está pasando?
>
> Se usa en la página: https://aaramirez.github.io/telco/31-el-noc.html#31-lab-2

## Corte de energía o corte de fibra

Cuando un barrio entero queda sin servicio, hay dos sospechosos habituales: se cortó la **fibra** o se cortó la **electricidad**. Distinguirlos cambia por completo la respuesta.

La clave está en una señal que las ONT saben dar. Cuando una ONT se queda sin electricidad, en los pocos milisegundos que le dura la energía de sus condensadores alcanza a mandar un último mensaje a la OLT: «me estoy apagando». Se llama **dying gasp**, literalmente «el último aliento». En cambio, si se corta la fibra, la ONT sigue encendida pero deja de recibir luz; no puede avisar nada, y es la OLT la que nota su silencio y levanta una alarma de **pérdida de señal** (**LOS**, *Loss of Signal*).

*Diagrama: **Último aliento o silencio: cómo llega cada alarma.** El tiempo corre hacia abajo. Arriba, la ONT se queda sin electricidad: alcanza a mandar su dying gasp a la OLT, la OLT lo informa al monitoreo y el NOC lee «sin energía». Abajo, se corta la fibra: la ONT sigue encendida pero su aviso ya no llega, la OLT nota el silencio y levanta un LOS, y el NOC lee «sin luz». En el primer caso habla la ONT; en el segundo, solo la OLT.* ([ver el diagrama](https://aaramirez.github.io/telco/31-el-noc.html#31-diagrama-7))

Con esas dos señales, el NOC razona así:

- **Muchas ONT con dying gasp** en la misma zona y a la misma hora: es un corte de electricidad del barrio. No hay que mandar cuadrilla de fibra; hay que esperar que vuelva la energía, avisar a los clientes y vigilar que las ONT regresen.
- **Muchas ONT con LOS** en el mismo puerto o splitter: es la fibra. Hay que despachar una cuadrilla al tramo común.
- **Una sola ONT con LOS**: probablemente un problema en la **acometida** (*drop*), el tramo de fibra que entra a la casa, de ese cliente o en su conector. Es un ticket individual.
- **Una sola ONT con dying gasp**: el cliente desenchufó el equipo o se cortó la luz en su casa. Muchas veces se resuelve con una pregunta por teléfono.

Hay un tercer caso que el NOC vigila de cerca: la falla de energía **en el propio nodo** del operador, donde vive la OLT. Ese nodo tiene baterías y, a veces, un generador (capítulo 15). La alarma de «nodo funcionando con baterías» le da al NOC un reloj: el tiempo que duran las baterías antes de que se caigan todos los clientes del nodo.

*Diagrama: **Energía o fibra: cómo se distinguen.** Cada fila es una situación típica y las columnas muestran qué alarma llega, a cuántos clientes afecta, qué significa y qué hace el NOC. La diferencia clave está en la primera columna: el «último aliento» de la ONT apunta a la electricidad; la pérdida de luz, a la fibra.* ([ver el diagrama](https://aaramirez.github.io/telco/31-el-noc.html#31-diagrama-6))

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región recibe una noche, en menos de un minuto, alarmas de decenas de ONT de un mismo puerto **PON** (*Passive Optical Network*, red óptica pasiva). La consola de la OLT muestra que todas informaron dying gasp antes de desconectarse, y el mapa indica que están en tres manzanas contiguas. Media hora antes, otra ONT de la misma zona había avisado lo mismo y volvió en diez segundos: un parpadeo de la red eléctrica. El NOC no despacha cuadrilla. Registra un incidente masivo por corte de energía, pone un mensaje en la central telefónica para esa zona y vigila. A los cuarenta minutos las ONT vuelven solas. La semana siguiente, en el mismo puerto, las alarmas son de LOS y no hay dying gasp: esta vez la fibra se cortó por una obra. La cuadrilla sale en minutos hacia el tramo entre la central y el primer splitter, que el inventario señala como el único tramo común.

## Gestión de incidentes y escalamiento

Un **incidente** (*incident*) es cualquier interrupción o degradación del servicio que hay que resolver. Para que nada quede en el aire, cada incidente sigue un ciclo con pasos conocidos, inspirado en buenas prácticas como **ITIL** (*Information Technology Infrastructure Library*, biblioteca de infraestructura de tecnologías de la información), un marco de buenas prácticas de gestión de servicios:

1. **Detectar.** Llega una alarma o una llamada.
2. **Registrar.** Se abre un **ticket**: un expediente con número, hora, descripción, clientes afectados y quién lo tiene.
3. **Clasificar y priorizar.** No es lo mismo un cliente sin **Wi-Fi**, la red inalámbrica de su casa, que un barrio sin servicio. La prioridad combina **impacto** (*impact*: a cuántos afecta) y **urgencia** (*urgency*: qué tan rápido empeora).
4. **Diagnosticar.** Se buscan las pruebas: la señal óptica, la sesión en el BNG, las alarmas de los vecinos.
5. **Resolver.** Se arregla, a distancia o en terreno.
6. **Cerrar.** Se confirma con el cliente o con los datos que el servicio volvió, y se anota la causa.

El **escalamiento** (*escalation*) es pasar el caso al nivel siguiente cuando el actual no puede resolverlo o se acaba el tiempo. Hay dos tipos: el **funcional**, que pasa el caso a alguien que sabe más (de atención al NOC, del NOC al especialista de **core**, el núcleo de la red, del especialista al fabricante), y el **jerárquico**, que avisa a jefaturas cuando el incidente es grande o lleva mucho tiempo abierto.

Los tiempos de cada paso se comprometen en **acuerdos de nivel de servicio** (**SLA**, *Service Level Agreements*): por ejemplo, responder un incidente crítico en quince minutos y restablecer el servicio en cuatro horas. Los clientes empresariales suelen tener esos tiempos por contrato.

*Diagrama: **El ciclo de un incidente individual.** Un cliente llama porque no tiene servicio. Atención abre el ticket y hace las pruebas básicas; si no alcanza, lo escala al NOC, que revisa la señal y la sesión a distancia y, si hace falta, agenda un técnico. Al final, el servicio se confirma con el cliente y el ticket se cierra con su causa anotada.* ([ver el diagrama](https://aaramirez.github.io/telco/31-el-noc.html#31-diagrama-4))

Cuando el incidente es **masivo**, el ciclo cambia: se abre un **ticket maestro** (*master ticket*) para la causa raíz y los reclamos de los clientes afectados se cuelgan de él en vez de investigarse uno por uno. Así, cuando la fibra se repara y el ticket maestro se cierra, todos los reclamos asociados se cierran juntos.

*Diagrama: **Un incidente masivo de principio a fin.** Las alarmas de un puerto completo llegan al NOC, que las correlaciona y abre un ticket maestro. En paralelo avisa a atención al cliente, pone un mensaje en la central telefónica y notifica a los clientes afectados, mientras despacha la cuadrilla al tramo común. Cuando la fibra se repara, las ONT vuelven, las alarmas se limpian solas y se avisa a todos que el servicio se restableció.* ([ver el diagrama](https://aaramirez.github.io/telco/31-el-noc.html#31-diagrama-3))

## Comunicar al cliente de forma proactiva

Un cliente sin servicio tiene dos problemas: no tiene Internet y no sabe por qué. El NOC no puede resolver el primero en un minuto, pero sí el segundo. Eso es la **comunicación proactiva** (*proactive communication*): avisar antes de que el cliente pregunte.

Funciona en varios frentes a la vez:

- **Atención al cliente sabe primero.** El ticket maestro aparece en la pantalla del agente. Cuando entra la llamada, el agente ve que el cliente está en la zona afectada y no le pide reiniciar el router: le dice qué pasó y cuándo se estima la solución.
- **La central telefónica avisa sola.** Un mensaje grabado para la zona afectada responde a la mayoría antes de llegar a un agente.
- **Mensajes directos.** Un **SMS** (*Short Message Service*, servicio de mensajes cortos), un correo o una notificación en la app a los clientes afectados.
- **Aviso de cierre.** Cuando el servicio vuelve, otro mensaje lo confirma.

El efecto se nota en los números: menos llamadas, menos visitas técnicas innecesarias y clientes que, aunque estén molestos por la falla, valoran que se les haya avisado. La regla de oro es **no prometer lo que no se sabe**: si la hora de solución es incierta, se dice, y se actualiza.

### Práctica (en el navegador): Lee cómo informa sus incidentes un servicio grande

Muchas empresas publican una **página de estado** (*status page*): una web pública donde informan sus fallas mientras ocurren. Abre el historial de dos de ellas: [GitHub Status](https://www.githubstatus.com/history) y [Cloudflare Status](https://www.cloudflarestatus.com/history).

1. Entra a un incidente reciente y lee sus actualizaciones de abajo hacia arriba. Suelen pasar por *Investigating* (investigando), *Identified* (causa identificada), *Monitoring* (vigilando la solución) y *Resolved* (resuelto).
2. Mira la hora de cada actualización: ¿cada cuánto informan, aunque no haya novedades?
3. Fíjate si dicen a quién afecta (qué servicio, qué región) y si prometen una hora de solución.

**Qué observar:** es comunicación proactiva por escrito: avisar pronto aunque la causa todavía no se sepa, actualizar seguido y cerrar con un mensaje de servicio restablecido. Casi nunca prometen una hora exacta, justamente para no prometer lo que no se sabe. Estas páginas también se pueden leer como datos, para que otros sistemas reaccionen solos: mira [el resumen](https://www.githubstatus.com/api/v2/summary.json) de la primera, escrito en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto con campos con nombre pensado para que lo lean los programas.

## Mantenimiento planificado y ventanas

No toda interrupción es una falla. A veces el operador **necesita** cortar el servicio: actualizar el software de una OLT, cambiar una tarjeta, mover una fibra para una obra vial. Para eso existen las **ventanas de mantenimiento** (*maintenance windows*): horarios acordados, casi siempre de madrugada, en los que se permite hacer cambios con impacto.

Un mantenimiento bien hecho se parece al cambio masivo del capítulo 30:

- Se **planifica y aprueba** con anticipación, con su plan de **vuelta atrás** (*rollback*).
- Se **avisa** a los clientes afectados, sobre todo a los empresariales, con días de anticipación.
- Durante la ventana, el NOC **silencia** las alarmas esperadas de esos equipos para que no tapen otras, y vigila que todo vuelva al terminar.
- Si algo se complica, se aplica la vuelta atrás antes de que termine la ventana.

Junto con el mantenimiento planificado está el **preventivo** (*preventive maintenance*): limpiar filtros de aire, probar baterías y generadores, revisar el estado de la fibra antes de que falle. Cada hora invertida en prevenir ahorra varias de incidente.

> **En la práctica.** Cuando un cliente llama y el agente ya sabe que «hay una falla en su zona», es porque el NOC correlacionó alarmas y abrió un ticket maestro antes de esa llamada. Si trabajas en atención, revisar primero los incidentes masivos activos evita pedir reinicios inútiles y abrir tickets duplicados. Si trabajas en ventas o en el área comercial, los avisos de mantenimiento son la oportunidad de anticipar a un cliente empresarial lo que va a pasar, en vez de explicarlo después.

### Pruébate

- **¿Qué diferencia hay entre un evento y una alarma?**
  Respuesta: Un evento es cualquier cosa que un equipo informa; una alarma es un evento que indica un problema y pide atención.
- **¿Por qué un corte de fibra genera decenas de alarmas si la causa es una sola?**
  Respuesta: Porque cada equipo afectado avisa por su cuenta: cada ONT, el BNG por sus sesiones y el ACS por los equipos que dejan de reportar. La correlación las agrupa en una sola causa.
- **Muchas ONT del mismo barrio enviaron dying gasp antes de desconectarse. ¿Qué es lo más probable?**
  Respuesta: Un corte de electricidad en la zona: el dying gasp es el último aviso de una ONT que se queda sin energía. No hace falta una cuadrilla de fibra.
- **¿Para qué sirve un ticket maestro?**
  Respuesta: Para agrupar todos los reclamos causados por una misma falla masiva, investigarla una sola vez y cerrar todos los reclamos juntos cuando se resuelve.
- **¿Qué es la comunicación proactiva?**
  Respuesta: Avisar a los clientes afectados, y a atención al cliente, antes de que llamen: qué pasó, qué se está haciendo y cuándo se estima la solución.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué −27 dBm es un umbral típico para la luz que recibe una ONT y qué rango de potencia se considera normal en una red PON?
   Pista: busca «potencia de recepción GPON clase B+».
2. En SNMP, ¿qué son una **MIB** (*Management Information Base*, base de información de gestión) y un **OID** (*Object Identifier*, identificador de objeto), y cómo sabe el sistema de monitoreo qué significa cada trap?
3. ¿Cómo se convierte una matriz de impacto y urgencia en prioridades P1 a P4 y qué tiempos de respuesta suele tener cada una?
4. ¿Qué es un **post mortem sin culpables** (*blameless postmortem*) y qué preguntas responde?
   Pista: el libro de SRE de Google le dedica un capítulo.
5. ¿Qué miden el **MTTR** (*Mean Time To Repair*, tiempo medio de reparación) y el **MTBF** (*Mean Time Between Failures*, tiempo medio entre fallas), y qué dicen del trabajo de un NOC?
6. ¿Cómo se calcula cuántas horas aguantan las baterías de un nodo cuando se corta la energía?
   Pista: busca «autonomía de baterías» y «amperios hora».

### Para saber más

- [NMS: la gestión de red, el curso que lo lleva a fondo](https://aaramirez.github.io/nms/temario.html) · curso
- [Gestión de incidentes (Atlassian)](https://www.atlassian.com/es/incident-management) · lectura
- [¿Qué es un centro de operaciones de red? (IBM)](https://www.ibm.com/es-es/think/topics/network-operations-center) · lectura
- [Managing incidents, del libro de SRE de Google (en inglés)](https://sre.google/sre-book/managing-incidents/) · lectura
