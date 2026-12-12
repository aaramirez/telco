---
titulo: "OSS: del pedido al servicio funcionando"
curso: "Cómo funciona un telco"
posicion: "Capítulo 36 de 49"
url: https://aaramirez.github.io/telco/36-oss.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# OSS: del pedido al servicio funcionando

*Los sistemas de operación convierten una venta en un servicio funcionando y lo mantienen vivo: saben qué hay en la red (inventario), lo configuran (aprovisionamiento), mandan a las cuadrillas (fuerza de trabajo) y vigilan fallas y rendimiento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/36-oss.html.

El capítulo 34 terminó con una **orden de venta** (*sales order*): «alta del Plan Hogar 600 en tal dirección». Para el **BSS** (*Business Support Systems*, sistemas de soporte al negocio), que vende y cobra, ese es el final de un trabajo. Para la operación es el principio de otro: ¿hay fibra en esa calle?, ¿queda un puerto libre en la caja del poste?, ¿qué técnico puede ir y cuándo?, ¿qué hay que configurar en la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las casas de una zona; en el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el que reconoce al cliente y le da salida a Internet, y en la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de la casa, para que el cliente navegue a 600 megas (megabits por segundo, *Mbps*)? Y, una vez funcionando, ¿cómo nos enteramos si deja de funcionar?

Las respuestas las dan los **sistemas de soporte a la operación**, que la industria llama **OSS** (*Operations Support Systems*). Este capítulo recorre sus piezas en el orden en que actúan sobre un cliente nuevo: inventario (*inventory*), factibilidad (*feasibility*), aprovisionamiento (*provisioning*), órdenes de trabajo (*work orders*) y la app del técnico; y después las que cuidan el servicio todos los días: fallas (*faults*), rendimiento (*performance*) y **AAA** (*Authentication, Authorization and Accounting*, autenticación, autorización y registro de uso).

> **Imagínalo así.** La logística de una mudanza: primero hay que saber qué camiones y cuántas cajas hay disponibles; después, si el camión entra en la calle del destino; luego asignar un equipo, programar el día y darle a cada persona su lista de tareas. Y si algo se rompe en el camino, alguien tiene que enterarse rápido y resolverlo.

*Diagrama: **Dónde estamos.** En el mapa de sistemas, este capítulo enciende la capa OSS, entre la integración que trae las órdenes del negocio y la red que las ejecuta. En la cadena de valor cubre los eslabones que van de la cobertura a la operación diaria: saber dónde se puede vender, ordenar, agendar, instalar, activar y mantener.* ([ver el diagrama](https://aaramirez.github.io/telco/36-oss.html#36-diagrama-1))

## Inventario físico y lógico

El **inventario de red** es la memoria del operador: qué equipos y qué cables tiene, dónde están, cómo se conectan y qué cliente usa cada cosa. Sin inventario no se puede vender con certeza, ni configurar sin pisar a otro cliente, ni saber a quién afecta una falla.

Se divide en dos mitades que deben estar amarradas entre sí:

- El **inventario físico** (*physical inventory*): lo que se puede tocar. Las OLT y sus tarjetas (*cards*) y puertos, los cables de fibra, las **cajas de empalme** (*splice closures*), donde se unen los tramos de fibra, los **splitters** (divisores ópticos), que reparten la luz de una fibra entre varias, las cajas terminales en los postes (las **CTO**, cajas de terminación óptica, en inglés *fiber access terminal*, donde se conecta la **acometida**, en inglés *drop*, el cable que llega a cada casa) y las ONT instaladas.
- El **inventario lógico** (*logical inventory*): lo que se configura. Los perfiles de velocidad, las **VLAN** (*Virtual LAN*, red local virtual), que separan el tráfico por servicio, las **direcciones IP** (*Internet Protocol address*, dirección del protocolo de Internet), el número que identifica a cada equipo en la red, los identificadores de cada ONT en su puerto **PON** (*Passive Optical Network*, red óptica pasiva), el puerto de la OLT del que cuelgan las ONT de una zona, y las sesiones de cada cliente.

Lo valioso es la conexión entre las dos mitades. El cliente de la calle Los Olivos 120 tiene una ONT con tal número de serie, conectada al puerto 5 de la caja CTO-14, que cuelga de un splitter alimentado por el puerto PON 3 de la tarjeta 2 de la OLT de la central norte; en ese puerto lógico tiene el identificador 17, el perfil de 600 megas y la VLAN residencial. Con esa cadena, cualquier pregunta tiene respuesta.

*Diagrama: **Inventario lógico y físico, conectados.** Arriba, la cadena física de un cliente: OLT, tarjeta y puerto PON, fibra troncal, splitter, caja CTO y su puerto, acometida y ONT. Abajo, lo que la red tiene configurado para ese mismo cliente: identificador en el puerto PON, perfil de velocidad, VLAN y sesión con su dirección IP. Las líneas punteadas son los amarres que el inventario guarda entre una mitad y la otra; sin ellos, cada mitad responde solo la mitad de las preguntas.* ([ver el diagrama](https://aaramirez.github.io/telco/36-oss.html#36-diagrama-5))

El capítulo 37 muestra cómo se dibuja la parte física sobre un mapa. Aquí basta con la idea: el inventario es una **fuente de verdad** (*source of truth*) que muchos sistemas consultan, y su valor depende de que esté al día.

### Práctica (en el navegador): Recorre un inventario de red de verdad

**NetBox** es una herramienta de **código abierto** (*open source*, con el código publicado y libre de usar) muy usada para documentar redes, y tiene una demo pública con datos inventados que se reinicia cada noche. Abre [demo.netbox.dev](https://demo.netbox.dev/plugins/demo/login/) y pulsa *Create & Sign In* sin llenar nada: crea un usuario de prueba al azar, sin pedir correo.

1. En el menú, entra a *Devices* (dispositivos) y abre el **router** (enrutador, el equipo que dirige el tráfico entre redes) `dmi01-akron-rtr01`, o cualquier otro que termine en `rtr01`. Mira su sitio (*Site*), su **armario de equipos** (*rack*) y su posición en él.
2. Abre la pestaña *Interfaces*: para cada puerto, mira si tiene un cable conectado y hacia qué equipo y qué puerto va.
3. Ahora entra a *IPAM* (*IP Address Management*, gestión de direcciones IP) y luego a *IP Addresses* y a *VLANs*: es la mitad lógica del mismo inventario.

**Qué observar:** el mismo sistema guarda lo físico (sitios, armarios, equipos, cables) y lo lógico (direcciones IP, VLAN), y los amarra: desde un puerto llegas al cable, al equipo del otro lado y a su configuración. La demo es de una red de oficinas, no de una red FTTH, pero la idea es la misma que la del cliente de Los Olivos 120. Es un espacio de prueba: mira sin miedo, nada de lo que veas es real.

## Factibilidad y cobertura

Antes de vender, alguien tiene que contestar una pregunta simple: **¿se puede instalar en esta dirección?** Eso es la **factibilidad** (o viabilidad técnica). La **cobertura** (*coverage*) es la versión general, el mapa de las zonas donde llega la red; la factibilidad es la respuesta para una casa concreta.

Para que una dirección sea factible en fibra hacen falta tres cosas:

1. Que haya una **caja terminal** cerca: la acometida, el cable que va del poste a la casa, tiene un largo máximo razonable (el valor depende de cada operador y del tipo de cable).
2. Que esa caja tenga un **puerto libre**. Una caja con todos sus puertos ocupados no sirve, aunque esté en la puerta de la casa.
3. Que la cadena hacia atrás tenga capacidad: un splitter con salidas disponibles y un puerto PON que no esté saturado.

Ahí está la explicación de una queja frecuente: «la fibra pasa por mi puerta y me dicen que no hay cobertura». La fibra que pasa puede ser un cable **troncal** (*feeder*), el cable principal que lleva la fibra hacia los splitters, sin cajas en esa cuadra, o la caja más cercana puede estar llena. Hasta que alguien amplíe la red, no hay dónde conectar.

> **Laboratorio interactivo: ¿Hay puerto libre?**
>
> Elige una dirección en el mapa del barrio. El sistema busca la caja terminal más cercana dentro de la distancia máxima de acometida y te dice si hay puerto libre. Cambia la distancia máxima y reserva puertos para ver cómo se llena una zona.
>
> Mapa de ejemplo: un cuadro de la cuadrícula equivale a unos 100 metros. Las cajas en naranja están llenas. La línea gruesa naranja es el cable troncal: pasa cerca de varias casas, pero solo se puede conectar a un cliente en una caja terminal.
>
> Se usa en la página: https://aaramirez.github.io/telco/36-oss.html#36-lab-2

## Aprovisionamiento de servicios

**Aprovisionar** es configurar la red para que el servicio vendido funcione. En la fibra, un alta típica toca varios sistemas, en orden:

1. **Reservar los recursos** en el inventario: el puerto de la caja, el puerto PON, la dirección IP si es fija.
2. **Dar de alta la ONT en la OLT**: registrar su número de serie en el puerto PON y darle un identificador.
3. **Aplicar el perfil de servicio**: la velocidad contratada, las VLAN y, si corresponde, la voz y la televisión.
4. **Habilitar al suscriptor** (*subscriber*) **en RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), el sistema que autoriza la sesión y le dice al BNG qué velocidad aplicar (capítulo 20).
5. **Configurar el equipo de la casa** a través del **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), que configura la ONT a distancia: la red **Wi-Fi** (el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11), la clave y el **firmware**, el software interno del equipo (capítulo 28).
6. **Confirmar**: comprobar que la ONT está en línea, que la sesión se abrió, y avisar al BSS que la orden está completa para que empiece la facturación.

*Diagrama: **Del pedido al servicio activo.** El tiempo corre hacia abajo. La orden llega del BSS; el OSS reserva recursos en el inventario; cuando el técnico conecta la ONT, el gestor de la OLT la da de alta y le aplica el perfil; RADIUS habilita al suscriptor; el ACS configura el Wi-Fi; la ONT abre su sesión y el OSS confirma al BSS que el servicio está activo. A la derecha, las fases: reserva, activación en la red y confirmación. Dos nombres de la figura: la OLT configura la ONT por **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU; ONU es otro nombre de la ONT), un canal de gestión que viaja por la misma fibra, y el ACS le habla por **TR-069** (*Technical Report 069*, informe técnico 069), la norma del Broadband Forum para configurar a distancia los equipos de la casa.* ([ver el diagrama](https://aaramirez.github.io/telco/36-oss.html#36-diagrama-4))

Hacer todo esto a mano, comando por comando, es lento y propenso a errores: basta un perfil equivocado para que el cliente navegue a la velocidad de otro plan. Por eso los operadores automatizan el aprovisionamiento, y en los más grandes lo coordina un **orquestador** (*orchestrator*), el traductor entre el negocio y la red que explica el capítulo 38. Cuando todo está automatizado y la ONT se activa sola al conectarla, se habla de **aprovisionamiento sin intervención** (*zero-touch*), que el capítulo 40 recorre de punta a punta.

## Gestión de órdenes de trabajo y cuadrillas

Muchas órdenes necesitan manos en la calle: instalar, reparar, trasladar, retirar un equipo. Cada una se convierte en una **orden de trabajo**, y el sistema de **gestión de la fuerza de trabajo** (*workforce management*) decide quién la hace y cuándo.

No es una decisión trivial. El sistema cruza la zona de la orden, la habilidad que requiere (no es lo mismo instalar una casa que **empalmar** (*splice*), es decir, unir por fusión, un cable troncal), los materiales que hacen falta, la agenda del cliente y la ubicación de cada **cuadrilla** (*field crew*), el equipo de técnicos que sale a la calle, para armar rutas que no crucen la ciudad de punta a punta. De ese cálculo salen las fechas que ventas le promete al cliente.

*Diagrama: **La vida de una orden de trabajo.** De izquierda a derecha: se crea a partir de la orden comercial, se agenda con el cliente, se asigna a una cuadrilla, el técnico va en camino, trabaja en sitio y cierra con evidencia. Debajo de cada etapa, qué sistema actúa y qué dato deja; mientras el técnico va en camino, la app usa el **GPS** (*Global Positioning System*, sistema de posicionamiento global) del celular para estimar la hora de llegada. Las flechas hacia abajo muestran las salidas que no son el camino feliz (*happy path*, el recorrido sin tropiezos): el cliente no estaba, falta material o el puerto reservado está ocupado.* ([ver el diagrama](https://aaramirez.github.io/telco/36-oss.html#36-diagrama-3))

Las órdenes que no se completan en la primera visita son caras: otra visita, otra cita con el cliente y una fecha de activación que se aleja. Sus causas más comunes son que el cliente no estaba, que faltaba material o que el inventario estaba desactualizado y el puerto «libre» en el sistema estaba ocupado en la calle.

*Diagrama: **Una orden de trabajo, mensaje por mensaje.** El tiempo corre hacia abajo y cada flecha es un mensaje entre sistemas o personas. El BSS crea la orden (①); el sistema de fuerza de trabajo acuerda la cita con el cliente (②③), elige la cuadrilla y la ruta (④) y manda la agenda a la app del técnico (⑤). La app avisa al cliente que el técnico va en camino (⑥), el técnico instala y mide la luz (⑦), y al cerrar envía al inventario lo que realmente hizo (⑧), cierra la orden con la firma del cliente (⑨) y el BSS se entera de que el trabajo terminó (⑩). A la derecha, las cinco fases: creación, agenda, asignación, en campo y cierre.* ([ver el diagrama](https://aaramirez.github.io/telco/36-oss.html#36-diagrama-8))

## La app del técnico en campo

El técnico es la punta del OSS. Su herramienta es una **app en el celular** que reemplazó a las órdenes en papel: le muestra la agenda del día con la ruta, los datos del cliente, el puerto reservado en la caja y cómo llegar a ella, y la lista de pasos de la instalación.

La app también recoge información de vuelta, y eso es tan importante como lo primero. Al terminar, el técnico registra:

- El **número de serie** de la ONT instalada, a menudo escaneando el código de barras.
- La **potencia óptica** (*optical power*), la cantidad de luz que llega, medida en la **roseta** (*optical wall outlet*, la caja de pared donde termina la fibra dentro de la casa) o leída de la ONT, para dejar constancia de que la luz llega bien.
- El **puerto realmente usado** en la caja, por si no fue el reservado.
- **Fotos** de la caja, de la acometida y del equipo instalado.
- La **firma** o la conformidad del cliente.

Con esos datos la orden se cierra sola, el inventario se actualiza y el aprovisionamiento puede terminar. Cuando la app permite activar el servicio en sitio, el técnico se va sabiendo que el cliente ya navega.

## Gestión de fallas

Una vez funcionando, el servicio puede dejar de funcionar. La **gestión de fallas** (*fault management*) recibe las alarmas de todos los equipos de la red (una ONT que perdió la luz, un puerto PON caído, una OLT sin energía), las ordena y decide qué merece atención.

Su trabajo más valioso es la **correlación** (*correlation*). Si se corta una fibra troncal, se apagan a la vez decenas de ONT, y cada una manda su alarma. Mostrarlas como cuarenta problemas distintos sería un caos. El sistema de fallas reconoce que todas cuelgan del mismo puerto PON y del mismo tramo de fibra, y las agrupa en **un solo incidente** (*incident*), con la causa probable y la lista de clientes afectados.

*Diagrama: **Correlación de alarmas.** A la izquierda, lo que llega del gestor de la OLT en un minuto: muchas alarmas de pérdida de señal (**LOS**, *Loss of Signal*) de ONT distintas. En el centro, el sistema de fallas las cruza con el inventario y ve que todas comparten el mismo splitter y el mismo puerto PON. A la derecha, el resultado: un incidente con su causa probable, los clientes afectados y el aviso a atención al cliente antes de que empiecen las llamadas.* ([ver el diagrama](https://aaramirez.github.io/telco/36-oss.html#36-diagrama-6))

Ese incidente viaja al **NOC** (*Network Operations Center*, centro de operaciones de red, capítulo 31) para que despache una cuadrilla, y a atención al cliente, para que el **bot** (programa que conversa de forma automática) y los agentes respondan «hay una falla en tu zona, estimamos resolverla a tal hora» sin abrir cuarenta **tickets** (casos de atención). Otra vez, la correlación solo funciona si el inventario sabe qué ONT cuelga de qué splitter.

*Diagrama: **La correlación, mensaje por mensaje.** El tiempo corre hacia abajo. Llegan cuarenta alarmas LOS casi a la vez (①). El sistema de fallas le pregunta al inventario de qué cuelgan esas ONT (②③) y comprueba con el gestor de la OLT que las de otros splitters siguen en línea (④⑤). Con eso arma un solo incidente con su causa probable (⑥) y avisa a la vez al NOC, para que mande una cuadrilla (⑦), y a atención al cliente, con la lista de afectados (⑧). Cuando la fibra se repara, las ONT vuelven y el incidente se cierra (⑨⑩). A la derecha, las fases: alarmas, cruce, incidente, avisos y cierre.* ([ver el diagrama](https://aaramirez.github.io/telco/36-oss.html#36-diagrama-9))

## Gestión de rendimiento y capacidad

No todas las fallas son cortes. A veces el servicio funciona, pero mal: el puerto PON va lleno en la **hora pico** (*peak hour*), cuando más clientes navegan, el enlace de salida a Internet se satura de noche, la luz que llega a una ONT se va debilitando mes a mes. La **gestión de rendimiento** (*performance management*) recoge mediciones periódicas de toda la red (tráfico, ocupación, errores, potencia óptica, **latencia** (*latency*), el tiempo que tarda un paquete en llegar) y las guarda para ver tendencias.

Con esas tendencias se hace la **gestión de capacidad** (*capacity management*): decidir con tiempo dónde ampliar. Si un puerto PON pasa la mayor parte de la hora pico por encima de cierto **umbral** (*threshold*) de ocupación, conviene dividirlo antes de que los clientes lo sientan; si una caja terminal se está llenando, hay que agregar otra antes de que ventas empiece a recibir «no hay puertos».

*Diagrama: **Capacidad de cuatro puertos PON, con valores de ejemplo.** Cada barra muestra dos cosas de un mismo puerto: arriba, cuántas ONT tiene conectadas de las que admite su diseño; abajo, cuánto de su capacidad usa en la hora pico. La línea punteada marca un umbral de alerta ilustrativo. Un puerto puede estar lleno de clientes y holgado de tráfico, o al revés: por eso se miran las dos cosas.* ([ver el diagrama](https://aaramirez.github.io/telco/36-oss.html#36-diagrama-7))

### Práctica (en el navegador): Decide qué puerto PON hay que dividir

Supón dos puertos PON con 2.500 Mbps de bajada cada uno y un umbral de alerta de 2.000 Mbps, el 80 %. Estos son sus tráficos en la hora pico, medidos cada cinco minutos (datos inventados). Cópialos en una hoja de cálculo, con los encabezados en la fila 1:

| Hora | Puerto A | Puerto B |
|---|---|---|
| 20:00 | 1400 | 1950 |
| 20:05 | 1500 | 2050 |
| 20:10 | 1450 | 2100 |
| 20:15 | 1600 | 1980 |
| 20:20 | 2350 | 2150 |
| 20:25 | 1500 | 2080 |
| 20:30 | 1550 | 2120 |
| 20:35 | 1480 | 1990 |
| 20:40 | 1520 | 2010 |
| 20:45 | 1600 | 2060 |
| 20:50 | 1450 | 1940 |
| 20:55 | 1400 | 1900 |

1. Calcula el promedio y el máximo del puerto A: `=PROMEDIO(B2:B13)` y `=MAX(B2:B13)` (en una hoja en inglés, `=AVERAGE(B2:B13)` y `=MAX(B2:B13)`). Repite con la columna C.
2. Cuenta cuántas mediciones pasan el umbral: `=CONTAR.SI(B2:B13;">2000")` (en inglés, `=COUNTIF(B2:B13,">2000")`), y lo mismo con la columna C.
3. Si puedes, haz un gráfico de líneas con las dos columnas.

**Qué observar:** el puerto A tiene el pico más alto (2.350 Mbps), pero solo una medición sobre el umbral: fue un salto aislado. El puerto B nunca llega tan alto, pero pasa el umbral en 7 de las 12 mediciones y promedia más de 2.000 Mbps: va lleno casi toda la hora pico. El que hay que dividir es el B. Mirar solo el máximo habría llevado a la decisión equivocada.

## Suscriptores y AAA

La última pieza del OSS es la que decide, cada vez que una ONT se conecta, si ese cliente puede navegar y cómo. Es la **gestión de suscriptores** (*subscriber management*), apoyada en el modelo **AAA**: autenticación (*authentication*: ¿quién eres?), autorización (*authorization*: ¿qué puedes hacer?) y registro de uso (*accounting*: ¿cuánto usaste?). El servidor RADIUS es su pieza más conocida, y el capítulo 20 la explica a fondo.

Para el OSS, lo importante es que la base de suscriptores refleja el estado comercial del cliente. Cuando el BSS ordena una suspensión por **mora** (*delinquency*), el atraso en el pago, el cambio llega aquí y la próxima sesión del cliente se autoriza de otra forma: con una velocidad mínima o dirigida a una página de pago. Cuando paga, el cambio inverso lo devuelve a su plan (el flujo completo de la suspensión y la reconexión está en el ciclo de facturación del capítulo 34 y en el capítulo 44; el de RADIUS, en el capítulo 20). Y los registros de uso que genera RADIUS son los que la **mediación** (*mediation*) del BSS, el proceso que junta y depura los registros de uso, recoge para facturar lo que se cobra por consumo.

> **Así lo hace un operador.** Comparar lo que la red debería tener con lo que realmente tiene es una práctica habitual en la industria. Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región empezó a cruzar cada noche dos fuentes: el sistema donde se diseña y documenta la **planta** (*outside plant*, la red física de cables, cajas y splitters), que dice qué debería haber, y los sistemas que leen la red en vivo, que dicen qué equipos están conectados y en línea. Las diferencias aparecieron enseguida: equipos en línea en cajas que el diseño daba por vacías y puertos «ocupados» sin nada detrás. Corregirlas mejoró a la vez las respuestas de factibilidad y la correlación de fallas.

> **En la práctica.** Cuando a un cliente le dicen que «no hay cobertura» aunque la fibra pase frente a su casa, casi siempre es que no hay una caja con puerto libre al alcance de una acometida. Y cuando ventas promete una fecha de instalación, esa fecha sale de la agenda de las cuadrillas, de la zona y de los materiales. Entender el OSS ayuda a explicar esas respuestas al cliente y a ver por qué un inventario desactualizado termina en visitas fallidas, ventas perdidas y fallas que tardan más en resolverse.

### Pruébate

- **¿Qué diferencia hay entre el inventario físico y el lógico?**
  Respuesta: El físico registra lo que se puede tocar (OLT, cables, cajas, splitters, ONT) y el lógico lo que se configura (perfiles, VLAN, IP, identificadores). Su valor está en que estén amarrados entre sí.
- **La fibra pasa frente a una casa, pero la respuesta es «no factible». ¿Por qué puede pasar?**
  Respuesta: Porque la caja terminal más cercana está llena o fuera del alcance de una acometida, o el cable que pasa es troncal y no tiene cajas en esa cuadra.
- **Nombra tres sistemas que toca el aprovisionamiento de un alta de fibra.**
  Respuesta: El gestor de la OLT (alta de la ONT y perfil), RADIUS (habilitar al suscriptor) y el ACS (configurar el Wi-Fi), además del inventario para reservar recursos.
- **¿Para qué sirve la correlación de alarmas?**
  Respuesta: Para agrupar muchas alarmas con una misma causa (por ejemplo, un corte de fibra) en un solo incidente con su causa probable y la lista de clientes afectados.
- **¿Por qué la app del técnico recoge el número de serie, la potencia y el puerto usado?**
  Respuesta: Para cerrar la orden, actualizar el inventario con lo que realmente se hizo y terminar el aprovisionamiento con los datos correctos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuántas ONT puede atender como máximo un puerto GPON y qué relaciones de división (1:32, 1:64, 1:128) usan los operadores?
   Pista: busca «relación de división GPON».
2. ¿Qué es el **presupuesto óptico** (*optical power budget*) y cómo limita el largo de una acometida o de toda la red de acceso?
3. ¿Cómo se hace un empalme por fusión y cuánta pérdida de luz se acepta en cada uno?
   Pista: busca «fusionadora de fibra óptica».
4. ¿Qué es el «problema del viajante» y por qué armar las rutas de las cuadrillas es un cálculo difícil incluso para una computadora?
5. ¿Qué es la **doble etiqueta VLAN** (*QinQ*) y por qué algunos operadores la usan para separar a cada cliente?
   Pista: busca «IEEE 802.1ad».

### Para saber más

- [OSS: los sistemas que operan la red, el curso que lo lleva a fondo](https://aaramirez.github.io/oss/temario.html) · curso
- [Operations support system, en inglés (Wikipedia)](https://en.wikipedia.org/wiki/Operations_support_system) · lectura
- [Fault management, en inglés (Wikipedia)](https://en.wikipedia.org/wiki/Fault_management) · lectura
- [Workforce management, en inglés (Wikipedia)](https://en.wikipedia.org/wiki/Workforce_management) · lectura
- [Protocolo AAA (Wikipedia)](https://es.wikipedia.org/wiki/Protocolo_AAA) · lectura
