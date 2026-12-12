---
titulo: "Dónde viven las aplicaciones: servidores, data center, virtualización y nube"
curso: "Cómo funciona un telco"
posicion: "Capítulo 11 de 49"
url: https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Dónde viven las aplicaciones: servidores, data center, virtualización y nube

*Detrás de cada página, app o sistema del telco hay servidores que corren en un data center propio o en la nube, y hoy casi nunca son máquinas sueltas: son máquinas virtuales y contenedores que se crean, se mueven y se duplican por software para que el servicio no se caiga.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html.

En el capítulo 1 el viaje de un clic terminaba en «el servidor de `www.ejemplo.com`», como si fuera una sola máquina esperando en algún lugar. En la práctica, ese servidor casi nunca es una sola máquina, y casi nunca está sola. Vive en un edificio preparado para no apagarse, comparte el **hierro** (*hardware*, el equipo físico) con decenas de otros programas y tiene copias listas para reemplazarlo si falla.

Lo mismo pasa con los sistemas de un telco: la factura, el registro de clientes, el servidor que configura las **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo que el operador instala en la casa del cliente), el que autoriza cada conexión. Este capítulo cuenta dónde viven todas esas aplicaciones y cómo se las arreglan para no caerse.

> **Imagínalo así.** Piensa en un edificio de oficinas, con energía, aire acondicionado y seguridad propios. Cada piso es una computadora grande. Dentro del piso, tabiques que lo dividen en oficinas separadas, y cubículos que se arman y desarman en minutos. Y en vez de construir tu propio edificio, puedes alquilar oficinas amuebladas en el de otro. Cada una de estas piezas tiene su nombre técnico, y el capítulo los va presentando uno por uno.

*Diagrama: **Dónde estamos.** Este capítulo se para al final del viaje del clic, en el servidor, y en el edificio donde viven los servidores del operador, junto al **core** (núcleo), el corazón de la red del operador. Las capas que más importan son las de arriba: la aplicación (*application layer*) y el transporte (*transport layer*), que es lo que el servidor atiende.* ([ver el diagrama](https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html#11-diagrama-1))

## Qué es un servidor y en qué se diferencia de una computadora de escritorio

Un **servidor** (*server*) es una computadora cuyo trabajo es atender pedidos de otras: «dame esta página», «guarda esta factura», «¿este cliente puede navegar?». Por dentro tiene las mismas piezas que tu computadora: un procesador (**CPU**, *Central Processing Unit*, unidad central de procesamiento) que hace los cálculos, memoria (**RAM**, *Random Access Memory*, memoria de acceso aleatorio) donde guarda lo que está usando, discos donde guarda lo que debe durar y **tarjetas de red** (*network interface cards*) para conversar.

La diferencia está en para qué está hecho:

- **No se apaga.** Está pensado para funcionar años sin parar, las 24 horas.
- **Tiene piezas repetidas.** Dos fuentes de energía, varios discos que se copian entre sí y dos o más conexiones de red. Si una pieza falla, la otra sigue y la pieza dañada se cambia **en caliente** (*hot swap*), sin apagar.
- **Es mucho más grande por dentro.** Un servidor típico tiene decenas de núcleos de procesador (*cores*) y cientos de gigabytes de memoria, diez o veinte veces lo que tiene una computadora de oficina.
- **No tiene pantalla ni teclado.** Se administra a distancia, por la red, y tiene una **tarjeta de gestión** propia (*BMC*, *Baseboard Management Controller*, controlador de gestión de la placa base) para encenderlo o reiniciarlo aunque el sistema esté colgado.
- **Tiene forma de bandeja.** Es plano y se atornilla en un mueble estándar, el **rack** (bastidor).

Fíjate que «servidor» nombra un papel, no un aparato. Tu computadora puede hacer de servidor si comparte una carpeta, y un servidor puede hacer de cliente cuando le pide algo a otro. Por eso en este capítulo vas a ver la palabra usada para el hierro (el equipo físico) y para el programa que atiende.

### Práctica (en la terminal): Compara tu computadora con un servidor

Vas a ver cuántos núcleos de procesador y cuánta memoria RAM tiene tu computadora, para compararla con los números de esta sección.

```
# Windows (PowerShell)
gcim Win32_Processor | fl Name,NumberOf*
systeminfo

# macOS
sysctl -n machdep.cpu.brand_string
sysctl hw.ncpu hw.memsize

# Linux
lscpu | grep -E "Model name|^CPU\(s\)"
free -h
```

1. Anota el modelo del procesador, los núcleos (*cores*) y los **procesadores lógicos** (*logical processors*, los núcleos que ve el sistema operativo; a veces cada núcleo físico cuenta como dos).
2. Anota la memoria. En Windows, busca **Memoria física total** en la salida de `systeminfo` (en megabytes: divide entre 1.024 para pasarla a gigabytes). En macOS, `hw.memsize` sale en bytes: divídela entre 1.073.741.824.
3. Compara con un servidor típico de decenas de núcleos y cientos de gigabytes.

**Qué observar:** una computadora de oficina suele tener entre 4 y 16 núcleos y entre 8 y 32 GB de memoria. Un servidor tiene diez o veinte veces más, y por eso puede alojar muchas máquinas virtuales a la vez, como verás en la sección de virtualización.

## El sistema operativo del servidor: Linux y Windows Server

Sobre el hierro corre un **sistema operativo** (*operating system*), el programa que administra el procesador, la memoria y los discos y se los presta a las aplicaciones. En los servidores reinan dos familias:

- **Linux**, gratuito y de **código abierto** (*open source*, su código fuente es público), en sus distintas variantes (Debian, Ubuntu, Red Hat y otras). Es mayoría en Internet, en la nube y en los equipos de red: muchos **routers** (enrutadores, los equipos que deciden hacia dónde mandar cada mensaje) y **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo del operador que atiende la fibra de toda una zona) llevan un Linux adentro. Se maneja casi siempre escribiendo comandos.
- **Windows Server**, de Microsoft, que se usa mucho para los servicios internos de oficina: las cuentas de los empleados, las carpetas compartidas, el correo de algunas empresas y aplicaciones de proveedores que solo corren en Windows.

Para alguien que no es de sistemas, lo importante es una idea: el sistema operativo también hay que **mantenerlo**. Recibe actualizaciones de seguridad todos los meses (el capítulo 12 explica por qué), y cada actualización es una pequeña operación que se planifica, porque muchas obligan a reiniciar. Es una de las razones por las que los sistemas tienen «ventanas de mantenimiento» (*maintenance windows*) de madrugada.

## El data center por dentro: racks, energía, enfriamiento, conectividad y seguridad

Un **data center** (centro de datos) es un edificio, o una sala, hecho para que los servidores no se apaguen nunca. Visto desde afuera es aburrido: paredes sin ventanas y una puerta con mucho control. Adentro hay filas de racks, ruido de ventiladores y aire frío.

Lo que lo hace especial son cinco servicios que le da a los servidores, igual que un edificio de oficinas da luz, agua y portería a sus inquilinos:

1. **Racks.** Muebles metálicos estándar de unos dos metros de alto. Su altura se mide en «unidades» (**U**, *rack units*, unidades de rack) de 4,45 cm; un servidor común ocupa 1 o 2 U, así que en un rack caben varias decenas.
2. **Energía.** Dos alimentaciones independientes que llegan a cada rack, baterías (**UPS**, *Uninterruptible Power Supply*, sistema de alimentación ininterrumpida) que sostienen todo durante los segundos o minutos que tarda en arrancar el generador, y combustible para horas o días. El capítulo 15 lo cuenta en detalle.
3. **Enfriamiento.** Cada servidor convierte en calor casi toda la electricidad que consume. El aire acondicionado de precisión arma **pasillos fríos** (*cold aisles*), por donde los servidores aspiran, y **pasillos calientes** (*hot aisles*), por donde expulsan, para que el aire caliente no se mezcle con el frío.
4. **Conectividad.** Fibras de al menos dos operadores, que entran al edificio por caminos distintos para que una sola excavación no deje al data center aislado. Adentro, **switches** (conmutadores, los equipos que conectan entre sí los equipos de una red local) en cada rack y switches centrales que los unen.
5. **Seguridad física.** Guardias, cámaras, tarjetas, a veces huella digital, y un registro de quién entró a qué sala y cuándo. Proteger los datos empieza por proteger la puerta.

*Diagrama: **Un data center por dentro.** Las fibras de dos operadores entran por caminos distintos y llegan a los routers de borde (*edge routers*); de ahí a los switches centrales y a un switch en lo alto de cada rack (*top of rack*). Abajo, la energía llega por dos caminos (A y B), cada uno con su UPS y su generador. El aire frío sale del piso hacia el pasillo frío, atraviesa los servidores y vuelve caliente al equipo de enfriamiento.* ([ver el diagrama](https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html#11-diagrama-3))

Los data centers se clasifican según cuánta **redundancia** (*redundancy*, piezas y caminos duplicados) tienen. La escala más conocida va del nivel I (*Tier I*), con un solo camino para todo y que hay que apagar para darle mantenimiento, al nivel IV, donde cada sistema está duplicado y el edificio aguanta una falla cualquiera sin que se note. La norma TIA-942, de la Asociación de la Industria de Telecomunicaciones de Estados Unidos (*Telecommunications Industry Association*), y las del Uptime Institute describen esos niveles.

## Virtualización: varias máquinas dentro de una

Durante años cada aplicación tenía su propio servidor. El resultado era un data center lleno de máquinas que pasaban la mayor parte del día al 10 % de su capacidad, consumiendo energía y espacio igual.

La **virtualización** (*virtualization*) resolvió eso. Un programa especial, el **hipervisor** (*hypervisor*), se instala directo sobre el hierro y lo reparte en varias **máquinas virtuales** (**VM**, *virtual machines*). Cada máquina virtual cree que es una computadora completa: tiene su procesador, su memoria, su disco y su sistema operativo. En realidad, todas comparten el mismo hierro, y el hipervisor se encarga de que una no pueda ver ni tocar lo que hace la otra. Son las oficinas separadas por tabiques dentro del mismo piso.

Las ventajas para un telco son muy concretas:

- **Se aprovecha el hierro.** Un servidor físico puede alojar diez o veinte máquinas virtuales.
- **Se crean en minutos.** Pedir una máquina nueva ya no es comprar, esperar el envío e instalar; es llenar un formulario.
- **Se mueven en caliente.** Una máquina virtual puede pasar de un servidor físico a otro mientras funciona. Así se da mantenimiento al hierro sin apagar el servicio.
- **Se copian enteras.** Una máquina virtual es, en el fondo, un conjunto de archivos: se puede respaldar, clonar o recuperar de una sola vez.

Hay hipervisores comerciales y libres; VMware, Hyper-V, Proxmox y KVM son ejemplos del mercado. Los operadores también virtualizan funciones de red que antes eran equipos dedicados, como el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha, el equipo que autoriza y controla la conexión de cada cliente) o el **firewall** (cortafuegos, el filtro que deja pasar solo el tráfico permitido). A eso la industria le llama **NFV** (*Network Functions Virtualization*, virtualización de funciones de red), y vuelve a aparecer en el capítulo 49.

### Práctica (en la terminal): ¿Tu computadora sabe virtualizar?

Los procesadores modernos traen instrucciones especiales para que un hipervisor funcione rápido, llamadas **VT-x** en Intel y **AMD-V** en AMD (*hardware virtualization*, virtualización por hardware). Vas a ver si la tuya las tiene.

```
# Windows (PowerShell o Símbolo del sistema)
systeminfo

# macOS
sysctl kern.hv_support

# Linux
lscpu | grep -i virtualiz
```

1. En Windows, baja hasta la línea **Requisitos de Hyper-V** (*Hyper-V Requirements*), la última de la salida.
2. En macOS, un `1` quiere decir que el procesador admite virtualización.
3. En Linux, busca `VT-x` o `AMD-V`.

**Qué observar:** en Windows puedes ver dos respuestas. Una lista con «Virtualización habilitada en el firmware: Sí» (el **firmware** es el software interno que arranca la computadora antes que el sistema operativo) dice que el procesador está listo para un hipervisor. «Se detectó un hipervisor» dice algo más curioso: tu propio Windows ya corre encima de uno, porque muchas computadoras modernas usan la virtualización para aislar partes delicadas del sistema, como las credenciales.

## Contenedores y orquestadores (Docker y Kubernetes) explicados simple

Una máquina virtual trae su sistema operativo completo, y eso pesa: varios gigabytes y un minuto o más para arrancar. Los **contenedores** (*containers*) son una idea más liviana. En lugar de simular una computadora entera, empaquetan solo la aplicación con lo que necesita para correr (sus bibliotecas, *libraries*, y su configuración) y comparten el sistema operativo de la máquina donde corren.

El resultado es un paquete de pocos megabytes que arranca en segundos y funciona igual en la computadora del programador, en el data center o en la nube. Son los cubículos que se arman y se desarman en minutos. **Docker** es la herramienta que popularizó esta forma de empaquetar.

Cuando una aplicación se parte en decenas de contenedores, y cada uno corre en varias copias, hace falta alguien que los ubique y los vigile. Ese alguien es el **orquestador** (*orchestrator*), y el más usado es **Kubernetes**. Le dices «quiero cinco copias de este contenedor siempre funcionando» y él decide en qué máquinas ponerlas, reemplaza la que se cae, agrega copias cuando sube la demanda y las quita cuando baja.

Un aviso para no confundir los nombres: un contenedor no es «una máquina virtual chiquita». La máquina virtual aísla con un sistema operativo propio y es más fuerte como frontera; el contenedor comparte el sistema operativo y es más rápido y liviano. En la práctica se usan juntos: casi siempre los contenedores corren dentro de máquinas virtuales.

## La nube: infraestructura, plataforma y software como servicio

La **nube** (*cloud*) es usar servidores, almacenamiento o aplicaciones de otro, por Internet, pagando por lo que usas y pidiéndolo tú mismo desde una página o una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones, la puerta por la que un programa le pide cosas a otro), sin hablar con nadie. Esa última parte es la clave. El instituto de normas de Estados Unidos (**NIST**, *National Institute of Standards and Technology*, Instituto Nacional de Estándares y Tecnología) la define con cinco rasgos: autoservicio, acceso por la red, recursos compartidos entre muchos clientes, crecimiento rápido según la demanda y cobro por uso medido.

Hay tres formas principales de comprarla, según cuántas capas del servidor (la **pila**, *stack*, de la figura de más abajo) te entregan hechas:

- **IaaS** (*Infrastructure as a Service*, infraestructura como servicio). Te alquilan máquinas virtuales, discos y redes. Tú instalas y cuidas el sistema operativo y la aplicación. Es alquilar la oficina vacía.
- **PaaS** (*Platform as a Service*, plataforma como servicio). Te dan una base de datos lista o un lugar donde subir tu código, y el proveedor cuida todo lo de abajo. Es la oficina amueblada: solo traes tu trabajo.
- **SaaS** (*Software as a Service*, software como servicio). Te dan la aplicación terminada y la usas desde el navegador: el correo, la hoja de cálculo en línea o un sistema de atención al cliente. Es contratar el servicio de recepción completo.

*Diagrama: **La pila de un servidor moderno.** De abajo hacia arriba: el hierro (procesador, memoria, discos, red), el hipervisor que lo reparte, las máquinas virtuales con su sistema operativo, el motor de contenedores y, arriba de todo, las aplicaciones. A la derecha, quién se ocupa de cada capa según el modelo de nube: en un servidor propio, todo es tuyo; en IaaS, PaaS y SaaS, el proveedor se va quedando con más capas.* ([ver el diagrama](https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html#11-diagrama-2))

*Diagrama: **Cuatro formas de tener un servidor.** Las columnas comparan un servidor físico propio, una máquina virtual, un contenedor y un servicio en la nube en cinco aspectos: cuánto tarda en estar listo, cuánto pesa, cuánto aislamiento da, cómo se paga y quién lo mantiene. Ninguna es la mejor en todo: cada fila tiene un ganador distinto.* ([ver el diagrama](https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html#11-diagrama-5))

## Nube pública, privada e híbrida: costos, control y riesgos

La nube puede ser de tres tipos según de quién es el edificio:

- **Pública** (*public cloud*). El proveedor (Amazon Web Services, o **AWS**, Microsoft Azure, Google Cloud y otros) comparte su infraestructura entre miles de clientes, cada uno aislado de los demás.
- **Privada** (*private cloud*). La empresa arma en su propio data center la misma experiencia de autoservicio, solo para ella.
- **Híbrida** (*hybrid cloud*). Una mezcla: algunos sistemas en casa, otros en la nube pública, conectados entre sí. Es lo más común en un telco.

¿Cuál conviene? Depende sobre todo de **cómo se usa**. La nube brilla cuando la demanda sube y baja, porque solo pagas las horas de más. Los servidores propios brillan cuando la carga es pareja y dura años, porque el hierro comprado se paga una vez. Además hay costos que no se ven en la primera cuenta: en la nube, sacar datos hacia Internet se cobra aparte; en casa, la energía, el espacio y las personas que cuidan los equipos.

> **Laboratorio interactivo: ¿Comprar o alquilar?**
>
> Mueve la carga normal, el pico y cuántas horas al día dura el pico. El gráfico suma mes a mes lo que cuesta tener servidores propios y lo que cuesta alquilarlos en la nube. Busca el punto donde las líneas se cruzan. Las cifras son de ejemplo, no precios reales.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html#11-lab-7

El costo no es lo único. Con la nube se gana velocidad y se pierde algo de **control**: los datos quedan en un edificio ajeno, a veces en otro país, y la ley de protección de datos o el regulador pueden pedir que ciertos datos de clientes se queden dentro de las fronteras. Y la nube no es infalible: los grandes proveedores también tienen caídas, y una configuración mal hecha (un depósito de archivos, o *bucket*, abierto a todo Internet, por ejemplo) es responsabilidad del cliente, no del proveedor.

### Práctica (en el navegador): Mide cuánto tardas en llegar a cada región de la nube

Los proveedores de nube pública tienen data centers agrupados en **regiones** (*regions*), cada una en una ciudad del mundo. Abre [cloudping.info](https://www.cloudping.info/), que mide desde tu navegador la **latencia** (*latency*, el tiempo que tarda un mensaje en ir y volver) hasta cada región de uno de los grandes proveedores.

1. Pulsa el botón para medir (*HTTP Ping*, una medición que usa **HTTP**, *Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto, el de la web) y espera a que se llene la tabla.
2. Anota la región con menor latencia y la de mayor latencia.
3. Abre la [página de estado de AWS](https://health.aws.amazon.com/health/status) o la de [Google Cloud](https://status.cloud.google.com/) y mira si hay algún servicio con problemas hoy.

**Qué observar:** desde América Latina, la región más cercana suele estar en São Paulo o en el este de Estados Unidos, con decenas de milisegundos; las de Asia superan los 200 o 300 ms. Elegir dónde poner un sistema en la nube es también elegir su latencia. Y las páginas de estado muestran que los grandes proveedores también tienen incidentes.

## Bases de datos: dónde se guardan clientes, facturas y equipos

Casi todos los sistemas de un telco son, en el fondo, una aplicación que lee y escribe en una **base de datos** (*database*). La base de datos es el archivo ordenado: guarda que el cliente 10 245 vive en tal dirección, tiene tal plan, su ONT tiene tal número de serie y su última factura venció el día 5.

Hay dos grandes estilos:

- **Relacionales** (*relational*), que guardan todo en tablas con filas y columnas relacionadas entre sí (la tabla de clientes, la de facturas, la de pagos) y se consultan con el lenguaje **SQL** (*Structured Query Language*, lenguaje de consulta estructurado). Son las preferidas para el dinero, porque garantizan que una operación se haga completa o no se haga: un pago no puede quedar registrado a medias. PostgreSQL, MySQL, Oracle y SQL Server son ejemplos del mercado.
- **No relacionales** (a veces llamadas NoSQL), que guardan documentos, pares de clave y valor o series de tiempo. Son útiles para volúmenes enormes que cambian rápido, como las mediciones de tráfico de miles de equipos cada cinco minutos.

Hay que separar dos ideas que se confunden: el **servidor de aplicación** (*application server*), que tiene la lógica («si el cliente no pagó, suspender»), y el **servidor de base de datos** (*database server*), que guarda los datos. Puedes tener diez copias del primero repartiendo trabajo, pero la base de datos es más delicada de duplicar, porque todas las copias tienen que decir lo mismo. Por eso, cuando «el sistema está lento», muchas veces el cuello de botella (*bottleneck*), la pieza que frena a todas las demás, es la base de datos.

## Alta disponibilidad: balanceadores, réplicas y respaldos

La **disponibilidad** (*availability*) es el porcentaje del tiempo que un servicio funciona. Suena bien decir 99,9 %, pero ese 0,1 % que falta son casi nueve horas de caída al año. Cada nueve más divide la caída por diez: 99,99 % son unos 53 minutos al año, y 99,999 %, unos 5 minutos. Cada nueve cuesta bastante más que el anterior.

La receta para subir la disponibilidad es siempre la misma: **no depender de una sola pieza**. Tres herramientas la hacen posible:

- **El balanceador de carga** (*load balancer*). Es la recepcionista que reparte. Los usuarios le hablan a una sola dirección, y el balanceador pasa cada pedido a uno de varios servidores iguales. Cada pocos segundos les pregunta «¿estás bien?» (una **revisión de salud**, *health check*), y si uno no contesta, deja de mandarle trabajo. Ojo con la **sesión** (*session*), lo que la aplicación recuerda de cada usuario mientras la usa, como que ya inició sesión o lo que lleva en el carrito: si cada servidor la guarda solo en su memoria, cuando ese servidor cae el usuario pierde la sesión y tiene que volver a entrar. Por eso las sesiones se guardan en un lugar compartido que todos los servidores pueden leer.
- **Las réplicas** (*replicas*). La base de datos se copia en tiempo real a una segunda base de datos, en otra máquina o en otro edificio. Si la principal muere, la réplica toma su lugar.
- **Los respaldos** (*backups*). Copias guardadas aparte, para volver atrás si alguien borra algo por error o un virus cifra los datos. Una réplica no sirve para eso: copia el error en el acto. La regla clásica es **3-2-1**: tres copias, en dos medios distintos, una fuera del edificio.

*Diagrama: **Un servidor se cae y nadie lo nota.** El balanceador reparte los pedidos (`GET`, el pedido de una página en HTTP, que se contesta con `200 OK` si todo salió bien) entre los servidores A y B y les pregunta periódicamente si están bien. En el paso ⑤ el servidor A deja de responder; tras fallar dos revisiones seguidas, el balanceador lo saca de la lista y desde el paso ⑧ todo va a B. Los usuarios que tenían un pedido en curso en A lo reintentan; los demás no se enteran.* ([ver el diagrama](https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html#11-diagrama-4))

> **Laboratorio interactivo: El servidor que se cae**
>
> Hay tres servidores detrás de un balanceador. Apaga uno, o dos, y mira qué notan los usuarios. Después desactiva la revisión de salud del balanceador o cambia dónde se guardan las sesiones, y vuelve a probar.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html#11-lab-6

## Recuperación ante desastres: qué pasa si se pierde un data center

La alta disponibilidad protege de que falle una pieza. Pero ¿y si falla el edificio entero? Un incendio, una inundación, un corte de energía largo o el cable de fibra que se corta en el único camino de salida. Para eso existe el **plan de recuperación ante desastres** (*disaster recovery plan*): tener un segundo sitio, lejos del primero, listo para tomar el trabajo.

Dos números ordenan ese plan, y cualquiera que trabaje en un telco los va a escuchar:

- **RPO** (*Recovery Point Objective*, objetivo de punto de recuperación): cuántos datos estamos dispuestos a perder. Si el respaldo se hace cada noche, el RPO es de hasta 24 horas: lo que pasó en el día se pierde. Con réplica en tiempo real, el RPO es casi cero.
- **RTO** (*Recovery Time Objective*, objetivo de tiempo de recuperación): cuánto tarda el servicio en volver. Puede ser minutos, si el segundo sitio está encendido y sincronizado, o días, si hay que reinstalar todo desde las copias.

Menos RPO y menos RTO cuestan más, así que cada sistema recibe el suyo según su importancia. No necesitan lo mismo el sistema que autoriza la conexión de cada cliente que el reporte mensual de ventas. Y un plan que nunca se probó no es un plan: los operadores serios simulan la pérdida del sitio principal al menos una vez al año.

## Dónde corren los sistemas de un telco: BSS, OSS, ACS, RADIUS y DNS

Con todo esto, ya se puede dibujar el mapa de dónde viven los sistemas de un operador. Hay dos grandes grupos, con necesidades distintas:

- **Los sistemas de la red**, que participan en cada conexión: **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios por acceso telefónico), que dice si un cliente puede navegar y a qué velocidad (capítulo 20); el **DNS** (*Domain Name System*, sistema de nombres de dominio), que traduce nombres (capítulo 8); el **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), que reparte direcciones; y el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), que configura los equipos de la casa a distancia (capítulo 28). Si se caen, los clientes se quedan sin servicio en minutos. Por eso viven cerca del core, en el data center propio, duplicados en dos sitios.
- **Los sistemas del negocio y de operación**: el **BSS** (*Business Support Systems*, sistemas de soporte al negocio: clientes, catálogo, facturación y cobro) y el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación: inventario, órdenes, fallas), que se explican en la parte 4. Si se caen, nadie pierde Internet, pero no se puede vender, instalar ni cobrar. Son candidatos naturales para la nube o para un modelo híbrido.

*Diagrama: **Dónde vive cada sistema en un operador típico.** A la izquierda, el data center principal y el de respaldo, pegados al core de la red: allí corren RADIUS, DNS, DHCP y el ACS, duplicados. A la derecha, la nube pública con las aplicaciones del negocio que no tocan cada conexión. En el medio, enlaces privados y cifrados. La línea punteada muestra la réplica de los datos al sitio de respaldo.* ([ver el diagrama](https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html#11-diagrama-8))

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) mediano de la región suele tener un data center propio junto a su core, con un segundo sitio más chico en otra ciudad. Ahí guarda siempre lo que toca cada conexión: RADIUS, DNS, DHCP, el gestor de las OLT y el ACS, y la base de datos de clientes. En la nube pública pone lo que crece y decrece o se beneficia de estar en Internet: la web de ventas, la app de autogestión, el correo de los empleados, el sistema de **tickets** (los registros de cada reclamo o pedido) como servicio y los análisis de datos. La regla que siguen casi todos es sencilla: si al caerse deja a los clientes sin Internet, se queda en casa y duplicado; si al caerse solo frena al negocio, puede vivir afuera.

> **En la práctica.** Cuando alguien dice «se cayó el sistema», puede tratarse de cosas muy distintas: el servidor de la aplicación, la base de datos que está saturada, la red entre la oficina y el data center, o el proveedor de nube. Preguntar «¿se cayó para todos o solo para mí?» y «¿qué pantalla falla?» ayuda a quien lo va a resolver. Y cuando se discute pasar algo a la nube, conviene recordar que la nube no es gratis (cobra cada hora y cada gigabyte que sale) ni infalible (también se cae, y la configuración sigue siendo responsabilidad de la empresa).

### Pruébate

- **¿Qué diferencia a un servidor de una computadora de escritorio, además del tamaño?**
  Respuesta: Está hecho para no apagarse: tiene piezas duplicadas (fuentes, discos, red) que se cambian en caliente, se administra a distancia y vive en un rack dentro de un data center.
- **¿Qué hace un hipervisor?**
  Respuesta: Reparte un servidor físico en varias máquinas virtuales aisladas entre sí, cada una con su propio sistema operativo.
- **¿Por qué un contenedor arranca más rápido que una máquina virtual?**
  Respuesta: Porque no trae un sistema operativo completo: empaqueta solo la aplicación y sus dependencias y comparte el sistema operativo de la máquina donde corre.
- **Si el balanceador no hace revisiones de salud y se cae uno de tres servidores, ¿qué pasa?**
  Respuesta: Sigue mandándole pedidos, así que cerca de un tercio de los usuarios recibe errores hasta que alguien lo saque a mano.
- **¿Por qué una réplica de la base de datos no reemplaza a un respaldo?**
  Respuesta: Porque copia todo en el acto, también los errores: si alguien borra datos o un virus los cifra, la réplica queda igual de dañada. El respaldo permite volver a un momento anterior.
- **¿Qué sistemas de un telco conviene mantener en el data center propio y duplicados?**
  Respuesta: Los que participan en cada conexión, como RADIUS, DNS, DHCP y el ACS, porque si se caen los clientes se quedan sin servicio.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué los racks se llaman «de 19 pulgadas» y de dónde sale que una unidad (U) mida 4,45 cm?
   Pista: busca «rack de 19 pulgadas EIA-310».
2. ¿Qué separa los niveles II y III (*Tier II* y *Tier III*) de un data center, y qué disponibilidad promete cada nivel?
   Pista: busca «Uptime Institute niveles Tier».
3. ¿Qué es un arreglo RAID y cómo hace un servidor para que «varios discos se copien entre sí»?
   Pista: busca «RAID 1 RAID 5 RAID 10».
4. ¿Qué significan las siglas ACID y qué tienen que ver con que un pago no quede registrado a medias?
   Pista: busca «transacciones ACID base de datos».
5. ¿Qué es un SLA (*Service Level Agreement*, acuerdo de nivel de servicio) y qué pasa cuando un proveedor de nube no cumple la disponibilidad que promete?
   Pista: busca el SLA publicado por cualquier gran proveedor de nube.

### Para saber más

- [¿Qué es un centro de datos? (IBM)](https://www.ibm.com/es-es/think/topics/data-centers) · lectura
- [¿Qué es la virtualización? (Red Hat)](https://www.redhat.com/es/topics/virtualization/what-is-virtualization) · lectura
- [¿Qué es un contenedor? (Docker)](https://www.docker.com/resources/what-container/) · lectura
- [La definición de computación en la nube (NIST SP 800-145)](https://csrc.nist.gov/pubs/sp/800/145/final) · lectura
