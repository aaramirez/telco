---
titulo: "Construir la red: de la idea a la zona lista para vender"
curso: "Cómo funciona un telco"
posicion: "Capítulo 39 de 49"
url: https://aaramirez.github.io/telco/39-construir-la-red.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Construir la red: de la idea a la zona lista para vender

*Antes de vender el primer plan hay que construir: elegir la zona, diseñar la red, conseguir permisos, contratar y vigilar la obra, certificar que la luz llega y documentar todo en el mapa; cada paso tiene costo, plazos y riesgos que deciden cuándo la zona empieza a dar dinero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/telco/39-construir-la-red.html.

Un vendedor no puede ofrecer fibra en una calle por donde no pasa fibra. Parece obvio, pero detrás de esa frase hay meses de trabajo y la inversión más grande que hace un telco. Antes de que un cliente firme el primer contrato, alguien decidió que ese barrio valía la pena, otro dibujó por dónde iría cada cable, una alcaldía dio permiso, una **cuadrilla** (*field crew*), un equipo de técnicos de calle, colgó kilómetros de fibra y un técnico midió que la luz llegara a cada caja.

Este capítulo abre la Parte 5, la de los procesos de punta a punta, y empieza por el principio: cómo nace una **zona de cobertura** (*coverage area*), el área donde el operador puede vender. Es la historia que va de «aquí podría haber clientes» a «esta zona está lista para vender».

> **Imagínalo así.** Construir un barrio nuevo: estudiar dónde conviene, hacer los planos, pedir los permisos a la alcaldía, contratar a los constructores, inspeccionar cada obra y recién entonces entregar las llaves.

*Diagrama: **Dónde estamos.** Este capítulo vive en los primeros tres eslabones de la cadena de valor: la demanda (dónde hay clientes), la cobertura (dónde se puede vender) y la red (lo que se construye). En el mapa de sistemas toca la red física y el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), que guarda el inventario de lo construido.* ([ver el diagrama](https://aaramirez.github.io/telco/39-construir-la-red.html#39-diagrama-1))

Todo el proceso cabe en una sola película, con siete actos: estudiar, diseñar, pedir permisos, construir, certificar, documentar y liberar a ventas. El diagrama de abajo la muestra como una conversación entre las áreas que participan. Las secciones del capítulo recorren cada acto.

*Diagrama: **Del estudio a la zona lista para vender.** Cada columna es un área o un tercero y cada flecha, una entrega de trabajo; el tiempo corre hacia abajo. Las flechas llevan el color de su fase, y a la derecha está cada fase con su duración típica. Tres rótulos se explican más adelante: el **OTDR** (*Optical Time-Domain Reflectometer*, reflectómetro óptico), el instrumento que revisa la fibra por dentro; el **as-built** («tal como se construyó»), el plano final de la obra, y el **GIS** (*Geographic Information System*, sistema de información geográfica), el mapa digital de la red, junto al inventario. Fíjate en la flecha ⑨: si la certificación encuentra problemas, la obra vuelve al contratista y la zona no se libera hasta corregirlos. Los plazos son ilustrativos.* ([ver el diagrama](https://aaramirez.github.io/telco/39-construir-la-red.html#39-diagrama-2))

## Elegir dónde construir: demanda, competencia y costo por casa pasada

Ningún operador tiene dinero para cablear una ciudad entera de una vez. Tiene que elegir por dónde empezar, y esa elección se hace con tres preguntas.

**¿Hay demanda?** Cuántas casas y negocios hay, cuántos ya pagan por Internet, cuánto pueden pagar, cuántos pidieron el servicio sin poder tenerlo. Las listas de espera, las consultas de cobertura rechazadas en la web y los datos de población son la materia prima. Esta etapa de la **cadena de valor** (*value chain*), la secuencia de actividades con que el telco crea y cobra su servicio, se llama, justamente, **demanda** (*demand*).

**¿Quién más está ahí?** Una zona donde ya hay dos operadores con fibra se reparte entre tres. Una donde solo hay cobre viejo o antenas es una oportunidad: los clientes cambian con gusto. La competencia no impide construir, pero baja la cantidad de clientes que se puede esperar.

**¿Cuánto cuesta llegar?** Aquí aparece el indicador estrella de este capítulo: el **costo por casa pasada** (*cost per home passed*). Una casa está «pasada» (*home passed*) cuando la red llega lo bastante cerca como para conectarla con una instalación normal, es decir, cuando hay una caja con puertos en su cuadra. El costo por casa pasada es la inversión de la zona dividida entre esas casas. En un barrio denso, con casas pegadas y postes disponibles, es bajo. En una zona rural, donde hay que tender un kilómetro de fibra para llegar a diez casas, se multiplica.

Con esas tres respuestas se arma un **ranking** (clasificación) de zonas. La que va primero no es la más grande ni la más barata, sino la que **devuelve la inversión más rápido**: muchos clientes probables por cada peso invertido. Pruébalo.

> **Laboratorio interactivo: Elige la zona**
>
> Tienes un presupuesto para este año y cuatro zonas candidatas. Marca las que quieres construir y mira cuántos clientes se esperan, cuánto entra cada mes y en cuántos meses se recupera la inversión. Las cifras son de ejemplo.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/39-construir-la-red.html#39-lab-5

## Diseño de la red: rutas, nodos, cajas y divisiones

Elegida la zona, ingeniería hace los planos. Diseñar una red de fibra hasta el hogar (**FTTH**, *Fiber To The Home*) es decidir cuatro cosas, que el capítulo 17 explica con más detalle:

- **El nodo** (*node*). El punto donde vive la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo activo que alimenta la zona. Puede ser una central existente o un **gabinete** (*cabinet*), un armario en la calle, nuevo.
- **La troncal o red de alimentación** (*feeder network*). Los cables gruesos, con decenas o cientos de hilos, que salen del nodo hacia el barrio. Siguen las rutas más directas que permitan los postes o las **canalizaciones** (*conduits*), los tubos bajo tierra.
- **La distribución** (*distribution*). Cables más delgados que se reparten por las calles. En algún punto del camino hay un **splitter** (divisor óptico) primario que reparte la luz de un hilo entre varios.
- **Las cajas terminales** (*terminal boxes*). Las cajas en el poste o en la acera, con 8 o 16 puertos, de donde sale la **acometida** (*drop*), el cable final que entra a cada casa el día de la instalación.

El diseñador hace cuentas todo el tiempo. Una de ellas es el **presupuesto óptico** (*optical power budget*): cada splitter, cada **empalme** (*splice*), la unión entre dos fibras, y cada kilómetro le quitan un poco de luz a la señal, y al final tiene que llegar suficiente para que la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de la casa, la entienda. Otra es la **división** (*split ratio*): si un puerto de la OLT alimenta un splitter de 1 a 4 y cada una de esas cuatro ramas llega a una caja con un splitter de 1 a 16, ese puerto atiende hasta 64 casas. Otra más es la **reserva** (*spare capacity*): dejar hilos y puertos libres para crecer sin volver a hacer obra.

*Diagrama: **Anatomía de una zona.** De izquierda a derecha: el nodo con la OLT, la troncal que lleva la fibra al barrio, el gabinete con el splitter primario, los cables de distribución por las calles y las cajas terminales de donde sale la acometida a cada casa. Las casas con borde lleno ya tienen el servicio; las punteadas están «pasadas»: la red llega a su cuadra y se pueden conectar cuando lo pidan. El nodo dice «puerto PON»: **PON** (*Passive Optical Network*, red óptica pasiva) es el nombre de este tipo de red, en la que entre la OLT y la casa no hay equipos con electricidad, solo fibra y splitters, y cada puerto PON de la OLT alimenta un árbol completo. Las cantidades son un ejemplo.* ([ver el diagrama](https://aaramirez.github.io/telco/39-construir-la-red.html#39-diagrama-3))

El resultado del diseño son planos, una **lista de materiales** (*bill of materials*) y un presupuesto. Con eso la dirección aprueba o rechaza la inversión. Si los números no dan, se rediseña o se cambia de zona antes de gastar un peso en obra.

### Práctica (en el navegador): Haz el presupuesto óptico de una casa en una hoja de cálculo

Abre una hoja de cálculo (Google Sheets, Excel o LibreOffice Calc) y arma la cuenta del diseñador con valores típicos de ejemplo. Las pérdidas se miden en **dB** (*decibels*, decibelios) y la potencia de la luz, en **dBm** (*decibel-milliwatts*, decibelios referidos a un milivatio).

1. En las filas 2 a 6, escribe en la columna A el elemento, en la B la cantidad y en la C la pérdida por unidad: fibra, 5 km a 0,4 dB por km; splitter 1:4 primario, 1 a 7,3 dB; splitter 1:16 en la caja, 1 a 13,5 dB; empalmes, 10 a 0,05 dB; conectores, 4 a 0,5 dB.
2. En la columna D multiplica cantidad por pérdida (`=B2*C2`, y así en cada fila) y suma la columna al final (`=SUMA(D2:D6)`, o `=SUM(D2:D6)` si tu hoja está en inglés).
3. Resta esa pérdida total a la potencia que sale de la OLT, por ejemplo +4 dBm, y compara el resultado con lo mínimo que acepta la ONT, por ejemplo −28 dBm.
4. Alarga la fibra a 15 km y mira cuánto margen queda. Después vuelve a 5 km y cambia los dos splitters (1:4 y 1:16) por uno solo de 1:64 (unos 20,4 dB).

**Qué observar:** la pérdida total es de 25,3 dB, así que a la ONT le llegan unos −21,3 dBm: 6,7 dB de margen. Los splitters se llevan casi toda la luz; diez kilómetros más de fibra se comen 4 dB del margen y lo dejan en 2,7. Con un solo splitter 1:64 la pérdida queda casi igual (20,4 dB frente a 7,3 + 13,5 = 20,8 dB): lo que cuenta es en cuántas partes se reparte la luz, no en cuántos pasos. Por eso el diseñador cuida la división y la distancia a la vez, y deja margen para el envejecimiento de la red. Los valores son de ejemplo (los de los splitters, de la misma hoja de datos pública del capítulo 17); cada fabricante publica los suyos.

## Permisos, postes y servidumbres

La fibra no se puede colgar donde uno quiera. Los postes casi nunca son del telco: son de la compañía eléctrica, de la alcaldía o de otro operador, y usarlos exige un contrato y, muchas veces, un alquiler mensual por cada poste. Para romper una acera y meter un **ducto** (*duct*), un tubo subterráneo para cables, hace falta un permiso municipal. Para cruzar un terreno privado, un conjunto cerrado o una autopista se negocia una **servidumbre** (*easement* o *right of way*): el derecho de paso por una propiedad ajena.

Los permisos son la fase más impredecible de todo el proceso. La obra se puede acelerar sumando cuadrillas; un trámite municipal no. Por eso los operadores con experiencia piden los permisos en paralelo con el diseño, llevan un registro de cada trámite con su fecha de vencimiento y cuidan la relación con las alcaldías y con los dueños de los postes. Una zona con todo listo menos un permiso es una zona parada.

### Práctica (en el navegador): Cuenta los postes de una zona con datos abiertos

Abre [overpass-turbo.eu](https://overpass-turbo.eu/), una herramienta pública para hacer consultas sobre los datos de OpenStreetMap (el mapa libre del mundo que dibujan voluntarios, como una Wikipedia de mapas), y mueve el mapa de la derecha hasta unas pocas cuadras de tu ciudad.

```
node["power"="pole"]({{bbox}});
out;
```

1. Borra la consulta de ejemplo del panel izquierdo, pega esta y toca **Ejecutar** (*Run*).
2. Anota cuántos nodos (postes) encontró, en el aviso que aparece sobre el mapa, y mira cómo se reparten por las calles.
3. Cambia `"power"="pole"` por `"man_made"="street_cabinet"` y vuelve a ejecutar para ver los gabinetes en la calle.

**Qué observar:** cada punto es un poste con dueño. Si el telco quisiera colgar fibra ahí, tendría que firmar un contrato con ese dueño y, muchas veces, pagar un alquiler mensual por cada uno. Multiplica los postes de esas cuadras por un alquiler inventado y verás por qué los permisos pesan tanto en el costo y en los plazos. Si aparecen pocos o ninguno, no es que no existan: nadie los mapeó todavía, y el operador tendría que levantarlos en campo.

## Aéreo o subterráneo: costos y tiempos

Hay dos formas de llevar la fibra por la calle. La **aérea** (*aerial*) cuelga el cable de los postes existentes, sujeto con **herrajes** (*hardware*), las piezas metálicas de sujeción. La **subterránea** (*underground*) lo mete en ductos bajo la acera o la calzada, con **cámaras de registro** (*manholes*), pozos con tapa, cada tantos metros para empalmar y revisar.

La aérea es mucho más barata y rápida: no hay que romper nada. A cambio, queda expuesta a vientos, choques de vehículos contra postes, cables que cuelgan bajo y robos. La subterránea cuesta varias veces más y tarda más, pero dura décadas casi sin tocarla, y en muchos centros urbanos y urbanizaciones nuevas es la única que permite la norma.

*Diagrama: **Aéreo frente a subterráneo.** Cada fila es un criterio y cada barra, qué tan alto es ese valor para cada tipo de obra (más largo = más). La aérea gana en costo, tiempo y facilidad de permisos; la subterránea gana en resistencia a daños, vida útil y estética. Es una comparación cualitativa, sin cifras de un caso real.* ([ver el diagrama](https://aaramirez.github.io/telco/39-construir-la-red.html#39-diagrama-4))

En la práctica, casi todas las redes son mixtas: aéreas donde hay postes y se permite, subterráneas en cruces de avenidas, zonas históricas y conjuntos nuevos que ya traen ductos.

## Materiales e inventario de obra

Una zona de dos mil casas necesita kilómetros de cable de distintos tamaños, cientos de herrajes, decenas de cajas y splitters, empalmes, etiquetas y mangas de protección. Todo eso se compra con meses de anticipación, porque muchos materiales vienen de lejos.

El almacén entrega el material a cada obra contra una **orden de salida** (*goods issue*), el documento que registra qué sale del almacén y para qué obra, y la cuadrilla devuelve lo que no usó. Al cierre, lo que salió debe coincidir con lo que quedó instalado más lo que volvió. Esa **conciliación** (*reconciliation*) evita dos problemas caros: obras paradas porque falta un tipo de caja y material que «desaparece» entre el almacén y el poste. Además, cada caja y cada splitter instalado pasa a ser un **activo** (*asset*) del telco, con su ubicación, su fecha y su costo.

*Diagrama: **El material, del almacén al poste y de vuelta.** Cuatro columnas: el supervisor del operador, el almacén, la cuadrilla y el inventario de activos; el tiempo corre hacia abajo. Arriba, la entrega (① y ②): nada sale del almacén sin una orden de salida. En el medio, la obra (③ y ④): la cuadrilla instala y reporta qué quedó y dónde. Abajo, el cierre (⑤ a ⑦): vuelve el sobrante, el supervisor comprueba que la cuenta cierre (la flecha punteada) y cada pieza instalada entra al inventario como activo.* ([ver el diagrama](https://aaramirez.github.io/telco/39-construir-la-red.html#39-diagrama-5))

## Contratistas y cuadrillas: cómo se contrata y se controla la obra

Pocos operadores construyen con personal propio. Lo habitual es contratar empresas especializadas, con contratos que pagan **por unidad de obra** (*unit price*): tanto por metro de cable tendido, tanto por caja instalada, tanto por empalme. Así se paga lo que se hizo y se puede comparar el precio entre contratistas.

Antes de asignarle trabajo, el contratista pasa por una **homologación** (*qualification*): demuestra que sabe empalmar, que cumple las normas de seguridad para trabajar en altura y cerca de cables eléctricos, y que tiene equipos de medición. Durante la obra, un supervisor del operador recorre las calles, revisa fotos y avance y aprueba cada **hito** (*milestone*), cada etapa acordada del avance. Al final, el contratista no cobra hasta que la red pasa la **certificación** (*certification*), las mediciones que prueban que funciona.

Un dato que sorprende: cuando un telco quiere crecer rápido, muchas veces el freno no es el dinero sino **cuántas cuadrillas confiables** hay disponibles. Sin gente que sepa empalmar fibra, el presupuesto se queda en el banco.

## Certificar la red: mediciones de potencia y OTDR antes de entregar

Que el cable esté colgado no quiere decir que funcione. Un empalme mal hecho, una curva demasiado cerrada o un conector sucio se comen la luz, y el cliente lo nota meses después como un servicio inestable. Por eso, antes de aceptar la obra, se mide.

- **Potencia óptica** (*optical power*). Se inyecta luz desde el nodo y se mide cuánta llega a cada puerto de cada caja. El valor tiene que caer dentro del rango que la ONT acepta, con margen para el envejecimiento de la red.
- **OTDR** (reflectómetro óptico en el dominio del tiempo). Funciona como un sonar: manda pulsos de luz por la fibra y escucha los ecos. La gráfica que devuelve muestra a qué distancia hay un empalme, cuánto pierde cada uno y dónde termina la fibra. Si un empalme pierde de más, el OTDR dice exactamente en qué metro está.

Las mediciones se guardan como evidencia, caja por caja. Las que fallan vuelven al contratista para corregir; es la flecha de regreso del diagrama de flujo. Una red bien certificada es una red que no genera reclamos el primer año.

## Documentar lo construido en el GIS

El último trabajo de la obra no se hace en la calle sino en la computadora: dibujar **lo que se construyó de verdad**, que casi nunca es idéntico a lo que se diseñó. Una ruta cambió porque un poste estaba podrido, una caja se movió media cuadra, un cable de 48 hilos se reemplazó por uno de 96. Ese plano final es el **as-built**.

El as-built se carga en el **GIS**, donde vive el mapa de la **planta** (*outside plant*, la red física de cables y cajas; el capítulo 37 lo explica). Ahí queda cada cable con sus hilos, cada empalme, cada splitter y cada puerto de cada caja, conectado con la casa que atenderá. Sin ese registro, la red existe en la calle pero no en los sistemas: nadie puede venderla, asignar un puerto ni encontrar una falla.

## Casas pasadas, casas conectables y la zona lista para vender

Con la obra certificada y documentada, la zona cambia de estado. Para entender ese cambio hay que separar tres conceptos que en el día a día se confunden:

- **Casas pasadas.** La red llega a la cuadra.
- **Casas conectables** (*serviceable homes*). Además de pasar, hay una caja con un puerto libre a distancia de acometida, la potencia medida está en rango y la casa está registrada en el sistema con su dirección. Solo estas se pueden vender.
- **Casas conectadas** (*homes connected*). Las que ya tienen cliente con servicio activo.

La **liberación a ventas** (*release to sales*) es el momento en que las casas conectables aparecen como disponibles en las herramientas de venta: la web de cobertura, la app del vendedor y el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el sistema con la ficha de cada cliente. Desde ahí, cuando alguien consulta su dirección, el sistema responde «sí, hay fibra» y reserva un puerto. El capítulo 40 sigue a ese cliente desde la venta hasta que navega.

> **Así lo hace un operador.** Un operador FTTH de la región que crece barrio por barrio suele ordenar sus zonas en una lista priorizada por retorno: primero las densas, con postes disponibles y poca competencia; después las que exigen obra subterránea o tienen rival fuerte. Para liberar una zona a ventas no mira los kilómetros tendidos, sino un solo dato: cuántas casas conectables quedaron registradas en el sistema, con puerto libre y potencia certificada. Hasta que ese número no aparece en el mapa, la zona no se anuncia, aunque la fibra ya cuelgue de los postes.

## Indicadores: costo por casa pasada, plazo de obra y penetración inicial

La salud de un programa de expansión se sigue con pocos números:

- **Costo por casa pasada.** Cuánto costó la red dividido entre las casas que alcanza. Baja con la densidad y con la obra aérea; sube con la obra subterránea y con las zonas dispersas.
- **Costo por casa conectada** (*cost per home connected*). Suma la instalación de cada cliente (acometida, ONT y mano de obra) y lo reparte entre los clientes reales. Es el que de verdad importa para el negocio.
- **Plazo de obra** (*build time*). Desde la aprobación hasta la liberación. Cada mes de retraso es un mes de inversión parada, sin ingresos.
- **Penetración** (o *take rate*). Qué porcentaje de las casas pasadas se vuelven clientes. Se mide a los 6, 12 y 24 meses. Una zona barata con penetración baja puede ser peor negocio que una cara con penetración alta.

Juntos dicen en cuánto tiempo la zona devuelve lo invertido. El laboratorio muestra cómo se mueven.

> **Laboratorio interactivo: Costo por casa pasada y tiempo de retorno**
>
> Mueve la densidad de casas, los kilómetros de red, el tipo de obra y la penetración esperada. Mira el costo por casa pasada, el costo por cliente y en cuántos meses se recupera la inversión. La curva muestra el retorno para cada penetración posible. Las cifras son de ejemplo.
>

>
> Se usa en la página: https://aaramirez.github.io/telco/39-construir-la-red.html#39-lab-6

### Práctica (en el navegador): Calcula el retorno de una zona con datos inventados

En una hoja de cálculo, escribe los datos de una zona de ejemplo: inversión en la red, 400.000; casas pasadas, 2.000; costo de conectar a cada cliente (acometida, ONT y mano de obra), 150; precio promedio del plan, 25 al mes; penetración, 30 %.

1. Calcula el costo por casa pasada: inversión dividida entre casas pasadas.
2. Calcula los clientes esperados (casas pasadas por penetración), la inversión total (la red más los clientes por 150) y el ingreso mensual (clientes por 25).
3. Divide la inversión total entre el ingreso mensual: son los meses que tarda en volver el dinero.
4. Repite con una penetración de 15 % y de 45 %.

**Qué observar:** el costo por casa pasada es 200 en los tres casos, pero el retorno pasa de unos 33 meses con 30 % de penetración a unos 59 con 15 % y a unos 24 con 45 %. La misma red puede ser un buen o un mal negocio según cuántas casas se conviertan en clientes. La cuenta ignora los costos de operar la red, así que el retorno real es más largo.

## Errores típicos: obra sin documentar, cajas sin puertos y zonas sin demanda

Los tropiezos más comunes se repiten de operador en operador:

- **Obra sin documentar.** La fibra está en la calle pero no en el GIS. Ventas no la ve, el técnico no sabe qué puerto usar y el **NOC** (*Network Operations Center*, centro de operaciones de red) no puede ubicar una falla. Es dinero enterrado, literalmente.
- **Cajas sin puertos.** Se diseñó con poca reserva y la caja de la esquina se llenó en tres meses. Los vecinos que llegan después quedan en lista de espera hasta que alguien amplíe, que es otra obra.
- **Zonas sin demanda.** Se construyó donde era barato y no donde había clientes. La red queda «pasando» casas que nunca compran y la inversión no vuelve.
- **Mapa comercial que miente.** Se anuncia cobertura con el plano del diseño, no con lo certificado. Se venden instalaciones que después fallan por falta de puerto o de potencia, y el cliente se va antes de empezar.

> **En la práctica.** Que haya fibra colgada en tu calle no significa que la zona esté «disponible». Falta que la red esté certificada, que lo construido esté cargado en el mapa y que cada casa tenga un puerto libre asignable. Por eso un vendedor puede ver fibra en el poste y aun así el sistema le dice que no hay cobertura. Y por eso la expansión es la mayor inversión de un telco: se paga toda por adelantado, años antes de que la zona se llene de clientes (el capítulo 46 cuenta cómo se recupera).

### Pruébate

- **¿Qué es una casa «pasada»?**
  Respuesta: Una casa a la que la red llega lo bastante cerca, con una caja en su cuadra, como para conectarla con una instalación normal.
- **¿Por qué una casa pasada todavía puede no ser vendible?**
  Respuesta: Porque para ser conectable necesita además un puerto libre en una caja cercana, potencia certificada y estar registrada en el sistema.
- **¿Para qué sirve un OTDR?**
  Respuesta: Para ver la fibra por dentro: manda pulsos de luz y, por los ecos, muestra a qué distancia hay empalmes, cuánto pierde cada uno y dónde hay un problema.
- **¿Por qué la red aérea se usa tanto si es más vulnerable?**
  Respuesta: Porque cuesta mucho menos y se construye más rápido, al aprovechar los postes existentes.
- **¿Qué es el as-built y por qué importa?**
  Respuesta: El plano de lo que realmente se construyó. Cargado en el GIS, permite vender, asignar puertos y ubicar fallas; sin él, la red existe en la calle pero no en los sistemas.
- **Una zona tiene el costo por casa pasada más bajo de la ciudad. ¿Es seguro que conviene construirla primero?**
  Respuesta: No. Si la penetración esperada es baja, por falta de demanda o por mucha competencia, puede tardar más en devolver la inversión que una zona más cara con más clientes probables.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la «zona muerta» (*dead zone*) de un OTDR y por qué a veces se mide la fibra desde los dos extremos?
   Pista: busca «OTDR medición bidireccional».
2. ¿Qué es un cable ADSS y por qué se usa para colgar fibra en postes eléctricos?
3. ¿Qué es el microzanjado (*microtrenching*) y por qué abarata la obra subterránea en algunas ciudades?
4. ¿Qué son el VAN (valor actual neto) y la TIR (tasa interna de retorno), y por qué un área de finanzas no se conforma con el tiempo de retorno simple?
   Pista: busca «valor del dinero en el tiempo».
5. ¿Qué distancia mínima debe guardar un cable de telecomunicaciones de los cables de energía en un mismo poste, y qué norma lo fija en tu país?
   Pista: busca el reglamento técnico de instalaciones eléctricas de tu país.

### Para saber más

- [Fibra hasta el hogar (Wikipedia)](https://es.wikipedia.org/wiki/FTTH) · lectura
- [OTDR (Wikipedia)](https://es.wikipedia.org/wiki/OTDR) · lectura
- [Cómo se lee una medición con OTDR, en inglés (Fiber Optic Association)](https://www.thefoa.org/tech/ref/testing/OTDR/OTDR.html) · lectura
- [Sistema de información geográfica (Wikipedia)](https://es.wikipedia.org/wiki/Sistema_de_informaci%C3%B3n_geogr%C3%A1fica) · lectura
