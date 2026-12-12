---
titulo: "Ruta de estudio sugerida"
curso: "Cómo funciona un telco"
posicion: "Apéndice f"
url: https://aaramirez.github.io/telco/apendice-f-ruta-de-estudio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ruta de estudio sugerida

*Recorridos cortos por el libro según el área en que trabajas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/apendice-f-ruta-de-estudio.html.

El libro está pensado para leerse de principio a fin: cada parte se apoya en la anterior. Pero leerlo completo lleva unas trece horas, y no todo pesa lo mismo para todas las áreas. A quien vende le sirve más entender el **Wi-Fi** de la casa (el nombre comercial de las redes inalámbricas IEEE 802.11) que el **routing** (enrutamiento, cómo se eligen los caminos) del **core** (núcleo de la red); a quien trabaja en el **NOC** (*Network Operations Center*, centro de operaciones de red), al revés.

Este apéndice propone **un recorrido por área**. Cada uno tiene dos listas: los capítulos **imprescindibles**, en el orden en que conviene leerlos, con una línea de lo que te llevas de cada uno; y los **recomendados**, para seguir cuando termines. Los tiempos salen de contar las palabras de cada capítulo a unas 200 palabras por minuto, redondeados a cinco minutos; no incluyen el tiempo de jugar con los laboratorios, hacer las prácticas ni buscar las preguntas para investigar, que vale la pena.

> **Imagínalo así.** Un museo grande. Nadie lo recorre entero en una tarde: en la entrada te dan rutas de una hora según lo que te interesa, la de pintura, la de escultura o la de los imprescindibles. Cada ruta pasa por las mismas salas en otro orden y se salta algunas. Si un día vuelves, puedes hacer otra ruta, o el museo completo.

## Cómo usar estas rutas

- **Empieza siempre por el capítulo 1.** Casi todas las rutas lo incluyen porque es el mapa del resto: el viaje de un clic, de la casa al servidor y de vuelta.
- **Respeta el orden de los imprescindibles.** No siempre es el orden del libro: a veces conviene ver primero un proceso completo y después el sistema que lo hace posible.
- **Si un término no te suena**, búscalo en el glosario (apéndice A) o vuelve al capítulo donde se presenta. Las siglas se explican la primera vez que aparecen en cada capítulo.
- **No hace falta saber de redes** para ninguna ruta, salvo la de red y operaciones, que da por hecho que ya trabajas con equipos.

La tabla resume las siete rutas. La figura muestra por qué partes del libro pasa cada una.

| Área | Imprescindibles | Tiempo | Con los recomendados |
|---|---|---|---|
| Comercial y ventas | 7 capítulos | 2 h 5 min | 13 capítulos · 4 h 5 min |
| Atención al cliente | 8 capítulos | 2 h 35 min | 15 capítulos · 4 h 50 min |
| Cobranza y finanzas | 8 capítulos | 2 h 25 min | 12 capítulos · 3 h 35 min |
| Sistemas y **TI** (tecnologías de la información, *IT*) | 10 capítulos | 3 h 35 min | 18 capítulos · 5 h 55 min |
| Red y operaciones | 12 capítulos | 3 h 50 min | 22 capítulos · 6 h 45 min |
| Campo e instalaciones | 9 capítulos | 2 h 55 min | 15 capítulos · 4 h 35 min |
| Dirección o recién llegados | 8 capítulos | 2 h 20 min | 14 capítulos · 4 h 10 min |

*Diagrama: **Qué partes del libro recorre cada área.** Las filas son las áreas y las columnas, las seis partes del libro. En cada celda de color están los números de los capítulos imprescindibles de esa parte para esa área y, con un signo más, los recomendados. Las celdas punteadas solo tienen recomendados, y el guion marca las partes que la ruta no toca. Recorre una fila para ver el viaje de un área, o una columna para ver qué áreas necesitan esa parte: todas pasan por la parte I y casi todas por la VI.* ([ver el diagrama](https://aaramirez.github.io/telco/apendice-f-ruta-de-estudio.html#apf-diagrama-1))

## Comercial y ventas

Vendes algo que el cliente no ve. Saber cómo llega la **fibra** (*fiber*, el cable de vidrio que lleva la luz) a la casa, por qué el Wi-Fi no da todos los **megas** del plan (megabits por segundo, *Mbps*, la unidad de velocidad), qué es una **IP pública** (*public IP*, una dirección del protocolo de Internet visible desde cualquier lugar) y cuándo hay un **puerto** (*port*) libre en la calle te permite prometer lo que la red puede cumplir y explicar por qué tu oferta es mejor que la de la competencia.

**Imprescindibles, en este orden** (unas 25.227 palabras: 2 h 5 min de lectura).

1. [cap. 01 · El viaje de un clic](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html): el mapa del viaje de un clic, para explicar en dos frases qué compra el cliente.
2. [cap. 16 · Tecnologías de acceso](https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html): por qué la fibra le gana al cobre, al cable y a la radio, y qué preguntar sobre la oferta de la competencia.
3. [cap. 25 · El Wi-Fi de la casa](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html): por qué un plan de muchos megas no llega completo a un celular por Wi-Fi, y qué equipo recomendar.
4. [cap. 26 · Calidad de servicio](https://aaramirez.github.io/telco/26-calidad-de-servicio.html): que la experiencia no es solo megas: **latencia** (*latency*, el tiempo de ida y vuelta), **jitter** (la variación de esa latencia) y cómo leer una **prueba de velocidad** (*speed test*).
5. [cap. 37 · La planta en el mapa](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html): cómo se confirma que hay una caja con puerto libre antes de prometer una instalación.
6. [cap. 43 · Cambio de plan](https://aaramirez.github.io/telco/43-cambio-de-plan.html): qué pasa en la red cuando el cliente sube de plan y por qué su factura sale **prorrateada** (*prorated*, cobrando cada plan solo por los días usados).
7. [cap. 46 · Cómo gana dinero un telco](https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html): cómo gana dinero el operador y por qué retener a un cliente vale tanto como conseguir uno.

**Recomendados después** (unas 24.154 palabras: 2 h más).

- [cap. 05 · IP](https://aaramirez.github.io/telco/05-ip.html)
- [cap. 22 · Voz sobre IP](https://aaramirez.github.io/telco/22-voz-sobre-ip.html)
- [cap. 23 · Televisión por IP](https://aaramirez.github.io/telco/23-television-por-ip.html)
- [cap. 34 · BSS](https://aaramirez.github.io/telco/34-bss.html)
- [cap. 40 · Una instalación sin tocar nada](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html)
- [cap. 47 · Regulación](https://aaramirez.github.io/telco/47-regulacion.html)

## Atención al cliente

Eres la primera persona que escucha «no tengo Internet». Si sabes por qué **capa** (*layer*) empezar a preguntar, qué te dicen la luz de la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de la casa), la **sesión** (*session*, la conexión registrada del cliente) y el Wi-Fi, y qué puedes resolver desde tu pantalla, resuelves en la primera llamada y mandas al técnico solo cuando hace falta.

**Imprescindibles, en este orden** (unas 31.228 palabras: 2 h 35 min de lectura).

1. [cap. 01 · El viaje de un clic](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html): los tramos donde puede estar la falla: Wi-Fi, ONT, fibra, sesión, **DNS** (*Domain Name System*, sistema de nombres de dominio, que traduce nombres a direcciones) o el sitio.
2. [cap. 13 · Manos a la obra](https://aaramirez.github.io/telco/13-manos-a-la-obra.html): las herramientas de diagnóstico que el cliente ya tiene y cómo pedirle una prueba de velocidad bien hecha.
3. [cap. 19 · De la casa al core](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html): qué hacen la ONT, la **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central) y el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha, el que reconoce al cliente), y qué es la sesión del cliente.
4. [cap. 25 · El Wi-Fi de la casa](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html): las causas más comunes de «Internet lento» dentro de la casa.
5. [cap. 28 · Gestionar el equipo en casa del cliente](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html): qué puede hacer el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) desde tu pantalla: cambiar el Wi-Fi, reiniciar, medir desde la ONT.
6. [cap. 35 · Atención al cliente](https://aaramirez.github.io/telco/35-atencion-al-cliente.html): **tickets** (casos registrados con número), **niveles de soporte** (*support tiers*), **escalamiento** (*escalation*, pasar el caso a un nivel superior), **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio) y las métricas con que se mide la atención.
7. [cap. 42 · «No tengo Internet»](https://aaramirez.github.io/telco/42-no-tengo-internet.html): el diagnóstico por capas, paso a paso, como un guion de llamada.
8. [cap. 44 · Corte y reconexión](https://aaramirez.github.io/telco/44-corte-y-reconexion.html): por qué un cliente suspendido ve la página de pago y cómo vuelve en segundos cuando paga.

**Recomendados después** (unas 27.044 palabras: 2 h 15 min más).

- [cap. 05 · IP](https://aaramirez.github.io/telco/05-ip.html)
- [cap. 08 · Los servicios invisibles](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html)
- [cap. 26 · Calidad de servicio](https://aaramirez.github.io/telco/26-calidad-de-servicio.html)
- [cap. 29 · Las plataformas de gestión en la práctica](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html)
- [cap. 41 · Autogestión del Wi-Fi y actualizaciones de firmware](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html)
- [cap. 45 · Cuando se corta la fibra](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html)
- [cap. 47 · Regulación](https://aaramirez.github.io/telco/47-regulacion.html)

## Cobranza y finanzas

Cada factura, cada corte y cada reconexión pasan por sistemas y equipos que conviene entender. Saber cómo se arma la factura, cómo se suspende a un cliente sin visitarlo y dónde se fuga el dinero te ayuda a cobrar mejor, a explicar los reclamos y a leer los números del negocio.

**Imprescindibles, en este orden** (unas 28.638 palabras: 2 h 25 min de lectura).

1. [cap. 01 · El viaje de un clic](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html): el panorama: quién vende, quién instala, quién vigila y quién cobra.
2. [cap. 33 · OSS y BSS](https://aaramirez.github.io/telco/33-oss-y-bss.html): el mapa de sistemas: qué hace el **BSS** (*Business Support Systems*, sistemas de soporte al negocio), qué hace el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación) y por qué deben hablarse.
3. [cap. 34 · BSS](https://aaramirez.github.io/telco/34-bss.html): catálogo, **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), facturación, cobranza, fraude y **aseguramiento de ingresos** (*revenue assurance*, detectar el dinero que se pierde entre sistemas).
4. [cap. 20 · AAA y RADIUS](https://aaramirez.github.io/telco/20-aaa-y-radius.html): cómo **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) aplica la suspensión por **mora** (*delinquency*, deuda vencida) y la reconexión en segundos.
5. [cap. 44 · Corte y reconexión](https://aaramirez.github.io/telco/44-corte-y-reconexion.html): el ciclo completo de **prepago** (*prepaid*) y **postpago** (*postpaid*), de la factura a la reconexión.
6. [cap. 46 · Cómo gana dinero un telco](https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html): la inversión por adelantado, el ingreso por cliente y el valor de retener.
7. [cap. 47 · Regulación](https://aaramirez.github.io/telco/47-regulacion.html): las obligaciones y los tributos que impone la regulación.
8. [cap. 48 · La cadena de valor de punta a punta](https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html): cómo cada eslabón de la **cadena de valor** (*value chain*, la secuencia de actividades con que el operador crea y entrega el servicio) gana o pierde dinero.

**Recomendados después** (unas 13.917 palabras: 1 h 10 min más).

- [cap. 14 · Anatomía de una red de operador](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html)
- [cap. 35 · Atención al cliente](https://aaramirez.github.io/telco/35-atencion-al-cliente.html)
- [cap. 39 · Construir la red](https://aaramirez.github.io/telco/39-construir-la-red.html)
- [cap. 43 · Cambio de plan](https://aaramirez.github.io/telco/43-cambio-de-plan.html)

## Sistemas y TI

Los sistemas del negocio y los de la red se hablan por **API** (*Application Programming Interfaces*, interfaces de programación) y comparten datos todo el tiempo. Entender las capas, las direcciones IP, los servicios de base y cómo una orden comercial se convierte en configuración te permite integrar, automatizar y diagnosticar sin depender de otra área para cada pregunta.

**Imprescindibles, en este orden** (unas 42.882 palabras: 3 h 35 min de lectura).

1. [cap. 01 · El viaje de un clic](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html): el viaje de un clic, el contexto de todo lo demás.
2. [cap. 03 · Capas](https://aaramirez.github.io/telco/03-capas.html): el modelo de capas, el idioma común con la gente de red.
3. [cap. 05 · IP](https://aaramirez.github.io/telco/05-ip.html): **direcciones IP** (*IP addresses*), **subredes** (*subnets*), **NAT** (*Network Address Translation*, traducción de direcciones de red) y **CGNAT** (*Carrier-Grade NAT*, NAT a escala de operador); con el apéndice G para practicar.
4. [cap. 08 · Los servicios invisibles](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html): **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), DNS y **NTP** (*Network Time Protocol*, protocolo de tiempo de red), los servicios invisibles de los que todo depende.
5. [cap. 09 · La web y las APIs](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html): **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), **REST** (*Representational State Transfer*, transferencia de estado representacional) y API, la forma en que se integran todos los sistemas.
6. [cap. 11 · Dónde viven las aplicaciones](https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html): **servidores** (*servers*), **virtualización** (*virtualization*), **contenedores** (*containers*) y **nube** (*cloud*).
7. [cap. 12 · Ciberseguridad básica](https://aaramirez.github.io/telco/12-ciberseguridad-basica.html): **cifrado** (*encryption*), **certificados** (*certificates*), **autenticación** (*authentication*) y las amenazas más comunes.
8. [cap. 33 · OSS y BSS](https://aaramirez.github.io/telco/33-oss-y-bss.html): el mapa de sistemas de un telco y la **fuente de verdad** (*source of truth*, el sistema que manda) de cada dato.
9. [cap. 38 · El orquestador](https://aaramirez.github.io/telco/38-el-orquestador.html): el **orquestador** (*orchestrator*): cómo una orden se vuelve configuración y cómo se deshace si algo falla.
10. [cap. 30 · Automatización de red](https://aaramirez.github.io/telco/30-automatizacion-de-red.html): **scripts** (pequeños programas), **Ansible** (una herramienta de automatización de código abierto) y API para cambiar miles de equipos con seguridad.

**Recomendados después** (unas 27.538 palabras: 2 h 20 min más).

- [cap. 07 · Transporte](https://aaramirez.github.io/telco/07-transporte.html)
- [cap. 10 · Correo, archivos y acceso remoto](https://aaramirez.github.io/telco/10-correo-archivos-y-acceso-remoto.html)
- [cap. 29 · Las plataformas de gestión en la práctica](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html)
- [cap. 32 · Seguridad en un telco](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html)
- [cap. 34 · BSS](https://aaramirez.github.io/telco/34-bss.html)
- [cap. 36 · OSS](https://aaramirez.github.io/telco/36-oss.html)
- [cap. 37 · La planta en el mapa](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html)
- [cap. 49 · Hacia dónde va](https://aaramirez.github.io/telco/49-hacia-donde-va.html)

## Red y operaciones

Trabajas con la red todos los días, pero quizá conoces a fondo solo un tramo. Este recorrido te da el mapa completo, del protocolo al NOC, para entender cómo tu parte afecta a las demás y leer una alarma sabiendo qué hay antes y después de tu equipo.

**Imprescindibles, en este orden** (unas 45.767 palabras: 3 h 50 min de lectura).

1. [cap. 03 · Capas](https://aaramirez.github.io/telco/03-capas.html): las capas, para ubicar cada problema en su lugar.
2. [cap. 05 · IP](https://aaramirez.github.io/telco/05-ip.html): direcciones, subredes, **ARP** (*Address Resolution Protocol*, protocolo de resolución de direcciones), NAT, CGNAT e **IPv6** (*Internet Protocol version 6*, la versión 6 del protocolo de Internet).
3. [cap. 06 · Routing](https://aaramirez.github.io/telco/06-routing.html): **OSPF** (*Open Shortest Path First*, primero la ruta más corta), **IS-IS** (*Intermediate System to Intermediate System*, de sistema intermedio a sistema intermedio), **BGP** (*Border Gateway Protocol*, protocolo de pasarela de frontera) e **ICMP** (*Internet Control Message Protocol*, protocolo de mensajes de control de Internet): cómo se arma el mapa de rutas.
4. [cap. 14 · Anatomía de una red de operador](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html): los tramos de la red del operador y su economía.
5. [cap. 18 · La PON por dentro](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html): la **PON** (*Passive Optical Network*, red óptica pasiva) por dentro: OLT, **splitters** (divisores ópticos), ONT y sus variantes.
6. [cap. 19 · De la casa al core](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html): de la ONT al BNG: la sesión del cliente.
7. [cap. 20 · AAA y RADIUS](https://aaramirez.github.io/telco/20-aaa-y-radius.html): RADIUS: perfiles, **contabilidad** (*accounting*), **CoA** (*Change of Authorization*, cambio de autorización) y **alta disponibilidad** (*high availability*).
8. [cap. 21 · El core del operador](https://aaramirez.github.io/telco/21-el-core-del-operador.html): **MPLS** (*Multiprotocol Label Switching*, conmutación de etiquetas multiprotocolo), **VPN** (*Virtual Private Network*, red privada virtual) de empresa e **IPsec** (*Internet Protocol Security*, seguridad del protocolo de Internet) en el core.
9. [cap. 27 · Gestión de red](https://aaramirez.github.io/telco/27-gestion-de-red.html): **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red), **Syslog** (el protocolo estándar de mensajes de registro) y las cinco áreas de la gestión de red.
10. [cap. 29 · Las plataformas de gestión en la práctica](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html): **gestor de OLT** (*OLT manager*), ACS y **NMS** (*Network Management System*, sistema de gestión de red) en el trabajo diario.
11. [cap. 31 · El NOC](https://aaramirez.github.io/telco/31-el-noc.html): el NOC: **alarmas** (*alarms*), **correlación** (*correlation*, agrupar alarmas por causa común) e **incidentes** (*incidents*).
12. [cap. 45 · Cuando se corta la fibra](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html): cómo se detecta y se ubica un corte de fibra antes de que llamen los clientes.

**Recomendados después** (unas 34.714 palabras: 2 h 55 min más).

- [cap. 04 · Ethernet y switching](https://aaramirez.github.io/telco/04-ethernet-y-switching.html)
- [cap. 07 · Transporte](https://aaramirez.github.io/telco/07-transporte.html)
- [cap. 15 · Energía y respaldo](https://aaramirez.github.io/telco/15-energia-y-respaldo.html)
- [cap. 22 · Voz sobre IP](https://aaramirez.github.io/telco/22-voz-sobre-ip.html)
- [cap. 23 · Televisión por IP](https://aaramirez.github.io/telco/23-television-por-ip.html)
- [cap. 24 · La red móvil](https://aaramirez.github.io/telco/24-la-red-movil.html)
- [cap. 26 · Calidad de servicio](https://aaramirez.github.io/telco/26-calidad-de-servicio.html)
- [cap. 30 · Automatización de red](https://aaramirez.github.io/telco/30-automatizacion-de-red.html)
- [cap. 32 · Seguridad en un telco](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html)
- [cap. 49 · Hacia dónde va](https://aaramirez.github.io/telco/49-hacia-donde-va.html)

## Campo e instalaciones

Eres quien toca la fibra. Entender qué le pasa a la luz, qué hace cada sistema mientras instalas y qué datos hacen falta de vuelta hace que la instalación salga en la primera visita y que el mapa de la red quede igual que la calle.

**Imprescindibles, en este orden** (unas 35.280 palabras: 2 h 55 min de lectura).

1. [cap. 01 · El viaje de un clic](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html): dónde encaja tu trabajo en el viaje de un clic.
2. [cap. 02 · Señales, bits y medios](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html): cómo viaja la luz por la fibra y qué la debilita.
3. [cap. 17 · La fibra y la red de distribución óptica](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html): la **red de distribución óptica** (*ODN*, *Optical Distribution Network*): cajas, splitters, **empalmes** (*splices*, uniones de fibra) y **presupuesto de potencia** (*power budget*, cuánta luz se puede perder en el camino).
4. [cap. 18 · La PON por dentro](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html): la PON por dentro y por qué una ONT mal conectada puede afectar a los vecinos.
5. [cap. 15 · Energía y respaldo](https://aaramirez.github.io/telco/15-energia-y-respaldo.html): la energía de los nodos y de la casa del cliente.
6. [cap. 37 · La planta en el mapa](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html): el **GIS** de planta (*Geographic Information System*, sistema de información geográfica): puertos, cajas y por qué hay que documentar lo que se hace.
7. [cap. 40 · Una instalación sin tocar nada](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html): la instalación orquestada: qué se dispara cuando conectas la ONT.
8. [cap. 25 · El Wi-Fi de la casa](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html): dónde poner el **router** (enrutador) y cómo explicarle el Wi-Fi al cliente.
9. [cap. 45 · Cuando se corta la fibra](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html): cortes de fibra, alarmas y cómo se ubica la falla.

**Recomendados después** (unas 20.026 palabras: 1 h 40 min más).

- [cap. 13 · Manos a la obra](https://aaramirez.github.io/telco/13-manos-a-la-obra.html)
- [cap. 19 · De la casa al core](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html)
- [cap. 28 · Gestionar el equipo en casa del cliente](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html)
- [cap. 36 · OSS](https://aaramirez.github.io/telco/36-oss.html)
- [cap. 39 · Construir la red](https://aaramirez.github.io/telco/39-construir-la-red.html)
- [cap. 42 · «No tengo Internet»](https://aaramirez.github.io/telco/42-no-tengo-internet.html)

## Dirección o recién llegados

Si llegas a la empresa o diriges un área, necesitas el mapa completo antes que el detalle. Este recorrido corto muestra cómo se arma la red, cómo se convierte en un negocio, qué reglas lo limitan y hacia dónde va la industria, para que cualquier conversación técnica o comercial tenga contexto.

**Imprescindibles, en este orden** (unas 28.448 palabras: 2 h 20 min de lectura).

1. [cap. 01 · El viaje de un clic](https://aaramirez.github.io/telco/01-el-viaje-de-un-clic.html): el viaje de un clic, la idea que ordena todo el libro.
2. [cap. 14 · Anatomía de una red de operador](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html): la anatomía de la red de un operador, tramo por tramo.
3. [cap. 16 · Tecnologías de acceso](https://aaramirez.github.io/telco/16-tecnologias-de-acceso.html): las tecnologías de acceso y el modelo de negocio de cada una.
4. [cap. 33 · OSS y BSS](https://aaramirez.github.io/telco/33-oss-y-bss.html): el mapa de los sistemas del negocio y de la operación.
5. [cap. 46 · Cómo gana dinero un telco](https://aaramirez.github.io/telco/46-como-gana-dinero-un-telco.html): cómo gana dinero un telco.
6. [cap. 47 · Regulación](https://aaramirez.github.io/telco/47-regulacion.html): la regulación: habilitación, calidad, datos y tributos.
7. [cap. 48 · La cadena de valor de punta a punta](https://aaramirez.github.io/telco/48-la-cadena-de-valor-de-punta-a-punta.html): la cadena de valor completa, de la demanda al **gobierno** (*governance*).
8. [cap. 49 · Hacia dónde va](https://aaramirez.github.io/telco/49-hacia-donde-va.html): redes programables, nuevas fibras, datos e **IA** (inteligencia artificial, *artificial intelligence*).

**Recomendados después** (unas 21.670 palabras: 1 h 50 min más).

- [cap. 03 · Capas](https://aaramirez.github.io/telco/03-capas.html)
- [cap. 31 · El NOC](https://aaramirez.github.io/telco/31-el-noc.html)
- [cap. 32 · Seguridad en un telco](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html)
- [cap. 35 · Atención al cliente](https://aaramirez.github.io/telco/35-atencion-al-cliente.html)
- [cap. 39 · Construir la red](https://aaramirez.github.io/telco/39-construir-la-red.html)
- [cap. 44 · Corte y reconexión](https://aaramirez.github.io/telco/44-corte-y-reconexion.html)

## Si quieres ir más allá

Cuando termines tu ruta, el mejor siguiente paso es la de **otra área con la que trabajas todos los días**. Si estás en atención, lee la ruta de campo: vas a entender qué necesita el técnico que recibe tu ticket. Si estás en ventas, la de cobranza: vas a ver qué pasa con el cliente que vendiste cuando no paga. Los procesos de la parte V (capítulos 39 a 45) son el mejor punto de encuentro, porque cada uno recorre varias áreas de punta a punta.

Y si te quedaste con ganas de más, el apéndice D reúne lecturas por capítulo, el [apéndice E](https://aaramirez.github.io/telco/apendice-e-mapa-de-herramientas.html) ubica cada familia de herramientas en su capítulo y el [apéndice G](https://aaramirez.github.io/telco/apendice-g-direccionamiento-ip.html) es un cuaderno de práctica para las direcciones IP.

> **En la práctica.** Estas rutas también sirven para la **inducción** (*onboarding*) de personas nuevas. Un jefe de área puede asignar la ruta que corresponde en las primeras semanas, a razón de un capítulo por día, y usar las preguntas de «Pruébate» de cada capítulo para conversar sobre lo leído. En dos semanas la persona entiende no solo su trabajo, sino de dónde viene lo que recibe y a dónde va lo que entrega.
