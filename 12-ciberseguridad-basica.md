---
titulo: "Ciberseguridad básica: proteger la información y las conexiones"
curso: "Cómo funciona un telco"
posicion: "Capítulo 12 de 49"
url: https://aaramirez.github.io/telco/12-ciberseguridad-basica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ciberseguridad básica: proteger la información y las conexiones

*La seguridad informática protege tres cosas (que la información sea confidencial, que no la alteren y que esté disponible), y casi todo se apoya en unas pocas herramientas (cifrado, firmas, certificados, contraseñas con segundo factor, firewalls y actualizaciones) y en el factor humano, que es el blanco más común de los atacantes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/12-ciberseguridad-basica.html.

En el viaje de un clic hay un momento que pasa casi sin que lo veas: el candado que aparece junto a la dirección del sitio. Ese candado es el resultado de varias ideas de seguridad trabajando juntas. Este capítulo las explica una por una, sin matemáticas, y después baja a lo que más importa en el día a día: cómo nos engañan a las personas y qué hábitos nos protegen.

No es un capítulo solo para los de sistemas. Un telco guarda datos de cientos de miles de clientes y opera una red de la que depende la vida diaria de una región. Cualquier empleado con un usuario y una contraseña es, para un atacante, una puerta posible.

> **Imagínalo así.** Piensa en una casa: cerraduras y llaves, el sello de lacre que muestra si alguien abrió la carta, el documento de identidad avalado por una autoridad, el portón con vigilante y el estafador que toca el timbre haciéndose pasar por el técnico. Cada una de esas piezas tiene su equivalente en las redes, y el capítulo las presenta una por una.

*Diagrama: **Dónde estamos.** La seguridad no vive en una sola capa ni en un solo tramo: el cifrado protege la aplicación, los **firewalls** (cortafuegos, los filtros que deciden qué tráfico pasa entre redes) cuidan la red, los equipos de la casa y los servidores necesitan **parches** (*patches*, correcciones del software), y las personas están en todas partes. Por eso este mapa se enciende completo.* ([ver el diagrama](https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-diagrama-1))

## Confidencialidad, integridad y disponibilidad

Todo lo que hace la seguridad informática se resume en proteger tres cosas, que en la industria se conocen por sus iniciales en inglés, **CIA** (*Confidentiality, Integrity, Availability*):

- **Confidencialidad** (*confidentiality*). Que solo lea la información quien debe. Si alguien ve la factura de otro cliente, o la lista de contraseñas **Wi-Fi** de una zona (Wi-Fi es el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11), se rompió la confidencialidad.
- **Integridad** (*integrity*). Que nadie la altere sin permiso. Si alguien cambia el monto de una factura, el número de cuenta de un proveedor o la configuración de un **router** (enrutador, el equipo que decide hacia dónde mandar cada mensaje), se rompió la integridad.
- **Disponibilidad** (*availability*). Que esté ahí cuando se necesita. Si un ataque deja sin servicio al **DNS** (*Domain Name System*, sistema de nombres de dominio, el que traduce nombres a direcciones) del operador, o un virus bloquea el sistema de facturación, se rompió la disponibilidad.

Sirve tener las tres a mano porque cada medida de seguridad protege sobre todo una de ellas. El cifrado protege la confidencialidad; las firmas, la integridad; los **respaldos** (*backups*) y la **redundancia** (*redundancy*, piezas duplicadas) del capítulo 11, la disponibilidad. Y cada incidente se puede describir diciendo cuál de las tres se perdió.

## Cifrado simétrico y asimétrico: una llave o un par de llaves

**Cifrar** (*encrypt*) es transformar un mensaje con una regla y una **llave** (*key*) para que quien no tenga la llave solo vea ruido. La regla (el **algoritmo**, *algorithm*) es pública y conocida por todos; el secreto está únicamente en la llave. Hay dos formas de hacerlo.

**Cifrado simétrico** (*symmetric encryption*): **una sola llave.** La misma llave cierra y abre, como el candado de una bicicleta. Es muy rápido, y por eso se usa para cifrar casi todo: tu conexión con el banco, el disco de una **laptop** (computadora portátil), el Wi-Fi de la casa. El algoritmo más usado se llama **AES** (*Advanced Encryption Standard*, estándar de cifrado avanzado). Su problema es práctico: ¿cómo le haces llegar la llave a la otra persona sin que nadie la copie en el camino?

**Cifrado asimétrico** (*asymmetric encryption*): **un par de llaves.** Cada persona tiene dos llaves que van juntas. Una es **pública** (*public key*): se la puede dar a todo el mundo, como el buzón de una casa por cuya ranura cualquiera mete una carta. La otra es **privada** (*private key*) y nunca sale de su dueño: es la única que abre ese buzón. Lo que se cierra con la pública solo se abre con la privada. Así nadie tiene que mandar un secreto por el camino.

> **Laboratorio interactivo: Candado y llave**
>
> Escribe un mensaje y cífralo primero con una llave compartida y después con un par de llaves. Prueba a descifrar con la llave equivocada y mira qué sale. Las llaves de este laboratorio son de juguete; las reales tienen cientos de dígitos.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-lab-2

En la práctica se usan las dos juntas. Cuando abres un sitio con candado, el saludo **TLS** (*Transport Layer Security*, seguridad de la capa de transporte; el del capítulo 1) usa la parte asimétrica para que tu **navegador** (*browser*) y el **servidor** (*server*) acuerden, sin mandarla por el camino, una llave simétrica nueva solo para esa conversación. Después, todo viaja cifrado con esa llave rápida.

## Hash y firmas digitales: saber si algo fue alterado

Un **hash** (resumen criptográfico) es una huella digital de un archivo o un mensaje: un número corto que se calcula a partir del contenido. Tiene dos propiedades útiles. Siempre da el mismo resultado para el mismo contenido, y si cambias aunque sea una coma, la huella cambia por completo. Además, no se puede volver atrás: de la huella no se puede reconstruir el mensaje.

Por eso los sitios que publican un programa muestran su hash al lado del enlace: si el archivo que bajaste tiene otra huella, alguien lo cambió en el camino. Y por eso los sistemas bien hechos no guardan tu contraseña, sino su hash: cuando la escribes, calculan la huella y comparan.

Una **firma digital** (*digital signature*) junta el hash con el par de llaves. El autor calcula la huella del documento y la cifra con su llave **privada**. Cualquiera puede verificarla con su llave pública: si cuadra, sabe dos cosas a la vez, que el documento no cambió (integridad) y que lo firmó quien tiene esa llave privada (**autenticidad**, *authenticity*). Es el sello de lacre de la carta, pero imposible de falsificar. Con firmas se protegen las actualizaciones de los equipos, los correos importantes y, como sigue, los certificados.

*Diagrama: **Firmar y verificar un documento.** A la izquierda, el autor calcula el hash del documento ① y lo cifra con su llave privada ②: eso es la firma. Manda el documento junto con la firma ③. A la derecha, el receptor hace dos cuentas por separado: recalcula el hash del documento que recibió ④ y abre la firma con la llave pública del autor ⑤. Si las dos huellas son iguales ⑥, el documento no cambió y lo firmó el dueño de la llave privada. Nadie mandó un secreto por el camino.* ([ver el diagrama](https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-diagrama-12))

### Práctica (en la terminal): Calcula la huella de un archivo y cámbiale una sola letra

Vas a crear un archivo de texto, calcular su hash con el algoritmo **SHA-256** (*Secure Hash Algorithm*, algoritmo de hash seguro, de 256 bits), cambiar un solo carácter y volver a calcularlo.

```
# Windows (PowerShell)
Set-Content nota.txt "Paga 100 dolares a Ana"
Get-FileHash nota.txt
Set-Content nota.txt "Paga 900 dolares a Ana"
Get-FileHash nota.txt

# macOS
echo "Paga 100 dolares a Ana" > nota.txt
shasum -a 256 nota.txt

# Linux
echo "Paga 100 dolares a Ana" > nota.txt
sha256sum nota.txt
```

1. Anota los primeros ocho caracteres de la primera huella.
2. Cambia el 100 por 900 (en macOS y Linux, repite el `echo` con el texto nuevo y vuelve a calcular) y compara.
3. Vuelve a escribir el texto original y comprueba que sale la misma huella del principio.

**Qué observar:** un solo dígito distinto produce una huella que no se parece en nada a la anterior, y el mismo texto siempre da la misma huella. Así se detecta que una factura, un programa o un **firmware** (el software interno que hace funcionar un equipo) fueron alterados. Al terminar, puedes borrar `nota.txt`.

## Certificados y autoridades: por qué confiamos en el candado del navegador

Queda un problema. Cuando tu navegador recibe la llave pública de `www.ejemplo.com`, ¿cómo sabe que es de verdad de ese sitio y no de un impostor en el camino? La respuesta es el **certificado digital** (*digital certificate*): un documento que dice «esta llave pública pertenece a `www.ejemplo.com`», firmado por una **autoridad de certificación** (**CA**, *Certificate Authority*).

Es como un documento de identidad: no lo crees porque lo diga la persona, sino porque lo emitió una oficina en la que confías. Tu **sistema operativo** (*operating system*) y tu navegador traen de fábrica una lista de unas pocas decenas de autoridades confiables, las **raíces** (*root CAs*, autoridades raíz). Cada certificado lleva la firma de una de ellas, a veces a través de una **autoridad intermedia** (*intermediate CA*): es la **cadena de confianza** (*chain of trust*).

*Diagrama: **Cómo el navegador revisa un certificado.** El navegador saluda al servidor; el servidor responde con su certificado y el de la autoridad intermedia. El navegador revisa, sin preguntarle a nadie, que el nombre coincida, que no esté vencido y que la firma lleve hasta una raíz de su lista. Puede consultar además si fue **revocado** (*revoked*, anulado antes de vencer), preguntándole a la autoridad por **OCSP** (*Online Certificate Status Protocol*, protocolo de estado de certificados en línea) ⑥ ⑦. Solo si todo cuadra aparece el candado; si algo falla, muestra la pantalla de advertencia.* ([ver el diagrama](https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-diagrama-4))

Dos cosas que conviene saber. Primero, el candado dice que la conexión es privada y que hablas con el dueño de ese nombre, **no que el sitio sea honesto**: un estafador puede sacar un certificado válido para `ejemplo-pagos-seguros.net`. Segundo, la pantalla roja de «la conexión no es privada» no se ignora: puede ser un certificado vencido, pero también alguien interceptando la conexión.

### Práctica (en el navegador): Revisa la cadena de confianza de un sitio y mira una advertencia sin riesgo

En la computadora, abre [es.wikipedia.org](https://es.wikipedia.org/) y haz clic en el ícono a la izquierda de la dirección (el candado o el de ajustes). Busca la opción para ver el certificado («La conexión es segura» y luego «El certificado es válido», en Chrome y Edge).

1. Anota para qué nombres es válido el certificado, quién lo emitió y hasta qué fecha vale.
2. Busca la pestaña de detalles o la jerarquía: verás la raíz, la intermedia y el certificado del sitio.
3. Ahora abre [expired.badssl.com](https://expired.badssl.com/), un sitio de prueba hecho a propósito con un certificado vencido. Lee la advertencia y **no** sigas adelante.

**Qué observar:** la cadena tiene tres eslabones, como en el diagrama de esta sección, y el certificado vence en pocos meses: hoy los certificados duran cada vez menos. En el sitio de prueba, el navegador te frena porque una de sus revisiones falló. En la vida real esa misma pantalla puede ser alguien interceptando la conexión.

## Contraseñas, gestores y segundo factor (MFA)

La contraseña sigue siendo la llave más usada, y la más atacada. Los atacantes casi nunca «adivinan» una por una: prueban millones de combinaciones por segundo sobre bases robadas, o usan listas de contraseñas filtradas de otros sitios. Por eso las reglas modernas, como las del **NIST** (*National Institute of Standards and Technology*, Instituto Nacional de Estándares y Tecnología) de Estados Unidos (guía SP 800-63B), dicen algo distinto de lo que muchos aprendimos:

- **Largo antes que raro.** Una frase de cuatro o cinco palabras sin relación entre sí es más difícil de adivinar que `P@ssw0rd!` y más fácil de recordar.
- **Una contraseña distinta para cada sitio.** Si se filtra la de una tienda en línea, no debe abrir tu correo del trabajo.
- **Nada de cambiarla por calendario**, solo cuando hay sospecha de que se filtró. Los cambios obligatorios cada mes terminan en `Enero2026`, `Febrero2026`…
- **Un gestor de contraseñas** (*password manager*), un programa que las genera y las guarda cifradas, para no tener que recordarlas todas. Solo memorizas una, larga.

El **segundo factor** (*second factor*), o **MFA** (*Multi-Factor Authentication*, autenticación de varios factores), agrega algo que tienes, además de algo que sabes: un código en una app del celular, una notificación que apruebas o una llave física que se conecta al puerto **USB** (*Universal Serial Bus*, bus serie universal) de la computadora. Así, aunque alguien robe la contraseña, le falta el celular. Es la medida que más ataques frena por sí sola. Una advertencia: si te llega una notificación de aprobación que no pediste, **es un ataque**. Recházala y avisa.

> **Laboratorio interactivo: ¿Cuánto tarda en caer una contraseña?**
>
> Mueve el largo, elige qué tipos de caracteres usa y qué tan rápido prueba el atacante. Después marca si la contraseña ya apareció en una filtración, y activa el segundo factor para ver qué cambia.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-lab-5

## Phishing e ingeniería social: el ataque que entra por las personas

Romper un cifrado es carísimo. Convencer a una persona de que entregue su contraseña es barato. Por eso la mayoría de los ataques empieza con **ingeniería social** (*social engineering*): engañar a alguien para que haga algo que no debería. Su forma más común es el **phishing** («pesca»): un correo, un **SMS** (*Short Message Service*, servicio de mensajes cortos; *smishing*), un mensaje de WhatsApp o una llamada (*vishing*) que se hace pasar por alguien de confianza.

Las señales se repiten, y aprender a verlas es la mejor defensa:

- **Urgencia o miedo.** «Tu cuenta se bloquea en 2 horas», «el gerente necesita esto ya».
- **Remitente o enlace que casi coincide.** `soporte@ejemp1o.test` con un uno en lugar de la ele, o un enlace cuyo texto dice una cosa y cuya dirección real dice otra.
- **Un pedido fuera de lo normal.** Una contraseña, un código que te llegó por SMS, un pago a una cuenta nueva, instalar un programa de acceso remoto.
- **Saltarse el procedimiento.** «No le digas a nadie», «no abras **ticket** (el registro formal de un pedido o reclamo), es urgente».

> **Laboratorio interactivo: ¿Es phishing?**
>
> Te llegan seis mensajes. Decide si cada uno es legítimo o un engaño y después mira qué señales tenía. Ojo: no todos son falsos.
>
> Se usa en la página: https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-lab-3

*Diagrama: **Un ataque de phishing de punta a punta, y dónde se corta.** El atacante manda el correo; el **filtro de correo** (*mail filter*) puede detenerlo (corte 1). Si llega, la persona puede reconocerlo y reportarlo (corte 2). Si hace clic y escribe su contraseña en la página falsa, el segundo factor impide que el atacante entre (corte 3). Si aun así entra, el monitoreo puede detectar un acceso raro y bloquear la cuenta (corte 4). Cada capa que falla deja pasar el ataque a la siguiente.* ([ver el diagrama](https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-diagrama-7))

## Malware y ransomware

**Malware** (*malicious software*, software malicioso) es cualquier programa hecho para dañar: **virus**, **troyanos** (*trojans*) que se esconden dentro de un programa aparentemente útil, **programas espía** (*spyware*) que roban contraseñas. Casi siempre llega por la misma puerta que el phishing: un archivo adjunto, un enlace o un programa descargado de donde no se debía.

El más dañino hoy es el **ransomware** (secuestro de datos). Entra en una computadora, se mueve en silencio por la red de la empresa durante días buscando servidores y respaldos, y de golpe cifra todo lo que encuentra. Después pide un rescate por la llave. Rompe a la vez la disponibilidad (nada funciona) y, cada vez más, la confidencialidad: los atacantes copian los datos antes de cifrarlos y amenazan con publicarlos.

Las defensas son las de todo el capítulo: no abrir lo que no se esperaba, tener parches al día, **segmentar** la red (*segment*, dividirla en partes separadas) para que no se mueva libremente y, sobre todo, **respaldos fuera de línea** (*offline backups*), que el ransomware no pueda alcanzar. Con un buen respaldo, el secuestro se convierte en un mal día en vez de un desastre.

## Qué hace un firewall: reglas, orden y política por defecto

Un **firewall** es el vigilante del portón: un equipo o programa que se para entre dos redes, mira cada **paquete** (*packet*, cada pedacito en que se divide la información) que quiere cruzar y decide si pasa, según una lista de reglas. Funciona como el vigilante de un edificio con su planilla: «los repartidores, solo hasta la recepción», «el técnico del ascensor, solo con orden de trabajo», «cualquier otro, no pasa».

Cada regla dice qué hacer, **permitir** (*permit* o *allow*) o **bloquear** (*deny* o *block*), con el tráfico que coincide con cuatro datos, los mismos de los capítulos 5 y 7:

- **Origen** (*source*): de qué dirección o red viene.
- **Destino** (*destination*): a qué dirección o red va.
- **Puerto** (*port*): a qué servicio quiere llegar (443 es la web cifrada, 22 es **SSH**, *Secure Shell*, el acceso remoto cifrado, y 25 es el envío de correo).
- **Protocolo** (*protocol*): **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión), **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario) o **ICMP** (*Internet Control Message Protocol*, protocolo de mensajes de control de Internet).

Una lista de reglas para el servidor web de una empresa pequeña podría verse así:

| # | Acción | Origen | Destino | Protocolo y puerto | Para qué |
|---|---|---|---|---|---|
| 1 | Permitir | cualquiera | `203.0.113.10` | TCP 443 | que todos vean el sitio web |
| 2 | Permitir | `10.99.0.0/24` (gestión) | `203.0.113.10` | TCP 22 | que sistemas administre el servidor |
| 3 | Permitir | `192.168.10.0/24` (oficina) | Internet | TCP 443 | que las oficinas naveguen |
| — | Bloquear | cualquiera | cualquiera | todo | la política por defecto |

**Las reglas se leen en orden, y gana la primera que coincide.** El firewall compara el paquete con la regla 1; si coincide, aplica esa acción y deja de leer. Si no, pasa a la 2, y así hasta el final. Por eso el orden importa tanto como el contenido. El error clásico es poner una regla amplia antes que una específica: si alguien agrega «bloquear todo lo que venga de `198.51.100.66`», una dirección que atacó ayer, **debajo** de la regla 1, los paquetes de ese atacante hacia el puerto 443 coinciden primero con «permitir a cualquiera» y entran; el bloqueo nunca llega a leerse. La regla específica va arriba de la general.

Si el paquete llega al final sin coincidir con ninguna regla, se aplica la **política por defecto** (*default policy*). Hay dos filosofías. «Permitir todo lo que no esté prohibido» obliga a imaginar de antemano cada ataque posible, y siempre se escapa alguno. «**Denegar todo lo que no esté permitido**» abre solo lo necesario, y lo que nadie pensó queda cerrado. La buena práctica es la segunda, y por eso la última línea de la tabla bloquea todo.

Las reglas valen **en los dos sentidos**. Las de **entrada** (*inbound*, de Internet hacia la empresa) son las que todos imaginan. Las de **salida** (*outbound*, de la empresa hacia Internet) importan igual: una computadora infectada que intenta mandar correo basura por el puerto 25, o hablar con el servidor del atacante, se topa con un firewall que solo deja salir lo que la empresa usa. El router de tu casa aplica la versión más simple: deja salir todo lo que pides y no deja entrar nada que nadie haya pedido.

> **Laboratorio interactivo: Arma las reglas del firewall**
>
> Activa, desactiva y cambia de orden las reglas del firewall de una empresa pequeña, y elige la política por defecto. Abajo, ocho paquetes de ejemplo muestran si pasan o se bloquean y qué regla lo decidió. El orden inicial tiene un error clásico: encuéntralo y corrígelo hasta que los ocho casos salgan como la empresa quiere. La casilla «con estado» se explica en la sección siguiente; apágala al final y mira qué le pasa a la respuesta que vuelve a la laptop.
>
> Se usa en la página: https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-lab-10

### Práctica (en la terminal): Mira la política por defecto del firewall de tu computadora

Tu computadora tiene su propio firewall. Vas a ver si está encendido y qué hace con lo que no coincide con ninguna regla. Solo mirar: no cambies nada.

```
# Windows (PowerShell o Símbolo del sistema)
netsh advfirewall show currentprofile

# macOS
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate

# Linux (si usa ufw; pide tu clave)
sudo ufw status verbose
```

1. En Windows, busca **Estado** y **Directiva de firewall** (*Firewall Policy*).
2. En macOS, mira si dice *enabled* (activado) o *disabled* (desactivado).
3. En Linux con **ufw** (*Uncomplicated Firewall*, firewall sin complicaciones, el que traen Ubuntu y otras variantes), busca la línea **Default** (por defecto).

**Qué observar:** en Windows lo normal es `BlockInbound,AllowOutbound`: bloquear lo que entra sin que nadie lo pida y dejar salir lo que pides, la misma política del router de la casa. En Linux con ufw verás algo como `deny (incoming), allow (outgoing)`. En macOS el firewall viene apagado de fábrica, y si lo está, el que te protege en casa es el del router. En una computadora de la empresa, sistemas define estas reglas.

## Tipos de firewall: filtro de paquetes, con estado, de aplicación y de nueva generación

No todos los vigilantes miran lo mismo. Uno solo lee el sobre; otro recuerda quién salió y deja volver a la misma persona; otro abre el paquete y revisa lo que trae. Los firewalls evolucionaron en ese orden, y hoy conviven los cuatro tipos.

### Filtro de paquetes: sin memoria

El más simple mira cada paquete por separado y solo su **cabecera** (*header*): origen, destino, puerto y protocolo. No recuerda nada de los paquetes anteriores. En los routers y **switches** (conmutadores, los equipos que conectan los equipos de una red local) se llama **ACL** (*Access Control List*, lista de control de acceso). Es muy rápido y por eso los operadores lo usan en sus routers para filtrar enormes volúmenes de tráfico, por ejemplo para que nadie de afuera llegue a las direcciones de gestión.

Su problema es la falta de memoria. Para que la laptop de la oficina reciba la respuesta del sitio web que pidió, hay que escribir una regla que deje entrar paquetes desde el puerto 443 de cualquier servidor, y un atacante puede aprovecharla fabricando paquetes que parezcan respuestas.

### Con estado (*stateful*): recuerda las conversaciones

El firewall **con estado** lleva una tabla de las conexiones abiertas, parecida a la tabla del **NAT** (*Network Address Translation*, traducción de direcciones de red) del capítulo 5. Cuando la laptop abre una conexión hacia un sitio web, el firewall revisa sus reglas una sola vez, con ese primer paquete, y si la permite la anota. Cuando vuelve la respuesta, la encuentra en la tabla y la deja pasar sin volver a leer las reglas. Un paquete que dice ser una respuesta pero no corresponde a ninguna conexión anotada se descarta.

Así, con una sola regla de salida («la oficina puede navegar») las respuestas vuelven solas, y nadie de afuera puede colarse disfrazado de respuesta. Hoy es lo normal: con estado son el firewall del router de tu casa, el de tu computadora y el de cualquier empresa.

*Diagrama: **Cómo decide un firewall con estado.** Tres paquetes llegan al firewall, que primero mira su tabla de conexiones y después, si hace falta, sus reglas en orden. Un visitante pide el sitio web (①): no es de una conexión conocida, así que el firewall lee las reglas, la regla 1 lo permite y la conexión queda anotada (②). La respuesta del servidor (③) sí es de una conexión conocida y pasa sin leer reglas. Un desconocido intenta entrar por el puerto 22 (④): ninguna regla coincide, se aplica la política por defecto y el paquete se descarta (⑤).* ([ver el diagrama](https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-diagrama-9))

### De aplicación o proxy: entiende lo que se dice

El firewall **de aplicación** trabaja en la **capa de aplicación** (*application layer*): entiende **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto, el de la web), DNS o el correo. En lugar de dejar pasar la conexión, la recibe él y abre otra hacia el destino, como un intermediario (eso significa **proxy**). Por eso puede leer el contenido: bloquear una página prohibida, un archivo con virus o un comando mal formado. Es el vigilante que abre los paquetes. A cambio, es más lento y tiene que conocer cada protocolo que revisa.

### De nueva generación (NGFW): aplicaciones, usuarios y tráfico cifrado

El firewall **de nueva generación** (**NGFW**, *Next-Generation Firewall*) junta todo lo anterior y suma más. Reconoce la **aplicación** aunque use un puerto común: distingue una videollamada, un juego o un programa de descargas aunque todos viajen por el 443. Conoce al **usuario**, porque se conecta al **directorio** (*directory*, la base central de usuarios) de la empresa, y puede tener reglas como «finanzas puede usar el banco en línea; nadie puede usar programas de acceso remoto no aprobados». Y suele traer adentro un **IPS** (*Intrusion Prevention System*, sistema de prevención de intrusos), que se explica en la sección siguiente.

Para ver adentro del tráfico cifrado hace **inspección de TLS** (*TLS inspection*): descifra la conexión, la revisa y la vuelve a cifrar. Para lograrlo, se pone en el medio con un certificado de la propia empresa que las computadoras de la empresa tienen instalado como confiable. Es, literalmente, un intermediario autorizado. Tiene límites claros:

- Solo funciona en los equipos que la empresa administra; en un celular personal aparecería la pantalla de advertencia que vimos en «Certificados y autoridades».
- Algunas aplicaciones, como las de bancos, rechazan cualquier certificado que no sea el suyo y se rompen, así que se dejan fuera de la inspección.
- Descifrar y volver a cifrar todo exige mucho procesamiento.
- Y tiene un **impacto en la privacidad**: la empresa puede ver el contenido de lo que sus empleados hacen en la web, incluso trámites personales. Por eso debe estar declarado en la política de uso, dejar fuera categorías sensibles como salud o banca y respetar la ley de cada país.

Sin descifrar, el firewall solo ve las direcciones y el nombre del sitio, no lo que se dice.

### Dónde viven los firewalls

- **En el router de la casa**: un firewall con estado básico, junto con el NAT.
- **En la computadora**: el firewall del sistema operativo, que protege al equipo aunque esté en el Wi-Fi de un hotel o de un aeropuerto.
- **En el borde de la empresa**: equipos dedicados, casi siempre de nueva generación y en pareja, para que si uno falla siga el otro.
- **En la nube**: firewalls virtuales y reglas por cada **máquina virtual** (*virtual machine*), que el proveedor llama **grupos de seguridad** (*security groups*) (capítulo 11).

Para empresas pequeñas existe además el **UTM** (*Unified Threat Management*, gestión unificada de amenazas): una sola caja que hace de firewall, antivirus, filtro web, **VPN** (*Virtual Private Network*, red privada virtual, un túnel cifrado a través de Internet) e IPS a la vez; hoy la frontera entre un UTM y un NGFW es más comercial que técnica.

## IDS, IPS y WAF: detectar y frenar ataques

El firewall decide según quién habla y hacia dónde. Pero si el puerto 443 del servidor web está permitido, y tiene que estarlo, un ataque que viaja **dentro** de una conexión permitida pasa igual. Para eso hay otras herramientas que miran el contenido.

- El **IDS** (*Intrusion Detection System*, sistema de detección de intrusos) mira una copia del tráfico y levanta una alarma cuando ve algo sospechoso, pero no bloquea nada. Es la cámara de seguridad.
- El IPS está en el camino del tráfico, en línea, y puede descartar el paquete o cortar la conexión en el momento. Es el vigilante que detiene a la persona. Por eso, si se equivoca, bloquea tráfico legítimo.

Los dos reconocen un ataque de dos maneras. Por **firmas** (*signatures*): patrones de ataques conocidos, como un antivirus, que hay que actualizar todo el tiempo y que no ven un ataque nuevo. Y por **comportamiento** (*behavior*): aprenden qué es normal en la red y avisan cuando algo se sale de lo común, como un servidor que de pronto manda diez veces más datos de lo habitual. Esto último detecta ataques nuevos, pero da más alarmas falsas.

Ese es el problema de fondo: los **falsos positivos** (*false positives*, alarmas sin ataque) y los **falsos negativos** (*false negatives*, ataques sin alarma). Si el sistema es muy sensible, genera tantas alarmas que el equipo de seguridad termina por ignorarlas; si es muy permisivo, deja pasar ataques reales. Por eso un IPS suele empezar en modo «solo detectar», y el bloqueo se activa regla por regla cuando se confirma que no molesta al tráfico legítimo.

El **WAF** (*Web Application Firewall*, firewall de aplicaciones web) es un especialista: se pone delante de un sitio web o de una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones; capítulo 9) y revisa cada pedido HTTP. Bloquea ataques típicos de la web, como escribir un comando de base de datos en el campo de un formulario (**inyección SQL**, *SQL injection*; SQL es el lenguaje de consulta de las bases de datos), los **robots** (*bots*) que prueban miles de contraseñas o un cliente que hace demasiados pedidos por segundo. Muchas **CDN** (*Content Delivery Network*, red de entrega de contenido) lo ofrecen como servicio.

Todas estas herramientas mandan sus alarmas al sistema de monitoreo de seguridad que se explica más abajo, en «Detectar y responder».

## Zonas, DMZ y segmentación

Un solo portón no basta. Si el atacante logra pasar, no debería poder recorrer la casa entera. Piensa en un hotel: el lobby está abierto a todos, los pisos de habitaciones solo se abren con la tarjeta de huésped, y la cocina y la sala de máquinas son solo para el personal. Las redes se ordenan igual: se dividen en **zonas** (*zones*), separadas por firewalls, y cada paso de una zona a otra tiene sus propias reglas.

- **Internet**: la zona en la que no se confía nada.
- **DMZ** (*Demilitarized Zone*, zona desmilitarizada): una red aparte para los servidores que tienen que verse desde Internet, como el sitio web, el correo o el portal de clientes. Si alguno de ellos cae en manos de un atacante, el atacante queda en la DMZ, no adentro: el firewall no deja que la DMZ inicie conexiones hacia la red interna, salvo la mínima necesaria, por ejemplo que el servidor web consulte una base de datos por un solo puerto.
- **Red interna**: las computadoras de los empleados y los sistemas del negocio, como facturación o la atención al cliente. Puede salir a Internet, pero nadie de Internet puede entrar.
- **Red de gestión** (*management network*): la red desde la que se administran los propios equipos de red (routers, switches, **OLT**, *Optical Line Terminal*, terminal de línea óptica, el equipo que atiende la fibra de una zona) y las **consolas** (*consoles*) de los servidores. No se llega a ella desde Internet, y desde la red interna solo a través de un puesto de salto (*jump host* o bastión), con segundo factor y con registro de cada comando.

¿Por qué la gestión va aparte en un operador? Porque quien controla la gestión controla el servicio de todos los clientes a la vez: podría cortar una ciudad entera, desviar tráfico o leer configuraciones con claves. Por eso vive en su propia red o en su propia **VLAN** (*Virtual Local Area Network*, red de área local virtual; capítulo 4), con una lista corta de personas autorizadas, y las páginas de administración de los equipos nunca quedan expuestas a Internet.

*Diagrama: **Las zonas de una red, separadas por firewalls.** A la izquierda, Internet. El firewall de borde deja pasar desde Internet solo hacia la DMZ, donde viven los servidores públicos, y solo a los puertos publicados (①); hacia la red interna, nada (②). Desde la DMZ, solo la consulta justa a la base de datos interna (③). La red interna sale a Internet (④). A la derecha, la red de gestión de los equipos de red, detrás de su propio firewall: se entra solo desde el puesto de salto, con segundo factor (⑤), y nunca desde Internet (⑥).* ([ver el diagrama](https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-diagrama-11))

Adentro de cada zona también se divide. La red interna no es una sola: cada área tiene su segmento, de modo que la computadora de un vendedor no pueda hablar con los servidores de facturación ni con la gestión de las OLT. Así, si el ransomware entra por una computadora, no puede saltar libremente a las demás, que es justo lo que busca hacer (el **movimiento lateral**, *lateral movement*). La idea llevada al extremo se llama **confianza cero** (*zero trust*): no confiar en nada por el solo hecho de estar «adentro» y verificar cada acceso. El capítulo 32 cuenta cómo lo aplica un operador.

## El principio de mínimo privilegio

La misma idea vale para las personas: el **principio de mínimo privilegio** (*principle of least privilege*). Cada usuario recibe solo los accesos que necesita para su trabajo, y no más. Un agente de atención ve la cuenta del cliente que atiende, pero no exporta la base completa. Cuando alguien cambia de puesto, se le quitan los accesos viejos. Así, si roban una cuenta, el daño queda acotado.

Y vale también para las máquinas y las reglas. Cada regla del firewall abre solo el puerto y el origen que hacen falta, no «todo, por las dudas». Las cuentas que usan los programas para hablar entre sí tienen solo los permisos de su tarea. Nadie trabaja a diario con una cuenta de administrador. Los accesos especiales, como los de un proveedor que viene a reparar un equipo, se dan por un tiempo y vencen solos. Y cada cierto tiempo alguien revisa quién tiene qué, porque los permisos tienden a acumularse.

*Diagrama: **Defensa en capas.** Cinco anillos alrededor de lo que se protege, los datos: las personas que reconocen engaños, los dispositivos con parches y antivirus, la red con firewalls y segmentos, las aplicaciones con contraseñas y segundo factor, y los datos cifrados y respaldados. Un ataque tiene que atravesarlos todos; ninguno es perfecto, pero juntos lo hacen muy difícil.* ([ver el diagrama](https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-diagrama-6))

## Actualizaciones y vulnerabilidades: por qué parchear

Todo programa tiene errores, y algunos errores son **vulnerabilidades** (*vulnerabilities*): agujeros que permiten a un atacante hacer algo que no debería. Cuando alguien descubre una, el fabricante publica una corrección, el **parche**. Desde ese día empieza una carrera, porque el parche también le muestra a los atacantes dónde estaba el agujero, y en pocos días ya hay herramientas automáticas que buscan por Internet a quienes no actualizaron.

*Diagrama: **La vida de una vulnerabilidad.** La línea de tiempo va de izquierda a derecha: el agujero existe sin que nadie lo sepa, alguien lo descubre, el fabricante publica el parche y, desde ese momento, los ataques se multiplican (la franja de arriba). Abajo, dos equipos: el que se actualiza en días queda expuesto un tramo corto; el que se actualiza en meses queda expuesto justo cuando el ataque circula en masa. Parchear rápido es achicar esa ventana.* ([ver el diagrama](https://aaramirez.github.io/telco/12-ciberseguridad-basica.html#12-diagrama-8))

Esto vale para la computadora de cada empleado, pero también para los servidores, los routers, las OLT y los equipos en casa de los clientes, que reciben actualizaciones de firmware (capítulo 41). Por eso aceptar la actualización cuando el sistema la pide, y reiniciar cuando hace falta, es una tarea de seguridad, no una molestia.

## Detectar y responder: registros, alertas y a quién avisar

Ninguna defensa es perfecta, así que la seguridad también consiste en **darse cuenta a tiempo**. Cada sistema deja **registros** (*logs*): quién entró, desde dónde, a qué hora, qué hizo. Un sistema de monitoreo de seguridad, conocido como **SIEM** (*Security Information and Event Management*, gestión de información y eventos de seguridad), junta los registros de toda la empresa y levanta alertas cuando algo no cuadra: un usuario que entra desde otro país a las tres de la mañana, cien intentos de contraseña fallidos, una computadora que de pronto habla con cientos de otras.

Del otro lado de esas alertas hay un equipo de seguridad que sigue un procedimiento: confirmar, contener (bloquear la cuenta, aislar el equipo), limpiar, recuperar y aprender. El marco de ciberseguridad del NIST (*Cybersecurity Framework*) ordena todo este trabajo en seis funciones: gobernar, identificar, proteger, detectar, responder y recuperar.

Para un empleado, la parte que le toca es simple y muy valiosa: **avisar rápido**. Si hiciste clic en algo raro, escribiste tu contraseña donde no debías o ves un comportamiento extraño, repórtalo de inmediato por el canal que tenga la empresa (la mesa de ayuda o el correo de seguridad). Avisar no es confesar una culpa: cada minuto cuenta, y el que avisa a tiempo es el que evita el incidente grande.

> **Así lo hace un operador.** El engaño más común contra el personal de un operador no llega por correo sino por teléfono o chat. Alguien llama a un agente de atención o a un técnico, dice ser «de soporte del sistema» o «del **NOC**» (*Network Operations Center*, centro de operaciones de red), conoce algunos nombres internos que sacó de redes sociales, y pide con urgencia la clave de un sistema, que le lea el código que acaba de llegar por SMS o que cambie el número de teléfono asociado a la cuenta de un cliente. Con eso puede tomar el control de la línea del cliente o entrar al sistema con el usuario del empleado. La defensa es un procedimiento que nadie se salta: soporte nunca pide contraseñas ni códigos, los cambios sensibles se verifican devolviendo la llamada al número oficial, y cualquier pedido así se reporta aunque parezca legítimo.

## Hábitos de seguridad para cualquier empleado

Todo lo anterior se convierte en una lista corta de hábitos:

1. **Usa contraseñas largas, distintas para cada sistema**, guardadas en un gestor, y activa el segundo factor donde se pueda.
2. **Nunca compartas tu contraseña ni un código de verificación**, ni siquiera con alguien que dice ser de soporte.
3. **Desconfía de la urgencia.** Ante un pedido raro, verifica por otro canal: llama al número que ya conoces, no al que viene en el mensaje.
4. **Mira la dirección real** de los enlaces y de los remitentes antes de hacer clic.
5. **Actualiza** la computadora y el celular cuando lo piden.
6. **Bloquea la pantalla** al levantarte y no dejes documentos de clientes a la vista.
7. **Usa solo los canales autorizados** para mover datos de clientes: nada de reenviarlos a correos personales ni subirlos a servicios no aprobados.
8. **Reporta rápido** cualquier cosa sospechosa, incluso si fuiste tú quien se equivocó.

> **En la práctica.** Cualquier empleado es una puerta de entrada: el atacante no necesita romper el cifrado si consigue que alguien le dé su contraseña. Reconocer un phishing, no compartir códigos, usar segundo factor y avisar a tiempo protegen a la empresa y, sobre todo, los datos de los clientes, que confían en que su operador los cuida. Y cuando un cliente pregunta si un mensaje «del operador» es real, quien atiende ya sabe qué señales mirar.

### Pruébate

- **¿Qué parte de la tríada CIA se rompe si alguien cambia el número de cuenta de un proveedor en el sistema de pagos?**
  Respuesta: La integridad: la información fue alterada sin permiso.
- **En el cifrado asimétrico, ¿con qué llave se cifra un mensaje para que solo lo lea su destinatario?**
  Respuesta: Con la llave pública del destinatario. Solo su llave privada, que nunca comparte, puede abrirlo.
- **¿El candado del navegador garantiza que el sitio sea honesto?**
  Respuesta: No. Garantiza que la conexión está cifrada y que hablas con el dueño de ese nombre de dominio, pero un estafador puede tener un certificado válido para un dominio parecido.
- **¿Por qué el segundo factor frena tantos ataques?**
  Respuesta: Porque al atacante ya no le basta con robar o adivinar la contraseña: también necesita algo que tienes tú, como tu celular o una llave física.
- **Te llega una notificación para aprobar un inicio de sesión que no hiciste. ¿Qué haces?**
  Respuesta: La rechazas y lo reportas: alguien tiene tu contraseña e intenta entrar.
- **¿Por qué un respaldo fuera de línea es la mejor defensa contra el ransomware?**
  Respuesta: Porque el ransomware cifra todo lo que alcanza por la red; un respaldo desconectado queda fuera de su alcance y permite recuperar los datos sin pagar.
- **Un firewall tiene arriba «permitir a cualquiera hacia el servidor web, puerto 443» y abajo «bloquear todo lo que venga de `198.51.100.66`». ¿Ese atacante puede entrar al sitio web?**
  Respuesta: Sí. Las reglas se leen en orden y gana la primera que coincide: su paquete al puerto 443 coincide con la regla de arriba y nunca llega a la de bloqueo. La regla específica tiene que ir antes que la amplia.
- **¿Qué diferencia a un IDS de un IPS, y por qué los servidores públicos van en una DMZ?**
  Respuesta: El IDS mira una copia del tráfico y avisa; el IPS está en el camino y puede cortar el ataque. Los servidores públicos van en una DMZ para que, si un atacante toma uno, quede en una red aparte y el firewall no lo deje pasar a la red interna.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significa que AES use llaves de 128 o 256 bits, y cuánto tardaría en probarlas todas la computadora más rápida del mundo?
   Pista: busca «ataque de fuerza bruta AES-256».
2. ¿Cómo se llaman los algoritmos de cifrado asimétrico que se usan hoy y por qué la computación cuántica los amenaza?
   Pista: busca «RSA curvas elípticas criptografía poscuántica».
3. ¿Por qué MD5 y SHA-1 ya no se consideran seguros para firmar, si siguen calculando huellas?
   Pista: busca «colisión de hash SHA-1».
4. ¿Qué es la «sal» (*salt*) que se agrega a una contraseña antes de guardar su hash, y qué ataque evita?
5. ¿Qué es una lista de revocación de certificados (CRL) y por qué varios navegadores dejaron de consultar OCSP en cada conexión?
   Pista: busca «OCSP stapling» y «privacidad de OCSP».
6. ¿Qué es un CVE y qué mide la escala CVSS con que se califica una vulnerabilidad?
   Pista: busca una vulnerabilidad famosa, como «Log4Shell».

### Para saber más

- [Qué es el phishing (INCIBE, Oficina de Seguridad del Internauta)](https://www.incibe.es/ciudadania/tematicas/fraudes-online) · lectura
- [Cómo funciona la autenticación multifactor (Microsoft Learn)](https://learn.microsoft.com/es-es/entra/identity/authentication/concept-mfa-howitworks) · lectura
- [Cómo funciona una autoridad de certificación (Let's Encrypt)](https://letsencrypt.org/es/how-it-works/) · lectura
- [Marco de Ciberseguridad del NIST 2.0](https://www.nist.gov/cyberframework) · lectura
