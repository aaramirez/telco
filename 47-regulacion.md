---
titulo: "Regulación: las reglas del juego"
curso: "Cómo funciona un telco"
posicion: "Capítulo 47 de 49"
url: https://aaramirez.github.io/telco/47-regulacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Regulación: las reglas del juego

*Un telco no opera solo: necesita una habilitación del Estado, cumple obligaciones de calidad, de atención al usuario y de protección de datos, paga tributos específicos y responde ante un regulador, y esas reglas influyen en precios, contratos, cortes y hasta en cómo se construye la red.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/47-regulacion.html.

Casi todo lo que vimos en el libro, desde la **fibra** (*fiber*, el cable de vidrio que lleva la luz) en el poste hasta el mensaje que avisa que la factura vence, tiene detrás una regla escrita por alguien que no trabaja en el telco. Esa regla dice quién puede ofrecer el servicio, cómo hay que tratar al cliente, cuándo se puede cortar, qué se hace con sus datos y cuánto hay que aportar al Estado.

Este capítulo no es un manual de derecho. Cada país de Latinoamérica tiene sus propias leyes, y cambian con los años. Lo que sigue son las **reglas típicas** del sector, las que se repiten en casi todos los países con distintos nombres, para que cualquier persona del telco reconozca cuándo una decisión tiene un costado regulatorio y sepa que tiene que preguntar.

> **Imagínalo así.** Las reglas de tránsito: cualquiera puede tener un auto, pero para manejar un autobús de pasajeros hace falta licencia especial, revisiones periódicas, seguro y respetar a un fiscal que puede multar.

*Diagrama: **Dónde estamos.** La regulación no vive en un sistema ni en un eslabón: toca a todos. Este capítulo enciende las cinco capas de sistemas, entre ellas el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación, los que manejan la red), el **BSS** (*Business Support Systems*, sistemas de soporte al negocio, donde viven la facturación y los ingresos) y el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente, donde quedan las ventas y los reclamos), y se apoya en el eslabón de **gobierno** (*governance*), desde donde el telco cuida que la red, las ventas, la atención y la cobranza cumplan las reglas.* ([ver el diagrama](https://aaramirez.github.io/telco/47-regulacion.html#47-diagrama-1))

## Por qué las telecomunicaciones están reguladas

Hay tres razones, y las tres se entienden con sentido común.

La primera es que las telecomunicaciones son un **servicio esencial** (*essential service*). Sin conexión no se estudia, no se trabaja a distancia, no se hace un trámite ni se pide una ambulancia. Por eso los Estados las tratan como tratan el agua o la electricidad: no pueden quedar solo a la suerte del mercado.

La segunda es que usan **recursos escasos y públicos**: el **espectro radioeléctrico** (*radio spectrum*, el conjunto de frecuencias por las que viajan las ondas de radio), las calles por donde pasan los **ductos** (*ducts*, los tubos subterráneos para cables), los postes, los números de teléfono. Alguien tiene que repartirlos y cobrar por su uso.

La tercera es que hay una **diferencia de poder** entre el operador y el usuario. El operador redacta el contrato, conoce la red y controla la factura; el usuario no puede verificar si su velocidad es la prometida o si su reclamo fue bien atendido. La regulación pone reglas mínimas para equilibrar esa relación, y también para que un operador grande no use su tamaño para dejar fuera a los pequeños.

## El regulador y los organismos internacionales (UIT y otros)

En casi todos los países hay tres niveles de actores. Arriba, el **Estado**, normalmente a través de un ministerio, define la política: cuánta cobertura quiere, qué zonas priorizar, qué leyes proponer. En el medio, el **regulador** (*regulator*) sectorial, una agencia técnica que convierte esa política en reglas concretas, otorga las habilitaciones, asigna el espectro, mide la calidad, recibe reclamos y puede sancionar. Y alrededor, otras autoridades que también tocan al telco: la de defensa del consumidor, la de protección de datos personales, la de competencia, la tributaria y los municipios, que dan los permisos de obra en la calle.

Por encima de los países está la **UIT** (Unión Internacional de Telecomunicaciones; en inglés, *International Telecommunication Union*, ITU), el organismo de las Naciones Unidas para el sector. La UIT no manda sobre los telcos de cada país, pero coordina lo que necesita acuerdo global: el reparto del espectro entre servicios, las normas técnicas (la serie G.984 de **GPON**, *Gigabit-capable Passive Optical Network* o red óptica pasiva con capacidad de gigabit, por ejemplo, es una recomendación de la UIT) y los planes de numeración. Su rama de desarrollo, la **UIT-D** (*ITU-D*, sector de desarrollo de las telecomunicaciones), publica estudios y guías de buenas prácticas que muchos reguladores toman como modelo. En las Américas, la **CITEL** (Comisión Interamericana de Telecomunicaciones, *Inter-American Telecommunication Commission*), de la Organización de los Estados Americanos, coordina posiciones regionales. Y los reguladores de la región se reúnen en foros propios para compartir experiencias.

*Diagrama: **Quién es quién alrededor de un telco.** El operador está en el centro. Cada flecha dice qué le pide o le da cada actor: el Estado fija la política, el regulador habilita y controla, los usuarios pagan y reclaman, los municipios dan permisos de obra, otros operadores se interconectan y comparten infraestructura, y los organismos internacionales fijan normas técnicas y reparten el espectro entre países.* ([ver el diagrama](https://aaramirez.github.io/telco/47-regulacion.html#47-diagrama-2))

### Práctica (en el navegador): Conoce al regulador de tu país y lo que publica

Busca el sitio del regulador de telecomunicaciones de tu país. Algunos de la región: [Conatel](https://www.conatel.gob.ve/) en Venezuela, [Osiptel](https://www.osiptel.gob.pe/) en Perú, [CRC](https://www.crcom.gov.co/) en Colombia, [Enacom](https://www.enacom.gob.ar/) en Argentina y [Subtel](https://www.subtel.gob.cl/) en Chile; en República Dominicana es el Indotel. Si el tuyo no está, el sitio de [Regulatel](https://www.regulatel.org/), el foro de reguladores latinoamericanos, reúne a sus miembros.

1. Busca la sección de normativa: ¿encuentras el reglamento de calidad o el de derechos de los usuarios?
2. Busca dónde se presenta un reclamo contra un operador y qué te piden antes (normalmente, haber reclamado primero al operador).
3. Busca si publica estadísticas del sector: accesos a Internet fijo, participación de cada operador, velocidades.
4. Compara con los datos de tu país en la página de [estadísticas de la UIT](https://www.itu.int/en/ITU-D/Statistics/Pages/stat/default.aspx) (en inglés): busca las suscripciones de banda ancha fija por cada 100 habitantes (*fixed broadband subscriptions per 100 inhabitants*).

**Qué observar:** el regulador no solo sanciona: también publica reglas, recibe reclamos y produce estadísticas que el telco usa para planificar. Cada país organiza su sitio a su manera, y los datos de la UIT y los del regulador pueden no coincidir del todo, porque se miden en fechas y con definiciones distintas.

## Habilitaciones y licencias

Para ofrecer servicios de telecomunicaciones al público hace falta un permiso del Estado. Según el país se llama **licencia** (*license*), **concesión** (*concession*), **título habilitante**, **registro** o **autorización**, y puede cubrir todos los servicios o uno por uno (Internet, telefonía, televisión). La tendencia en la región es ir hacia habilitaciones más simples, a veces un registro, para servicios que no usan espectro, y dejar los procesos más exigentes para quien necesita frecuencias.

La habilitación trae obligaciones: pagar derechos, entregar información periódica al regulador, cumplir metas de calidad o de cobertura y avisar antes de cambios importantes, como vender la empresa o dejar de prestar un servicio. Tiene fecha de vencimiento y se renueva. Perderla, aunque sea por un trámite olvidado, puede significar no poder operar.

También se regulan los **equipos**. Muchos países exigen que los aparatos que se conectan a la red o que emiten radio, como **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de la casa) con **Wi-Fi** (el nombre comercial de las redes inalámbricas IEEE 802.11), **routers** (enrutadores) o teléfonos, estén **homologados** (*type-approved*): probados y aprobados para usarse en el país. Un lote de ONT sin homologar puede quedar retenido en la aduana o no poder instalarse.

## El espectro radioeléctrico: un recurso público

Las ondas de radio que usan la televisión, la radio, los celulares y el Wi-Fi viajan por el mismo aire. Si dos emisoras usan la misma **frecuencia** (*frequency*) en la misma zona, se interfieren y ninguna funciona. Por eso el **espectro radioeléctrico** se trata como un recurso público y se reparte con un plan: cada servicio tiene sus **bandas** (*bands*, rangos de frecuencias), como cada auto tiene su carril.

Hay dos grandes formas de uso. Las **bandas con licencia** (*licensed bands*) se asignan a un operador en exclusiva, por concurso o subasta, a cambio de un pago y de obligaciones de cobertura; así funcionan las redes móviles 4G y 5G (cuarta y quinta generación de telefonía móvil). Las **bandas de uso libre** (*unlicensed bands*) pueden usarlas todos sin pedir permiso, siempre que respeten límites de potencia; ahí vive el Wi-Fi de la casa, y por eso el Wi-Fi del vecino puede molestar al tuyo.

*Diagrama: **El espectro, como una regla.** De izquierda a derecha, las frecuencias suben (la escala no es exacta). La frecuencia se mide en **hercios** (*hertz*, Hz), las veces por segundo que oscila la onda: un **kHz** (kilohercio) son mil, un **MHz** (megahercio) un millón y un **GHz** (gigahercio) mil millones. Abajo, las bandas que se asignan con licencia exclusiva; arriba, las de uso libre. La radio, la televisión y la telefonía móvil compiten por las frecuencias bajas, que llegan lejos y atraviesan paredes; el Wi-Fi usa bandas libres de 2,4, 5 y 6 GHz. Las bandas exactas cambian por país y por región.* ([ver el diagrama](https://aaramirez.github.io/telco/47-regulacion.html#47-diagrama-6))

Para un operador de fibra, el espectro importa menos que para uno móvil, pero no desaparece: el Wi-Fi que entrega con la ONT depende de qué bandas libres habilita el país (no todos abrieron aún la de 6 GHz), y los enlaces de **microondas** (*microwave*, radioenlaces punto a punto) que a veces llevan la red a zonas alejadas sí necesitan frecuencias asignadas.

### Práctica (en el navegador): Averigua si tu país ya abrió la banda de 6 GHz para el Wi-Fi

El reparto del espectro de cada país está en un documento público, el **cuadro nacional de atribución de frecuencias** (*national frequency allocation table*, CNAF; en algunos países, plan nacional de frecuencias).

1. En un buscador, escribe «cuadro nacional de atribución de bandas de frecuencias» o «plan nacional de frecuencias» y el nombre de tu país. Prefiere el resultado del sitio del regulador o del ministerio.
2. Busca el rango de 5.925 a 7.125 MHz, la banda de 6 GHz, y lee para qué servicios está atribuido y si menciona el uso libre para redes inalámbricas.
3. Busca también una noticia o resolución reciente con las palabras «6 GHz» y el nombre del regulador.

**Qué observar:** algunos países abrieron los 1.200 MHz completos de la banda, otros solo una parte y otros todavía no la habilitan. De esa decisión depende que un router Wi-Fi moderno pueda usar 6 GHz en tu país: un ejemplo concreto de cómo una regla del regulador cambia lo que el operador puede entregar en la casa.

## Obligaciones de calidad y de información al usuario

El regulador suele fijar **indicadores de calidad** (*quality indicators*) que el operador debe medir y reportar: **disponibilidad** (*availability*, el porcentaje del tiempo en que el servicio funciona), tiempo de instalación, tiempo para reparar una falla, porcentaje de reclamos, velocidad real frente a la contratada. Algunos países publican esos datos para que los usuarios comparen operadores; otros miden por su cuenta con **sondas** (*probes*, equipos de medición instalados en la red) o aplicaciones de prueba de velocidad.

La otra mitad es **informar bien**. Las reglas típicas piden que la oferta diga con claridad el precio final con impuestos, la velocidad de bajada y de subida, si hay una velocidad mínima garantizada, el plazo del contrato, las penalidades por cancelar antes y las condiciones de las promociones. Una publicidad que dice «hasta 1 Gbps» (un **Gbps**, *gigabit per second*, son mil megabits por segundo) sin aclarar qué velocidad se puede esperar en la práctica es, en muchos países, motivo de reclamo y de multa.

Para el telco, esto tiene una consecuencia técnica concreta: hay que **poder medir**. Las métricas de la red y los registros de atención que vimos en los capítulos 27, 31 y 35 no solo sirven para operar; también son la evidencia que se entrega al regulador.

### Práctica (en el navegador): Compara tu velocidad con lo que promete tu plan

Necesitas el contrato o la página de tu plan de Internet y unos minutos en dos horarios distintos.

1. Anota la velocidad de bajada y de subida de tu plan, y si menciona una velocidad mínima garantizada o dice «hasta».
2. Con la computadora conectada por cable al router (o lo más cerca posible por Wi-Fi), abre [speed.cloudflare.com](https://speed.cloudflare.com/) y espera el resultado.
3. Repite la prueba en la hora de más uso, por ejemplo a las nueve de la noche.
4. Busca en el sitio del regulador de tu país si publica mediciones de velocidad por operador o una aplicación oficial para medirla.

**Qué observar:** si tu plan dice solo «hasta», compara con lo que exige la norma de tu país sobre informar la velocidad. Por cable deberías acercarte a lo contratado; por Wi-Fi el resultado baja por la radio de la casa, no por la red del operador, y por eso los reguladores que miden en serio usan sondas o aplicaciones con reglas claras. Los resultados cambian según el país, el operador y el horario.

## Derechos del usuario: contratos, reclamos, cortes y portabilidad

Los derechos que se repiten en casi todos los marcos de la región son pocos y fáciles de recordar.

- **Contrato claro.** El usuario recibe sus condiciones por escrito y no se le pueden cambiar sin aviso. Las cláusulas de **permanencia mínima** (*minimum term*, el tiempo que el cliente se compromete a quedarse) suelen estar limitadas.
- **Reclamar y recibir respuesta.** El operador debe recibir el reclamo por canales accesibles, entregar un número o constancia y responder dentro de un plazo. Si el usuario no queda conforme, puede acudir al regulador o a la autoridad de consumo.
- **Aviso antes del corte.** Por falta de pago, el servicio no se corta de un día para otro: suele exigirse un aviso previo y un plazo para pagar. Algunos países protegen además ciertos servicios mínimos, como llamar a emergencias.
- **Dar de baja sin trabas.** Cada vez más reguladores exigen que cancelar sea tan fácil como contratar, por los mismos canales.
- **Portabilidad** (*number portability*). En telefonía, el usuario puede cambiar de operador y conservar su número; el operador que pierde al cliente no puede demorar el cambio.
- **Compensación por fallas.** Cuando el servicio se cae por más de cierto tiempo por causa del operador, muchos marcos obligan a descontar esos días de la factura.

*Diagrama: **El camino de un reclamo.** Como en todo diagrama de flujo, el tiempo corre hacia abajo. Primero el usuario reclama ante el operador, que debe dejar constancia y responder en un plazo. Solo si no queda conforme, el reclamo sube al regulador, que pide información al operador, escucha sus descargos y resuelve. Si el regulador da la razón al usuario, el operador corrige, devuelve lo cobrado o compensa, y puede recibir además una sanción.* ([ver el diagrama](https://aaramirez.github.io/telco/47-regulacion.html#47-diagrama-3))

Fíjate en un detalle del flujo: casi todo se decide en la primera instancia. Un reclamo bien atendido y bien registrado en el sistema de **tickets** (*ticketing system*, donde cada caso queda con un número y un historial) no llega nunca al regulador. Uno mal registrado, sin número, sin plazo o sin respuesta, se convierte en una queja formal en la que el operador tiene que demostrar lo que hizo, y si no hay registro, no hay forma de demostrarlo.

> **Así lo hace un operador.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región tenía un proceso de **cobranza** (*collections*) muy simple: al día siguiente del vencimiento, el sistema suspendía el servicio de todos los clientes con deuda. Cuando la norma del país pasó a exigir un aviso previo con un plazo mínimo antes del corte, ese proceso dejó de servir. El operador tuvo que rediseñarlo de punta a punta: el sistema de facturación empezó a generar el aviso por mensaje y correo con fecha de corte; el **orquestador** (*orchestrator*, el programa que coordina las órdenes entre sistemas) solo podía suspender a quien tuviera un aviso registrado con el plazo vencido; los pagos hechos dentro del plazo cancelaban la orden de corte automáticamente; y cada aviso quedaba guardado como prueba ante un eventual reclamo. El cambio llevó semanas de trabajo de sistemas, pero bajó los reclamos por cortes y los clientes empezaron a pagar antes, porque el aviso les recordaba la fecha.

## Neutralidad de red

La **neutralidad de red** (*net neutrality*) es el principio de que el operador debe tratar todo el tráfico de Internet de la misma forma, sin bloquear, frenar ni favorecer contenidos, aplicaciones o servicios según quién los ofrece. Un operador no puede, por ejemplo, ralentizar una aplicación de videollamadas para que sus clientes usen su propia telefonía, ni cobrarle a un sitio para que cargue más rápido que su competencia.

La neutralidad no prohíbe **gestionar** la red. Los marcos típicos permiten medidas razonables, transparentes y no discriminatorias: proteger la red de un ataque, cumplir una orden judicial de bloqueo, o administrar una congestión excepcional tratando por igual a todo el tráfico de un mismo tipo. Lo que se pide es que se informe y que no se use para favorecer a nadie.

Hay zonas grises donde los países difieren, como el **zero rating** (tarifa cero): planes móviles en los que ciertas aplicaciones no consumen datos. Algunos reguladores lo permiten, otros lo limitan y otros lo prohíben. Es el ejemplo perfecto de una decisión comercial que hay que consultar antes de lanzar.

## Protección de datos personales y secreto de las comunicaciones

Un telco sabe mucho de sus clientes: dónde viven, cuánto pagan, a qué hora navegan, a quién llaman. La mayoría de los países de la región tiene una **ley de protección de datos personales**, con principios parecidos a los del reglamento europeo (**RGPD**, Reglamento General de Protección de Datos; en inglés, *GDPR*, *General Data Protection Regulation*): usar los datos solo para el fin con el que se pidieron, pedir consentimiento para otros usos, guardarlos de forma segura, dejar que el titular los consulte, corrija o pida borrarlos, y avisar si hay una filtración.

Además, las telecomunicaciones tienen una regla propia, mucho más antigua: el **secreto de las comunicaciones** (*secrecy of communications*). El contenido de lo que el cliente habla o envía no se puede interceptar ni revelar, salvo con orden de un juez y por los procedimientos que la ley fije. Muchos marcos obligan también a **conservar** ciertos registros, como qué **dirección IP** (*IP address*, el número que identifica a un equipo en Internet) tenía un cliente en un momento dado, por un tiempo determinado, y a entregarlos solo a la autoridad que los pida formalmente.

En la práctica esto se traduce en conductas diarias: verificar la identidad antes de dar información de una cuenta, no sacar bases de clientes en planillas, no compartir datos con empresas aliadas sin consentimiento y derivar al área legal cualquier pedido de información que llegue de una autoridad.

Con cortes, neutralidad y datos ya sobre la mesa, prueba tu instinto regulatorio con casos que aparecen en cualquier telco.

> **Laboratorio interactivo: ¿Se puede?**
>
> Para cada situación, decide si se puede, si no se puede o si depende de la norma de cada país. Después de responder verás la regla típica y su porqué. Las respuestas describen lo habitual en la región; ante un caso real, siempre se consulta al área legal o regulatoria.
>
> Se usa en la página: https://aaramirez.github.io/telco/47-regulacion.html#47-lab-5

## Uso de postes y ductos, y compartición de infraestructura

La fibra tiene que pasar por algún lado, y casi siempre ese lado es de otro: los postes de la empresa eléctrica o de un municipio, los ductos de otro operador, las fachadas de los edificios. Por eso existen reglas de **uso compartido de infraestructura** (*infrastructure sharing*): el dueño del poste debe permitir el uso a precios razonables y sin discriminar, y el telco que cuelga su cable debe respetar alturas, pesos, señalización y pagar por cada apoyo.

Los **municipios** también participan: dan los permisos para abrir zanjas, instalar postes nuevos o gabinetes en la acera, y en algunos casos cobran tasas por ocupar el espacio público. Un despliegue puede atrasarse meses por un permiso municipal.

Para el telco, esto se ve en el **inventario de planta** (*outside plant inventory*, el registro de cables, postes y cajas) y en el **GIS** (*Geographic Information System*, sistema de información geográfica) del capítulo 37: cada poste usado debe estar registrado con su dueño, porque de ahí sale lo que se paga y lo que se reporta. Cables colgados sin acuerdo o fuera de norma son una fuente frecuente de multas y de retiros forzados.

La compartición va también en el otro sentido. Muchos marcos permiten u obligan a compartir torres, ductos o incluso redes de acceso, para que no haya cinco fibras paralelas en la misma calle. Por eso cada vez más operadores alquilan infraestructura a otros o la compran como **servicio mayorista** (*wholesale*, el que un operador le vende a otro).

## Tributos y aportes del sector

Además de los impuestos de cualquier empresa, un telco suele pagar **cargas propias del sector**: derechos por la habilitación, una tasa por el uso del espectro, un aporte porcentual sobre los ingresos para financiar al regulador y, en muchos países, otro aporte a un **fondo de servicio universal** (*universal service fund*). A eso se suman los impuestos que se cobran al cliente en la factura y que el telco solo recauda y entrega, como el **impuesto al valor agregado** (IVA; en inglés, *VAT*, *value-added tax*) y, en algunos lugares, impuestos específicos a los servicios digitales o a las telecomunicaciones.

Estas cargas suelen calcularse sobre los ingresos declarados y se reportan con información que sale del **BSS**, donde viven la facturación y los ingresos. Por eso facturar bien no es solo un tema con el cliente: un error en cómo se clasifica un servicio en la factura puede terminar en un pago de más o de menos al fisco, con su multa.

Con los tributos queda completo el mapa: no hay área del telco sin una regla que cumplir.

*Diagrama: **Qué regla toca cada parte del negocio.** Cada fila es una parte del telco, de la red a las finanzas. La columna del medio resume las reglas típicas que la afectan; la de la derecha, qué área suele responder por ellas y qué evidencia se le pide. Ninguna fila queda fuera: todas las áreas tienen algo que cumplir.* ([ver el diagrama](https://aaramirez.github.io/telco/47-regulacion.html#47-diagrama-4))

## Servicio universal y conectividad rural

Llevar fibra a un pueblo pequeño o a una zona rural casi nunca es rentable con las cuentas del capítulo 46: muchos kilómetros de cable para pocos hogares. Si todo quedara librado al mercado, esas zonas no se conectarían nunca.

El **servicio universal** es la respuesta de los Estados. Con los aportes que pagan los operadores se forma un fondo que financia proyectos en zonas no rentables: subsidios para construir red, conectividad para escuelas y centros de salud, puntos de acceso públicos. A veces se adjudican por concurso al operador que pide menos subsidio; otras veces las metas de cobertura rural se exigen como condición al otorgar espectro.

Para un operador regional, estos programas pueden ser una oportunidad: construir con ayuda en zonas donde después puede vender. Pero vienen con compromisos estrictos de plazos, calidad y reportes.

*Diagrama: **Cómo funciona un fondo de servicio universal.** Se lee de izquierda a derecha. Los operadores aportan un pequeño porcentaje de sus ingresos; el fondo, administrado por el Estado o el regulador, elige proyectos en zonas donde el mercado no llega; un operador construye y opera la red con esa ayuda y se compromete a metas; y los hogares, escuelas y centros de salud de esas zonas quedan conectados. La flecha de abajo cierra el ciclo: los nuevos usuarios también pagan, y el operador reporta el avance.* ([ver el diagrama](https://aaramirez.github.io/telco/47-regulacion.html#47-diagrama-7))

## Cómo se prepara una empresa para una auditoría o inspección

El regulador puede pedir información, mandar inspectores a una central, medir la calidad en la calle o auditar una muestra de reclamos. A veces avisa con poca anticipación, y lo que pide casi siempre es evidencia: datos, registros y documentos que muestren que la empresa hizo lo que dice.

La mejor preparación es la que se hace todos los días. Una empresa bien preparada tiene, como mínimo:

1. Un **calendario regulatorio** con vencimientos de habilitaciones, reportes periódicos y pagos de tasas, con un responsable para cada uno.
2. **Evidencia a mano**: indicadores de calidad, registros de reclamos con fechas y respuestas, avisos de corte enviados, contratos firmados, acuerdos de uso de postes.
3. **Procesos escritos** que digan cómo se atiende un reclamo, cómo se corta y se reconecta, cómo se responde a un pedido de una autoridad, y que coincidan con lo que los sistemas hacen de verdad.
4. Un **punto de contacto** con el regulador y un área (legal, regulatoria o de **cumplimiento**, *compliance*) a la que cualquier empleado sabe que debe consultar.
5. **Revisiones internas** antes de que lleguen las externas: tomar una muestra de reclamos o de cortes y verificar que se cumplieron los plazos.

> **En la práctica.** No hace falta saber de leyes para cumplir: hace falta reconocer las señales. Si una decisión toca **precios o promociones**, **contratos**, **cortes o bajas**, **datos de clientes**, **cómo se trata un tipo de tráfico**, **postes o permisos de obra** o **información que pide una autoridad**, consulta al área regulatoria o legal antes de actuar. Una pregunta a tiempo cuesta minutos; una multa o una campaña retirada cuesta meses.

### Pruébate

- **¿Qué diferencia hay entre el Estado y el regulador en el sector?**
  Respuesta: El Estado, normalmente un ministerio, define la política; el regulador es la agencia técnica que la convierte en reglas, habilita a los operadores, asigna espectro, controla la calidad y sanciona.
- **¿Por qué el Wi-Fi de un vecino puede interferir con el tuyo y no pasa lo mismo entre dos operadores móviles?**
  Respuesta: Porque el Wi-Fi usa bandas de uso libre que todos comparten, mientras que cada operador móvil tiene bandas con licencia exclusiva en su zona.
- **Un cliente reclamó y no quedó conforme con la respuesta. ¿Qué puede hacer?**
  Respuesta: Acudir al regulador o a la autoridad de consumo, que pedirá información y descargos al operador y resolverá.
- **¿La neutralidad de red prohíbe toda gestión del tráfico?**
  Respuesta: No. Permite medidas razonables, transparentes y no discriminatorias, como proteger la red de un ataque o administrar una congestión excepcional; prohíbe bloquear, frenar o favorecer contenidos según quién los ofrece.
- **Una empresa aliada pide la base de clientes para ofrecerles un seguro. ¿Qué regla entra en juego?**
  Respuesta: La de protección de datos personales: los datos solo pueden usarse para otro fin si el cliente dio su consentimiento.
- **¿De dónde sale el dinero de los fondos de servicio universal?**
  Respuesta: Principalmente de aportes que pagan los propios operadores, un porcentaje de sus ingresos, que el Estado usa para conectar zonas no rentables.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se llama el título habilitante para ofrecer Internet en tu país, quién lo otorga y por cuánto tiempo?
   Pista: busca en el sitio del regulador o del ministerio de telecomunicaciones.
2. ¿Qué son la UIT-R y la Conferencia Mundial de Radiocomunicaciones (CMR), y qué decidieron sobre la banda de 6 GHz?
   Pista: busca «CMR-23 banda de 6 GHz».
3. ¿Tu país tiene una norma de neutralidad de red? ¿Permite el zero rating, lo limita o lo prohíbe?
4. ¿Cómo se llama la ley de protección de datos personales de tu país, qué autoridad la aplica y cuánto tiempo obliga a un telco a conservar los registros de direcciones IP?
5. ¿Cómo se llama el fondo de servicio universal de tu país, qué porcentaje de sus ingresos aportan los operadores y qué proyectos financió en los últimos años?
   Pista: busca «fondo de servicio universal» con el nombre de tu país.

### Para saber más

- [UIT-D: el sector de desarrollo de la UIT](https://www.itu.int/es/ITU-D/Pages/default.aspx) · lectura
- [Neutralidad de red (Wikipedia)](https://es.wikipedia.org/wiki/Neutralidad_de_red) · lectura
- [Espectro radioeléctrico (Wikipedia)](https://es.wikipedia.org/wiki/Espectro_radioel%C3%A9ctrico) · lectura
- [Protección de datos personales (Wikipedia)](https://es.wikipedia.org/wiki/Protecci%C3%B3n_de_datos_personales) · lectura
