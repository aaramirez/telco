---
titulo: "La web y las APIs: HTTP, HTTPS, REST y CDN"
curso: "Cómo funciona un telco"
posicion: "Capítulo 09 de 49"
url: https://aaramirez.github.io/telco/09-la-web-y-las-apis.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La web y las APIs: HTTP, HTTPS, REST y CDN

*Casi todo lo que usamos en Internet es un cliente que pide y un servidor que responde con HTTP, y los mismos principios explican una página web, una app, la integración entre dos sistemas o una película en streaming.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/09-la-web-y-las-apis.html.

Abres el banco en el celular, revisas tu factura, miras una serie, mandas un audio, consultas el saldo de tu plan. Son cosas muy distintas, pero por debajo casi todas hablan el mismo idioma: **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto). Lo inventó Tim Berners-Lee en 1990 para compartir documentos entre científicos, y treinta y cinco años después mueve la mayor parte del tráfico de Internet, incluido el de los sistemas internos de un telco que nunca muestran una página.

Este capítulo explica ese idioma: cómo se pide y cómo se responde, cómo un sitio te recuerda, qué significa el candado, cómo dos sistemas se hablan sin personas de por medio y por qué una película en **4K** (ultra alta definición, unos 4.000 puntos de ancho) llega sin cortes aunque el **servidor** (*server*) original esté en otro continente.

> **Imagínalo así.** Piensa en un restaurante. Tú eres el **cliente**: pides algo del menú, con palabras que la cocina entiende (el **protocolo**). El mesero lleva el pedido y la **cocina** (el **servidor**) lo prepara y lo manda de vuelta, con una nota si algo salió mal («se acabó el pescado»). Cuando el pedido es delicado, viaja en un **sobre sellado** que solo la cocina puede abrir. Y si el plato es muy popular, el restaurante deja porciones listas en una barra cerca de la puerta para no ir a la cocina cada vez.

*Diagrama: **Dónde estamos.** HTTP es un protocolo de la **capa de aplicación** (*application layer*) que viaja sobre **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) o sobre **QUIC** (un transporte moderno; su nombre no es una sigla), dentro de **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario). Funciona en los extremos: tu celular y el servidor del sitio. En el medio, el operador aparece de otra forma: hospeda **cachés** (*caches*), copias guardadas de contenido, dentro de su red, para que lo más visto quede a pocos kilómetros del cliente.* ([ver el diagrama](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-1))

## El modelo cliente-servidor

En la web siempre hay dos papeles. El **cliente** (*client*) es el que pide: el navegador, una app, o un sistema que consulta a otro. El **servidor** es el que espera pedidos y responde: una máquina (o miles) en un **centro de datos** (*data center*). El cliente siempre habla primero; el servidor nunca llama por su cuenta.

Cada pedido es independiente. Para HTTP, tu segundo clic no tiene nada que ver con el primero: el servidor no recuerda quién eres entre un pedido y otro, a menos que se lo recuerdes tú. A eso se le dice que HTTP es un **protocolo** (*protocol*), un conjunto de reglas para conversar, **sin estado** (*stateless*). Parece una limitación, pero es justamente lo que permite que un sitio con millones de usuarios reparta los pedidos entre muchas máquinas: cualquiera de ellas puede atender cualquier pedido.

Para llegar al servidor, el cliente necesita su dirección, y la consigue en orden: primero el **DNS** (*Domain Name System*, sistema de nombres de dominio) traduce el nombre (capítulo 8), después TCP abre la conexión (capítulo 7), luego **TLS** (*Transport Layer Security*, seguridad de la capa de transporte) pone el candado y recién entonces viaja el pedido HTTP.

*Diagrama: **Visitar un sitio HTTPS, mensaje por mensaje.** Primero el DNS ① ②. Después el saludo TCP ③ ④ ⑤. Luego el saludo TLS ⑥ ⑦ ⑧, en el que el servidor muestra su documento de identidad digital y el navegador lo revisa. Con el candado puesto viaja el pedido `GET` ⑨ y llega la respuesta `200 OK` ⑩ con la página escrita en **HTML** (*HyperText Markup Language*, lenguaje de marcado de hipertexto), el texto con marcas que el navegador convierte en títulos, párrafos y enlaces. Los pedidos siguientes (el archivo del diseño, las fotos) reaprovechan la misma conexión y cuestan solo un viaje de ida y vuelta cada uno ⑪ ⑫.* ([ver el diagrama](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-3))

## HTTP: métodos (GET, POST, PUT, DELETE), códigos de respuesta y cabeceras

Un pedido HTTP es, literalmente, unas pocas líneas de texto. La primera dice **qué quieres hacer** (el **método**, *method*), **con qué** (la **ruta**, *path*) y en qué versión del idioma hablas. Después vienen las **cabeceras** (*headers*), una por línea, con datos adicionales. Una línea en blanco marca el final de las cabeceras, y después puede venir un **cuerpo** (*body*) con datos, por ejemplo lo que llenaste en un formulario.

La respuesta tiene la misma forma: una primera línea con un **código de estado** (*status code*) de tres cifras, las cabeceras y, después de la línea en blanco, el contenido (la página, la foto, los datos).

*Diagrama: **El pedido y la respuesta HTTP, línea por línea.** Arriba, el pedido: el método `GET`, la ruta `/planes`, el nombre del sitio (`Host`), qué tipo de contenido acepta el navegador y la *cookie*, el dato con que el sitio lo reconoce (se explica más abajo). Abajo, la respuesta: el código `200 OK`, el tipo y tamaño del contenido, cuánto tiempo se puede guardar en caché, y la página en sí. A la derecha, qué significa cada línea.* ([ver el diagrama](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-5))

### Los métodos: qué quieres hacer

| Método | Qué pide | Ejemplo |
|---|---|---|
| `GET` | Traer algo, sin cambiar nada | Ver la lista de planes |
| `POST` | Crear algo nuevo o mandar datos para procesar | Enviar el formulario de contratación |
| `PUT` | Reemplazar algo que ya existe | Cambiar la clave del **Wi-Fi** (el nombre comercial de las redes locales inalámbricas IEEE 802.11) |
| `PATCH` | Modificar una parte de algo | Actualizar solo el correo del cliente |
| `DELETE` | Borrar algo | Eliminar un dispositivo de la cuenta |

### Los códigos de respuesta: cómo salió

El código de tres cifras resume el resultado, y la primera cifra ya dice casi todo:

- **2xx, salió bien.** `200 OK` (aquí está), `201 Created` (lo creé), `204 No Content` (hecho, no hay nada que mostrar).
- **3xx, está en otro lado.** `301 Moved Permanently` (se mudó para siempre, anota la dirección nueva), `302 Found` (por ahora, búscalo allá), `304 Not Modified` (no cambió, usa la copia que tienes).
- **4xx, el problema es del pedido.** `400 Bad Request` (no te entiendo), `401 Unauthorized` (identifícate primero), `403 Forbidden` (sé quién eres, pero no puedes), `404 Not Found` (no existe), `429 Too Many Requests` (estás pidiendo demasiado rápido).
- **5xx, el problema es del servidor.** `500 Internal Server Error` (algo se rompió aquí adentro), `502 Bad Gateway` y `504 Gateway Timeout` (el servidor del frente no obtuvo respuesta del de atrás), `503 Service Unavailable` (estoy saturado o en mantenimiento).

La distinción entre 4xx y 5xx vale oro cuando algo falla: un 4xx apunta a quien pide (un dato mal escrito, una sesión vencida), un 5xx apunta a quien responde.

### Las cabeceras: los datos del sobre

Las cabeceras llevan todo lo que no es el contenido. Algunas que vale la pena reconocer: `Host` (a qué sitio va el pedido, porque un mismo servidor atiende muchos), `User-Agent` (qué navegador o app pide), `Accept` (qué formatos entiende el cliente), `Content-Type` (qué formato tiene el contenido: una página `text/html`, datos `application/json` (en formato JSON, que verás en la sección de APIs), una foto `image/jpeg`), `Cache-Control` (cuánto tiempo se puede guardar una copia) y `Authorization` (la credencial de quien pide).

> **Laboratorio interactivo: Arma un pedido HTTP**
>
> Elige el método, la ruta y si mandas o no tu cookie de sesión. Mira el pedido tal como viaja y la respuesta del servidor, con su código y lo que significa.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-lab-2

### Práctica (en la terminal): Mira la primera línea y las cabeceras de una respuesta real

Con **curl** (un programa de línea de comandos que hace pedidos HTTP; viene instalado en Windows 10 y 11, macOS y casi todo Linux) vas a pedir solo las cabeceras, sin el contenido. La opción `-I` manda un pedido `HEAD`, que es un `GET` sin cuerpo.

```
# Windows (PowerShell: usa curl.exe)
curl.exe -I https://example.com
curl.exe -I http://wikipedia.org
curl.exe -I https://example.com/no-existe

# macOS y Linux
curl -I https://example.com
curl -I http://wikipedia.org
curl -I https://example.com/no-existe
```

1. En el primer pedido, mira la primera línea (`HTTP/1.1 200 OK` o `HTTP/2 200`) y busca `Content-Type`.
2. En el segundo, busca el código `301` y la cabecera `Location`: ¿a qué dirección te manda?
3. En el tercero, anota el código que vuelve.

**Qué observar:** el `200` dice que salió bien, el `301` que el sitio se mudó (de `http` a `https`, la versión con candado) y el `404` que esa ruta no existe. Es la misma tabla de códigos de esta sección, ahora de verdad. El navegador sigue el `301` solo, por eso nunca lo ves.

## Cookies y sesiones: cómo un sitio te recuerda

Si HTTP no recuerda nada entre un pedido y otro, ¿cómo sabe la tienda en línea qué pusiste en el carrito, o el portal del banco que ya iniciaste sesión? Con las **cookies** (literalmente, «galletas»).

Una cookie es un pequeño dato que el servidor le pide al navegador que guarde, con la cabecera `Set-Cookie`. Desde ese momento, el navegador la devuelve automáticamente en cada pedido a ese mismo sitio, en la cabecera `Cookie`. El servidor no guarda tu identidad en la conexión; la reconoce cada vez por la cookie que traes, como la pulsera de un hotel con todo incluido.

El caso más común es la **sesión** (*session*): cuando inicias sesión con tu clave, el servidor crea un número largo e imposible de adivinar, lo guarda de su lado asociado a tu cuenta y te lo entrega en una cookie. Mientras la cookie viaje en cada pedido, estás «adentro». Cuando cierras sesión o vence el plazo, el servidor borra ese número y la cookie deja de servir. Por eso alguien que roba esa cookie puede hacerse pasar por ti sin conocer tu clave, y por eso las cookies de sesión deben viajar siempre **cifradas** (*encrypted*), es decir, convertidas en un texto que solo el destinatario puede leer.

*Diagrama: **El flujo de una sesión con cookies.** El navegador manda tu usuario y tu clave con un `POST` (①). El servidor crea la sesión, un número largo asociado a tu cuenta, y te lo entrega con `Set-Cookie` (②). Desde ahí, cada pedido lleva ese número en la cabecera `Cookie` (③) y el servidor te reconoce (④). Al cerrar sesión (⑤), el servidor borra el número de su lado y le pide al navegador que olvide la cookie (⑥). Si alguien intenta usar después la cookie vieja (⑦), el servidor ya no la conoce y contesta `401` (⑧).* ([ver el diagrama](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-9))

Las cookies también sirven para recordar preferencias (el idioma, el modo oscuro) y, más polémico, para seguir a una persona de un sitio a otro con fines publicitarios. De ahí los avisos de «aceptar cookies» que exigen las leyes de protección de datos.

Las apps y los sistemas usan una variante: en lugar de cookies, mandan un **token** (una credencial temporal) en la cabecera `Authorization`. La idea es la misma: un dato que prueba quién eres, en cada pedido.

## HTTPS y TLS: el saludo, los certificados y el candado

HTTP viaja en **texto plano** (*plaintext*): cualquiera que tenga acceso al camino (el Wi-Fi de un café, un equipo comprometido) podría leer tus claves y tus datos. **HTTPS** (*HTTP Secure*, HTTP seguro) es HTTP dentro de un **túnel** (*tunnel*) cifrado que arma el protocolo TLS. Hoy más del 90 % de las páginas que se abren en los navegadores van por HTTPS.

TLS resuelve tres problemas a la vez:

1. **Confidencialidad** (*confidentiality*). Nadie en el camino puede leer lo que se dicen.
2. **Integridad** (*integrity*). Nadie puede cambiar un mensaje sin que se note.
3. **Autenticidad** (*authenticity*). El navegador comprueba que está hablando con el sitio verdadero, y no con un impostor.

Los dos primeros se logran con una **clave secreta** (*secret key*) que solo conocen el navegador y el servidor. Lo ingenioso es cómo se ponen de acuerdo en esa clave sin que nadie más la vea, aunque todo el saludo viaje a la vista: cada uno aporta una parte pública, la combinan con una parte privada que nunca envían, y los dos llegan al mismo secreto. Quien mira el saludo ve las partes públicas, pero no puede calcular el secreto.

El tercero, la autenticidad, se resuelve con el **certificado** (*certificate*). Es un documento digital que dice «esta **clave pública** (*public key*) pertenece a `www.ejemplo.com`», firmado por una **autoridad de certificación** (*Certificate Authority*, CA): una empresa u organización en la que confían los navegadores y **sistemas operativos** (*operating systems*). El navegador revisa que la firma sea válida, que el nombre coincida con el del sitio y que el certificado no esté vencido. Si algo no cuadra, muestra la advertencia «la conexión no es privada». Por eso un reloj mal puesto rompe todos los sitios seguros (capítulo 8): el navegador cree que los certificados están vencidos.

En la versión actual, **TLS 1.3**, el saludo cuesta una sola **ida y vuelta** (*round trip*): el navegador manda su propuesta y su parte pública (`ClientHello`), el servidor responde con la suya, su certificado y su confirmación (`ServerHello` y `Finished`), y el navegador ya puede mandar el pedido cifrado. Es lo que viste en el flujo de más arriba.

El candado significa que la conexión es privada y que el sitio es quien dice ser **por nombre**. No significa que el sitio sea honesto: un sitio de engaño (*phishing*) con un nombre parecido al de tu banco también puede tener su candado. Ese matiz es la base del capítulo 12.

## HTTP/2 y HTTP/3: más rápido sobre la misma idea

Una página moderna no es un solo archivo: son decenas de piezas (el texto, las **hojas de estilo** (*stylesheets*), que definen el diseño, los programas, las fotos, las fuentes). Con **HTTP/1.1**, la versión clásica, cada conexión TCP atiende un pedido a la vez: hay que esperar una respuesta para mandar el siguiente pedido. Los navegadores lo compensaban abriendo seis conexiones en paralelo a cada sitio.

**HTTP/2** (2015) mantiene los mismos métodos, códigos y cabeceras, pero cambia la forma de transportarlos: manda muchos pedidos y respuestas **entrelazados por una sola conexión** (*multiplexing*, multiplexación), en pedacitos numerados, y comprime las cabeceras repetidas. Menos saludos, menos idas y vueltas.

**HTTP/3** (2022) da el paso siguiente y viaja sobre **QUIC** (capítulo 7) en lugar de TCP. Así se libra del **bloqueo de cabeza de fila** (*head-of-line blocking*: un **paquete**, en inglés *packet*, perdido ya no frena a todas las piezas), junta el saludo de transporte y el de cifrado en una sola ida y vuelta y sobrevive al cambio del Wi-Fi a los datos móviles. Para el usuario, la página es la misma; para la red, el tráfico ya no es TCP sino UDP al **puerto** (*port*) 443.

### Práctica (en el navegador): Descubre qué versión de HTTP usa cada sitio

En la computadora, con Chrome, Edge o Firefox, abre las **herramientas de desarrollador** (*developer tools* o *DevTools*) con F12 (o Cmd+Opción+I en Mac) y ve a la pestaña **Red** (*Network*).

1. Haz clic derecho sobre los títulos de las columnas y activa la columna **Protocolo** (*Protocol*).
2. Con la pestaña abierta, carga [es.wikipedia.org](https://es.wikipedia.org/) y después [example.com](https://example.com/).
3. Mira qué dice la columna para cada pieza de la página: `http/1.1`, `h2` (HTTP/2) o `h3` (HTTP/3).

**Qué observar:** la mayoría de los sitios grandes ya responden en `h2` o `h3`. Si ves `h3`, ese tráfico viaja sobre QUIC, por UDP, y no por TCP. Si recargas la página, puede cambiar de `h2` a `h3`: el navegador primero se entera de que el sitio habla HTTP/3 y lo usa en la visita siguiente. En una red de empresa puede que no veas `h3`, porque algunos **cortafuegos** (*firewalls*), los equipos que filtran el tráfico según reglas, bloquean QUIC.

## APIs REST: cuando una máquina le pide a otra

Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es una puerta por la que un programa le pide algo a otro. Cuando la app del banco muestra tu saldo, no está leyendo una página web: le pide el dato a una API del banco, que le contesta solo con los números, sin diseño ni colores. Y la app los pinta a su manera.

La forma más extendida de construir APIs es el estilo **REST** (*Representational State Transfer*, transferencia de estado representacional), que usa HTTP tal cual:

- Cada **cosa** del sistema (un cliente, una factura, un pago) tiene una dirección, llamada **recurso** (*resource*): `/clientes/1234`, `/clientes/1234/facturas`, `/clientes/1234/pagos`.
- Los **métodos** de HTTP dicen qué hacer con ella: `GET` para leer, `POST` para crear, `PUT` o `PATCH` para cambiar, `DELETE` para borrar.
- Los **códigos** de respuesta dicen cómo salió, igual que en la web.
- Los datos viajan casi siempre en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto sencillo, legible por personas y máquinas: `{"factura": "F-2026-11", "monto": 25.90}`.

Todas las integraciones de un telco moderno se parecen a esto: la app del cliente le pide datos al sistema de **facturación** (*billing*), el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) le avisa al sistema de órdenes que hay una venta nueva, la plataforma de gestión le manda una configuración al **router** (*router*, enrutador) de una casa. Por delante de esas APIs suele haber una **pasarela de API** (*API gateway*): una puerta única que revisa quién pide (el token), cuánto pide (para que nadie sature el sistema) y a qué sistema de atrás le corresponde el pedido.

*Diagrama: **Pagar una factura desde la app.** La app crea un pago con un `POST` sobre el recurso de pagos ①. En el recuadro, lo que viaja: los datos en JSON y la credencial, en la cabecera `Authorization`, detrás de la palabra *Bearer*, que quiere decir «portador»: el servidor atiende a quien porta ese token, por eso hay que cuidarlo como una llave. La pasarela de API revisa el token y pasa el pedido al sistema de facturación ②, que pide la autorización del cobro al procesador de pagos ③ y la recibe ④. La factura queda pagada y la respuesta `201 Created` vuelve por el mismo camino hasta la app ⑤ ⑥. Si el token no sirve, la pasarela corta ahí mismo con un `401`.* ([ver el diagrama](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-7))

## Video y streaming: pedir la película a pedacitos

Una película en **alta definición** (*high definition*, HD) pesa varios **gigabytes** (*gigabytes*, GB: miles de millones de bytes, los grupos de 8 bits con que se mide la información), pero nadie espera a que baje entera para empezar a verla. Las plataformas de video cortan cada película en **pedazos de pocos segundos** y los guardan en varias calidades: 480p, 720p, 1080p, 4K. El **reproductor** (*player*) primero descarga un **índice** (el manifiesto, *manifest*) que dice qué pedazos y qué calidades existen, y después los pide uno por uno, con pedidos `GET` comunes y corrientes, unos segundos antes de que hagan falta.

La clave está en que el reproductor **elige la calidad de cada pedazo** según cómo le está yendo: si el último bajó rápido, pide el siguiente en mejor calidad; si tardó, baja la calidad antes de quedarse sin reserva. A esto se le llama **streaming adaptativo** (*adaptive streaming*, transmisión continua adaptativa), y es la razón por la que, cuando la red se pone lenta, la imagen se vuelve borrosa en lugar de detenerse. Los dos estándares más usados son **HLS** (*HTTP Live Streaming*, transmisión en vivo por HTTP) y **MPEG-DASH** (*Dynamic Adaptive Streaming over HTTP*, transmisión adaptativa dinámica sobre HTTP, del grupo MPEG, *Moving Picture Experts Group*), y los dos funcionan sobre HTTP normal.

*Diagrama: **Pedir la película a pedacitos.** El reproductor pide el manifiesto ① ② y empieza por un pedazo en 720p ③ ④. Como baja rápido, sube a 1080p ⑤ ⑥. Cuando la red se congestiona, el pedazo siguiente tarda mucho ⑦ ⑧ y el reproductor baja a 480p para no quedarse sin reserva ⑨ ⑩. Todo con pedidos `GET` comunes; a la derecha, la calidad elegida y los segundos de video guardados por adelantado.* ([ver el diagrama](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-8))

Para un operador el video es, de lejos, la mayor parte del tráfico de su red: en las **horas pico** (*peak hours*) de la noche, la mayoría de los bytes que cruzan la red de un operador residencial son series, películas, deportes y videos cortos. Por eso el capítulo siguiente de esta historia, la caché, le importa tanto.

## CDN y caché: acercar el contenido al cliente

En el capítulo 7 vimos que la **latencia** (*latency*), el tiempo de ida y vuelta, pesa más que los **megas** (los megabits por segundo, *megabits per second*, la velocidad del plan). Si el servidor está a 150 milisegundos, cada ida y vuelta cuesta 150 milisegundos, sin importar el plan del cliente. La solución es simple de decir: **poner copias del contenido cerca de los clientes**.

Una **CDN** (*Content Delivery Network*, red de entrega de contenido) es una red de servidores de caché repartidos por el mundo. Cuando un sitio contrata una CDN, su DNS responde con la dirección del **nodo** (*node*) de caché más cercano al cliente, no con la de su servidor original. Si ese nodo ya tiene una copia del archivo (un **acierto**, *cache hit*), lo entrega en el acto. Si no la tiene (un **fallo**, *cache miss*), la pide al **servidor de origen** (*origin server*), la entrega y la guarda para los siguientes. Cuánto tiempo puede guardarla lo dice la cabecera `Cache-Control` de la respuesta.

*Diagrama: **El flujo de un fallo y un acierto de la CDN.** El celular pregunta por el nombre del sitio y el DNS le contesta con la dirección del nodo de la CDN más cercano (① y ②). El primer pedido del video (③) encuentra el nodo vacío: es un fallo, y el nodo hace el viaje largo hasta el servidor de origen (④ y ⑤), guarda la copia el tiempo que dice `Cache-Control` y la entrega (⑥). Cuando un vecino pide el mismo video (⑦), el nodo ya lo tiene: es un acierto y la respuesta sale en el acto, sin cruzar el océano (⑧).* ([ver el diagrama](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-10))

Las CDN pueden estar en tres lugares, cada uno más cerca que el anterior: en centros de datos de las grandes ciudades del mundo, en los **puntos de intercambio de tráfico** (*Internet Exchange Points*, IXP) de cada país (capítulo 6), y **dentro de la propia red del operador**. Las plataformas más grandes de video y redes sociales ofrecen a los operadores sus propios servidores de caché para instalarlos en su red, sin costo, a cambio de espacio, energía y conexión. Para el operador es un gran negocio: el cliente recibe el video desde a pocos kilómetros, con mejor calidad, y ese tráfico ya no cruza los costosos enlaces internacionales.

*Diagrama: **Una CDN con caché cerca del cliente.** Los clientes de la izquierda piden un video. La caché dentro de la red del operador lo entrega en pocos milisegundos si lo tiene (acierto). Si no, lo busca en el nodo de la CDN del punto de intercambio y, solo si tampoco está ahí, en el servidor de origen en otro continente (fallo). La primera persona que ve un video nuevo paga el viaje largo; las siguientes lo reciben de cerca.* ([ver el diagrama](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-diagrama-6))

> **Laboratorio interactivo: Acercar el contenido**
>
> Elige dónde está el contenido y cuántas veces la caché ya lo tiene guardado. Mira cómo cambia el tiempo de carga de una página con 30 piezas y cuánto tráfico deja de cruzar los enlaces internacionales del operador.
>
> Se usa en la página: https://aaramirez.github.io/telco/09-la-web-y-las-apis.html#09-lab-4

### Práctica (en la terminal): Atrapa a la caché en el acto

Vas a mirar las cabeceras que agregan las CDN y las cachés. Ejecuta el comando dos o tres veces seguidas.

```
# Windows (PowerShell)
curl.exe -I https://example.com
curl.exe -I https://www.wikipedia.org

# macOS y Linux
curl -I https://example.com
curl -I https://www.wikipedia.org
```

1. En `example.com`, busca `Server`, `Age` y `cf-cache-status`.
2. En `www.wikipedia.org`, busca `cache-control`, `age` y `x-cache`.
3. Repite los pedidos y compara el valor de `Age`.

**Qué observar:** `cf-cache-status: HIT` o `x-cache: ... hit` es un **acierto** de caché: la respuesta salió de un nodo cercano, no del servidor de origen. `Age` dice cuántos segundos lleva guardada esa copia, y `cache-control` (`max-age=3600`, por ejemplo) cuánto tiempo se puede guardar. Los nombres exactos cambian según la CDN que use cada sitio.

## Peer-to-peer y otros modelos

No todo en Internet es cliente y servidor. En el modelo **peer-to-peer** (P2P, «de igual a igual») cada equipo es cliente y servidor a la vez: baja pedazos de un archivo de otros usuarios y al mismo tiempo comparte los que ya tiene. BitTorrent es el ejemplo más conocido, y algunos juegos y programas lo usan para repartir actualizaciones sin saturar un solo servidor. Las videollamadas, cuando pueden, también mandan el audio y el video directamente de un participante a otro, sin pasar por un servidor central, para ahorrar latencia, aunque para lograrlo tienen que ingeniárselas para atravesar el **NAT** (*Network Address Translation*, traducción de direcciones de red) de cada casa.

Hay otros patrones que complementan al pedido y respuesta clásico. Con **WebSocket** (literalmente, «enchufe web»), el navegador y el servidor mantienen una conexión abierta y cualquiera de los dos puede hablar en cualquier momento: así funcionan los chats y los tableros que se actualizan solos. Con los **webhooks** (literalmente, «ganchos web»), es el servidor el que avisa a otro sistema cuando ocurre algo («el pago se acreditó»), en lugar de que el otro pregunte cada minuto. Y en la **mensajería** (*messaging*) entre sistemas, los mensajes se dejan en una **cola** (*queue*) y cada sistema los toma cuando puede, lo que evita que la caída de uno arrastre a los demás.

Para el operador, el P2P tiene una particularidad: el tráfico de **subida** (*upload*), lo que sale de la casa, de sus clientes deja de ser mínimo, porque cada casa también sirve archivos. Es una de las razones por las que las redes de fibra simétrica, con la misma velocidad de bajada y de subida, se volvieron un argumento comercial.

> **Así lo hace un operador.** En la app de un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región, el cliente paga su factura sin ir a una oficina. Al tocar «Pagar», la app manda un `POST` al recurso de pagos con el número de la factura, el monto y su token. La pasarela de API comprueba que el token sea de un cliente con permiso sobre esa cuenta y que no esté mandando pedidos de más, y pasa el pedido al sistema de facturación. Ese sistema le pide la autorización del cobro al procesador de pagos con el que trabaja el operador (en el mercado hay muchos: bancos, plataformas de pago en línea) y, si la aprueba, marca la factura como pagada y responde `201 Created`. Si el banco rechaza la tarjeta, la respuesta es un código 4xx con el motivo, y la app lo traduce en un mensaje claro. Para el área de cobranzas, cada uno de esos pasos queda registrado con su código: cuando un pago «se pierde», el registro dice en qué sistema se quedó.

> **En la práctica.** Las integraciones entre los sistemas de un telco (CRM, facturación, **aprovisionamiento** (*provisioning*: dar de alta y configurar los servicios), apps, portales de pago) son APIs. Entender métodos, códigos y cabeceras ayuda a especificar un proyecto («necesitamos un `GET` que devuelva el saldo y un `POST` para registrar el pago») y a leer una falla sin ser programador: un `401` es una credencial vencida, un `404` un dato que no existe o una ruta mal escrita, un `500` un error del sistema que responde y un `504` un sistema de atrás que no contestó a tiempo. Y cuando un cliente reclama que «un video se ve borroso» con muchos megas contratados, la pregunta útil es desde dónde le está llegando ese contenido.

### Pruébate

- **¿Qué significa que HTTP sea un protocolo «sin estado»?**
  Respuesta: Que el servidor no recuerda nada entre un pedido y el siguiente; si necesita saber quién eres, se lo dices en cada pedido, por ejemplo con una cookie o un token.
- **Una app recibe un `401` y otra un `503`. ¿Dónde está el problema en cada caso?**
  Respuesta: El `401` es del lado de quien pide: falta la credencial o venció. El `503` es del lado del servidor: está saturado o en mantenimiento.
- **¿Qué comprueba el navegador antes de mostrar el candado?**
  Respuesta: Que el certificado del sitio esté firmado por una autoridad en la que confía, que el nombre coincida con el sitio que visitas y que esté vigente. Además, la conexión queda cifrada con una clave que solo conocen los dos extremos.
- **¿Por qué una película se ve borrosa en lugar de detenerse cuando la red se pone lenta?**
  Respuesta: Porque el reproductor pide la película en pedazos y elige la calidad de cada uno; si los pedazos tardan, pide los siguientes en menor calidad para no quedarse sin reserva.
- **¿Qué gana un operador al hospedar en su red la caché de una gran plataforma de video?**
  Respuesta: El cliente recibe el contenido desde muy cerca, con menos latencia y mejor calidad, y ese tráfico deja de cruzar los enlaces internacionales que el operador paga.
- **En una API REST, ¿qué método usarías para consultar las facturas de un cliente y cuál para registrar un pago nuevo?**
  Respuesta: `GET` sobre el recurso de facturas del cliente para consultar, y `POST` sobre el recurso de pagos para crear uno nuevo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significa la «p» de 480p, 720p y 1080p, y en qué se diferencia del vídeo entrelazado (1080i)?
   Pista: busca «escaneo progresivo y entrelazado».
2. ¿Cómo se llama el método con el que el navegador y el servidor acuerdan una clave secreta a la vista de todos, y quiénes lo inventaron?
   Pista: busca «intercambio de claves Diffie-Hellman».
3. ¿Por qué la web usa el puerto 80 para HTTP y el 443 para HTTPS, y quién reparte esos números?
   Pista: busca «IANA puertos bien conocidos».
4. ¿Dónde estaba y qué mostraba el primer sitio web de la historia, el de Tim Berners-Lee?
   Pista: busca «primer sitio web CERN 1991».
5. ¿Qué leyes obligan a los sitios a mostrar el aviso de «aceptar cookies», y qué diferencia hay entre una cookie propia y una de terceros?
   Pista: busca «RGPD cookies» y la ley de protección de datos de tu país.

### Para saber más

- [Generalidades del protocolo HTTP (MDN)](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Overview) · lectura
- [Códigos de estado de respuesta HTTP (MDN)](https://developer.mozilla.org/es/docs/Web/HTTP/Reference/Status) · lectura
- [Red de entrega de contenidos (Wikipedia)](https://es.wikipedia.org/wiki/Red_de_entrega_de_contenidos) · lectura
- [Seguridad de la capa de transporte, TLS (Wikipedia)](https://es.wikipedia.org/wiki/Seguridad_de_la_capa_de_transporte) · lectura
