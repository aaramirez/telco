---
titulo: "Seguridad en un telco"
curso: "Cómo funciona un telco"
posicion: "Capítulo 32 de 49"
url: https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Seguridad en un telco

*Un telco protege tres cosas a la vez (su red, los datos de sus clientes y la continuidad del servicio), y las amenazas van desde el robo de cable hasta los ataques de denegación de servicio y el fraude.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html.

El capítulo 12 explicó la **ciberseguridad** (*cybersecurity*) desde los ojos de una persona: claves, candados y correos falsos. Este capítulo la mira desde el otro lado del mostrador. Un operador de telecomunicaciones no solo tiene que cuidar sus propias computadoras: es el dueño de los caminos por donde pasa la información de cientos de miles de personas, guarda sus datos personales y, si su red se cae, se caen con ella hospitales, comercios y casas.

Por eso la seguridad en un telco no es un departamento aparte. Es una forma de trabajar que toca al técnico que abre una caja en la calle, al ingeniero que configura un **router** (enrutador), el equipo que decide por dónde va el tráfico, al agente que atiende una llamada y a quien diseña un sistema nuevo.

> **Imagínalo así.** Un banco: bóveda, cámaras, control de acceso del personal, procedimientos ante un asalto y auditorías. Ninguna de esas medidas alcanza sola. La bóveda no sirve si el cajero le da la llave a cualquiera, y las cámaras no sirven si nadie revisa las grabaciones. La fuerza está en tenerlas todas a la vez.

*Diagrama: **Dónde estamos.** La seguridad no vive en una capa ni en un tramo: atraviesa todo el mapa. Hay amenazas físicas (alguien corta o roba la fibra), de red (un ataque que inunda los enlaces), en los equipos de la casa y en las aplicaciones y los datos. Por eso este capítulo enciende todas las capas y todas las estaciones.* ([ver el diagrama](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html#32-diagrama-1))

## Qué se protege y de quién

Un telco protege tres cosas, y conviene nombrarlas porque a veces compiten entre sí:

- **La red y sus equipos**: que nadie los dañe, los robe ni los controle sin permiso.
- **Los datos de los clientes**: quiénes son, dónde viven, cuánto pagan, a qué hora se conectan, qué claves tienen.
- **La continuidad del servicio**: que la red siga funcionando aunque algo falle o alguien la ataque.

Los especialistas resumen las tres propiedades que se cuidan con una sigla conocida, **CIA** en inglés (*Confidentiality, Integrity, Availability*): **confidencialidad** (*confidentiality*: que solo vea quien debe), **integridad** (*integrity*: que nadie cambie lo que no debe) y **disponibilidad** (*availability*: que funcione cuando se necesita).

¿Y de quién se protege? La lista es más variada de lo que parece:

- **Ladrones de cable y equipos**, que buscan cobre, baterías o equipos para revender.
- **Atacantes desde Internet**, que inundan la red con tráfico basura, buscan equipos mal configurados o prueban claves.
- **Defraudadores**, que intentan usar el servicio sin pagar, suplantar a un cliente o revender accesos.
- **Personas de adentro**: empleados o contratistas que consultan datos por curiosidad, por dinero o por error.
- **Accidentes**: una retroexcavadora, una tormenta o un cambio mal hecho. No son ataques, pero la respuesta se parece.

*Diagrama: **Defensa en capas.** Cada fila es una barrera distinta, de la calle a las personas. Un atacante, la flecha, tiene que atravesarlas todas para llegar a lo que se protege, y cada barrera puede detenerlo. Los colores repiten los de las capas de red cuando la barrera trabaja en esa capa: la seguridad física en la física, la segmentación con **VLAN** (*Virtual LAN*, red local virtual) en la de enlace, los filtros y el **cortafuegos** (*firewall*), el equipo que deja pasar o bloquea tráfico según reglas, en la de red, y las cuentas y los datos en la de aplicación. Cada barrera se explica más abajo.* ([ver el diagrama](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html#32-diagrama-3))

## Seguridad física de la planta

La amenaza más antigua de un operador no viene de Internet sino de la calle. La **planta externa** (*outside plant*: fibras, postes, cajas, gabinetes y **nodos**, *nodes*, los locales donde el operador instala sus equipos) está repartida por toda la ciudad, a la vista de todos.

- **Robo y vandalismo.** Las baterías de los gabinetes y el cobre de las redes antiguas tienen valor de reventa. La fibra no lo tiene, pero a veces se corta igual por confusión con el cobre o por vandalismo.
- **Acceso a nodos y centrales.** Las salas donde viven la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo que atiende a las casas de una zona, los routers y los servidores tienen puertas con control de acceso, cámaras, registro de quién entra y a qué hora, y alarmas de apertura que llegan al **NOC** (*Network Operations Center*, centro de operaciones de red).
- **Cajas en la calle.** Las cajas de distribución y los **splitters** (divisores ópticos) llevan cierres que solo abre personal autorizado. Una caja abierta sin orden de trabajo es una alarma.
- **Ambiente.** La protección contra incendio, agua y temperatura también es seguridad física: protege la disponibilidad.

Un detalle importante: muchos ataques digitales empiezan por un acceso físico. Quien llega a un **puerto de consola** (*console port*), la entrada física para configurar un equipo, puede tomar su control, por eso los puertos de gestión no se dejan al alcance.

## Ataques a la red: DDoS, suplantación, equipos vulnerables

### Denegación de servicio (DDoS)

Un **ataque de denegación de servicio distribuido** (**DDoS**, *Distributed Denial of Service*) es la versión digital de mil camiones que estacionan a la vez frente a una tienda: nadie roba nada, pero los clientes de verdad no pueden entrar. Miles de equipos, casi siempre cámaras, routers o computadoras infectadas que forman una **botnet** (red de robots), una red de equipos infectados que alguien controla a distancia, mandan a la vez tráfico basura hacia una víctima. Si el tráfico supera la capacidad del enlace, que se mide en **Gbps** (*gigabits per second*, gigabits por segundo, miles de millones de bits por segundo), todo lo que pasa por ese enlace se ahoga, incluido el tráfico de clientes que no tenían nada que ver.

Para un telco, la víctima puede ser un cliente (un comercio, un servidor de juegos) o la propia red: su **DNS** (*Domain Name System*, sistema de nombres de dominio), su **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha) o sus enlaces a Internet. Las defensas típicas van de la más tosca a la más fina:

- **Agujero negro** (*blackhole*): se descarta todo el tráfico hacia la dirección atacada. Salva al resto de la red, pero la víctima queda desconectada: el atacante logra su objetivo.
- **Filtros en el borde** (*edge*), la frontera de la red con otras redes: se descarta tráfico que tiene una forma reconocible de ataque (ciertos puertos o protocolos), en los routers de entrada o pidiéndole al proveedor de Internet que lo filtre antes.
- **Centro de limpieza** (*scrubbing*): se desvía el tráfico de la víctima hacia equipos especializados que separan lo legítimo de lo malicioso y devuelven solo lo limpio. Lo ofrecen proveedores especializados o se instala en la propia red.

> **Laboratorio interactivo: Ataque de denegación de servicio**
>
> Mueve el tamaño del ataque y mira cómo se llena el enlace de entrada. Después prueba cada defensa: ¿cuál salva al resto de los clientes?, ¿cuál salva también a la víctima?
>

>
> Se usa en la página: https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html#32-lab-2

*Diagrama: **Cómo se detiene un DDoS con un centro de limpieza.** La botnet inunda la red; el detector, que mira muestras del tráfico de los routers de borde, nota el salto y avisa. El operador anuncia por **BGP** (*Border Gateway Protocol*, protocolo de pasarela de frontera) que el tráfico hacia la víctima entre por el centro de limpieza, que descarta lo malicioso y devuelve solo lo legítimo. Cuando el ataque termina, el desvío se retira.* ([ver el diagrama](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html#32-diagrama-6))

### Suplantación y equipos vulnerables

La **suplantación** (*spoofing*) es mandar paquetes con una dirección de origen falsa, como un sobre con remitente inventado. Se usa para esconder al atacante y para los ataques de **reflexión** (*reflection*): el atacante le hace preguntas cortas a miles de servidores mal configurados poniendo como remitente la dirección de la víctima, y todos le responden a ella con respuestas grandes. Un operador responsable filtra en su red los paquetes que salen con direcciones que no le pertenecen; esa buena práctica se conoce como **BCP 38** (*Best Current Practice 38*, mejor práctica actual 38, un documento del IETF, el organismo de normas de Internet) y la promueven iniciativas como **MANRS** (*Mutually Agreed Norms for Routing Security*, normas acordadas mutuamente para la seguridad del enrutamiento).

*Diagrama: **Un ataque de reflexión y dónde lo corta BCP 38.** El tiempo corre hacia abajo. Arriba, sin filtro: el atacante manda preguntas cortas con el remitente de la víctima, su operador las deja salir, los servidores mal configurados creen que pregunta la víctima y le mandan a ella respuestas decenas de veces más grandes. Abajo, con BCP 38: el router de salida del operador del atacante ve que esa dirección no pertenece a su red y descarta el paquete. Los servidores nunca reciben la pregunta y la víctima no recibe nada.* ([ver el diagrama](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html#32-diagrama-8))

Los **equipos vulnerables** son la otra gran puerta: un router con una falla de software conocida y sin actualizar, una interfaz de gestión abierta a Internet o una clave de fábrica que nadie cambió. Por eso los equipos del operador se gestionan desde una **red de gestión separada** (*management network*), a la que no se llega desde Internet, y se mantienen al día.

### Práctica (en el navegador): Mira qué redes todavía dejan salir paquetes con remitente falso

El proyecto **Spoofer**, del centro de investigación **CAIDA** (*Center for Applied Internet Data Analysis*, Centro de Análisis Aplicado de Datos de Internet) de la Universidad de California en San Diego, mide en todo el mundo qué redes filtran la suplantación (es decir, cumplen BCP 38) y cuáles no, con pruebas que hacen voluntarios. Abre sus [resultados por país](https://spoofer.caida.org/country_stats.php), en inglés.

1. Mira el mapa: los países en verde tienen pocas redes que permiten la suplantación; los que van hacia el rojo, más.
2. En la tabla, busca tu país y los de la región. Una de las columnas *Spoofing* dice cuántos bloques de direcciones probados dejaron salir paquetes con remitente falso, y qué porcentaje del total son.
3. Compara la cantidad de bloques probados entre países: ¿hay muchos datos o pocos?

**Qué observar:** aunque BCP 38 existe desde el año 2000, todavía hay redes que no filtran, y cada una puede servir de base para ataques de reflexión contra cualquiera. También verás países con muy pocas pruebas, donde el porcentaje dice poco. Basta con mirar los resultados: no hace falta descargar ni ejecutar el programa de prueba del proyecto.

## Seguridad de los equipos de la casa

El operador tiene cientos de miles de equipos en casas de clientes: **ONT** (*Optical Network Terminal*, terminal de red óptica), que terminan la fibra; routers **Wi-Fi**, la red inalámbrica de la casa según la norma IEEE 802.11; y **decodificadores** (*set-top boxes*) de televisión. Son la parte de la red más numerosa y la menos vigilada, y por eso las botnets los buscan.

Las reglas básicas para un parque de equipos seguro:

- **Sin claves de fábrica iguales.** Cada equipo sale con su propia clave de Wi-Fi y de administración, impresa en su etiqueta.
- **Gestión cerrada.** La página de administración del equipo no se ve desde Internet, y la gestión remota del **ACS** (*Auto Configuration Server*, servidor de autoconfiguración, capítulo 28) usa canales cifrados y autenticados.
- **Firmware** (el software interno del equipo) **al día.** El ACS permite actualizar miles de equipos por lotes, con piloto, como en el capítulo 30.
- **Autenticación en la red.** La OLT solo acepta ONT autorizadas, identificadas por su número de serie o una clave, y el BNG solo da servicio a quien **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) reconoce (capítulo 20). Así se evita que alguien conecte un equipo robado o clonado.
- **Vigilar lo raro.** Un equipo de cliente que de pronto manda tráfico a miles de destinos probablemente está infectado. Detectarlo y avisar al cliente protege a todos.

## Datos de clientes y privacidad

Un telco sabe mucho de sus clientes: su nombre y documento, su dirección, su número de cuenta, cuánto paga, cuándo se conecta y, en algunos sistemas, hasta la clave de su Wi-Fi. Esos datos son útiles para atenderlo bien y, en manos equivocadas, peligrosos: sirven para estafas, **suplantación de identidad** (*identity theft*) o simple acoso.

Los principios para cuidarlos son pocos y sencillos:

- **Mínimo necesario.** Se recoge y se muestra solo lo que hace falta para la tarea. Al agente que cambia un plan no le hace falta ver el historial de navegación.
- **Cifrado** (*encryption*). Los datos viajan y se guardan cifrados, sobre todo los más sensibles, como claves y datos de pago.
- **Quién y para qué.** Cada consulta tiene un motivo de trabajo. Mirar la cuenta de un vecino o de una persona famosa «por curiosidad» es una falta grave, aunque el sistema lo permita.
- **Cuidado con la verificación de identidad.** Muchas estafas empiezan con una llamada a atención al cliente haciéndose pasar por el titular para cambiar un dato o pedir una clave. Las preguntas de verificación existen por eso.
- **Retención** (*retention*) **y borrado.** Los datos se guardan el tiempo que exige la ley y el negocio, no para siempre.

*Diagrama: **Qué dato ve cada rol.** Las filas son datos de un cliente y las columnas, cuatro roles de ejemplo. Un cuadro lleno quiere decir que ese rol ve el dato; uno punteado, que lo ve solo en parte o con un **ticket** (caso registrado en el sistema de atención) que lo justifique, y que la consulta queda registrada; uno vacío, que no lo ve. La última fila está vacía para todos: lo que el cliente navega no lo mira nadie.* ([ver el diagrama](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html#32-diagrama-7))

### Práctica (en la terminal): Comprueba el cifrado de un sitio y quién lo garantiza

Cuando un sitio dice que tus datos «viajan cifrados», usa **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), el del candado del capítulo 12, y presenta un **certificado** (*certificate*) firmado por una autoridad que da fe de que el sitio es quien dice ser. Puedes verlo tú mismo, solo leyendo:

```
# Windows (PowerShell)
$t = [Net.Sockets.TcpClient]::new("www.wikipedia.org", 443)
$s = [Net.Security.SslStream]::new($t.GetStream())
$s.AuthenticateAsClient("www.wikipedia.org")
$s.SslProtocol
$s.RemoteCertificate.Subject
$s.RemoteCertificate.Issuer
$s.RemoteCertificate.GetExpirationDateString()
$t.Close()

# macOS y Linux
openssl s_client -connect www.wikipedia.org:443 -servername www.wikipedia.org < /dev/null
openssl s_client -connect www.wikipedia.org:443 -servername www.wikipedia.org < /dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -enddate
```

1. Busca la versión del protocolo: `Tls13` en Windows; `Protocol` y `TLSv1.3` en la salida del primer comando de `openssl`.
2. Busca a quién se emitió el certificado (`Subject` o `subject=`) y quién lo firmó (`Issuer` o `issuer=`).
3. Busca hasta cuándo vale (la última línea en Windows, `notAfter=` con `openssl`). Repite todo cambiando `www.wikipedia.org` por `example.com`.

**Qué observar:** el certificado dura apenas unos meses y lo firma una autoridad distinta del sitio: así la identidad se verifica sin que nadie tenga que intervenir. Es el mismo tipo de cifrado que protege los datos de los clientes cuando viajan entre la app del operador y sus sistemas. Si tienes Git para Windows, los comandos de `openssl` también funcionan en Git Bash.

## Accesos por rol y trazabilidad

En un telco cientos de personas usan los mismos sistemas, pero no todas necesitan lo mismo. El **control de acceso por rol** (**RBAC**, *Role-Based Access Control*) asigna permisos a funciones, no a personas: el rol «agente de atención» puede ver el estado de la conexión y reiniciar el equipo; el rol «soporte de segundo nivel» puede además cambiar el Wi-Fi; el rol «ingeniero de red» puede cambiar configuraciones de la OLT. Cuando una persona cambia de puesto, cambia de rol, y sus permisos cambian con él. Es el **principio de mínimo privilegio** (*principle of least privilege*): cada uno puede hacer lo que su trabajo requiere y nada más.

Junto a los roles, tres prácticas completan el cuadro:

- **Identidad fuerte.** Cuentas personales, nunca compartidas, con un **segundo factor** (*second factor*: un código en el celular, además de la clave) para entrar a los sistemas críticos.
- **Puerta única a los equipos.** Los ingenieros no entran a los routers desde su computadora, sino a través de un servidor intermedio, llamado **bastión** o *jump server*, que verifica quién es y registra todo lo que hace.
- **Registro de auditoría** (*audit log*). Cada consulta y cada cambio queda anotado: quién, qué, sobre qué cliente o equipo, cuándo y desde dónde. El registro se guarda donde nadie puede editarlo, ni siquiera los administradores.

*Diagrama: **Accesos por rol y registro de auditoría.** A la izquierda, personas con distintos roles. Todas entran por el mismo control de identidad, con segundo factor, que les asigna sus permisos. Desde ahí llegan a las consolas de operación, que actúan sobre la ONT de la casa a través del ACS, o, a través del bastión y por una conexión remota cifrada, a los equipos de red: la OLT, el BNG y el núcleo de la red. Cada acción, en cualquier punto, deja una línea en el registro de auditoría, que alimenta las alertas y las revisiones periódicas.* ([ver el diagrama](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html#32-diagrama-5))

*Diagrama: **Un ingeniero entra a un router, paso a paso.** El tiempo corre hacia abajo. El ingeniero se identifica con su clave y el código del celular; el control de identidad le asigna su rol. Recién entonces pide al bastión entrar a un router. El bastión comprueba que su rol lo permite, anota la entrada en el registro y abre la conexión con su propia credencial: el ingeniero nunca conoce la clave del equipo. Cada comando pasa por el bastión, que lo anota antes de entregarlo.* ([ver el diagrama](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html#32-diagrama-9))

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región usa una consola de operación para gestionar los equipos de sus clientes. Un agente de primer nivel puede ver si la ONT está en línea y reiniciarla, pero no puede ver la clave del Wi-Fi: esa función está reservada a un rol de soporte, y cada vez que alguien la consulta, la consola registra quién fue, de qué cliente, a qué hora y con qué ticket. Lo mismo ocurre con cada cambio de configuración. Cuando un cliente reclama que alguien cambió el nombre de su red sin su permiso, el operador puede responder con certeza qué pasó: si fue el propio cliente desde la app, un agente con un ticket abierto o nadie. Y la revisión mensual de los registros detecta consultas que no tienen un ticket que las justifique.

### Práctica (en la terminal): Comprueba si una clave de ejemplo ya está filtrada

Las claves robadas en filtraciones circulan en listas que los atacantes prueban en todas partes; por eso la identidad fuerte pide algo más que una clave. El servicio público **Pwned Passwords** permite consultar si una clave aparece en esas listas sin enviarla: se mandan solo los cinco primeros caracteres de su **resumen** (*hash*), una huella matemática de la clave de la que no se puede volver atrás. Usa una clave de ejemplo, nunca una tuya ni de la empresa. El resumen **SHA-1** (*Secure Hash Algorithm 1*, algoritmo de resumen seguro 1) de la clave `123456` es este:

```
7C4A8D09CA3762AF61E59520943DC26494F8941B
```

Pide al servicio los resúmenes que empiezan como el tuyo y busca entre ellos el resto:

```
# Windows (PowerShell)
curl.exe -s https://api.pwnedpasswords.com/range/7C4A8 | findstr D09CA37

# macOS y Linux
curl -s https://api.pwnedpasswords.com/range/7C4A8 | grep D09CA37
```

1. El servicio devuelve cerca de dos mil resúmenes que empiezan con `7C4A8`, y es tu computadora la que busca el tuyo entre ellos.
2. El número después de los dos puntos es cuántas veces apareció esa clave en filtraciones.
3. Si quieres probar otra palabra inventada, calcula su resumen con Python usando el comando de abajo. Los cinco primeros caracteres van en la dirección y el resto, en la búsqueda.

```
# Windows
python -c "import hashlib; print(hashlib.sha1(b'hola2026').hexdigest().upper())"

# macOS y Linux
python3 -c "import hashlib; print(hashlib.sha1(b'hola2026').hexdigest().upper())"
```

**Qué observar:** `123456` aparece más de doscientos millones de veces: una clave así la adivina cualquiera en segundos. Por eso los sistemas críticos de un telco piden un segundo factor: aunque la clave se filtre, sola no alcanza. Y fíjate en el truco del servicio: nunca recibió la clave ni su resumen completo.

## Respuesta a incidentes

Por más defensas que haya, algún **incidente de seguridad** (*security incident*) va a ocurrir: un equipo infectado, una cuenta robada, una base de datos expuesta. Lo que distingue a una organización madura es **tener un plan antes**, igual que un edificio tiene un plan de evacuación antes del incendio.

Uno de los marcos más usados es la versión clásica de la guía del **NIST** (*National Institute of Standards and Technology*, Instituto Nacional de Estándares y Tecnología) de Estados Unidos, la SP 800-61 revisión 2. Ordena la respuesta en cuatro fases; aquí la tercera se parte en dos para verla mejor:

1. **Preparar.** Tener el equipo, las herramientas, los contactos y el plan escritos y practicados.
2. **Detectar y analizar.** Notar algo raro (una alerta, un aviso de un cliente) y confirmar si es un incidente real y de qué tamaño.
3. **Contener.** Detener el daño: aislar un equipo, bloquear una cuenta, cortar un acceso. Primero se frena, después se investiga a fondo.
4. **Erradicar y recuperar.** Eliminar la causa (el programa malicioso, la clave filtrada) y volver a la normalidad con cuidado.
5. **Aprender.** Revisar qué pasó sin buscar culpables y cambiar lo necesario para que no se repita.

En los operadores grandes, esta tarea la coordina un **SOC** (*Security Operations Center*, centro de operaciones de seguridad), primo del NOC del capítulo 31: el NOC vigila que la red funcione; el SOC, que nadie la esté usando mal.

*Diagrama: **Respuesta a un incidente de seguridad.** Una alerta muestra que una cuenta de soporte consulta cientos de clientes a deshoras. El equipo de seguridad confirma que no es normal y bloquea la cuenta; el área dueña del sistema revisa qué datos se vieron; dirección y legal deciden a quién avisar, incluidos el regulador y los clientes afectados si la ley lo exige. Al final, la revisión deja cambios concretos.* ([ver el diagrama](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html#32-diagrama-4))

## Regulación y cumplimiento

Los telcos son de las empresas más reguladas, y la seguridad no es la excepción. Aunque las reglas cambian de un país a otro, casi todas las legislaciones de la región piden cosas parecidas:

- **Protección de datos personales.** Leyes que dicen qué datos se pueden recoger, para qué, por cuánto tiempo y qué derechos tiene el cliente para consultarlos, corregirlos o pedir que se borren.
- **Secreto de las comunicaciones.** El operador transporta las comunicaciones de sus clientes, pero no puede mirarlas ni entregarlas a nadie sin una orden de una autoridad competente.
- **Aviso de incidentes.** En muchos países hay que avisar al regulador, y a veces a los clientes, cuando se filtran datos o hay una caída grave del servicio.
- **Continuidad del servicio.** Obligaciones de disponibilidad, planes ante emergencias y, en algunos casos, prioridad para servicios de emergencia.

Cumplir no es solo evitar multas. Las auditorías obligan a revisar que los controles existan y funcionen. El capítulo 47 vuelve sobre la regulación con más detalle.

> **En la práctica.** Si trabajas en un telco, manejas datos de clientes, aunque sea solo su nombre y su dirección. Los controles que a veces parecen trabas (no poder ver la clave del Wi-Fi, tener que justificar una consulta con un ticket, pedir datos de verificación a quien llama) existen para evitar estafas, filtraciones y multas. Si recibes una llamada o un correo que te pide saltarte uno de esos pasos con urgencia, sospecha: es la forma más común de engaño. Y si ves algo raro, avísalo a seguridad: un aviso temprano vale más que cualquier investigación.

### Pruébate

- **¿Cuáles son las tres cosas que protege un telco?**
  Respuesta: Su red y sus equipos, los datos de sus clientes y la continuidad del servicio.
- **¿Por qué el agujero negro (blackhole) detiene un DDoS pero no salva a la víctima?**
  Respuesta: Porque descarta todo el tráfico hacia la dirección atacada, el malo y el bueno: el resto de la red se salva, pero la víctima queda desconectada igual.
- **¿Qué es la suplantación (spoofing) y cómo ayuda un operador a frenarla?**
  Respuesta: Mandar paquetes con una dirección de origen falsa. El operador filtra los paquetes que salen de su red con direcciones que no le pertenecen (BCP 38).
- **¿Qué significa el principio de mínimo privilegio?**
  Respuesta: Que cada persona tiene solo los permisos que su trabajo requiere, asignados por su rol, y nada más.
- **¿Para qué sirve el registro de auditoría?**
  Respuesta: Para saber quién consultó o cambió qué, sobre qué cliente, cuándo y desde dónde, y así detectar abusos y responder reclamos con certeza.
- **En la respuesta a un incidente, ¿qué se hace primero: investigar a fondo o contener?**
  Respuesta: Contener: primero se frena el daño (aislar, bloquear) y después se investiga y se corrige la causa.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo aplica un router el filtrado de BCP 38?
   Pista: busca qué es **uRPF** (*unicast Reverse Path Forwarding*) y en qué se diferencia de una lista de acceso.
2. ¿Qué fue la botnet Mirai, en 2016, qué tipo de equipos infectó y cómo entraba en ellos?
   Pista: relaciónalo con las claves de fábrica.
3. ¿Cómo le pide un operador a su proveedor de Internet que descarte el tráfico hacia una dirección atacada antes de que llegue a su red?
   Pista: busca «RTBH» y «comunidades BGP».
4. ¿Qué es el fraude de duplicado de SIM (*SIM swapping*) y qué controles usa un operador móvil para evitarlo?
5. ¿Qué ley de protección de datos personales rige en tu país, desde cuándo y qué autoridad la vigila?
6. ¿Qué cambió en la versión 3 de la guía NIST SP 800-61, publicada en 2025, respecto de las fases clásicas de respuesta a incidentes?
   Pista: busca su relación con el «NIST Cybersecurity Framework 2.0».

### Para saber más

- [Ataque de denegación de servicio (Wikipedia)](https://es.wikipedia.org/wiki/Ataque_de_denegaci%C3%B3n_de_servicio) · lectura
- [Ataques DDoS: qué son y cómo protegerse (INCIBE)](https://www.incibe.es/empresas/blog/ataques-ddos) · lectura
- [Guía de respuesta a incidentes NIST SP 800-61 (en inglés)](https://csrc.nist.gov/pubs/sp/800/61/r3/final) · lectura
- [MANRS: buenas prácticas de seguridad para operadores de red (en inglés)](https://manrs.org/) · lectura
