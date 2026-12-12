---
titulo: "BSS: del producto a la factura"
curso: "Cómo funciona un telco"
posicion: "Capítulo 34 de 49"
url: https://aaramirez.github.io/telco/34-bss.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# BSS: del producto a la factura

*Los sistemas de negocio llevan al cliente desde la oferta hasta el pago: el catálogo define qué se vende, el CRM conoce al cliente, la orden pide el servicio, la facturación cobra y el aseguramiento de ingresos vigila que nada se escape.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/34-bss.html.

Un cliente no compra «una ONT, un perfil de velocidad en la OLT y una sesión en el BNG». Compra el «Plan Hogar 600», con un precio, una promoción de bienvenida y una fecha de pago. Aquellas tres piezas técnicas son la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de su casa; la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las ONT de una zona, y el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el que reconoce al cliente y le aplica la velocidad de su plan. Alguien tiene que traducir esa promesa comercial en algo que la red entienda, y después convertir cada mes de servicio en una factura que el cliente pague. Ese trabajo lo hacen los **sistemas de soporte al negocio**, que la industria llama **BSS** (por sus siglas en inglés, *Business Support Systems*).

Este capítulo recorre el BSS en el orden en que lo vive un cliente: primero ve el catálogo, después le abren una ficha, firma una orden, usa el servicio, recibe la factura y paga (o no paga). Al final aparece la pieza que casi nadie ve: el equipo que vigila que todo lo que la red entrega termine cobrado.

> **Imagínalo así.** Una tienda en línea: el catálogo dice qué se vende y a qué precio, la ficha del cliente guarda quién eres y qué compraste, el carrito se convierte en un pedido, el pedido en una factura y la factura en un cobro. Y al cierre del día, alguien cuadra la caja para ver si lo que salió del depósito coincide con lo que entró al banco.

*Diagrama: **Dónde estamos.** En el mapa de sistemas del telco, este capítulo enciende la capa BSS, entre los canales por donde entra el cliente y la integración que lleva las órdenes al **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), el conjunto de sistemas que opera la red. En la cadena de valor cubre los eslabones donde el servicio se vende, se ordena, se factura y se cobra.* ([ver el diagrama](https://aaramirez.github.io/telco/34-bss.html#34-diagrama-1))

## Catálogo de productos y precios

El **catálogo** (*product catalog*, catálogo de productos) es la lista oficial de todo lo que el operador vende. No es el folleto de mercadeo: es una base de datos con reglas. Para cada producto guarda el nombre comercial, el precio, la moneda, los impuestos que aplican, las promociones que se le pueden sumar, a quién se le puede vender (por ejemplo, solo en zonas con fibra o solo a empresas) y con qué otros productos es compatible.

La idea más importante del catálogo es que separa **lo que se vende** de **lo que la red tiene que hacer**. El «Plan Hogar 600» es una oferta comercial. Por dentro, esa oferta se descompone en piezas técnicas: un servicio de acceso a Internet de 600 **Mbps** (*megabits per second*, megabits por segundo) de bajada y 300 de subida, una ONT con **Wi-Fi** (el nombre comercial de las redes locales inalámbricas que siguen la norma IEEE 802.11) entregada en comodato y quizá una línea de voz. Mercadeo puede cambiar el nombre, el precio o la promoción sin tocar la red; y la red puede cambiar de fabricante sin tocar la oferta.

*Diagrama: **Del producto comercial a lo que configura la red.** A la izquierda, lo que ve el cliente en la web o en la tienda: un plan con precio y promoción. En el centro, cómo lo guarda el catálogo: una oferta que agrupa precios y especificaciones de producto. A la derecha, los servicios técnicos que el OSS debe activar para cumplir esa promesa. Uno de ellos es el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), el sistema que configura a distancia el equipo de la casa, como el nombre de la red Wi-Fi y su clave. Cambiar la columna izquierda no obliga a tocar la derecha.* ([ver el diagrama](https://aaramirez.github.io/telco/34-bss.html#34-diagrama-6))

Un catálogo bien hecho evita el gran problema de los operadores que crecen rápido: cientos de planes casi iguales, creados a mano para cada campaña, que nadie se anima a borrar. Cada plan duplicado es una regla más que facturación debe aplicar bien y una fuente más de errores.

## CRM: la ficha del cliente

El **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) es la ficha del cliente. Guarda quién es (nombre, documento de identidad, dirección, teléfonos, correo), qué tiene contratado, qué contactos ha tenido con el operador y en qué estado está su relación: activo, suspendido por mora, en proceso de baja.

En un telco la ficha se organiza en tres niveles que conviene distinguir:

- **El cliente**: la persona o la empresa.
- **La cuenta de facturación**: a quién y cómo se le cobra. Una empresa puede tener una sola cuenta para veinte sedes, o una por sede.
- **El servicio**: cada cosa contratada en una dirección concreta. Una familia con fibra en la casa y en la casa de la playa tiene un cliente, quizá una cuenta y dos servicios.

Esta separación parece burocrática, pero resuelve problemas reales: permite mudar un servicio sin crear un cliente nuevo, cobrar en una sola factura servicios de varias direcciones o cambiar al responsable del pago sin cortar Internet. Cuando un agente de atención abre la ficha, ve las tres cosas a la vez, y por eso el CRM es la pantalla más usada de todo el operador.

## Gestión de órdenes

Cada vez que algo cambia en la relación con el cliente nace una **orden** (*order*): un alta (cliente nuevo), un cambio de plan, un traslado a otra dirección, una suspensión, una reconexión o una baja. La orden es el «carrito confirmado» de la tienda en línea: dice qué se pidió, para qué servicio, desde cuándo y con qué precio.

El sistema de **gestión de órdenes** (*order management*) tiene dos trabajos. Primero, validar que la orden tenga sentido: que el plan exista en el catálogo, que la dirección tenga cobertura, que el cliente no tenga deudas que lo impidan. Segundo, **descomponerla**: una orden comercial de alta se convierte en varias órdenes técnicas (reservar un puerto, agendar la visita del técnico, activar la ONT, crear el perfil de velocidad) que viajan hacia el OSS, el mundo de la operación que cuenta el capítulo 36. Cuando todas las piezas técnicas terminan, la orden vuelve al BSS como «completada» y recién ahí empieza a facturarse.

*Diagrama: **La vida de una orden de alta.** Cada flecha es un mensaje entre sistemas y el tiempo corre hacia abajo. El canal registra el pedido en el CRM (①), que crea la orden comercial (②). La gestión de órdenes la valida (③) y la descompone en órdenes técnicas para el OSS (④), que hace cada pieza en la red (⑤) y avisa cuando todo terminó (⑥). Solo entonces la orden vuelve al CRM como completada (⑦) y facturación empieza a cobrar (⑧). A la derecha, las cuatro fases: pedido, validación, ejecución y cierre.* ([ver el diagrama](https://aaramirez.github.io/telco/34-bss.html#34-diagrama-8))

Ese último detalle importa: si el servicio se activa en la red pero la orden nunca se marca como completada, el cliente navega y no paga. Si la orden se marca completada pero la red no se activó, el cliente paga y no navega. Las dos cosas pasan, y son de los reclamos más caros.

*Diagrama: **La arquitectura del BSS.** Arriba, los canales por donde entra el cliente. En la franja del BSS, el CRM y el catálogo alimentan a la gestión de órdenes; la mediación y la tarificación, que explica la sección siguiente, recogen el uso que anota la red y le ponen precio; la facturación arma la factura y la cobranza persigue el pago. A la derecha, el fraude y el aseguramiento de ingresos (el equipo que busca lo que se entregó y no se cobró) miran todo el recorrido. Abajo, el OSS y la red reciben las órdenes técnicas y devuelven el uso. En la red aparece el **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), el servidor que autoriza a cada cliente a navegar y anota su consumo.* ([ver el diagrama](https://aaramirez.github.io/telco/34-bss.html#34-diagrama-5))

## Mediación y tarificación

Algunos servicios se cobran por lo que se usa: minutos de voz, llamadas internacionales, datos móviles fuera del plan, películas alquiladas en la televisión. La red registra ese uso, pero cada equipo lo anota a su manera: la central de voz deja un **CDR** (*Call Detail Record*, registro de detalle de llamada) por cada llamada; el servidor RADIUS, que autoriza a cada cliente a navegar, anota cuántos bytes usó cada sesión (el **accounting**, registro de consumo, del capítulo 20); la plataforma de video registra cada alquiler.

La **mediación** (*mediation*) es el traductor que recoge esos registros de decenas de equipos, los pone en un mismo formato, descarta los duplicados y los incompletos y los asocia al servicio correcto. Después, la **tarificación** (*rating*) les pone precio: esta llamada fue a un celular de otro operador, duró 3 minutos y 20 segundos, se cobra por minuto iniciado y el plan incluía 100 minutos de los que quedan 40, así que cuesta cero.

En un operador de fibra residencial con planes de tarifa plana, la mediación pesa menos que en un operador móvil, porque el precio no depende del uso. Pero no desaparece: la voz, los extras, los planes con tope de datos y los servicios mayoristas siguen dependiendo de que cada registro llegue completo y una sola vez.

### Práctica (en el navegador): Media y tarifica seis llamadas en una hoja de cálculo

Vas a hacer el trabajo de la mediación y la tarificación con datos inventados. Abre una hoja de cálculo en blanco (Google Sheets, Excel en la web o LibreOffice Calc) y copia esta tabla desde la celda A1. Son los CDR de un cliente que llegaron de la central de voz, con una tarifa por minuto en la columna F:

| Registro | Hora | Destino | Segundos | Minutos | Tarifa | Importe |
|---|---|---|---|---|---|---|
| 1 | 09:15:02 | celular | 200 |  | 0,10 |  |
| 2 | 10:40:10 | celular | 59 |  | 0,10 |  |
| 3 | 12:05:33 | internacional | 61 |  | 0,50 |  |
| 4 | 09:15:02 | celular | 200 |  | 0,10 |  |
| 5 | 15:20:00 | celular | 0 |  | 0,10 |  |
| 6 | 18:02:45 | internacional | 600 |  | 0,50 |  |

1. En E2 calcula los minutos que se cobran, por minuto iniciado: `=REDONDEAR.MAS(D2/60;0)` (en una hoja en inglés, `=ROUNDUP(D2/60,0)`, y las tarifas con punto: 0.10). En G2 escribe `=E2*F2`. Copia las dos fórmulas hacia abajo y suma la columna G.
2. Ahora haz de mediación: ¿hay algún registro repetido?, ¿alguno incompleto? Borra esas filas y vuelve a sumar.
3. Por último, cambia la fórmula de los minutos por `=D2/60` (cobro por segundo) y compara el total.

**Qué observar:** con todos los registros el total da 6,90; sin el duplicado (el 4, idéntico al 1) y sin la llamada de cero segundos da 6,50. Esos 40 centavos son un cobro de más que la mediación evita. Y cobrar por segundo baja el total a unos 5,94: la regla del minuto iniciado es parte del precio, aunque el cliente no la vea en el folleto.

## Facturación y ciclos

La **facturación** (*billing*) junta todo lo que corresponde cobrarle a una cuenta en un período: los cargos fijos de cada plan, los cargos por uso ya tarificados, los cargos únicos (instalación, un equipo extra), los descuentos y las promociones, y los impuestos. El resultado es la factura, que en muchos países debe emitirse además como documento fiscal electrónico ante la autoridad tributaria.

Facturar a todos los clientes el mismo día sería un cuello de botella para los sistemas y para la cobranza. Por eso los clientes se reparten en **ciclos de facturación** (*billing cycles*): unos cierran el día 1, otros el 10, otros el 20. Cada ciclo tiene su fecha de corte, su fecha de emisión y su fecha de vencimiento.

Dos decisiones de diseño explican muchas dudas de los clientes:

- **Mes adelantado o mes vencido.** Algunos operadores cobran el mes que empieza; otros, el mes que terminó. El primer caso exige una factura de «ajuste» cuando algo cambia a mitad de mes.
- **Prorrateo** (*proration*). Si el cliente se instaló el día 12 o subió de plan el día 15, el sistema cobra cada plan solo por los días que lo tuvo. La factura de ese mes no coincide con ningún precio del folleto, y eso genera llamadas.

*Diagrama: **El ciclo de facturación, de punta a punta.** Cada flecha es un paso y el tiempo corre hacia abajo. La red entrega el uso, la mediación y la tarificación le ponen precio, el cierre de ciclo arma la factura, el cliente paga o no paga, y si no paga la cobranza escala hasta pedirle a la red que suspenda el servicio. A la derecha, las cinco fases: uso, tarifa, factura, cobro y mora.* ([ver el diagrama](https://aaramirez.github.io/telco/34-bss.html#34-diagrama-4))

El laboratorio muestra el prorrateo en acción. Arma un plan, véndelo y cámbialo a mitad de mes: la factura cambia línea por línea.

> **Laboratorio interactivo: De la oferta a la factura**
>
> Arma el plan con las piezas del catálogo, elige qué día se instaló el cliente y si cambió de plan a mitad de mes. La factura se recalcula al instante y explica de dónde sale cada importe.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/34-bss.html#34-lab-2

## Cobranza y mora

Emitir la factura no es cobrarla. La **cobranza** (*collections*) recibe los pagos por todos los medios disponibles (débito automático, tarjeta, transferencia, puntos de pago en comercios, la app) y los **concilia** (*reconcile*): asocia cada pago a la factura correcta, aunque el cliente haya pagado de menos, de más o con la referencia equivocada. Un pago que no se concilia es un cliente que pagó y sigue apareciendo como deudor, y probablemente llame enojado.

Cuando el pago no llega, el cliente entra en **mora** (*delinquency*), y el operador sigue una escalera de acciones definida de antemano. Los números cambian de un operador a otro, pero la forma es parecida:

1. Unos días antes del vencimiento, un recordatorio amable por mensaje o correo.
2. Vencida la factura, avisos más insistentes y, en algunos casos, una llamada.
3. Pasado un plazo, la **suspensión** (*suspension*): el BSS pide al OSS que corte el servicio, a menudo enviando al cliente a una página que le explica cómo pagar.
4. Si la deuda sigue, la baja del servicio, el retiro del equipo y el paso a gestión externa o a pérdida.

Cuando el cliente paga, la escalera se recorre al revés: la cobranza registra el pago y dispara una **orden de reconexión** (*reconnection order*), que debe llegar a la red en minutos, no en días. El capítulo 44 recorre ese proceso completo, con la diferencia entre **prepago** (*prepaid*), donde el cliente paga antes de usar, y **postpago** (*postpaid*), donde paga después.

## Fraude

En un telco, el fraude es usar el servicio con la intención de no pagarlo o de cobrárselo a otro. En la fibra residencial toma formas concretas: contratar con documentos falsos y desaparecer con el equipo, conectar vecinos de forma clandestina desde una caja de la calle, revender el acceso a todo un edificio con un plan residencial o clonar una ONT para colgarla de la cuenta de otro cliente. En la voz aparecen otras, como desviar tráfico internacional hacia números de tarifa especial o colar llamadas internacionales como si fueran locales.

También existe el fraude interno: altas que nunca se facturan, descuentos que alguien aplica sin autorización o bajas que no se ejecutan en la red. Por eso los sistemas registran quién hizo cada cambio y con qué permiso.

La **gestión de fraude** (*fraud management*) combina reglas («más de cinco altas con el mismo documento en un mes», «una ONT que aparece en dos puertos distintos») con análisis de patrones de uso. Cuando algo salta, no corta automáticamente: abre un caso para que una persona lo revise, porque un **falso positivo** (*false positive*), una alerta sobre alguien que no hizo nada malo, también cuesta un cliente.

## Aseguramiento de ingresos (revenue assurance)

El fraude es alguien que quiere no pagar. Las **fugas de ingresos** (*revenue leakage*) son algo más silencioso: el operador entrega un servicio y, por un error de proceso o de sistemas, no lo cobra o lo cobra de menos. Nadie lo hizo a propósito y nadie reclama, porque el cliente beneficiado no va a llamar para pedir que le cobren.

El **aseguramiento de ingresos** (*revenue assurance*) es la disciplina que busca esas fugas. Su herramienta principal es la **conciliación** (*reconciliation*): comparar, registro por registro, lo que dice cada sistema. ¿Todos los servicios activos en la red tienen un contrato en el CRM? ¿Todos los contratos se están facturando? ¿El plan que se factura es el mismo que tiene configurado la ONT? ¿Todas las bajas del CRM se ejecutaron en la red?

*Diagrama: **Por dónde se escapa el dinero.** El ingreso fluye de izquierda a derecha, de la venta al cobro, como agua por una tubería. Cada unión entre dos sistemas es un punto donde puede haber una fuga: servicios activos sin facturar, planes configurados más rápidos que los cobrados, promociones que no vencen, uso que nunca llega a tarificarse o pagos que no se concilian. Debajo de cada fuga, la conciliación que la detecta.* ([ver el diagrama](https://aaramirez.github.io/telco/34-bss.html#34-diagrama-3))

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región cruzó tres listas una noche: las ONT que estaban en línea en las OLT, los servicios activos en el CRM y las cuentas facturadas en el último ciclo. Aparecieron grupos que no deberían existir: ONT navegando sin contrato asociado (altas de prueba olvidadas, traslados donde el puerto viejo nunca se liberó, bajas que no llegaron a la red), contratos activos que no se facturaban por un error al crear la cuenta, y clientes con un perfil de velocidad mayor que el plan cobrado tras un cambio de plan a medias. Ninguno de esos casos aparecía en un reporte de facturación, porque lo que no se factura simplemente no figura. Desde entonces la conciliación corre todas las noches y cada diferencia abre un caso con dueño y plazo.

### Práctica (en el navegador): Concilia tres listas y encuentra las fugas

Vas a repetir en pequeño la conciliación del caso real, con datos inventados. En una hoja de cálculo en blanco copia esta tabla con los encabezados en la fila 1: en la columna A, las ONT en línea en la red; en la B, los servicios activos en el CRM; en la C, las cuentas facturadas en el último ciclo.

| Red | CRM | Facturación |
|---|---|---|
| ONT-01 | ONT-01 | ONT-01 |
| ONT-02 | ONT-02 | ONT-02 |
| ONT-03 | ONT-03 | ONT-03 |
| ONT-04 | ONT-04 | ONT-05 |
| ONT-05 | ONT-05 | ONT-06 |
| ONT-06 | ONT-06 | ONT-09 |
| ONT-07 | ONT-09 |  |
| ONT-08 |  |  |

1. En D2 escribe `=CONTAR.SI(B$2:B$9;A2)` (en inglés, `=COUNTIF(B$2:B$9,A2)`) y cópiala hacia abajo hasta D9. Un 0 quiere decir que esa ONT navega sin contrato.
2. En E2 escribe `=CONTAR.SI(C$2:C$9;B2)` (en inglés, `=COUNTIF(C$2:C$9,B2)`) y cópiala hasta E8. Un 0 quiere decir un contrato que no se factura.
3. Por último, busca qué aparece en el CRM pero no en la red.

**Qué observar:** ONT-07 y ONT-08 navegan sin contrato; ONT-04 tiene contrato pero no se factura; ONT-09 tiene contrato y se factura, pero no está en la red: ¿una baja que nunca llegó al CRM o un cliente que paga sin servicio? Ninguno de esos casos aparecería en un reporte de facturación: solo se ven al cruzar las listas. Con cientos de miles de clientes se hace igual, pero con un programa que corre cada noche.

## Ciclo de vida del producto

Los productos también nacen, viven y mueren. La **gestión del ciclo de vida del producto** (*product lifecycle management*) ordena ese recorrido: la idea (qué necesita el mercado y qué hace la competencia), el diseño (precio, condiciones y piezas técnicas), las pruebas (¿la red puede entregarlo?, ¿facturación sabe cobrarlo?), el lanzamiento, la revisión periódica de resultados y, al final, el retiro.

*Diagrama: **El ciclo de vida de un producto.** Seis etapas, de la idea al retiro, y una flecha que vuelve al principio. Debajo de cada una, qué área lleva la voz cantante y qué sistema se toca. El retiro no borra el plan: deja de venderse, pero los clientes que ya lo tienen siguen facturándose hasta que migran.* ([ver el diagrama](https://aaramirez.github.io/telco/34-bss.html#34-diagrama-7))

El retiro es la etapa que más se olvida. Cuando un plan deja de venderse, los clientes que ya lo tienen siguen ahí, a veces durante años. El operador debe decidir si los mantiene con sus condiciones (a esos planes se les dice «heredados», en inglés *legacy*), si los migra a un plan nuevo equivalente o si les ofrece algo mejor para que se muden por voluntad propia. Mientras tanto, el catálogo debe seguir sabiendo cobrar ese plan viejo, y la red debe seguir sabiendo configurarlo.

## Sistemas de ejemplo: plataformas de gestión para proveedores de Internet que juntan CRM, facturación y cobranza

Los grandes operadores suelen armar su BSS con varios sistemas especializados, comprados a distintos fabricantes o desarrollados en casa, e integrados entre sí. Los proveedores de Internet pequeños y medianos, en cambio, suelen empezar con una **plataforma de gestión para ISP** (*Internet Service Provider*, proveedor de servicios de Internet) que reúne en un solo producto la ficha del cliente, el catálogo de planes, la facturación, la cobranza, el corte y la reconexión automáticos, los **tickets** de soporte (*support tickets*, los casos que se abren por cada reclamo) y, a veces, un mapa básico de la red.

En América Latina hay varias plataformas de este tipo, comerciales y de **código abierto** (*open source*, de código publicado y libre de usar), desarrolladas tanto en la región como fuera de ella. Muchas se conectan directamente a los equipos de red para cortar y reconectar, y se integran con **pasarelas de pago** (*payment gateways*, los servicios que procesan pagos con tarjeta o transferencia) y con la factura electrónica de cada país.

La ventaja de una plataforma así es la rapidez: un ISP puede estar cobrando en semanas. La desventaja aparece con el crecimiento: cuando el operador quiere un catálogo más flexible, varios países, ventas mayoristas o una integración profunda con su **orquestador** (*orchestrator*, el sistema que coordina las órdenes entre el BSS y el OSS), la plataforma única se queda corta y empieza la migración a sistemas separados. Ninguna opción es mejor en abstracto; depende del tamaño y de la etapa del operador.

> **En la práctica.** Cuando un cliente reclama «me cobraron de más», casi siempre la respuesta está en una de estas piezas: un prorrateo por cambio de plan, una promoción que venció, un cargo único de instalación, un pago que no se concilió o un ciclo de facturación que no coincide con la fecha en que se instaló. Saber cómo se arma la factura permite explicarla en una llamada en vez de abrir un reclamo. Y cuando alguien de cualquier área ve un servicio que funciona sin estar en el sistema, ya sabe que no es un detalle: es una fuga de ingresos.

### Pruébate

- **¿Qué diferencia hay entre una oferta del catálogo y un servicio técnico?**
  Respuesta: La oferta es lo que se vende (nombre, precio, promoción); el servicio técnico es lo que la red debe configurar para cumplirla (perfil de velocidad, ONT, línea de voz). Separarlos permite cambiar uno sin tocar el otro.
- **Un cliente sube de plan el día 15 de un ciclo de 30 días. ¿Por qué su factura no coincide con ninguno de los dos precios?**
  Respuesta: Porque el sistema prorratea: cobra el plan viejo por los días que lo tuvo y el nuevo por los días restantes.
- **¿Para qué sirve la mediación si la red ya registra el uso?**
  Respuesta: Para juntar registros de muchos equipos en un mismo formato, quitar duplicados e incompletos y asociarlos al servicio correcto antes de ponerles precio.
- **¿Qué diferencia hay entre fraude y fuga de ingresos?**
  Respuesta: El fraude es intencional: alguien quiere no pagar o cargarle el consumo a otro. La fuga es un error de proceso o de sistemas que hace que un servicio entregado no se cobre bien.
- **¿Cómo se detecta un cliente que navega pero no se factura?**
  Respuesta: Conciliando sistemas: comparando las ONT activas en la red con los servicios del CRM y con las cuentas facturadas, registro por registro.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **comodato** y por qué el operador sigue siendo dueño de la ONT que deja en la casa del cliente?
2. ¿Cómo funciona la factura electrónica en tu país, desde cuándo es obligatoria y qué autoridad tributaria la recibe?
3. ¿Qué son el fraude de reparto de ingresos internacionales (**IRSF**, *International Revenue Share Fraud*) y las **SIM box**?
   Pista: son los dos fraudes de voz que el capítulo describe sin nombrarlos.
4. ¿Qué es el estándar **PCI DSS** (*Payment Card Industry Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas de pago) y qué le exige a quien procesa pagos con tarjeta?
   Pista: relaciónalo con las pasarelas de pago.
5. ¿Qué es una nota de crédito y en qué casos la emite un operador en lugar de corregir la factura original?
   Pista: piensa en la factura de «ajuste» del mes adelantado.

### Para saber más

- [BSS: los sistemas del negocio del operador, el curso que lo lleva a fondo](https://aaramirez.github.io/bss/temario.html) · curso
- [Business support system, en inglés (Wikipedia)](https://en.wikipedia.org/wiki/Business_support_system) · lectura
- [Gestión de relaciones con clientes, CRM (Wikipedia)](https://es.wikipedia.org/wiki/Customer_relationship_management) · lectura
- [Telecommunications billing, en inglés (Wikipedia)](https://en.wikipedia.org/wiki/Telecommunications_billing) · lectura
- [Revenue assurance, en inglés (Wikipedia)](https://en.wikipedia.org/wiki/Revenue_assurance) · lectura
