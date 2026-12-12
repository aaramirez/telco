---
titulo: "Mapa de herramientas"
curso: "Cómo funciona un telco"
posicion: "Apéndice e"
url: https://aaramirez.github.io/telco/apendice-e-mapa-de-herramientas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Mapa de herramientas

*Qué tipo de sistema usa un operador para cada tarea, con ejemplos comerciales y de código abierto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/apendice-e-mapa-de-herramientas.html.

A lo largo del libro aparecen muchos nombres de sistemas: un **gestor de OLT** (*OLT manager*; la **OLT**, *Optical Line Terminal* o terminal de línea óptica, es el equipo de fibra de la central), un **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), un **NMS** (*Network Management System*, sistema de gestión de red), un **GIS** de planta (*Geographic Information System*, sistema de información geográfica), un **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente). Este apéndice los junta en un solo lugar. Para cada **familia de herramientas** dice para qué sirve, da algunos ejemplos comerciales y de **código abierto** (*open source*, software cuyo código se publica y se puede usar y modificar libremente), y señala el capítulo donde se explica cómo funciona.

Una advertencia importante: los productos que se nombran son **ejemplos del mercado**, elegidos porque son conocidos o tienen documentación pública. No son una recomendación ni dicen qué usa un operador en particular. Cada familia tiene muchas más opciones, y lo que importa es entender qué problema resuelve cada una, porque los nombres cambian y los problemas no.

> **Imagínalo así.** El taller de un mecánico. Hay una herramienta para cada trabajo: el gato para levantar el auto, el escáner para leer la computadora del motor, la llave de torque para apretar justo lo necesario. Nadie usa el gato para leer la computadora. Con los sistemas de un telco pasa lo mismo: cada familia hace bien una tarea, y el trabajo se complica cuando se le pide a una herramienta lo que le corresponde a otra.

## Cómo leer este mapa

Las familias están ordenadas por **capa de sistemas** (*systems layer*), la misma división del capítulo 33: primero las plataformas que le hablan directo a los equipos de la red, después las de operación (**OSS**, *Operations Support Systems*, sistemas de soporte a la operación), luego la **integración** (*integration layer*, el software que conecta a los demás) y al final las del negocio (**BSS**, *Business Support Systems*, sistemas de soporte al negocio) y los canales por donde llega el cliente. La figura las ubica a todas de un vistazo.

Para cada familia hay casi siempre tres caminos, como explica el capítulo 29: el **sistema del fabricante** de los equipos, un **servicio en la nube** (*cloud service*) que se paga por mes y una herramienta de **código abierto** que no cobra **licencia** (*license*, el permiso de uso que se paga) pero exige un equipo propio que la instale, la actualice y la cuide. Ninguno es gratis y ninguno es mejor en abstracto: depende del tamaño del operador y de su gente.

*Diagrama: **Las familias de herramientas en las capas de sistemas.** Cada franja es una capa, de la persona (arriba) a la red (abajo). Dentro de cada franja están las familias de herramientas que trabajan en ella, con el capítulo que las explica. Las flechas de la izquierda recuerdan que cada capa le pide cosas a la de abajo. Tres familias tienen una parte en dos franjas y comparten el color del borde: los **tickets** (cada caso registrado con número y estado) y su bandeja **omnicanal** (*omnichannel*, que junta todos los canales), la **gestión de técnicos** (*field service management*) y la app que lleva el técnico, y la **prueba de velocidad** (*speed test*), que el cliente lanza desde la app contra un servidor de la red. El **orquestador** (*orchestrator*, el programa que coordina a los demás sistemas) va punteado porque no es una herramienta que se compra por catálogo, pero sin él las demás no se hablan. Toca un recuadro para ir a su capítulo.* ([ver el diagrama](https://aaramirez.github.io/telco/apendice-e-mapa-de-herramientas.html#ape-diagrama-1))

## Red: las plataformas que le hablan a los equipos

Son las herramientas más cercanas a los equipos. Le hablan a la OLT, a la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de la casa), al **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha, el equipo que reconoce a cada cliente) o al **router** (enrutador) en sus propios protocolos, y casi todo lo que el cliente ve como «su servicio» pasa por alguna de ellas.

### Gestor de OLT

|  | Gestor de OLT |
|---|---|
| **Para qué sirve** | Autorizar las ONT nuevas con su perfil y su **VLAN** (*Virtual LAN*, red local virtual), ver la señal óptica y la causa de cada caída, y actuar sobre una ONT puntual: reiniciarla, cambiarle el perfil o darla de baja. |
| **Ejemplos comerciales** | SmartOLT (servicio en la nube que gestiona OLT de varias marcas); el sistema de gestión que vende cada fabricante para sus propias OLT. |
| **Código abierto** | No hay uno muy difundido. Algunos operadores construyen el suyo sobre las **API** (*Application Programming Interfaces*, interfaces de programación), la consola o el **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red) de cada fabricante. |
| **Dónde se explica** | [cap. 29](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html), con la **PON** (*Passive Optical Network*, red óptica pasiva) en el [cap. 18](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) y **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT) en el [cap. 28](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) |

### ACS (configuración remota del equipo de la casa)

|  | ACS |
|---|---|
| **Para qué sirve** | Configurar a distancia la parte de router del equipo del cliente por **TR-069** (*Technical Report 069* del Broadband Forum) o **USP** (*User Services Platform*, plataforma de servicios de usuario): el **Wi-Fi** (el nombre comercial de las redes inalámbricas IEEE 802.11), la cuenta de conexión, el **firmware** (el software interno del equipo), los reinicios y las pruebas desde la ONT. |
| **Ejemplos comerciales** | Plataformas de varios proveedores especializados (por ejemplo, Axiros o Friendly Technologies) y las de algunos fabricantes de equipos, que suman paneles de análisis del Wi-Fi y módulos para la app del cliente. |
| **Código abierto** | GenieACS, con interfaz web, API y reglas automáticas (*presets*). |
| **Dónde se explica** | [cap. 28](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) y [cap. 29](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html); en acción en el [cap. 41](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html) |

### RADIUS y AAA

|  | **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) y **AAA** (*Authentication, Authorization and Accounting*) |
|---|---|
| **Para qué sirve** | Responder al BNG quién es cada cliente, qué plan tiene y cuánto usó: autenticación, autorización y contabilidad. Es donde se aplican la velocidad, la suspensión por **mora** (*delinquency*, deuda vencida) y la reconexión. |
| **Ejemplos comerciales** | Servidores AAA comerciales como Radiator; plataformas de **control de políticas** (*policy control*) de los grandes fabricantes de red; muchas plataformas de gestión para **ISP** (*Internet Service Provider*, proveedor de servicios de Internet) traen su propio módulo RADIUS. |
| **Código abierto** | FreeRADIUS, el más usado del mundo, a veces con una interfaz web como daloRADIUS. |
| **Dónde se explica** | [cap. 20](https://aaramirez.github.io/telco/20-aaa-y-radius.html), con el BNG en el [cap. 19](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html) y el corte en el [cap. 44](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) |

### Pruebas de velocidad

|  | Pruebas de velocidad |
|---|---|
| **Para qué sirve** | Medir la bajada, la subida y la **latencia** (*latency*, el tiempo que tarda un paquete en ir y volver) entre un dispositivo y un servidor de pruebas. El operador también puede pedirle a la ONT que mida ella misma (**TR-143**, *Technical Report 143* del Broadband Forum), sin depender del Wi-Fi del cliente. |
| **Ejemplos comerciales** | Speedtest de Ookla, cuyos servidores de prueba puede alojar el propio operador dentro de su red; Fast.com; las pruebas integradas en los ACS comerciales. |
| **Código abierto** | LibreSpeed y OpenSpeedTest, para montar un servidor de pruebas propio; iperf3, la herramienta de los técnicos para medir entre dos equipos. |
| **Dónde se explica** | [cap. 13](https://aaramirez.github.io/telco/13-manos-a-la-obra.html), [cap. 26](https://aaramirez.github.io/telco/26-calidad-de-servicio.html) y [cap. 42](https://aaramirez.github.io/telco/42-no-tengo-internet.html) |

## Operación (OSS): vigilar, documentar y mandar a la calle

Estas familias no configuran al cliente uno por uno: vigilan la red completa, guardan lo que pasó, documentan qué hay y dónde, y organizan el trabajo de las **cuadrillas** (*field crews*, los equipos de técnicos de calle).

### NMS y monitoreo

|  | NMS y monitoreo |
|---|---|
| **Para qué sirve** | Consultar cada equipo cada pocos minutos, guardar el histórico, comparar con **umbrales** (*thresholds*, valores límite), alarmar y abrir tickets. Es la pantalla grande del **NOC** (*Network Operations Center*, centro de operaciones de red). |
| **Ejemplos comerciales** | PRTG, SolarWinds y los sistemas de monitoreo de cada fabricante. |
| **Código abierto** | Zabbix, LibreNMS y, para los **tableros** (*dashboards*), Grafana (no recolecta datos: los muestra). |
| **Dónde se explica** | [cap. 27](https://aaramirez.github.io/telco/27-gestion-de-red.html), [cap. 29](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) y [cap. 31](https://aaramirez.github.io/telco/31-el-noc.html) |

### Registros y respaldos

|  | Registros y respaldos |
|---|---|
| **Para qué sirve** | Dos tareas hermanas. Los **registros centralizados** (*centralized logging*) juntan el **Syslog** (el protocolo estándar con que los equipos envían sus mensajes de registro) de todos los equipos para buscar y alarmar en un solo lugar. Los **respaldos de configuración** (*configuration backups*) guardan cada noche cómo estaba cada equipo, con historial, para reemplazar uno dañado o ver qué cambió. |
| **Ejemplos comerciales** | Splunk para registros; Unimus o SolarWinds para respaldos de configuración. |
| **Código abierto** | Graylog, Elasticsearch u OpenSearch para registros; Oxidized y RANCID para respaldos. |
| **Dónde se explica** | [cap. 29](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) y [cap. 30](https://aaramirez.github.io/telco/30-automatizacion-de-red.html), con Syslog en el [cap. 27](https://aaramirez.github.io/telco/27-gestion-de-red.html) y la seguridad en el [cap. 32](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html) |

### Monitoreo de energía

|  | Monitoreo de energía |
|---|---|
| **Para qué sirve** | Vigilar **rectificadores** (*rectifiers*, que convierten la corriente alterna en continua para los equipos), baterías, generadores, temperatura y puertas de los nodos: falla de red eléctrica, batería baja, combustible bajo, puerta abierta. Es la cuenta regresiva de un nodo sin luz. |
| **Ejemplos comerciales** | Las controladoras y el software de cada fabricante de rectificadores, **UPS** (*Uninterruptible Power Supply*, sistema de alimentación ininterrumpida) y generadores; plataformas de gestión de sitios y de **centros de datos** (*data centers*), las llamadas **DCIM** (*Data Center Infrastructure Management*, gestión de infraestructura de centros de datos). |
| **Código abierto** | El mismo NMS de la red (Zabbix, LibreNMS) leyendo por SNMP las controladoras de energía; NUT (Network UPS Tools) para vigilar UPS. |
| **Dónde se explica** | [cap. 15](https://aaramirez.github.io/telco/15-energia-y-respaldo.html) y [cap. 31](https://aaramirez.github.io/telco/31-el-noc.html) |

### GIS e inventario de planta

|  | GIS e **inventario de planta** (*outside plant inventory*) |
|---|---|
| **Para qué sirve** | Dibujar sobre el mapa cada poste, **ducto** (*duct*), cable, caja, **splitter** (divisor óptico) y **fusión** (*fusion splice*, la unión de dos fibras con calor); responder si hay puerto libre cerca de una dirección, trazar el camino óptico de un cliente y saber a quién afecta un corte. |
| **Ejemplos comerciales** | OZMap, muy usado por proveedores de Internet de América Latina; otras plataformas de GIS para fibra, como IQGeo o 3-GIS; los mapas básicos que traen algunas plataformas de gestión para ISP. |
| **Código abierto** | QGIS, un GIS general sobre el que algunos operadores construyen su propio inventario de planta. |
| **Dónde se explica** | [cap. 37](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html), con el diseño de zonas nuevas en el [cap. 39](https://aaramirez.github.io/telco/39-construir-la-red.html) |

### IPAM (administración de direcciones IP)

|  | **IPAM** (*IP Address Management*) |
|---|---|
| **Para qué sirve** | Llevar el registro de qué bloques y qué **direcciones IP** (*IP addresses*, los números que identifican a cada equipo en la red) están usadas, libres o reservadas, junto con las VLAN y los equipos: la **fuente de verdad** (*source of truth*, el registro que manda cuando hay diferencias) del inventario lógico. Evita entregar dos veces la misma IP fija. |
| **Ejemplos comerciales** | Infoblox, BlueCat y el módulo de direcciones de SolarWinds. |
| **Código abierto** | NetBox (inventario lógico completo, con IPAM) y phpIPAM. |
| **Dónde se explica** | [cap. 37](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html), con las direcciones y los **pools** (conjuntos de direcciones que se reparten) en el [cap. 05](https://aaramirez.github.io/telco/05-ip.html) y el [apéndice G](https://aaramirez.github.io/telco/apendice-g-direccionamiento-ip.html) |

### Gestión de técnicos en campo

|  | Gestión de técnicos en campo |
|---|---|
| **Para qué sirve** | Convertir cada instalación o reparación en una **orden de trabajo** (*work order*), asignarla a la cuadrilla correcta según zona, habilidad y agenda, y recoger del celular del técnico la serie de la ONT, la potencia medida, las fotos y la firma. |
| **Ejemplos comerciales** | Salesforce Field Service, ServiceNow Field Service Management y Microsoft Dynamics 365 Field Service; las apps para técnicos que traen los GIS de planta y las plataformas de gestión para ISP. |
| **Código abierto** | Hay pocas opciones completas. Se suelen combinar las órdenes de trabajo de una **mesa de ayuda** (*help desk*) abierta, como GLPI, con un rastreador de vehículos como Traccar. |
| **Dónde se explica** | [cap. 36](https://aaramirez.github.io/telco/36-oss.html), con la instalación de punta a punta en el [cap. 40](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html) |

## Integración: el pegamento entre sistemas

### Automatización

|  | **Automatización** (*automation*) |
|---|---|
| **Para qué sirve** | Convertir un cambio repetitivo en un programa que se prueba, se aplica por lotes, se registra y se puede deshacer: **scripts** (pequeños programas que ejecutan pasos en orden), recetas de **estado deseado** (*desired state*) y llamadas a las APIs de las plataformas. Junto con el orquestador, es lo que evita copiar datos de una pantalla a otra. |
| **Ejemplos comerciales** | Red Hat Ansible Automation Platform; Cisco NSO; las plataformas de automatización de los propios fabricantes de red. |
| **Código abierto** | Ansible, Salt y Nornir; bibliotecas de Python como Netmiko, Scrapli, NAPALM y ncclient. |
| **Dónde se explica** | [cap. 30](https://aaramirez.github.io/telco/30-automatizacion-de-red.html), con el orquestador en el [cap. 38](https://aaramirez.github.io/telco/38-el-orquestador.html) y las APIs en el [cap. 09](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html) |

## Negocio (BSS) y canales: el cliente, el producto y el dinero

### Gestión de ISP y facturación

|  | Gestión de ISP y **facturación** (*billing*) |
|---|---|
| **Para qué sirve** | Llevar el catálogo de planes, facturar, registrar pagos, **conciliar** (*reconcile*, asociar cada pago a la cuenta correcta), avisar la mora y ordenar el corte y la reconexión. Se conecta con las **pasarelas de pago** (*payment gateways*: tarjetas, transferencias y billeteras digitales) y con la **factura electrónica** (*e-invoicing*) de cada país. |
| **Ejemplos comerciales** | Los proveedores de Internet pequeños y medianos suelen usar una **plataforma de gestión para ISP**, que junta en un solo producto la ficha del cliente, la facturación, la cobranza, el corte automático y los tickets. Hay varias en la región, comerciales y desarrolladas dentro y fuera de América Latina. Los operadores grandes, en cambio, arman su BSS con sistemas de facturación especializados e integrados entre sí. |
| **Código abierto** | También existen plataformas abiertas de gestión para ISP y módulos de facturación dentro de sistemas de gestión empresarial abiertos. Cobrar exige adaptarse a los impuestos y a la factura electrónica de cada país, así que casi siempre requieren trabajo local. |
| **Dónde se explica** | [cap. 34](https://aaramirez.github.io/telco/34-bss.html), con el cambio de plan en el [cap. 43](https://aaramirez.github.io/telco/43-cambio-de-plan.html) y el ciclo de cobro en el [cap. 44](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) |

### CRM

|  | CRM |
|---|---|
| **Para qué sirve** | La ficha del cliente: quién es, qué tiene contratado en cada dirección, a quién se le cobra y qué contactos tuvo con el operador. Es la pantalla más usada de todo el operador. |
| **Ejemplos comerciales** | Salesforce, Microsoft Dynamics 365 y HubSpot; muchas plataformas de gestión para ISP traen su propio CRM. |
| **Código abierto** | SuiteCRM y Odoo (edición comunitaria). |
| **Dónde se explica** | [cap. 34](https://aaramirez.github.io/telco/34-bss.html), con su integración en la atención en el [cap. 35](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) |

### Tickets y atención omnicanal

|  | Tickets y atención omnicanal |
|---|---|
| **Para qué sirve** | Convertir cada contacto (llamada, WhatsApp, chat, app) en un ticket con estado, prioridad, **nivel** (*tier*, de soporte) y reloj de **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio: el plazo comprometido), y juntar todos los canales en una sola historia del cliente. |
| **Ejemplos comerciales** | Zendesk, Freshdesk y Jira Service Management; los módulos de tickets de muchos CRM y plataformas para ISP. |
| **Código abierto** | GLPI y osTicket para la mesa de ayuda; Chatwoot para juntar WhatsApp, chat web, redes sociales y correo en una bandeja compartida. |
| **Dónde se explica** | [cap. 35](https://aaramirez.github.io/telco/35-atencion-al-cliente.html), con el diagnóstico en el [cap. 42](https://aaramirez.github.io/telco/42-no-tengo-internet.html) y las caídas masivas en el [cap. 31](https://aaramirez.github.io/telco/31-el-noc.html) |

## Antes de elegir una herramienta

Sea cual sea la familia, el capítulo 29 propone mirar tres cosas antes de decidir, y valen para todas:

1. **¿Tiene API?** Una herramienta que no se deja integrar obliga a copiar datos a mano, y cada copia es un error esperando ocurrir.
2. **¿Se puede sacar la información?** Si un día se cambia de herramienta, los clientes, los equipos y el historial tienen que poder exportarse completos.
3. **¿Qué pasa si se cae una hora?** Un CRM caído molesta; un RADIUS caído deja sin servicio a todo el que intente conectarse. Cuanto más cerca de la red, más alta tiene que ser la **disponibilidad** (*availability*, el porcentaje del tiempo en que funciona).

A eso se suma una pregunta de organización: **quién manda en cada dato**. Si la dirección del cliente vive en el CRM, en el GIS y en la orden del técnico, una sola de esas herramientas debe ser la fuente de verdad y las demás copiarla de ella (capítulo 33).

> **En la práctica.** Cuando un dato no aparece donde lo buscas, este mapa ayuda a saber a qué pantalla ir y a quién preguntar. La potencia óptica de una ONT vive en el gestor de OLT; el Wi-Fi del cliente, en el ACS; si su cuenta está suspendida, en RADIUS y en el sistema de facturación; dónde está su caja, en el GIS de planta; y si hay una falla masiva en su zona, en el monitoreo del NOC. Saber qué familia de herramientas responde cada pregunta ahorra llamadas entre áreas, aunque los nombres de los productos cambien de un operador a otro.
