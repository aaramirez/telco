---
titulo: "Automatización de red: scripts, Ansible y APIs"
curso: "Cómo funciona un telco"
posicion: "Capítulo 30 de 49"
url: https://aaramirez.github.io/telco/30-automatizacion-de-red.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Automatización de red: scripts, Ansible y APIs

*Cuando hay que cambiar algo en cientos o miles de equipos, hacerlo a mano es lento y propenso a errores; la automatización convierte el cambio en un programa que se prueba, se aplica por lotes, se registra y se puede deshacer.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/30-automatizacion-de-red.html.

Un martes por la tarde alguien decide que todos los equipos de la red deben usar un **servidor de hora** (*time server*) nuevo, el que les da la hora exacta. Si la red tiene veinte **routers** (enrutadores), los equipos que deciden por dónde va el tráfico, un ingeniero entra a cada uno, escribe dos líneas y se va a su casa. Si tiene cuatrocientas **OLT** (*Optical Line Terminal*, terminal de línea óptica), los equipos de la central que atienden a las casas de una zona, dos mil **switches** (conmutadores) y cien mil equipos en casas de clientes, ese mismo cambio a mano tomaría semanas, y en algún equipo alguien escribiría un número mal.

Este capítulo trata de cómo los operadores resuelven ese problema con la **automatización de red** (*network automation*): escribiendo el cambio una sola vez, como un programa, y dejando que una máquina lo aplique igual en todos los equipos, de a poco, revisando cada paso y con la puerta abierta para volver atrás.

> **Imagínalo así.** Una receta de cocina escrita frente a un cocinero que improvisa: la receta sale igual cada vez, la puede seguir cualquiera y, si algo sale mal, se sabe en qué paso fue. El cocinero que improvisa puede ser brillante, pero no puede cocinar en mil restaurantes a la vez, y cuando el plato sale salado nadie sabe por qué.

*Diagrama: **Dónde estamos.** La automatización no es una capa nueva: es un programa que conversa con los equipos usando protocolos de la capa de aplicación, que se explican más abajo, para cambiar cómo trabajan en todas las demás. Por eso se encienden la capa de aplicación y los equipos que el operador administra, del equipo en la casa del cliente al centro de la red.* ([ver el diagrama](https://aaramirez.github.io/telco/30-automatizacion-de-red.html#30-diagrama-1))

## Por qué automatizar: errores, tiempo y escala

Hay tres razones, y las tres crecen con el tamaño de la red.

- **Errores.** Una persona que repite la misma tarea cien veces se equivoca alguna vez: un dígito cambiado, una línea olvidada, el equipo equivocado. Un programa no se cansa ni se distrae. Si se equivoca, se equivoca siempre igual, y eso es más fácil de detectar y corregir.
- **Tiempo.** Entrar a un equipo, revisar, cambiar, guardar y comprobar lleva unos minutos. Multiplicado por miles de equipos son semanas. Un programa trabaja con decenas de equipos en paralelo y termina en una noche.
- **Escala.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) suma clientes todos los días. Si cada cliente nuevo exige que alguien configure algo a mano, el equipo humano tiene que crecer al mismo ritmo que la red. Con automatización, la red crece y el equipo no tanto.

Hay una cuarta razón menos visible: la **trazabilidad** (*traceability*). Un programa deja registro de qué hizo, en qué equipo y a qué hora. Cuando algo falla a las tres de la mañana, saber qué cambió y quién lo cambió ahorra horas de búsqueda.

> **Laboratorio interactivo: A mano o automático**
>
> Elige cuántos equipos hay que cambiar y cuánto tarda una persona en cada uno. Después activa «el programa tiene un error» y mira qué pasa con y sin lote piloto: la automatización ahorra tiempo, pero sin piloto también multiplica los errores.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/30-automatizacion-de-red.html#30-lab-5

## De la consola (CLI) a las APIs

Durante décadas, configurar un equipo de red quería decir conectarse a su **consola**, la **CLI** (*Command Line Interface*, interfaz de línea de comandos): una pantalla negra donde se escriben órdenes como `interface gigabit 0/1` o `ip address 192.0.2.1`. Cada fabricante tiene su propio idioma de comandos, y el equipo responde con texto pensado para que lo lea una persona.

Ese texto es el problema cuando quien lee es un programa. Si el fabricante cambia el formato de una respuesta en una versión nueva, el programa que la leía se rompe. Por eso la industria se movió hacia las **API** (*Application Programming Interfaces*, interfaces de programación de aplicaciones): puertas de entrada pensadas para que hablen dos programas, con preguntas y respuestas en formatos estructurados como **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript) o **XML** (*Extensible Markup Language*, lenguaje de marcado extensible), que tienen campos con nombre y no dependen de cómo se ve la pantalla.

La diferencia es como pedir un dato por teléfono a una persona frente a llenar un formulario. Por teléfono te pueden contestar «sí, está en línea desde ayer como a las tres»; el formulario dice `estado: en línea` y `desde: 2026-11-20 15:02`. Los dos dicen lo mismo, pero solo el segundo lo entiende un programa sin adivinar.

En la práctica conviven los dos mundos: equipos modernos con API y equipos viejos que solo hablan por consola. Las herramientas de automatización saben usar ambos.

### Práctica (en la terminal): Lee y «cambia» un dato por API, como lo haría un programa

Vas a hablarle a **JSONPlaceholder**, una API pública de prueba que no pide registro. Responde como si guardara los cambios, pero no guarda nada: puedes practicar sin romper nada. Primero lees un registro con `GET` y después lo «cambias» con `PATCH`, los mismos verbos que usa RESTCONF (un protocolo para configurar equipos con pedidos web, que se explica más adelante).

```
# Windows (PowerShell)
$url = "https://jsonplaceholder.typicode.com/todos/1"
Invoke-RestMethod $url
Invoke-RestMethod $url -Method Patch -ContentType "application/json" -Body '{"completed": true}'

# macOS y Linux
curl -s https://jsonplaceholder.typicode.com/todos/1
curl -s -X PATCH -H "Content-Type: application/json" -d '{"completed": true}' https://jsonplaceholder.typicode.com/todos/1
```

1. Mira la primera respuesta: cuatro campos con nombre (`userId`, `id`, `title` y `completed`). En macOS y Linux llega en JSON; PowerShell la convierte en una tabla.
2. Mira la segunda: el campo `completed` pasó de `false` a `true`. Es el servidor confirmando el cambio.
3. Vuelve a pedir el registro con el primer comando. Como es una API de prueba, `completed` dice otra vez `false`.

**Qué observar:** el programa no tiene que adivinar nada: pide un campo por su nombre y recibe un valor. Esa es la diferencia con leer la pantalla de una consola. Fíjate también en que el pedido de cambio manda solo el campo que cambia, no el registro entero: así trabaja `PATCH`.

## Scripts: Python y las bibliotecas para hablar con equipos

El primer paso de casi todo ingeniero de red hacia la automatización es un **script** (guion): un programa corto, casi siempre en **Python**, un lenguaje de programación muy usado, que repite lo que la persona haría a mano. Abre una conexión **SSH** (*Secure Shell*, intérprete de comandos seguro; el acceso remoto cifrado del capítulo 10) a cada equipo de una lista, escribe los comandos, lee la respuesta y anota el resultado.

Para no reinventar todo, existen **bibliotecas** (*libraries*), código listo para reutilizar, que ya saben conectarse a equipos de decenas de fabricantes y esperar el momento justo para escribir cada comando. Netmiko y Scrapli son ejemplos del mercado para hablar por consola; NAPALM, una biblioteca de Python, ofrece funciones comunes («dame las interfaces», «reemplaza la configuración») para varias marcas; ncclient habla **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red), que se explica más abajo. Con ellas, un script de veinte líneas puede recorrer cien equipos y entregar una planilla con la versión de software de cada uno.

Los scripts son rápidos de escribir y muy útiles para **consultar**: inventarios, auditorías, reportes. Para **cambiar** cosas tienen un riesgo: hacen exactamente lo que dicen, aunque el equipo ya estuviera bien o en un estado inesperado. Para eso aparecieron herramientas que piensan distinto.

### Práctica (en la terminal): Tu primer script de inventario

Un script de verdad recorre equipos de red por SSH. Aquí harás lo mismo con sitios web públicos, que cualquiera puede consultar. Necesitas **Python** instalado (gratis en [python.org](https://www.python.org/downloads/); en macOS y Linux suele venir de fábrica). Abre un editor de texto plano (el Bloc de notas, TextEdit en modo texto o el que uses), copia estas líneas y guárdalas como `inventario.py`:

```
import csv, urllib.request

equipos = ["example.com", "www.wikipedia.org",
           "www.ietf.org", "no-existe.example"]

with open("inventario.csv", "w", newline="") as f:
    hoja = csv.writer(f)
    hoja.writerow(["equipo", "estado", "servidor"])
    for nombre in equipos:
        try:
            pedido = urllib.request.Request(
                "https://" + nombre, method="HEAD",
                headers={"User-Agent": "curso-telco"})
            r = urllib.request.urlopen(pedido, timeout=10)
            fila = [nombre, r.status, r.headers.get("Server")]
        except Exception as e:
            fila = [nombre, "error", type(e).__name__]
        print(fila)
        hoja.writerow(fila)
```

Después, en una terminal abierta en la carpeta donde guardaste el archivo, ejecútalo (en Windows, si `python` no responde, prueba con `py inventario.py`):

```
# Windows
python inventario.py

# macOS y Linux
python3 inventario.py
```

1. Mira la pantalla: una línea por «equipo», con su estado (200 quiere decir que respondió bien) y el programa que lo atiende.
2. Abre con tu hoja de cálculo el archivo `inventario.csv` que apareció en la carpeta: es la planilla del inventario.
3. Agrega dos sitios más a la lista y vuelve a ejecutarlo.

**Qué observar:** el script hace exactamente lo que dice, uno por uno y sin cansarse, y anota también lo que falla (`no-existe.example` no existe a propósito) sin detenerse. Ese es el uso ideal de un script: **consultar**. Solo pide la cabecera de cada sitio (`HEAD`) y no cambia nada en ninguno. Si un sitio responde distinto desde tu país, el inventario lo mostrará igual: para eso está.

## Ansible: recetas (playbooks) que describen el estado deseado

**Ansible** es una herramienta de automatización de **código abierto** (*open source*: su código es público y gratuito) muy usada en redes (otras del mercado son Salt, Nornir o las plataformas de los propios fabricantes). Su idea central es que no le dices **qué comandos escribir**, sino **cómo debe quedar** el equipo. A esa descripción se le llama **estado deseado** (*desired state*).

Una receta de Ansible se llama **playbook** y se escribe en un formato de texto fácil de leer llamado **YAML** (*YAML Ain't Markup Language*, «YAML no es un lenguaje de marcado»). Tiene tres ingredientes:

- **El inventario** (*inventory*): la lista de equipos, agrupados por zona, modelo o función («todas las OLT del norte»).
- **Las tareas** (*tasks*): lo que debe quedar configurado en cada uno («el servidor DNS es 192.0.2.53», donde **DNS**, *Domain Name System*, sistema de nombres de dominio, es el servicio que traduce nombres de sitios a direcciones numéricas).
- **Las condiciones** (*conditions*): a qué equipos aplica cada tarea («solo los del modelo A»).

Ansible entra a cada equipo, mira cómo está y **cambia solo lo que no coincide** con la receta. Si un equipo ya estaba bien, no lo toca y lo informa como «sin cambios». A esa propiedad se la llama **idempotencia** (*idempotence*): aplicar la receta una vez o diez veces deja el mismo resultado. Es lo que permite volver a correrla sin miedo después de un corte a mitad de camino.

*Diagrama: **Cómo corre un playbook.** Ansible lee el inventario y la receta, se conecta a cada equipo, compara lo que hay con lo que debería haber y cambia solo la diferencia. El equipo A tenía otro DNS y se corrige; el equipo B ya estaba bien y no se toca. Al final, un reporte resume cuántos equipos quedaron bien, cuántos cambiaron y cuántos fallaron.* ([ver el diagrama](https://aaramirez.github.io/telco/30-automatizacion-de-red.html#30-diagrama-3))

> **Laboratorio interactivo: Lee la receta**
>
> Esta receta cambia el servidor DNS de un grupo de equipos. Para cada equipo del inventario, predice qué pasará: «cambiado», «sin cambios», «omitido», «falló» o «no lo toca» porque está fuera del grupo. Después ejecútala y compara.
>
> Se usa en la página: https://aaramirez.github.io/telco/30-automatizacion-de-red.html#30-lab-6

## Modelos de datos y protocolos: NETCONF, RESTCONF y YANG

Para que un programa configure equipos de distintos fabricantes, hace falta un idioma común. La industria lo construyó en dos piezas.

**YANG** (*Yet Another Next Generation*, nombre informal: «otra nueva generación más») es el **modelo de datos** (*data model*): un plano que describe qué se puede configurar en un equipo y cómo se llama cada cosa. Funciona como el formulario oficial de un trámite: dice que hay una casilla «interfaz», que dentro tiene «nombre», «descripción» y «encendida sí o no», y qué valores acepta cada una. Hay modelos estándar, escritos por el **IETF** (*Internet Engineering Task Force*, Grupo de Trabajo de Ingeniería de Internet), el organismo que publica las normas de Internet, y por grupos de operadores como **OpenConfig**, y modelos propios de cada fabricante.

NETCONF es el **protocolo** (*protocol*) con el que el programa entrega ese formulario lleno. Viaja dentro de SSH y usa mensajes XML. Su gran aporte es la **configuración candidata** (*candidate configuration*): el programa escribe los cambios en un borrador, el equipo los **valida** y solo cuando todo está bien se aplican de una sola vez con un `commit` (confirmación). Si algo falla a mitad de camino, no queda un equipo medio configurado. Muchos equipos aceptan además un **commit confirmado** (*confirmed commit*): si en unos minutos nadie confirma que el cambio funcionó, el equipo vuelve solo a la configuración anterior. Es la red de seguridad para un cambio que deja al equipo inaccesible.

**RESTCONF**, un protocolo hermano de NETCONF, ofrece lo mismo con el estilo de las API web del capítulo 9: pedidos **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto) (`GET` para leer, `PATCH` para cambiar) y respuestas en JSON o XML, sobre los mismos modelos YANG.

*Diagrama: **Una sesión NETCONF, paso a paso.** El programa y el equipo se saludan contándose qué saben hacer; el programa bloquea la configuración para que nadie más la toque, escribe el cambio en el borrador, pide validarlo y lo aplica con un `commit`. Al final libera el bloqueo y cierra. Si la validación falla, descarta el borrador y el equipo sigue como estaba. RESTCONF hace el mismo trabajo con pedidos web sueltos (`GET` para leer, `PATCH` para cambiar), sin sesión abierta ni bloqueo.* ([ver el diagrama](https://aaramirez.github.io/telco/30-automatizacion-de-red.html#30-diagrama-7))

### Práctica (en el navegador): Lee un modelo YANG de verdad

Los modelos de OpenConfig son públicos. Abre en GitHub el de las interfaces: [openconfig-interfaces.yang](https://github.com/openconfig/public/blob/master/release/models/interfaces/openconfig-interfaces.yang). Es texto en inglés, pero con una estructura muy ordenada.

1. Usa la búsqueda de la página (Ctrl+F, o Cmd+F en Mac) y busca `leaf description`. Una **hoja** (*leaf*) es una casilla del formulario: mira su `type` (qué tipo de valor acepta) y su `description` (qué significa).
2. Busca `leaf enabled`: ¿qué tipo tiene y qué valor toma si nadie lo configura (`default`)? Lee su descripción.
3. Busca `leaf oper-status` y mira la lista de valores posibles, cada uno marcado con `enum`.

**Qué observar:** `enabled` es `boolean` (verdadero o falso) y su descripción habla del *desired state*, el estado deseado de Ansible: lo que el operador quiere. `oper-status`, en cambio, es lo que el equipo informa que de verdad pasa (`UP`, `DOWN` y otros). Un programa que lee este plano sabe qué puede escribir y qué solo puede leer, sin importar la marca del equipo.

## APIs de las plataformas: gestor de OLT, ACS y NMS

En una red FTTH no siempre se habla con cada equipo por separado. Muchas veces se le pide el cambio a una **plataforma** que ya administra cientos de equipos, como las del capítulo 29:

- El **gestor de OLT** (por ejemplo, SmartOLT o el sistema del fabricante) expone una API para autorizar una **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo del operador en la casa, cambiarle el perfil de velocidad o consultar su señal óptica.
- El **ACS** (*Auto Configuration Server*, servidor de autoconfiguración; por ejemplo, GenieACS o una plataforma comercial) permite, por API, cambiar el nombre del **Wi-Fi**, la red inalámbrica de la casa, de miles de equipos de clientes o programar una actualización de **firmware** (el software interno del equipo).
- El **NMS** (*Network Management System*, sistema de gestión de red) de monitoreo (por ejemplo, Zabbix o LibreNMS) entrega por API la lista de **alarmas** (*alarms*), los avisos de falla, activas o el tráfico de un puerto.

Para el programa que automatiza, cada plataforma es un intermediario: él pide «cambia el DNS de estas 3.000 ONT» y la plataforma se encarga de hablar con cada una en su protocolo. El gestor de OLT le da la orden a la OLT, y la OLT se la pasa a la ONT por **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU, que es el nombre que la norma da a la ONT), un canal de gestión que viaja dentro de la misma fibra. El ACS, en cambio, habla directo con el equipo de la casa por **TR-069**, la norma del Broadband Forum para configurar equipos de clientes a distancia. Así el automatismo no necesita saber los detalles de cada marca.

*Diagrama: **Un pedido por API, de la plataforma a la ONT.** El tiempo corre hacia abajo. Arriba, el programa le pide al gestor de OLT que cambie el perfil de velocidad de una ONT: el gestor da la orden a la OLT, la OLT la pasa a la ONT por OMCI y la confirmación vuelve por el mismo camino. Abajo, el programa le pide al ACS que cambie el DNS: el ACS le avisa al equipo que se conecte, el equipo abre la sesión TR-069, recibe el valor nuevo y confirma. En los dos casos el programa solo habla con la plataforma.* ([ver el diagrama](https://aaramirez.github.io/telco/30-automatizacion-de-red.html#30-diagrama-8))

*Diagrama: **Las piezas de la automatización.** A la izquierda, el **repositorio** (*repository*), el archivo compartido donde viven las recetas y las configuraciones guardadas. En el centro, la herramienta de automatización. A la derecha, los dos caminos hacia la red: directo a los equipos por SSH, NETCONF o RESTCONF, o a través de las API web de las plataformas, que a su vez gestionan las ONT de las casas. Los equipos directos son la OLT, el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), que da la sesión de Internet a cada cliente, y el **core** (núcleo de la red). Las flechas punteadas son datos que vuelven: los respaldos al repositorio y el estado de los equipos al NMS, que lo lee por **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red).* ([ver el diagrama](https://aaramirez.github.io/telco/30-automatizacion-de-red.html#30-diagrama-4))

## Cambios masivos con lote piloto, verificación y vuelta atrás

Ningún operador serio aplica un cambio a toda la red de una sola vez. Un cambio masivo bien hecho sigue siempre la misma secuencia:

1. **Preparar.** Escribir el cambio, revisarlo entre dos personas, probarlo en un laboratorio y guardar un **respaldo** (*backup*) de la configuración actual de cada equipo.
2. **Probar en un lote piloto** (*pilot batch*). Aplicarlo a un grupo pequeño de equipos reales, elegido para que represente la variedad de la red: distintos modelos, zonas y versiones.
3. **Verificar.** Comprobar con datos que todo sigue bien: los equipos responden, los clientes navegan, no aparecen alarmas nuevas.
4. **Aplicar al resto por lotes.** Si el piloto salió bien, seguir con el resto en tandas, verificando entre una y otra.
5. **Deshacer si falla.** Si en cualquier lote algo sale mal, detenerse y restaurar el respaldo en los equipos afectados. A esto se le llama **vuelta atrás** (*rollback*), y se escribe antes de empezar, no durante la emergencia.

Estos cambios se hacen en una **ventana de mantenimiento** (*maintenance window*), un horario acordado para hacer cambios, casi siempre de madrugada, cuando hay menos clientes conectados y un problema afecta a menos gente.

*Diagrama: **Un cambio masivo con red de seguridad.** El tiempo corre hacia abajo. Primero se respaldan todos los equipos; luego el cambio va solo al lote piloto y el monitoreo confirma que todo sigue bien; recién entonces se aplica al resto por tandas. Si una tanda falla, la herramienta se detiene y restaura el respaldo solo en esos equipos.* ([ver el diagrama](https://aaramirez.github.io/telco/30-automatizacion-de-red.html#30-diagrama-2))

> **Así lo hace un operador.** Un operador FTTH de la región necesita cambiar el servidor DNS que reciben decenas de miles de equipos de clientes. El equipo técnico escribe el cambio en la plataforma de gestión, lo revisa en pareja y lo prueba con los equipos del propio laboratorio. A la una de la mañana lo aplica a un piloto de unos cientos de clientes repartidos entre todos los modelos de ONT, y durante veinte minutos mira dos indicadores: que las consultas al DNS nuevo crecen y que no aumentan las sesiones caídas. Con eso en verde, sigue por tandas de algunos miles. En la tanda cuatro aparece un modelo antiguo que no acepta el cambio: la herramienta se detiene, deja esos equipos con la configuración de antes y el resto sigue. A las cinco el cambio está hecho, con un reporte de qué equipos quedaron pendientes y por qué.

## La configuración como código: versiones, revisiones y respaldos

Si las recetas son programas, se pueden tratar como cualquier software. A esa práctica se le llama **configuración como código** (*configuration as code*; o infraestructura como código, *infrastructure as code*):

- **Versiones.** Las recetas y las configuraciones viven en un repositorio con **control de versiones** (*version control*), como **Git**, el sistema de control de versiones más usado. Cada cambio queda registrado con quién lo hizo, cuándo y por qué, y se puede volver a cualquier versión anterior.
- **Revisiones.** Antes de aplicar un cambio, otra persona lo revisa, igual que un contador revisa un asiento antes de cerrar el mes.
- **Respaldos automáticos.** Herramientas como Oxidized o RANCID (ejemplos del mercado) guardan cada noche la configuración de todos los equipos en el repositorio. Si alguien cambió algo a mano, aparece como una diferencia y se puede investigar.

La consecuencia más valiosa es que **la configuración de la red deja de vivir en la memoria de las personas**. Si un ingeniero se va de vacaciones, la receta sigue ahí.

## Automatizar respuestas: cuando una alarma dispara una acción

La automatización no sirve solo para cambios planificados. También puede **reaccionar**. Cuando el sistema de monitoreo detecta algo conocido, en vez de solo avisar a una persona, dispara una acción ya probada:

- Una ONT deja de reportar al ACS: el sistema consulta su estado en la OLT y adjunta el resultado al **ticket**, el registro del caso en el sistema de incidentes, antes de que nadie lo abra.
- Un puerto se llena de errores: se recoge automáticamente el diagnóstico completo del equipo para el ingeniero.
- Un cliente reinicia su equipo desde la app: la plataforma verifica después que volvió en línea y con buena señal.

*Diagrama: **Una alarma que se diagnostica sola.** El tiempo corre hacia abajo. El monitoreo nota que una ONT dejó de reportar al ACS y le avisa al automatismo. El automatismo le pregunta a la OLT, a través de su gestor, cómo está esa ONT y recibe la respuesta: sin luz desde hace diez minutos. Con eso abre el ticket, o lo completa, y adjunta el diagnóstico. Cuando una persona lo abre, ya sabe por dónde empezar. Ningún paso cambia nada en la red: solo junta información.* ([ver el diagrama](https://aaramirez.github.io/telco/30-automatizacion-de-red.html#30-diagrama-9))

La regla de oro es empezar por acciones que **juntan información** y dejar las que **cambian cosas** para cuando se tiene mucha confianza. Diagnosticar solo es inofensivo; reiniciar solo un equipo del core por una alarma mal interpretada puede tumbar una ciudad.

## Riesgos: un error automatizado se multiplica

La misma propiedad que hace valiosa la automatización la vuelve peligrosa: **repite todo a gran velocidad, incluido el error**. Una persona que se equivoca daña un equipo; un programa que se equivoca daña mil en el tiempo que la persona tarda en tomar un café.

Los riesgos típicos y sus remedios:

- **Un error en la receta.** Se contiene con revisión, laboratorio y lote piloto.
- **Un inventario equivocado** (la receta va a equipos que no debía). Se contiene con un inventario confiable y con condiciones explícitas en cada tarea.
- **Credenciales** (*credentials*: usuarios y claves) **poderosas.** La herramienta de automatización entra a toda la red; si alguien la roba, roba la red. Se protege con cuentas propias, permisos mínimos y registro de cada ejecución (capítulo 32).
- **Saber automatizar sin saber de redes.** La herramienta no reemplaza el criterio de quien entiende qué hace el cambio.

## Por dónde empezar: tareas repetitivas y de bajo riesgo

Los equipos que tienen éxito con la automatización no empiezan por lo más difícil. Empiezan por lo que **se repite mucho y casi no puede romper nada**:

1. **Leer antes que escribir**: inventarios, versiones de software, respaldos diarios, reportes de puertos libres.
2. **Diagnósticos de un clic** para soporte: el estado completo de un cliente (señal, sesión, Wi-Fi) en una sola consulta.
3. **Altas repetitivas** con una plantilla fija, como autorizar una ONT con el perfil de su plan.
4. **Cambios masivos con piloto**, cuando ya hay respaldos, revisión y vuelta atrás.

Cada paso deja algo que el siguiente aprovecha: el inventario confiable del paso uno es el que hace seguro el paso cuatro.

> **En la práctica.** Cuando el equipo técnico anuncia un cambio «esta madrugada, por lotes», está aplicando la secuencia de este capítulo: de noche para afectar a menos clientes, por lotes para detenerse a tiempo. Si trabajas en atención o ventas, pregunta qué clientes están en el piloto y a qué hora termina la ventana: si alguien llama esa mañana, sabrás si su caso puede tener que ver. Y si tu área repite a mano una tarea sobre muchos clientes o equipos, esa tarea es candidata a automatizarse: llévala al equipo técnico con el volumen y el tiempo que hoy cuesta.

### Pruébate

- **¿Por qué un script que lee la pantalla de la consola puede romperse con una actualización del equipo?**
  Respuesta: Porque la consola responde con texto pensado para personas; si el fabricante cambia el formato, el script ya no encuentra el dato. Las API responden con campos con nombre que no dependen de cómo se ve la pantalla.
- **¿Qué significa que un playbook sea idempotente?**
  Respuesta: Que aplicarlo una vez o varias deja el mismo resultado: solo cambia lo que no coincide con el estado deseado y no toca lo que ya estaba bien.
- **¿Qué aporta la configuración candidata de NETCONF?**
  Respuesta: Permite escribir los cambios en un borrador, validarlos y aplicarlos todos juntos con un commit, de modo que el equipo nunca queda medio configurado.
- **¿Para qué sirve el lote piloto en un cambio masivo?**
  Respuesta: Para descubrir un error con pocos equipos afectados, antes de que el programa lo repita en toda la red.
- **¿Qué tareas conviene automatizar primero?**
  Respuesta: Las que se repiten mucho y casi no pueden romper nada: consultas, inventarios, respaldos y diagnósticos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es **NTP** (*Network Time Protocol*, protocolo de hora de red) y por qué todos los equipos de una red necesitan tener la misma hora exacta?
   Pista: piensa en qué pasa al comparar los registros de dos equipos cuyos relojes no coinciden.
2. ¿De dónde viene la palabra «idempotencia» y cuáles de los verbos HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) son idempotentes?
   Pista: busca «métodos HTTP idempotentes» en la documentación de MDN.
3. ¿Quiénes crearon OpenConfig y por qué no les bastaban los modelos YANG del IETF ni los de cada fabricante?
4. ¿Qué es un *pull request* (o *merge request*) y cómo se usa en Git para que otra persona revise un cambio antes de aplicarlo?
   Pista: busca la documentación de GitHub o de GitLab.
5. ¿Qué norma del Broadband Forum reemplaza a TR-069 en los equipos de casa más nuevos y qué cambia?
   Pista: busca «TR-369» o «USP».

### Para saber más

- [¿Qué es la automatización de la red? (Red Hat)](https://www.redhat.com/es/topics/automation/what-is-network-automation) · lectura
- [Primeros pasos con Ansible (documentación oficial, en inglés)](https://docs.ansible.com/ansible/latest/getting_started/index.html) · lectura
- [RFC 6241: el protocolo NETCONF (IETF, en inglés)](https://www.rfc-editor.org/rfc/rfc6241) · lectura
- [RFC 8040: el protocolo RESTCONF (IETF, en inglés)](https://www.rfc-editor.org/rfc/rfc8040) · lectura
