---
titulo: "La cadena de valor de punta a punta"
curso: "Cómo funciona un telco"
posicion: "Capítulo 48 de 49"
url: https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La cadena de valor de punta a punta

*Todo lo que hace un telco forma una sola cadena, de la demanda al gobierno, y cada eslabón depende de la tecnología vista en el libro; donde la cadena se corta, se pierde dinero o clientes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html.

El libro empezó con un clic y fue abriendo, capítulo a capítulo, cada máquina y cada sistema que hace falta para que ese clic funcione. Este capítulo da un paso atrás y mira todo junto. Desde que alguien en el telco decide que un barrio merece **fibra** (*fiber*, el cable de vidrio que lleva la luz) hasta que ese cliente, años después, renueva su plan, el trabajo pasa por dieciséis estaciones. A esa secuencia se le llama **cadena de valor** (*value chain*), una idea que el economista Michael Porter popularizó en los años ochenta para cualquier empresa y que aquí adaptamos a un telco.

Cada estación agrega algo que el cliente valora y por lo que paga. Y cada una depende de la anterior: una venta sin cobertura no se puede instalar; una instalación sin activación no navega; un servicio sin factura no cobra.

> **Imagínalo así.** Una cadena de montaje: si una estación se atrasa, toda la línea se detiene, y el producto final es un cliente satisfecho que paga cada mes.

*Diagrama: **Dónde estamos.** Este capítulo enciende todo el mapa: los cinco niveles de sistemas, entre ellos el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el **BSS** (*Business Support Systems*, sistemas de soporte al negocio, donde viven ventas, facturación y cobro) y el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación, los que manejan la red), y los dieciséis eslabones de la cadena de valor. Es la vista completa que une los cuarenta y nueve capítulos del libro.* ([ver el diagrama](https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html#48-diagrama-1))

Antes de recorrerlos uno por uno, mira la cadena completa. Los eslabones se agrupan en cinco tramos: **planear** dónde y con qué red, **vender y conectar** al cliente, **operar** el servicio, **cobrar** lo que se presta y **hacer crecer** la relación. Debajo de todos corren dos eslabones que no son una etapa sino un piso: los **datos e IA** (inteligencia artificial, *artificial intelligence*), que alimentan las decisiones, y el **gobierno** (*governance*), que fija responsables, reglas y controles.

*Diagrama: **La cadena de valor completa.** Se lee de izquierda a derecha y de arriba abajo, como una línea de montaje que da vuelta. Cada color es un tramo: planear, vender y conectar, operar, cobrar y crecer. La franja de abajo sostiene a todos: datos e IA, y gobierno. La flecha punteada que vuelve al principio recuerda que lo que se aprende de los clientes actuales decide dónde se construye la próxima red.* ([ver el diagrama](https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html#48-diagrama-4))

## Demanda y cobertura

La cadena empieza antes de que exista un cliente. El eslabón de **demanda** (*demand*) responde dónde hay mercado: cuántos hogares hay en una zona, cuánto pueden pagar, qué competencia ya está. Se trabaja con datos censales, mapas y el historial de ventas en zonas parecidas, y su resultado es una lista de zonas candidatas con su **ARPU** (*average revenue per user*, ingreso promedio por usuario) y su **penetración** (*take rate*, la proporción de hogares que compran el servicio) esperados. Es la decisión más cara de toda la cadena, porque de ella depende dónde se entierra el **CAPEX** (*capital expenditure*, gasto de capital: la inversión en red), como vimos en el capítulo 46.

El eslabón de **cobertura** (*coverage*) responde algo más concreto: ¿desde qué direcciones se puede vender hoy? Una zona puede tener demanda y aun así no tener cobertura, porque la caja más cercana está llena o la red no llega. La cobertura vive en el **GIS** (*Geographic Information System*, sistema de información geográfica) y en el **inventario de planta** (*outside plant inventory*, el registro de cables, postes y cajas) del capítulo 37: cada dirección sabe a qué **caja** (*distribution box*) y a qué **puerto** (*port*) podría conectarse, y cuántos lugares libres quedan. Cuando un vendedor consulta si «hay factibilidad» (*feasibility*: si esa dirección se puede conectar), está preguntándole a este eslabón.

### Práctica (en el navegador): Estima la demanda de una manzana con un mapa público

Abre [OpenStreetMap](https://www.openstreetmap.org/), el mapa libre que construyen voluntarios, y busca tu barrio.

1. Acércate hasta ver los edificios dibujados uno por uno y elige una manzana.
2. Cuenta las casas y estima los apartamentos de los edificios por sus pisos y por lo que conoces de la zona. Esos serían tus hogares pasados si la fibra recorriera esa manzana.
3. Multiplica por una penetración de ejemplo, 30 %, y por un ARPU de ejemplo, 25 dólares: es el ingreso mensual esperado de la manzana.
4. Anota los datos que te faltan: ¿cuántos operadores ya pasan por ahí? ¿Cuánto puede pagar la gente?

**Qué observar:** con un mapa y dos supuestos ya tienes la cuenta básica del eslabón de demanda. Los equipos de planificación hacen lo mismo con datos censales, el historial de ventas y mapas mucho más completos. Si en tu zona OpenStreetMap no tiene los edificios dibujados, usa la vista satelital de otro mapa: descubrir lo que falta también es parte del trabajo.

## Red y despliegue

El eslabón de **red** es la promesa técnica hecha realidad: la fibra, los **splitters** (divisores ópticos), la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el **core** (núcleo de la red), la salida a Internet. Es donde más capítulos del libro viven, porque es donde está casi toda la tecnología: las bases de la parte 1 (las capas; **Ethernet**, la norma IEEE 802.3 de redes locales cableadas; **IP**, *Internet Protocol*, protocolo de Internet; el **routing** o enrutamiento; el transporte), el acceso y la **PON** (*Passive Optical Network*, red óptica pasiva) de los capítulos 16 a 18, el core del 21, la energía del 15 y la red móvil del 24.

El **despliegue** (*deployment*) sigue un proceso propio, que el capítulo 39 recorre: diseño en el mapa, permisos, **obra civil** (*civil works*), tendido, **fusiones** (*fusion splices*, uniones de fibra hechas con calor), certificación y, por último, la carga de toda esa planta en el inventario para que la cobertura sepa que la zona ya se puede vender. Si ese último paso falla, la red existe pero el negocio no la ve.

## Ventas y órdenes

El eslabón de **ventas** (*sales*) convierte una oportunidad en un cliente. Pasa por los canales: la web y la aplicación (con las **API**, *Application Programming Interfaces* o interfaces de programación, del capítulo 9), las tiendas, el teléfono, los vendedores en la calle. Se apoya en el **catálogo de productos** (*product catalog*) y el CRM del BSS (capítulo 34), y su salida no es un apretón de manos sino un **pedido** (*order*) con datos completos: quién, dónde, qué plan, qué equipo.

El eslabón de **órdenes** (*order management*) toma ese pedido y lo convierte en trabajo ejecutable. El BSS genera la orden comercial; el OSS la descompone en tareas técnicas: reservar un puerto, asignar una **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de la casa), programar una visita, preparar la configuración (capítulos 33, 36 y 38). Una orden mal armada, con una dirección incompleta o un plan que no existe en el sistema de red, se queda trabada y el cliente espera sin saber por qué.

## Agendamiento, instalación y activación

El eslabón de **agendamiento** (*scheduling*) coordina dos agendas: la del cliente, que tiene que estar en casa, y la de las **cuadrillas** (*field crews*, los equipos de técnicos), que tienen zonas, horarios y materiales. Un buen agendamiento confirma el día antes, reprograma sin perder el turno y no manda al técnico a una dirección sin cobertura.

La **instalación** (*installation*) es el momento físico: la **acometida** (*drop*, el cable de la caja a la casa), la **roseta** (*optical outlet*, la caja de pared donde termina la fibra), la ONT, las mediciones de **potencia óptica** (*optical power*, cuánta luz llega) del capítulo 17. Es el único eslabón donde la empresa entra a la casa del cliente, y la impresión que deja el técnico pesa durante años.

La **activación** (*activation*) es cuando el cliente pasa de tener un equipo a tener un servicio: la OLT reconoce la ONT, el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) le carga la configuración (capítulos 28 y 29), **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) y el BNG la autorizan con la velocidad del plan (capítulos 19 y 20). En los operadores más automatizados, como el del capítulo 40, la activación ocurre sola en minutos, sin que el técnico llame a nadie.

Del clic en «comprar» al primer minuto de navegación, el cliente atraviesa seis eslabones y varios sistemas que se pasan la posta. El diagrama de flujo muestra ese relevo.

*Diagrama: **De la venta a la activación, paso a paso.** El tiempo corre hacia abajo. Cada flecha es un sistema o una persona que le entrega algo al siguiente: la consulta de cobertura, la orden, la reserva del puerto, el turno, la instalación, la configuración automática y, al final, el aviso al BSS para que empiece a facturar. Las fases de la derecha son los eslabones de la cadena. Cada flecha es también un lugar donde la cadena se puede cortar.* ([ver el diagrama](https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html#48-diagrama-6))

## Operación y soporte

Con el cliente navegando empieza la parte más larga de la cadena: mantener el servicio funcionando durante años. La **operación** (*operations*) es el trabajo del **NOC** (*Network Operations Center*, centro de operaciones de red; capítulo 31) y de la gestión de red con el **NMS** (*Network Management System*, sistema de gestión de red; capítulo 27): vigilar alarmas, ver la calidad (capítulo 26), automatizar cambios (capítulo 30), reparar cortes de fibra (capítulo 45) y mantener los servicios invisibles, como **DNS** (*Domain Name System*, sistema de nombres de dominio) y **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), del capítulo 8.

El **soporte** (*support*) es lo que pasa cuando el cliente siente que algo anda mal: llama, escribe o abre un **ticket** (un caso registrado con número; capítulo 35). Ahí entran el diagnóstico por capas del capítulo 42, la autogestión del **Wi-Fi** (el nombre comercial de las redes inalámbricas IEEE 802.11) del 41 y la caja de herramientas del 13. Un soporte que resuelve en el primer contacto protege al cliente y al **margen** (*margin*, lo que queda de la cuota después de los costos); uno que manda técnicos sin diagnosticar consume los dos.

### Práctica (en la terminal): Mira los servicios invisibles que mantiene la operación

Tu computadora recibió su dirección y sus servidores DNS por DHCP en cuanto se conectó. Mira qué le dieron:

```
# Windows
ipconfig /all

# macOS (en0 suele ser el Wi-Fi)
ipconfig getpacket en0

# Linux
nmcli dev show
```

1. Busca el **servidor DHCP** (*DHCP server*): en Windows, la línea «Servidor DHCP»; en macOS, `server_identifier`; en Linux, la línea `DHCP4.OPTION` que dice `dhcp_server_identifier`. Suele ser tu router.
2. Busca los **servidores DNS** (*DNS servers*): «Servidores DNS» en Windows, `domain_name_server` en macOS, `IP4.DNS` en Linux.
3. En Windows, mira también «Concesión obtenida» y «La concesión expira»: la **concesión** (*lease*) es el tiempo por el que te prestaron la dirección.

**Qué observar:** sin que nadie lo note, tu equipo depende de dos servicios que alguien opera todos los días. Si los DNS son los del operador, ese alguien es el eslabón de operación del telco; si ves direcciones como 8.8.8.8 o 1.1.1.1, alguien los cambió por los de un servicio público. Cuando el DHCP o el DNS fallan, el cliente no dice «falló el DNS»: dice «no tengo Internet», y la llamada llega al eslabón de soporte.

## Facturación y cobranza

El eslabón de **facturación** (*billing*) convierte el servicio en un cargo correcto: el plan, los **prorrateos** (*proration*, cobrar solo los días usados) por altas y cambios a mitad de mes, los descuentos, los impuestos. Para que sea correcto, el BSS tiene que saber con exactitud qué tiene activo cada cliente, y para eso necesita que la red y el OSS le cuenten lo que pasó (capítulos 20 y 34).

La **cobranza** (*collections*) convierte ese cargo en dinero en la caja: medios de pago, recordatorios, avisos antes del corte, suspensión y reconexión (capítulo 44). Es donde la regulación del capítulo 47 se siente más cerca: los plazos de aviso y las reglas de corte cambian el diseño de todo el proceso.

*Diagrama: **Del servicio a la caja.** El tiempo corre hacia abajo. El OSS le avisa al BSS desde cuándo está activo el servicio; el BSS emite la factura y se la envía al cliente; el cliente paga por un medio de pago, que confirma el cobro; y el BSS lo **concilia** (*reconciles*: lo asocia a la cuenta correcta). Si el pago no llega, el camino de abajo muestra el aviso previo, la suspensión que ejecuta el OSS en la red y la reconexión apenas entra el pago.* ([ver el diagrama](https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html#48-diagrama-7))

## Retención y monetización

El eslabón de **retención** (*retention*) protege la base de clientes. Mira señales de riesgo, como reclamos repetidos, caídas, atrasos o un uso que baja, y actúa antes de que el cliente se vaya: una llamada, una visita preventiva, una mejora de plan. El capítulo 49 muestra cómo los datos permiten anticipar esas bajas.

La **monetización** (*monetization*) busca que cada cliente valga más: un plan más rápido con el cambio en caliente del capítulo 43, un Wi-Fi extendido (capítulo 25), telefonía (capítulo 22) o televisión (capítulo 23). No se trata de vender cualquier cosa, sino lo que el cliente de verdad aprovecha: una mejora que no se nota se convierte en un reclamo.

## Datos, IA y gobierno

Los dos últimos eslabones son transversales. **Datos e IA** reúne lo que generan todos los demás, de la red, las ventas, la factura y los tickets, en una sola fuente confiable, a menudo un **lago de datos** (*data lake*, un gran depósito donde se guardan los datos de todos los sistemas), y lo usa para medir con tableros e informes de **BI** (*Business Intelligence*, inteligencia de negocio), predecir y automatizar (capítulos 30 y 49). Sin ese piso, cada área decide con su propia planilla y nadie ve la cadena entera.

El **gobierno** asegura que cada eslabón tenga un dueño, un indicador y un control: quién responde por la cobertura, cuál es la meta de tiempo de instalación, quién aprueba un cambio en la red, cómo se cumplen la seguridad (capítulos 12 y 32) y la regulación (capítulo 47). Es el eslabón que impide que la cadena dependa de la buena voluntad de cada uno.

Para cerrar el recorrido, este diagrama parte de los capítulos y los ubica en la cadena. Algunos aparecen en más de un eslabón, porque una misma tecnología sirve a varios.

*Diagrama: **Cada capítulo en su eslabón.** Cada fila es un eslabón y cada ficha numerada, un capítulo del libro. El color de la ficha dice de qué parte del libro viene: las bases y la red (partes 1 a 3), los sistemas del negocio (parte 4), los procesos de punta a punta (parte 5) o la cadena de valor (parte 6). La fila de la red es la más larga porque ahí está casi toda la tecnología; las de facturación y cobranza son cortas, pero sin ellas nada de lo anterior se cobra.* ([ver el diagrama](https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html#48-diagrama-5))

Y para tener a mano todo lo visto, este último mapa abre cada eslabón por dentro. Toca una tarjeta para ir al capítulo principal.

*Diagrama: **Los dieciséis eslabones por dentro.** Es el mapa de referencia del libro: cada tarjeta es un eslabón y, debajo del nombre, muestra los sistemas que lo sostienen, los protocolos o estándares que usa y los capítulos donde se explica cada uno. El color del encabezado indica el tramo de la cadena, y cada tarjeta es un enlace al capítulo principal de ese eslabón. No hace falta recordar cada sigla; para ubicarlas: en la red, **GPON** (*Gigabit-capable Passive Optical Network*, la PON de gigabit), **BGP** (*Border Gateway Protocol*, con el que las redes se anuncian rutas) y **MPLS** (*Multiprotocol Label Switching*, conmutación por etiquetas en el core); en ventas, **HTTP** (*Hypertext Transfer Protocol*, el protocolo de la web) y las API **REST** (*Representational State Transfer*, el estilo más común de API web); en instalación, el **OTDR** (*Optical Time-Domain Reflectometer*, reflectómetro óptico, el instrumento que ubica cortes en la fibra); en activación, **OMCI** (*ONT Management and Control Interface*, con la que la OLT configura la ONT) y **TR-069** (la norma con la que el ACS gestiona los equipos a distancia); en operación, **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red), **Syslog** (el registro de eventos que envían los equipos) y **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red); en facturación, el **RADIUS accounting** (contabilidad de RADIUS: el registro de cuándo y cuánto se usó el servicio); en monetización, **SIP** (*Session Initiation Protocol*, el protocolo de la telefonía por Internet) e **IGMP** (*Internet Group Management Protocol*, con el que el decodificador pide un canal de televisión); en datos, **SQL** (*Structured Query Language*, el lenguaje para consultar bases de datos); y en gobierno, **eTOM** (*enhanced Telecom Operations Map*, un mapa de procesos para telcos) e **ITIL** (*Information Technology Infrastructure Library*, buenas prácticas para gestionar servicios de tecnología).* ([ver el diagrama](https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html#48-diagrama-2))

## Dónde se rompe la cadena (y cómo se nota)

Una cadena es tan fuerte como su eslabón más débil, y en un telco los cortes tienen síntomas reconocibles. Casi todos aparecen en el **paso de un eslabón al siguiente**, donde un sistema le entrega algo a otro o un área le pasa el trabajo a otra:

- **Demanda sin cobertura real.** Se hace publicidad en una zona donde las cajas están llenas. Síntoma: muchas ventas rechazadas por «no hay factibilidad» y clientes molestos antes de serlo.
- **Red construida pero no cargada en el inventario.** La fibra está en el poste, pero el sistema dice que no hay cobertura. Síntoma: zonas nuevas que no venden durante semanas.
- **Ventas que no se instalan.** Pedidos con datos incompletos u órdenes trabadas entre el BSS y el OSS. Síntoma: una pila de órdenes vencidas y cancelaciones antes de la instalación.
- **Instalaciones que no activan.** El técnico deja la ONT, pero la configuración no llega. Síntoma: clientes «instalados» que llaman el mismo día para decir que no navegan.
- **Servicio activo sin factura.** La red activó, pero el BSS no se enteró. Síntoma: clientes que navegan gratis, a veces durante meses, y que nadie detecta hasta una auditoría.
- **Factura sin servicio.** Al revés: se cobra un plan que no está activo o una baja que no se procesó. Síntoma: reclamos de facturación y quejas ante el regulador.
- **Soporte que no ve la red.** El agente no puede consultar la ONT del cliente y agenda una visita. Síntoma: muchas visitas que terminan en «no se encontró falla».
- **Cobranza sin reconexión rápida.** El cliente paga, pero el servicio tarda en volver. Síntoma: llamadas enojadas justo después de pagar y bajas evitables.

Todas estas roturas tienen dos cosas en común: el cliente las nota antes que la empresa, y casi siempre se resuelven **integrando** dos sistemas o **acordando** quién es responsable del paso entre dos áreas. Pruébalo tú mismo siguiendo a un cliente por la cadena.

> **Laboratorio interactivo: Sigue al cliente**
>
> Acompaña a Laura desde que busca Internet en la web hasta que renueva su plan dos años después. Avanza eslabón por eslabón y mira qué sistemas y qué áreas la atienden. En cualquier paso puedes romper el eslabón para ver qué le pasa a Laura y a la empresa.
>
> Se usa en la página: https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html#48-lab-3

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región siguió a un cliente típico, de forma anónima, a lo largo de su primer año. Lo vio por primera vez como una visita a la página de cobertura desde el celular; su dirección cayó en una zona recién construida, consultada en el GIS. Compró por el chat de ventas y el BSS generó el pedido; el OSS reservó un puerto en la OLT y una ONT del almacén. El sistema de agenda le ofreció tres turnos y le confirmó por mensaje el día anterior. El técnico instaló, midió la potencia óptica y la ONT se activó sola en pocos minutos. En el tercer mes, una caída de su zona fue detectada por el NOC antes de que llamara, y recibió un aviso con la hora estimada de solución. En el quinto mes, un atraso en el pago le generó un recordatorio y un aviso previo; pagó antes de la fecha de corte. En el décimo mes, el modelo de retención lo marcó por bajo uso del Wi-Fi en una habitación; la oferta de un **repetidor** (*repeater*, un equipo que extiende el Wi-Fi) resolvió el problema y subió su ARPU. En un año lo tocaron al menos ocho áreas y una docena de sistemas, y él solo vio una empresa.

> **En la práctica.** Busca tu puesto en la cadena. Si trabajas en marketing o planificación, estás en demanda y cobertura; en ingeniería y obras, en la red; en ventas, en ventas y órdenes; en la mesa de despacho y en campo, en agendamiento, instalación y activación; en el NOC y en atención, en operación y soporte; en facturación y finanzas, en facturación y cobranza; en fidelización y producto, en retención y monetización; en sistemas, datos, calidad o legal, en el piso que sostiene a todos. Después mira a los lados: el eslabón anterior es quien te entrega el trabajo y el siguiente, a quien se lo entregas tú. Conocer a esas dos personas, y lo que necesitan de ti, es la forma más rápida de que la cadena no se corte en tu puesto.

### Pruébate

- **¿Cuál es la diferencia entre el eslabón de demanda y el de cobertura?**
  Respuesta: Demanda responde dónde hay mercado y cuánto puede pagar; cobertura responde desde qué direcciones se puede vender hoy porque la red llega y tiene lugar libre.
- **¿Qué pasa si una zona se construye pero no se carga en el inventario?**
  Respuesta: La red existe pero el negocio no la ve: la consulta de cobertura dice que no hay factibilidad y la zona no vende.
- **Un cliente fue instalado pero llama el mismo día porque no navega. ¿Qué eslabón falló probablemente?**
  Respuesta: La activación: la ONT quedó instalada, pero su configuración o su autorización en RADIUS y el BNG no llegaron.
- **¿Por qué «servicio activo sin factura» es tan peligroso?**
  Respuesta: Porque el cliente usa la red sin pagar y nadie lo nota, ya que el cliente no reclama; es ingreso perdido que solo aparece en una auditoría o conciliación.
- **¿Por qué datos e IA y gobierno se dibujan como un piso y no como un eslabón más de la fila?**
  Respuesta: Porque no son una etapa por la que pasa el cliente, sino capacidades que sostienen a todas las etapas: la información para decidir y los responsables, reglas y controles.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo dividió Michael Porter la cadena de valor entre actividades primarias y de apoyo? ¿En cuál pondrías cada eslabón de este capítulo?
   Pista: empieza por el artículo de Wikipedia enlazado abajo.
2. ¿Qué es TM Forum y qué diferencia hay entre su mapa de procesos eTOM y su modelo de datos SID?
   Pista: busca «TM Forum Frameworx».
3. ¿Qué es el aseguramiento de ingresos (*revenue assurance*) y cómo detecta los casos de «servicio activo sin factura»?
   Pista: busca «revenue assurance telecom».
4. ¿Qué es el NPS (*Net Promoter Score*) y en qué momentos del recorrido del cliente suelen medirlo los operadores?
5. ¿Qué significan *lead-to-cash* y *order-to-cash*, y qué tramos de la cadena cubre cada uno?

### Para saber más

- [Cadena de valor (Wikipedia)](https://es.wikipedia.org/wiki/Cadena_de_valor) · lectura
- [eTOM, el mapa de procesos de TM Forum (Wikipedia, en inglés)](https://en.wikipedia.org/wiki/Business_Process_Framework_(eTOM)) · lectura
- [Customer journey: el recorrido del cliente (Wikipedia, en inglés)](https://en.wikipedia.org/wiki/Customer_journey) · lectura
