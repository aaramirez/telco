---
titulo: "OSS y BSS: el mapa de los sistemas de un telco"
curso: "Cómo funciona un telco"
posicion: "Capítulo 33 de 49"
url: https://aaramirez.github.io/telco/33-oss-y-bss.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# OSS y BSS: el mapa de los sistemas de un telco

*Un telco usa dos familias de sistemas: los de negocio (BSS), que se ocupan del cliente, el producto y el dinero, y los de operación (OSS), que se ocupan de la red y el servicio; la industria tiene mapas comunes para ordenarlos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/33-oss-y-bss.html.

Hasta aquí el libro habló de cables, luz, protocolos y equipos. Pero una red, por buena que sea, no es un negocio. Alguien tiene que decidir qué se vende y a qué precio, registrar a cada cliente, pedirle a la red que lo conecte, cobrarle cada mes y atenderlo cuando algo falla. Todo eso lo hacen **sistemas** (*systems*): programas, **bases de datos** (*databases*) y pantallas que usan cientos de personas.

Con este capítulo empieza la Parte 4, dedicada a esos sistemas. Aquí está el mapa general; los capítulos siguientes recorren cada región con detalle.

> **Imagínalo así.** Un restaurante: el salón, la caja y el menú (BSS) frente a la cocina, la despensa y los proveedores (OSS). El mozo toma el pedido y la caja cobra, pero el plato lo cocina otra gente con otros instrumentos. Si la comanda no llega bien a la cocina, o la caja cobra un plato que nunca salió, el restaurante pierde, aunque cada parte haga bien su trabajo.

*Diagrama: **Dónde estamos.** A la izquierda, las cinco capas de sistemas de un telco, de los canales por donde llega el cliente hasta la red. A la derecha, los eslabones de la **cadena de valor** (*value chain*), los pasos con que el telco convierte la red en ingresos. Este capítulo enciende todas las capas de sistemas, porque dibuja el mapa completo, y los eslabones donde esos sistemas trabajan todos los días: vender, ordenar, activar, operar, atender, facturar y cobrar.* ([ver el diagrama](https://aaramirez.github.io/telco/33-oss-y-bss.html#33-diagrama-1))

## BSS y OSS: dos mundos que deben hablarse

La industria agrupa los sistemas de un telco en dos grandes familias, con dos siglas que conviene aprender porque aparecen en todas partes:

- **BSS** (*Business Support Systems*, sistemas de soporte al negocio): los que se ocupan del **cliente, el producto y el dinero**. El **catálogo** (*catalog*) de planes y precios, el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente: la ficha de cada cliente y su historia con la empresa), la gestión de órdenes de venta, la **facturación** (*billing*), la **cobranza** (*collections*) y los **canales** (*channels*) de venta y atención.
- **OSS** (*Operations Support Systems*, sistemas de soporte a la operación): los que se ocupan de **la red y el servicio**. El **inventario de red** (*network inventory*: qué equipos y fibras hay y dónde), el **aprovisionamiento** (*provisioning*: configurar el servicio en la red), la **gestión de fallas** (*fault management*) y **de rendimiento** (*performance management*), que es el monitoreo del **NOC** (*Network Operations Center*, centro de operaciones de red), y la gestión del **trabajo de campo** (*field service*), las visitas de los técnicos.

Una forma simple de distinguirlos: el BSS habla de **clientes y planes** («Ana tiene 300 **Mbps**, megabits por segundo, y paga el día 5»); el OSS habla de **puertos y equipos** («la ONT con este número de serie cuelga del puerto 1/1/3 de la OLT norte y tiene el perfil de 300 Mbps»). La **ONT** (*Optical Network Terminal*, terminal de red óptica) es el equipo del operador en la casa; la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a las ONT de una zona.

Ninguno sirve sin el otro. El BSS vende un plan que solo existe si el OSS lo configura en la red, y el OSS configura un servicio que solo se cobra si el BSS se entera de que está activo. Por eso la palabra clave de este capítulo es **integración** (*integration*): cómo se pasan la información, en qué orden y quién tiene la última palabra sobre cada dato.

Entre las dos familias suele haber una capa intermedia: el **orquestador** (*orchestrator*) o la **capa de integración** (*integration layer*), que traduce el lenguaje comercial al técnico. Cuando el BSS dice «activar plan de 300 Mbps para Ana», el orquestador sabe qué hay que hacer en la OLT, en **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), que autoriza la conexión del cliente ante el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que le da a cada cliente su sesión de Internet, y en el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), que configura el equipo de la casa, para que eso ocurra (capítulo 38).

> **Laboratorio interactivo: ¿Esto es BSS u OSS?**
>
> Clasifica cada sistema o tarea. Piensa si habla del cliente, el producto y el dinero, o de la red y el servicio. Algunos tienen un pie en cada lado: la explicación te dirá por qué.
>
> Se usa en la página: https://aaramirez.github.io/telco/33-oss-y-bss.html#33-lab-3

## El viaje del cliente frente al viaje del servicio

Hay dos historias que ocurren al mismo tiempo cada vez que alguien contrata Internet, y cada familia de sistemas sigue una:

- **El viaje del cliente** (*customer journey*) es lo que la persona vive: ve la publicidad, consulta si hay cobertura en su dirección, elige un plan, firma, recibe al técnico, empieza a navegar, paga su factura, llama si algo falla y, algún día, cambia de plan o se va. Lo acompañan los BSS y los canales.
- **El viaje del servicio** es lo que la red vive: se reserva un puerto libre en una caja cercana, se asigna una ONT, se registra la fibra que llega a la casa, se autoriza la ONT en la OLT, se crea el perfil en RADIUS, se configura el **Wi-Fi** (la red inalámbrica de la casa), se vigila y, si el cliente se va, se libera el puerto. Lo acompañan los OSS.

Los dos viajes se cruzan en momentos precisos: la orden de venta dispara el viaje del servicio; la activación en la red dispara el inicio de la facturación; una falla en la red se convierte en un reclamo del cliente. Esos cruces son los lugares donde más cosas salen mal, y los que más cuidan los arquitectos de sistemas.

*Diagrama: **Una orden que pasa por todos los sistemas.** El tiempo corre hacia abajo. El cliente compra en la app; el CRM consulta en el inventario si hay un puerto libre y crea la orden; el orquestador agenda la instalación; el técnico instala y registra la ONT; el orquestador configura la OLT, RADIUS y el ACS; con el servicio activo, avisa al BSS, que empieza a facturar y le confirma al cliente que ya puede navegar.* ([ver el diagrama](https://aaramirez.github.io/telco/33-oss-y-bss.html#33-diagrama-4))

## Los mapas de la industria (TM Forum: eTOM, SID, TAM) explicados simple

Como todos los telcos del mundo resuelven problemas parecidos, la industria se organizó para escribir **mapas comunes**. El más conocido lo mantiene el **TM Forum** (antes *TeleManagement Forum*), una asociación internacional de operadores y proveedores. Sus tres mapas principales responden a tres preguntas distintas:

- **eTOM** (*enhanced Telecom Operations Map*, mapa mejorado de operaciones de telecomunicaciones; el mapa de procesos): **¿qué hace un telco?** Es una lista ordenada de todos los procesos, como un índice gigante: estrategia, construcción de la red, venta, instalación, aseguramiento, facturación, relación con proveedores. Su parte más usada divide la operación diaria en tres grandes flujos: **cumplimiento** (*fulfillment*, de la venta al servicio funcionando), **aseguramiento** (*assurance*, que siga funcionando) y **facturación** (*billing*, que se cobre bien).
- **SID** (*Shared Information/Data model*, modelo de información y datos compartidos): **¿con qué datos trabaja?** Define las entidades y cómo se relacionan: el **cliente** compra un **producto**; el producto se implementa con uno o más **servicios**; el servicio usa **recursos** (*resources*) de la red (un puerto, una ONT, una **dirección IP**, *Internet Protocol address*, la dirección de un equipo en Internet). Esa cadena cliente, producto, servicio y recurso es quizá la idea más útil de todo el capítulo.
- **TAM** (*Telecom Application Map*, mapa de aplicaciones de telecomunicaciones): **¿qué sistemas existen?** Ordena los tipos de aplicaciones que un telco suele tener, como el CRM, la facturación o el inventario, y qué procesos y datos atiende cada una.

Más recientemente el TM Forum agregó **ODA** (*Open Digital Architecture*, arquitectura digital abierta) y un catálogo de **APIs abiertas** (*Open APIs*) estándar, donde una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es la puerta por la que un programa le pide cosas a otro, para que los sistemas de distintos proveedores se conecten como piezas de un juego de construcción.

Nadie implementa estos mapas al pie de la letra. Sirven como **idioma común**: cuando un proveedor dice que su sistema «cubre el aseguramiento de servicio» (*service assurance*), o un consultor pregunta «¿cuál es su fuente de verdad del recurso?», ambos están usando estos mapas.

*Diagrama: **Los tres mapas del TM Forum, en una figura.** A la izquierda, eTOM: los procesos de la operación diaria en tres columnas (cumplimiento, aseguramiento y facturación). En el centro, SID: la cadena de datos que conecta al cliente con la red (cliente, producto, servicio y recurso). A la derecha, TAM: los tipos de sistemas que implementan esos procesos con esos datos.* ([ver el diagrama](https://aaramirez.github.io/telco/33-oss-y-bss.html#33-diagrama-6))

### Práctica (en el navegador): Encuentra la cadena del SID en las APIs abiertas del TM Forum

El TM Forum publica en GitHub las especificaciones de sus APIs abiertas, gratis y sin registro. Abre la [lista de repositorios tmforum-apis](https://github.com/tmforum-apis) y usa el buscador de repositorios que está arriba de la lista.

1. Busca `TMF629`, `TMF620`, `TMF622`, `TMF638` y `TMF639`, y anota el nombre en inglés de cada una.
2. Ordénalas según la cadena del SID: ¿cuál habla del cliente, cuál del producto, cuál del servicio y cuál del recurso?
3. Busca `TMF621` y `TMF678`: ¿a qué flujo de eTOM pertenecen, aseguramiento o facturación?

**Qué observar:** los nombres siguen la cadena del capítulo: *Customer Management* (cliente), *Product Catalog* y *Product Order* (producto), *Service Inventory* (servicio) y *Resource Inventory* (recurso). *Trouble Ticket* es aseguramiento y *Customer Bill* es facturación. Por eso un proveedor puede decir «cumplo la TMF622» y otro sistema sabe de antemano cómo pedirle una orden.

## Capas de la arquitectura: canales, negocio, integración, red, datos

Otra forma de ordenar los sistemas, más práctica que la de los mapas de la industria, es dibujarlos en **capas** (*layers*), de la persona a la red:

1. **Canales**: por donde entra el cliente o el empleado. La app y la web de **autogestión** (*self-service*), el **centro de llamadas** (*call center*), las tiendas, la fuerza de ventas y los mensajeros instantáneos.
2. **Negocio (BSS)**: el catálogo, el CRM, las órdenes, la facturación y la cobranza.
3. **Integración y orquestación**: el pegamento. Las APIs, los **buses de mensajes** (*message buses*), que reparten avisos entre sistemas, y el orquestador que traduce una orden comercial en tareas técnicas.
4. **Operación (OSS)**: el inventario y el mapa de la planta, el aprovisionamiento, el monitoreo y la gestión del trabajo de campo.
5. **Red**: los equipos y las plataformas que los gestionan, como el gestor de OLT, el ACS y RADIUS.

Atravesando todas, una capa vertical de **datos**: el **almacén de datos** (*data warehouse*) donde se juntan los datos de todos los sistemas para hacer reportes, **tableros** (*dashboards*) y análisis, sin cargar a los sistemas que atienden a los clientes.

La regla de oro de esta arquitectura es que las capas se hablan **con la de al lado**, por interfaces conocidas. La app no le habla directo a la OLT; le pide al BSS, que le pide al orquestador, que le pide a la plataforma de la OLT. Parece más largo, pero cada capa puede cambiar sin romper a las demás.

*Diagrama: **Las capas de los sistemas.** Cada franja es una capa, con sus sistemas típicos adentro. Las flechas muestran que cada capa le pide cosas a la de abajo. En la capa de red aparecen la OLT, el BNG y el **core** (núcleo de la red), los equipos grandes que unen toda la red y la conectan a Internet. La columna de la derecha es la capa de datos, que recibe copias de todas para hacer reportes, análisis e **IA** (*artificial intelligence*, inteligencia artificial).* ([ver el diagrama](https://aaramirez.github.io/telco/33-oss-y-bss.html#33-diagrama-5))

### Práctica (en el navegador): Mira a un canal pedirle datos a una API

Una web es un canal: no lee la base de datos directamente, sino que le pide los datos a una API de una capa de abajo. Puedes verlo con las **herramientas de desarrollador** (*DevTools*) del navegador de una computadora (Chrome, Edge o Firefox).

1. Abre [Wikipedia en español](https://es.wikipedia.org/) y presiona F12 (en Mac, Cmd+Opción+I). Ve a la pestaña **Red** (*Network*) y elige el filtro **Fetch/XHR** (en Firefox, **XHR**), que deja ver solo los pedidos que la página le hace por detrás a una API, sin recargarse.
2. Escribe despacio `fibra` en el buscador de Wikipedia, sin presionar Enter.
3. Mira las peticiones que aparecen mientras escribes. Haz clic en una y abre la pestaña **Respuesta** (*Response*) o **Vista previa** (*Preview*).

**Qué observar:** mientras escribes, la página le pide a una API de Wikipedia las coincidencias y recibe una respuesta en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto con campos con nombre que los programas leen sin adivinar, con títulos y descripciones, no una página armada. La página no sabe dónde ni cómo se guardan los artículos: solo conoce la API. Es la regla de las capas: la app del operador le pide al BSS, no a la OLT, y así cada lado puede cambiar sin romper al otro.

### La fuente de verdad

Con tantos sistemas, el mismo dato aparece en varios lugares: la dirección del cliente está en el CRM, en el inventario y en la orden del técnico. ¿Cuál vale cuando no coinciden? La respuesta debe estar decidida de antemano: cada dato tiene **una sola fuente de verdad** (*single source of truth*), el sistema dueño de ese dato, y los demás lo copian de él. El plan contratado manda el BSS; qué puerto ocupa el cliente, el inventario; si la ONT está en línea, la plataforma de la OLT.

Cuando esto no está claro aparecen problemas conocidos: clientes que navegan pero no se facturan, puertos que figuran ocupados por clientes que se fueron hace un año, técnicos que llegan a una dirección vieja.

*Diagrama: **El mapa de sistemas, del canal a la red.** Las columnas son los pasos de la vida de un cliente, de la venta a la atención; las filas, las capas de sistemas. En cada cruce está el sistema que trabaja en ese paso. Recorre una columna de arriba abajo para ver cuántos sistemas participan en un solo paso, o una fila de izquierda a derecha para ver en cuántos pasos trabaja cada sistema. Toca un sistema para ir a la parte del libro que lo explica.* ([ver el diagrama](https://aaramirez.github.io/telco/33-oss-y-bss.html#33-diagrama-2))

> **Así lo hace un operador.** Un patrón frecuente entre los operadores **FTTH** (*Fiber To The Home*, fibra hasta el hogar) medianos de la región es tener pocos sistemas, pero bien conectados. Los canales le hablan a un BSS que a veces reúne varias funciones del negocio en un solo producto. Entre ese BSS y la red, una capa de integración recibe cada orden y la traduce en pedidos por API a las plataformas que gestionan la red. Del lado de la operación, el inventario y el monitoreo siguen lo que se instaló. Cuando ese mapa funciona, una compra por la app pasa por cinco o seis sistemas antes de que el técnico toque la puerta, sin que nadie copie datos a mano. Cuando falla, el síntoma se repite en todos lados: alguien en una oficina pasando datos de una pantalla a otra.

## Sistemas comprados, construidos o en la nube

Cada caja del mapa se puede resolver de tres maneras, y casi todos los telcos mezclan las tres:

- **Comprar** un producto de un proveedor especializado. Es rápido de poner en marcha y trae las buenas prácticas de la industria, pero obliga a adaptarse a cómo el producto hace las cosas, y salir de él después es caro.
- **Construir** un sistema propio. Se adapta exactamente al negocio y puede ser una ventaja competitiva, pero exige un equipo de desarrollo que lo mantenga para siempre.
- **Usar en la nube** (*cloud*) como servicio (lo que se llama **SaaS**, *Software as a Service*, software como servicio): se paga una suscripción y el proveedor se ocupa de los servidores y las actualizaciones. Es lo más común hoy para CRM, **mesa de ayuda** (*help desk*) y algunas plataformas de gestión de OLT. A cambio, los datos viven fuera de la empresa y se depende de la continuidad del proveedor.

Una regla práctica bastante extendida: **comprar o suscribir lo que es igual en todos los telcos** (facturación, contabilidad, mesa de ayuda) y **construir lo que diferencia** (la experiencia de la app, la orquestación que hace única la instalación). Y, sea cual sea la opción, exigir siempre **APIs abiertas y documentadas**: un sistema que no se deja integrar termina obligando a alguien a copiar datos a mano.

> **En la práctica.** Antes de pedir un dato, pregunta cuál es su fuente de verdad: el plan y el precio están en el BSS; el puerto, la fibra y la caja, en el inventario; si el equipo está en línea, en la plataforma de la red. Pedirle a quien maneja ese sistema ahorra idas y vueltas, y evita decisiones tomadas con una copia vieja. Y si ves que tu área copia datos a mano de un sistema a otro, ese es un punto de integración pendiente: vale la pena señalarlo.

### Pruébate

- **¿Qué distingue a un BSS de un OSS?**
  Respuesta: El BSS se ocupa del cliente, el producto y el dinero (catálogo, CRM, órdenes, facturación, cobranza); el OSS, de la red y el servicio (inventario, aprovisionamiento, monitoreo, trabajo de campo).
- **¿Qué hace el orquestador entre los dos?**
  Respuesta: Traduce una orden comercial («activar este plan para este cliente») en las tareas técnicas que la red necesita, en el orden correcto, y avisa al BSS cuando el servicio queda activo.
- **¿Cuál es la cadena de datos del modelo SID?**
  Respuesta: Cliente, producto, servicio y recurso: el cliente compra un producto, que se implementa con servicios, que usan recursos de la red.
- **¿En qué tres grandes flujos divide eTOM la operación diaria?**
  Respuesta: Cumplimiento (de la venta al servicio funcionando), aseguramiento (que siga funcionando) y facturación (que se cobre bien).
- **¿Qué es la fuente de verdad de un dato?**
  Respuesta: El único sistema dueño de ese dato; los demás lo copian de él, y cuando hay diferencias, manda la fuente de verdad.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué partes de eTOM, SID y TAM se pueden leer gratis y cuáles están reservadas a los miembros del TM Forum?
   Pista: busca «TM Forum Frameworx» y «Open Digital Framework».
2. ¿Cómo funcionan Kafka o RabbitMQ y en qué se diferencia publicar un aviso en un bus de llamar directamente a la API de otro sistema?
   Pista: busca «patrón publicar y suscribir».
3. ¿Qué es un **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales) y cómo se conecta la facturación del BSS con la contabilidad de la empresa?
4. ¿Qué cláusulas de contrato (portabilidad de datos, salida, formatos) usan los telcos para reducir la **dependencia de un proveedor** (*vendor lock-in*)?
5. ¿Qué diferencia hay entre SaaS, PaaS e IaaS?
   Pista: compara qué parte administra el proveedor y qué parte tú en cada caso.

### Para saber más

- [BSS: los sistemas del negocio del operador, el curso que lo lleva a fondo](https://aaramirez.github.io/bss/temario.html) · curso
- [OSS: los sistemas que operan la red, el curso que lo lleva a fondo](https://aaramirez.github.io/oss/temario.html) · curso
- [OSS/BSS (Wikipedia)](https://es.wikipedia.org/wiki/OSS/BSS) · lectura
- [Business support system (Wikipedia, en inglés)](https://en.wikipedia.org/wiki/Business_support_system) · lectura
- [Operations support system (Wikipedia, en inglés)](https://en.wikipedia.org/wiki/Operations_support_system) · lectura
- [Enhanced Telecom Operations Map, eTOM (Wikipedia, en inglés)](https://en.wikipedia.org/wiki/Enhanced_Telecom_Operations_Map) · lectura
