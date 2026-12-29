# Cajeros automáticos

> El cajero automático de punta a punta, contado para cualquier área: el *hardware*, los depósitos y el reciclaje de billetes, CEN/XFS y el *software* del cajero, el retiro paso a paso, la red de cajeros, el monitoreo del parque, el abastecimiento de efectivo y los ataques físicos y lógicos, del *skimming* al *jackpotting*.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/cajeros-automaticos/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/temario.html.

## Parte 1 · El cajero por dentro

Qué es un cajero, qué piezas tiene y cómo maneja los billetes que entrega y los que recibe.

### 01. El mapa: qué es un cajero y quién lo opera

Lo que hace un cajero, los tipos que hay, quién es su dueño y qué sistemas lo rodean, desde la sucursal hasta la red interbancaria.

- La analogía del cajero humano que nunca duerme y consulta todo por teléfono
- El cajero en el banco, en una sección (el panorama está en Cómo funciona un banco, cap. 14)
- Tipos: dispensador, multifunción, reciclador, en sucursal, en pared o remoto
- Quién es el dueño: el banco, la red compartida o el operador independiente
- Lo que rodea al cajero: el *host* de cajeros, la red, el monitoreo, la transportadora y el técnico
- Qué operaciones ofrece: retiro, consulta, depósito, pago, cambio de PIN y retiro sin tarjeta
- El cajero del curso y su primera semana en el centro comercial

**Laboratorios**

- Mapa del cajero: haz clic en cada actor (*host*, red, transportadora, técnico, monitoreo) y mira qué le aporta al cajero; luego quita uno y mira qué deja de funcionar
- ¿Qué cajero va aquí?: elige un lugar (sucursal, centro comercial, gasolinera, pueblo sin banco) y mira qué tipo de cajero conviene y cuánto efectivo necesitaría

**Lo que te llevas:** El cajero es la punta de un sistema: decide poco, consulta todo y depende de una cadena de personas y sistemas para tener efectivo y estar en línea.

### 02. El *hardware*: computadora, dispensador y caja fuerte

Pieza por pieza: la computadora, el dispensador y sus casetes, el lector de tarjetas, el teclado cifrado, la impresora, las cámaras y la bóveda.

- Arriba la computadora, abajo la caja fuerte: las dos mitades del cajero
- El dispensador: casetes, recogida de billetes, conteo, detección de dobles y el casete de rechazo
- El lector de tarjetas: motorizado, de inserción breve y sin contacto
- El teclado cifrado (EPP): por qué el PIN se cifra antes de salir del teclado
- Pantalla, impresora de recibos y diario, cámaras y sensores
- La bóveda y sus niveles de resistencia certificados

**Laboratorios**

- Desarma el cajero: abre un cajero simulado, toca cada pieza y mira qué hace, qué falla suele tener y qué pasa con el retiro si se daña
- El dispensador en cámara lenta: pide un retiro de cinco billetes y mira la recogida, el conteo, un billete doble que va al casete de rechazo y la entrega

**Lo que te llevas:** El cajero junta dos mundos: una computadora común que se puede atacar y una caja fuerte que hay que abrir para robar; la seguridad cuida los dos.

### 03. Depósitos y reciclaje: el cajero que recibe billetes

Cómo el cajero acepta billetes, los valida, los guarda en custodia y, si es reciclador, los vuelve a entregar al siguiente cliente.

- Del sobre al billete validado: la historia del depósito en el cajero
- El módulo de aceptación: lectura, validación de autenticidad y billetes sospechosos
- La custodia: el cliente confirma o le devuelven los billetes
- El reciclador: los billetes de un depósito salen en el siguiente retiro
- Depósitos a cuenta propia y de terceros, y cuándo se acredita el saldo
- Cheques en el cajero, en una sección

**Laboratorios**

- Deposita: mete un fajo con un billete roto y uno falso, y mira qué acepta el cajero, qué devuelve, qué retiene y qué saldo ve la clienta
- Reciclar o no: mueve la mezcla de depósitos y retiros de un día y mira cuánto efectivo ahorra un reciclador frente a un dispensador

**Lo que te llevas:** Un cajero que recibe billetes se vuelve un pequeño centro de efectivo: cada billete que acepta tiene que poder probarse auténtico y cuadrar.

## Parte 2 · El software del cajero

La capa estándar que permite hablar con el *hardware* de cualquier fabricante, la aplicación que decide qué pantalla mostrar y el retiro de punta a punta.

### 04. CEN/XFS: un idioma común para el *hardware* de cualquier fabricante

La capa que separa la aplicación de los dispositivos: proveedores de servicio, comandos, eventos y su sucesor, XFS4IoT.

- La analogía del enchufe universal: la aplicación no sabe de qué marca es el dispensador
- La arquitectura: aplicación, administrador XFS y proveedores de servicio de cada fabricante
- Clases de dispositivo: lector, dispensador, teclado, impresora, sensores
- Comandos, respuestas y eventos: pedir un retiro y enterarse de que se atascó
- XFS4IoT: la versión nueva, sobre servicios web y pensada para más seguridad
- Por qué XFS también es una superficie de ataque (los ataques lógicos están en el capítulo 11)

**Laboratorios**

- Habla con el dispensador: manda comandos XFS a un dispensador simulado, mira las respuestas y los eventos, y provoca un atasco para ver qué evento llega
- Cambio de fabricante: reemplaza el dispensador por el de otra marca y mira qué cambia en la aplicación y qué no

**Lo que te llevas:** XFS separa la aplicación del *hardware*: por eso un banco puede tener cajeros de varias marcas con un solo *software*.

### 05. La aplicación del cajero: estados, pantallas y quién decide

El cajero manejado desde el centro con NDC o DDC frente al cajero inteligente, la aplicación multimarca, el sistema operativo y la distribución de *software*.

- Dos filosofías: el cajero que obedece al centro y el cajero que decide en local
- NDC y DDC: estados, pantallas y tablas que el *host* carga en el cajero
- La aplicación multimarca y la del fabricante
- Personalización: idiomas, pantallas, publicidad y accesibilidad para personas ciegas
- El sistema operativo y su ciclo de vida: actualizaciones, parches y el fin de soporte
- La distribución de *software* a cientos de cajeros sin visitarlos

**Laboratorios**

- Máquina de estados: recorre los estados de un retiro en un cajero NDC simulado; cambia una tabla de estados y mira cómo cambia lo que ve la clienta
- Fin de soporte: mueve la fecha en que vence el sistema operativo y el ritmo de actualización del parque, y mira cuántos cajeros quedan expuestos cada mes

**Lo que te llevas:** En el cajero clásico la inteligencia está en el centro: el *host* dice qué pantalla mostrar y la máquina obedece.

### 06. El retiro paso a paso: de la tarjeta a los billetes

Todo lo que pasa en treinta segundos: leer la tarjeta, cifrar el PIN, pedir autorización, contar, entregar y qué se hace si algo falla en el medio.

- Leer la tarjeta: chip, banda o sin contacto (el diálogo EMV a fondo está en Puntos de venta)
- El PIN en el teclado cifrado y el bloque que viaja (a fondo en Cómo funciona un banco, cap. 21)
- El mensaje al *host* de cajeros y la autorización del emisor (a fondo en Procesadores de tarjetas)
- Dispensar, presentar y retraer: el cliente que no toma los billetes
- El reverso cuando el cajero no pudo entregar
- El diario electrónico: la evidencia de cada operación
- Retiro sin tarjeta: código en la app o QR en la pantalla

**Laboratorios**

- Retiro completo: inserta, teclea el PIN y pide un monto; mira cada mensaje entre el cajero y el *host*, cada estado y la línea del diario electrónico
- Falla a mitad: haz fallar el dispensador después de la autorización, o deja que la clienta no tome los billetes, y mira el reverso, la retracción y lo que queda en el diario

**Lo que te llevas:** Un retiro solo termina bien si el dinero salió y la cuenta se debitó, o si no pasó ninguna de las dos: el reverso y el diario cuidan esa regla.

## Parte 3 · La red y la operación

Conectar el cajero con todos los bancos, saber en todo momento si está funcionando y que nunca le falte ni le sobre efectivo.

### 07. La red de cajeros: retirar en el cajero de cualquier banco

El *host* de cajeros, las operaciones propias y ajenas, las redes interbancarias nacionales e internacionales, las comisiones y las comunicaciones.

- El *host* de cajeros: el centro que maneja todo el parque
- Propias y ajenas: la tarjeta del banco en su cajero y la de otro banco
- Redes interbancarias nacionales y redes internacionales (Plus y Cirrus como ejemplos públicos)
- Quién cobra: comisión de interconexión, recargo al cliente y lo que se liquida entre bancos
- El enrutamiento en una línea (a fondo en Switch transaccional y pagos inmediatos)
- Las comunicaciones del cajero: enlace dedicado, VPN y datos móviles de respaldo
- Redes compartidas: bancos que juntan sus cajeros para llegar más lejos

**Laboratorios**

- Retiro ajeno: un cliente de otro banco retira en el cajero del curso; mira el camino por el *host*, la red y el emisor, y cuánto cobra cada uno
- Red compartida: junta los cajeros de tres bancos ficticios en un mapa y mira cuántos clientes quedan a menos de un kilómetro de un cajero antes y después

**Lo que te llevas:** Un cajero vale por la red a la que está conectado: cada banco que acepta sus tarjetas es un cliente más que puede usarlo.

### 08. Monitoreo del parque: saber en minutos qué cajero no funciona

Los estados de cada dispositivo, la disponibilidad, las alertas, el despacho del técnico y los acuerdos de servicio con los proveedores.

- La analogía de la torre de control: cientos de cajeros en una pantalla
- Qué informa el cajero: estado de cada dispositivo, efectivo restante, papel, puertas y conexión
- Disponibilidad: cómo se mide y por qué un cajero encendido puede no estar sirviendo
- De la alerta al incidente: primer nivel a distancia, segundo nivel en sitio
- Acuerdos de servicio con el fabricante, el técnico y la transportadora
- El tablero del parque: los indicadores que mira la gerencia

**Laboratorios**

- Torre de control: mira un parque simulado durante un fin de semana, atiende las alertas en orden y decide cuáles se resuelven a distancia y cuáles necesitan técnico
- ¿Disponible de verdad?: compara la disponibilidad que reporta el cajero con la que vive el cliente (sin billetes de un valor, sin recibo, solo consulta) y mira la diferencia

**Lo que te llevas:** Disponible no es encendido: un cajero sirve si puede hacer lo que el cliente vino a hacer, y el monitoreo tiene que medir eso.

### 09. Abastecimiento de efectivo: ni vacío ni lleno de más

Pronosticar cuánto van a retirar, planificar la carga, coordinar la transportadora, cuadrar el cajero y pagar el costo del dinero quieto.

- La analogía de la nevera de la casa: comprar lo justo antes de que se acabe
- El pronóstico de demanda: días de pago, quincenas, feriados y temporada
- Los billetes por casete: qué denominaciones cargar y en qué proporción
- La carga: casetes intercambiables o reposición en sitio, y la transportadora de valores
- El cuadre: lo que se cargó, lo que salió, lo que quedó y los descuadres
- El costo del efectivo: dinero inmovilizado, transporte y seguro

**Laboratorios**

- Planifica la carga: mueve el pronóstico, el monto cargado y la frecuencia de visitas, y mira cuántos días se queda sin efectivo y cuánto cuesta el dinero quieto
- El cuadre del lunes: compara contadores del cajero, diario electrónico y conteo de la transportadora, y encuentra de dónde sale un descuadre

**Prácticas**

- En una hoja de cálculo, toma los retiros diarios de un mes inventado con quincenas y feriados, calcula un pronóstico con promedio móvil y decide cuánto cargar cada tres días. Qué observar: qué días el pronóstico falla y cuánto efectivo sobra en promedio

**Lo que te llevas:** El efectivo del cajero se planifica como inventario: el objetivo es que nunca falte y que sobre lo menos posible.

## Parte 4 · La seguridad del cajero

Los que quieren la tarjeta, el PIN o los billetes, cómo lo intentan por fuera y por dentro, y qué hace el banco cuando un cliente reclama.

### 10. Ataques físicos: *skimming*, atrapadores y explosivos

Los lectores falsos, las cámaras ocultas, los teclados superpuestos, los atrapadores de billetes y tarjetas, los ataques a la bóveda y sus defensas.

- *Skimming* y *shimming*: copiar la banda o espiar el chip desde la ranura
- Cámaras ocultas y teclados superpuestos: robar el PIN
- Atrapadores de billetes y de tarjetas: el cajero que no entrega
- Ataques a la bóveda: arranque, corte y explosivos
- Las defensas: antiskimming, lectores sin contacto, entintado de billetes, sensores y alarmas
- Qué puede revisar el cliente y qué revisa el personal en cada visita

**Laboratorios**

- Encuentra el lector falso: compara fotos simuladas de un cajero sano y uno intervenido, y encuentra las piezas que no son del fabricante
- Capas de defensa: activa y desactiva antiskimming, entintado y sensores, y mira qué ataques fallan y cuánto pierde el banco al año en cada combinación

**Lo que te llevas:** Por fuera se ataca al cliente para robar su tarjeta y su PIN; por dentro, a la bóveda: cada defensa vuelve un ataque más caro o inútil.

### 11. Ataques lógicos: *malware*, caja negra y *jackpotting*

Cómo se hace que un cajero entregue todos sus billetes sin tarjeta: *malware*, cajas negras conectadas al dispensador y *hosts* falsos, y cómo se defiende.

- La analogía de engañar al cajero humano con una orden falsa del gerente
- *Jackpotting* con *malware*: los casos públicos y cómo se instala el programa
- La caja negra (*black box*): hablarle directo al dispensador
- El *host* falso y los ataques a la red del cajero
- Arranque desde USB y discos sin cifrar
- Las defensas: lista blanca de programas, cifrado del disco, autenticación del dispensador, BIOS protegida y comunicación cifrada con el *host*
- Parches, inventario y respuesta a incidentes en un parque grande

**Laboratorios**

- La caja negra: un atacante abre la parte superior y conecta un aparato al dispensador; activa una defensa a la vez y mira cuál detiene el ataque y en qué punto
- Endurece el cajero: elige qué controles aplicar con un presupuesto fijo y mira qué ataques lógicos quedan abiertos

**Lo que te llevas:** Para vaciar un cajero sin romper la bóveda hay que engañar al dispensador: la defensa es que solo obedezca órdenes autenticadas.

### 12. Reclamos y fraude en cajeros: «no me salió el dinero»

El cliente que reclama un retiro, la evidencia que tiene el banco, el fraude con tarjetas clonadas y lo que el cajero aporta a la investigación.

- «No me salió el dinero»: el reclamo más común y cómo se resuelve
- La evidencia: diario electrónico, contadores, video y el cuadre del cajero
- Retiros con tarjetas clonadas: cómo se detecta un punto de compromiso (las reglas y los modelos están en Motores antifraude)
- El retiro ajeno en disputa entre bancos (los contracargos están en Procesadores de tarjetas)
- Fraude interno: el cuadre que nunca se hace y la llave que nadie controla
- El cajero de mañana: menos efectivo, más funciones y la misma necesidad de evidencia

**Laboratorios**

- Investiga el reclamo: la clienta dice que no recibió el dinero; cruza diario, contadores y cuadre, y decide si se le devuelve
- Punto de compromiso: mira los retiros fraudulentos de cien tarjetas y encuentra el cajero que todas usaron antes del fraude

**Lo que te llevas:** En un reclamo de cajero gana la evidencia: un diario completo, contadores que cuadran y video a tiempo resuelven en minutos lo que sin ellos tarda semanas.

---

# El mapa: qué es un cajero y quién lo opera

*Lunes, 07:00, en un centro comercial: la persiana sube y un cajero nuevo empieza a atender. Antes de abrir sus piezas, este capítulo presenta a todos los que tienen que trabajar para que entregue un billete.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html.

Lunes 5 de julio de 2027, 07:00. En la planta baja del **Centro Comercial Los Apamates**, junto a la feria de comida, sube la persiana y se enciende la pantalla del cajero **`BEJ00147`** de **Banco Ejemplo**. Reemplaza a un aparato de 2014 que solo entregaba billetes y estaba en el mismo sitio. A tres cuadras, Clotilde Mejías abre la Panadería Trigo Dorado.

**Eleonora Urbina**, gerenta del canal de cajeros, no mira la pantalla: mira una lista. «Si a las 07:05 alguien mete su tarjeta, ¿quién contesta? Si se atasca, ¿quién se entera? Si se acaban los billetes, ¿quién los trae?». Su trabajo es esa lista. El cajero es la punta visible; detrás hay sistemas, empresas y personas.

## La analogía del cajero humano que nunca duerme y consulta todo por teléfono

> **Imagínalo así.** Imagina a un **cajero de ventanilla** que nunca duerme, nunca se va a almorzar y tiene una regla estricta: **no decide nada**. Cuando le muestras tu tarjeta, levanta el teléfono, llama a la central, repite lo que le pides y espera. Si la central dice «sí, entrega 200», cuenta los billetes, te los da y anota todo en un cuaderno. Si la central dice «no», te lo dice. Y si el teléfono está cortado, cierra la ventanilla.

Ese empleado es un **cajero automático** (**ATM**, *Automated Teller Machine*, máquina cajera automática). La comparación explica tres cosas que se repiten en todo el curso:

- **Depende de una conversación.** El cajero no sabe cuánto dinero tienes: lo pregunta.
- **Tiene una caja de efectivo.** Alguien tiene que llenarla, contarla y protegerla.
- **Deja constancia.** Lo que anota en su cuaderno es la prueba cuando alguien dice «no me salió el dinero».

La comparación también se rompe en un punto: el empleado de ventanilla mira a la cara a quien atiende. El cajero solo tiene la tarjeta, la clave secreta y, a veces, una cámara. De ahí salen buena parte de los ataques de los capítulos [10](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html) y [11](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html).

No es un invento reciente. El primer dispensador de billetes que se suele citar lo estrenó el banco Barclays en Enfield, al norte de Londres, el 27 de junio de 1967. Entonces se usaban vales de papel y no tarjetas de plástico con chip; la idea de «ventanilla sin persona» es la misma.

## El cajero en el banco, en una sección (el panorama está en Cómo funciona un banco, cap. 14)

El panorama completo, desde las piezas hasta las redes entre bancos, está en [Cómo funciona un banco, cap. 14](https://aaramirez.github.io/banca/14-cajeros-automaticos.html). Aquí va lo justo para situar el curso.

Para Banco Ejemplo el cajero es uno de sus **canales** (las vías por donde el cliente hace cosas: oficina, app, teléfono, cajero). Tiene **220 cajeros propios** y por ellos pasan **1,6 millones de operaciones al mes**. Hacen un promedio de unas 240 al día por cajero, aunque unos hacen muchas más y otros casi ninguna.

El banco calcula que cada operación en cajero le cuesta **0,60**, mucho menos que en una oficina (4,00) y más que en la app (0,05), según las cifras del curso de banca. Si se multiplica, el parque mueve unos 960 000 dólares de costo al mes. Ese número es el que Eleonora defiende cada vez que alguien propone quitar cajeros «porque ya todos pagan con el teléfono»: mientras haya efectivo en la calle, hace falta dónde sacarlo y dónde depositarlo.

## Tipos: dispensador, multifunción, reciclador, en sucursal, en pared o remoto

La palabra «cajero» junta aparatos muy distintos. Se clasifican por **dos preguntas** independientes: qué pueden hacer con billetes y dónde están.

Por lo que hacen con billetes:

| Tipo | Qué hace con billetes | Qué le falta |
|---|---|---|
| **Dispensador** (*cash dispenser*) | solo entrega | no recibe dinero |
| **Multifunción** (*multifunction ATM*) | entrega y recibe depósitos, pagos y otras gestiones | lo depositado no vuelve a salir: se guarda aparte hasta que pasa la transportadora |
| **Reciclador** (*cash recycler*) | recibe, valida y **vuelve a entregar** los billetes recibidos | es más caro y más complejo de mantener |

Por dónde están:

| Ubicación | Dónde | Lo que cambia |
|---|---|---|
| **En sucursal** (*branch ATM*) | dentro o en la puerta de una oficina | hay personal cerca y la caja del banco al lado |
| **En pared** (*through-the-wall*) | empotrado en la fachada; se usa desde la calle | resiste lluvia, golpes y manos ajenas, de noche |
| **De vestíbulo** (*lobby ATM*) | de pie, dentro de un local ajeno | el horario del local es el suyo |
| **Remoto** (*off-premise*) | fuera de una oficina: centro comercial, gasolinera, pueblo | sin nadie del banco a la vista; todo se sabe a distancia |

Las dos preguntas se cruzan: un reciclador puede ser de pared o de vestíbulo, y un dispensador remoto es muy común. Antes de ver los ejemplos, decide tú en el laboratorio.

> **Laboratorio interactivo: ¿Qué cajero va aquí?**
>
> Elige un lugar, apuesta qué tipo de cajero conviene y pulsa «Comprobar». Mueve cada cuántos días pasa la transportadora y mira cuánto efectivo habría que cargar y cuánto cuesta tenerlo quieto. Los números de cada lugar son inventados.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-lab-2

*Diagrama: **Dos preguntas, muchas combinaciones.** Arriba, lo que el cajero hace con los billetes, de menos a más. Abajo, dónde se instala. Un mismo lugar puede admitir más de una combinación; se elige según quién lo usa y cuánto cuesta atenderlo.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-diagrama-1))

Los fabricantes que venden cajeros en el mundo incluyen a NCR Atleos, Diebold Nixdorf, Hyosung, GRG e Hitachi, solo como ejemplos públicos. El del curso lo fabrica **Metalcaja**, una empresa inventada.

## Quién es el dueño: el banco, la red compartida o el operador independiente

El dueño del cajero decide dónde ponerlo, lo mantiene, pone el efectivo y puede cobrar por usarlo. Hay tres modelos, y en un mismo país pueden convivir.

*Diagrama: **Tres dueños posibles.** En cada columna, quién compra el aparato, quién pone el efectivo y de dónde sale el ingreso. En la práctica hay mezclas: un banco puede contratar a un tercero para operar sus cajeros sin dejar de ser el dueño.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-diagrama-2))

- **El banco.** Es el caso del curso: el `BEJ00147` y los otros 219 son de Banco Ejemplo.
- **La red compartida** (*shared ATM network*). Varios bancos usan una misma red de cajeros o se ponen de acuerdo para atenderse entre sí. En el país del curso, **Red Enlace** conecta los cajeros y las tarjetas de débito de los bancos: cuando usas un cajero de otro banco, tu banco le paga algo al dueño y el dueño puede cobrarte un recargo. En Banco Ejemplo, el recargo a tarjetas de otros bancos del país es de **2,50**.
- **El operador independiente** (**IAD**, *Independent ATM Deployer*, instalador independiente de cajeros). Una empresa que no es un banco instala y opera cajeros, muchas veces bajo su propia marca (*white-label ATM*, cajero «de marca blanca»), y vive de los recargos y de lo que los emisores le pagan.

En este curso el dueño siempre es el banco; en el capítulo [7](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html) lo que cambia es que quien usa el `147` es cliente de otro banco.

## Lo que rodea al cajero: el *host* de cajeros, la red, el monitoreo, la transportadora y el técnico

Eleonora dibuja el mapa en la pizarra. En el centro, el cajero. Alrededor, lo que sin ellos no funciona:

*Diagrama: **Quién rodea al `BEJ00147`.** Arriba, los sistemas que contestan sus preguntas. A los lados, los que lo vigilan y lo atienden. Abajo, las personas que llegan al lugar. Las líneas continuas son conexiones de datos; las punteadas, visitas en persona.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-diagrama-3))

- **El *host* de cajeros** (*ATM host*): el sistema central que «maneja» el parque. Le carga al cajero sus pantallas y parámetros, recibe lo que el cliente pide y le dice qué hacer. En Banco Ejemplo es un módulo del producto del *switch*, comprado en 2015. El [capítulo 5](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html) lo abre.
- **El *switch* transaccional** (*payment switch*): recibe la solicitud del *host* y la manda a donde corresponda. Cómo enruta está en [Switch transaccional y pagos inmediatos, cap. 2](https://aaramirez.github.io/switch-transaccional/02-enrutamiento.html).
- **El emisor y su procesador**: quien decide si se entrega el dinero. En las tarjetas de Banco Ejemplo, **Procesadora Ejemplo** revisa el **PIN** (*Personal Identification Number*, número de identificación personal: la clave secreta de la tarjeta) y los límites, pasa por el control de fraude y llega al **core** (el sistema central donde están las cuentas).
- **Las comunicaciones**: el `147` usa fibra del centro comercial con una **VPN** (*Virtual Private Network*, red privada virtual, un túnel cifrado) hacia el banco y, de respaldo, datos móviles de **Móvil Ejemplo**.
- **El monitoreo** (*monitoring*): un centro que trabaja a toda hora y mira el estado de cada cajero. Allí está **Yolimar Bracho** en el turno de noche (capítulo [8](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html)).
- **La transportadora de valores** (**CIT**, *cash-in-transit*): **Custodia Blindada** trae casetes llenos los **lunes y jueves a las 08:00** y cuenta lo que se lleva.
- **El técnico**: **Metalcaja** mantiene sus cajeros; promete un técnico en sitio en **4 horas** entre las 07:00 y las 22:00. En este curso es **Gerónimo Chacín**.

Una consulta de saldo es el viaje más corto y muestra la cadena entera: no salen billetes, pero pasan todos.

*Diagrama: **Una consulta de saldo, salto a salto.** El tiempo baja. El cajero pregunta, el *host* traduce y el *switch* encamina; la respuesta vuelve por el mismo camino. Ninguno de los intermedios guarda el saldo: solo el *core* lo sabe.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-diagrama-4))

Para que un retiro funcione tienen que estar en pie, además, varias cosas físicas. Juega a quitarlas de a una.

> **Laboratorio interactivo: Mapa del cajero**
>
> Toca cada actor para ver qué le aporta al cajero. Luego pulsa «Quitar» y mira qué deja de funcionar. Prueba a quitar el enlace principal solo y después los dos.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-lab-1

## Qué operaciones ofrece: retiro, consulta, depósito, pago, cambio de PIN y retiro sin tarjeta

El menú de un cajero es corto, pero cada renglón pide piezas distintas. Los billetes son lo caro; todo lo demás es información.

| Operación | Qué necesita el cajero | Qué necesita el banco |
|---|---|---|
| **Retiro** (*cash withdrawal*) | lector, teclado del PIN, dispensador con billetes | saldo, límites y control de fraude |
| **Consulta** (*balance inquiry*) | pantalla e impresora (opcional) | saber el saldo |
| **Depósito** (*cash deposit*) | módulo que recibe y valida billetes | acreditar la cuenta |
| **Pago** (*bill payment*) | pantalla para elegir el servicio | un acuerdo con quien cobra |
| **Cambio de PIN** (*PIN change*) | teclado cifrado | que el emisor cambie la clave de forma segura |
| **Retiro sin tarjeta** (*cardless withdrawal*) | pantalla, teclado o lector de **QR** (*Quick Response*, código de cuadros que lee una cámara) | un código de un solo uso enviado por la app |

El [capítulo 2](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html) explica cómo el PIN se cifra en el propio teclado. El depósito es tema del [capítulo 3](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html) y el retiro sin tarjeta, del [capítulo 6](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html).

En el `147` las operaciones propias de Banco Ejemplo aparecen completas. Un cliente de otro banco ve sobre todo retiro y consulta, con el aviso del recargo antes de aceptar.

## El cajero del curso y su primera semana en el centro comercial

| Dato del cajero | Valor |
|---|---|
| Identificador de terminal | `BEJ00147` |
| Lugar | Centro Comercial Los Apamates, planta baja, junto a la feria de comida |
| Modelo | **MX-500** de Metalcaja: reciclador multifunción de vestíbulo |
| Horario | 07:00 a 23:00, el del vestíbulo; fuera de él, persiana abajo |
| Billetes | de 10, 20 y 50, en casetes separados |
| Retiro | múltiplos de 10, máximo **300** por operación |
| Límite diario de la débito estándar | **500** |

Lo que viene en los próximos capítulos ocurre casi todo en dos semanas de julio de 2027: la instalación, las pruebas, la apertura y lo que puede salir mal.

*Diagrama: **La primera semana (y un poco más) del `147`.** Cada punto abre uno de los capítulos del curso. Los primeros tres ocurren antes de atender al primer cliente.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-diagrama-5))

Para las 07:00 del lunes, el aparato ya fue instalado el jueves 1, probado el viernes 2 y configurado desde el centro el domingo 4. Los casetes están cargados y Yolimar lo ve en verde en su pantalla. Si no, Eleonora recibe la llamada antes que nadie.

### Práctica (en la terminal): Prepara tu carpeta y quítale piezas a un cajero

Vas a crear la carpeta `cajeros-automaticos` con un entorno virtual de Python, que usan las prácticas de todo el curso, y un programa que responde qué deja de funcionar cuando falta un actor. Necesitas [Python 3](https://www.python.org/downloads/); el programa usa solo la biblioteca estándar.

```
# Windows (PowerShell)
mkdir $HOME\cajeros-automaticos
cd $HOME\cajeros-automaticos
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p ~/cajeros-automaticos
cd ~/cajeros-automaticos
python3 -m venv .venv
source .venv/bin/activate
```

Si PowerShell no deja activar el entorno, ejecuta `Set-ExecutionPolicy -Scope Process RemoteSigned` (vale solo para esa ventana) y repite la activación.

Guarda en la carpeta este programa como `cap01_mapa.py`.

```
# Un cajero decide poco: pregunta. Quita actores y mira qué deja de funcionar.
import sys

ACTORES = ["host", "fibra", "datos_moviles", "red_enlace", "monitoreo",
           "transportadora", "tecnico"]

def estado(faltan):
    hay = lambda a: a not in faltan
    enlace = hay("fibra") or hay("datos_moviles")
    base = hay("host") and enlace
    return [
        ("retiro con tarjeta de Banco Ejemplo", base),
        ("retiro con tarjeta de otro banco", base and hay("red_enlace")),
        ("depósito", base),
        ("alguien se entera de una falla", hay("monitoreo") and enlace),
        ("vuelven a llegar billetes", hay("transportadora")),
        ("se puede abrir la bóveda (dos personas)",
         hay("tecnico") and hay("transportadora")),
    ]

faltan = set(sys.argv[1:])
desconocidos = faltan - set(ACTORES)
if desconocidos:
    sys.exit(f"No conozco {desconocidos}. Actores: {', '.join(ACTORES)}")
print("Faltan:", ", ".join(sorted(faltan)) or "nadie")
for operacion, ok in estado(faltan):
    print(f"  {'sí' if ok else 'NO':<3} {operacion}")
```

Con el entorno activado, ejecútalo así:

```
python cap01_mapa.py
python cap01_mapa.py fibra
python cap01_mapa.py fibra datos_moviles
python cap01_mapa.py red_enlace
python cap01_mapa.py transportadora
```

1. Compara las salidas de `fibra` y de `fibra datos_moviles`.
2. Predice qué fila cambiará antes de probar `transportadora`.

**Qué observar:** con un solo enlace caído todo sigue en pie gracias al respaldo; sin `red_enlace` solo fallan las tarjetas de otros bancos; y sin transportadora no se puede abrir la bóveda, porque hacen falta dos personas. El programa es una simplificación: en la vida real, sin billetes nuevos, el cajero seguiría entregando un tiempo hasta vaciarse.

### Práctica (en el navegador): ¿Cuántos cajeros hay por cada 100 000 adultos?

El Banco Mundial publica ese indicador gratis y sin registro. Abre en el navegador la consulta [para el mundo, América Latina y el Caribe y España](https://api.worldbank.org/v2/country/WLD;LCN;ESP/indicator/FB.ATM.TOTL.P5?format=json&mrv=1). Responde en formato **JSON** (*JavaScript Object Notation*, texto con pares de nombre y valor).

1. Busca en la respuesta los campos `country`, `date` y `value` de cada bloque.
2. Cambia `LCN` por el código de tres letras de tu país y vuelve a cargar.
3. Cambia `mrv=1` (el último valor) por `date=2010:2024` y mira la evolución.

**Qué observar:** al escribir este capítulo (diciembre de 2026) la respuesta mostraba, para 2024, unos 42 cajeros por cada 100 000 adultos en el mundo, 47 en América Latina y el Caribe y 84 en España. Tus cifras pueden cambiar con las revisiones. Si tu país no aparece o su valor es `null`, no hay dato publicado.

> **En la práctica.** Cuando alguien reporta «el cajero no funciona», pregunta en qué eslabón: ¿la pantalla está apagada (energía o aparato)?, ¿muestra «fuera de servicio» (enlace o *host*)?, ¿deja consultar pero no retirar (billetes o dispensador)?, ¿rechaza solo a clientes de otro banco (la red)? Con el identificador del cajero, la hora exacta y el mensaje de la pantalla, el equipo correcto se encuentra en minutos.

**Lo que te llevas:** El cajero es la punta de un sistema: decide poco, consulta todo y depende de una cadena de personas y sistemas para tener efectivo y estar en línea.

### Pruébate

- **¿Quién decide si el cajero entrega el dinero?**
  Respuesta: El emisor de la tarjeta (con su procesador, control de fraude y *core*); el cajero solo pide y obedece.
- **¿En qué se diferencia un reciclador de un multifunción que recibe depósitos?**
  Respuesta: El reciclador vuelve a entregar los billetes que recibió; el multifunción los guarda aparte hasta que pasa la transportadora.
- **¿Qué es un operador independiente de cajeros?**
  Respuesta: Una empresa que no es un banco, instala y opera cajeros y vive de recargos y de lo que le pagan los emisores.
- **¿Qué ocurre si cae el enlace principal del `147`?**
  Respuesta: Cambia al respaldo por datos móviles; sin ninguno de los dos no puede preguntar y deja de atender.
- **¿Por qué hacen falta dos personas para abrir la bóveda?**
  Respuesta: Es el control dual: nadie solo tiene acceso al efectivo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una VPN IPsec y qué cifra exactamente?
   Pista: busca «IPsec túnel».
2. ¿Qué es un APN privado y en qué se diferencia de usar Internet por el celular?
   Pista: busca «private APN».
3. ¿Qué países regulan los cajeros de marca blanca y qué les exigen?
   Pista: busca «white-label ATM».
4. ¿Cuándo llegaron las tarjetas con banda magnética y cuándo el chip a los cajeros?
   Pista: busca «historia de la banda magnética» y «EMV».

### Para saber más

- [Cómo funciona un banco, cap. 14: redes de cajeros automáticos](https://aaramirez.github.io/banca/14-cajeros-automaticos.html) · lectura
- [Cajero automático (Wikipedia)](https://es.wikipedia.org/wiki/Cajero_autom%C3%A1tico) · introducción
- [Barclays: el cajero cumple 50 años (inglés)](https://home.barclays/news/2017/06/from-the-archives-the-atm-is-50) · historia
- [White-label ATM (Wikipedia, inglés)](https://en.wikipedia.org/wiki/White-label_ATM) · introducción
- [Banco Mundial: cajeros por cada 100 000 adultos, en JSON](https://api.worldbank.org/v2/country/WLD/indicator/FB.ATM.TOTL.P5?format=json&mrv=5) · datos

---

# El hardware: computadora, dispensador y caja fuerte

*Jueves, 09:00. Un técnico fija un cajero nuevo al piso, abre su bóveda con un segundo custodio y pide billetes de mentira. Es el mejor momento para verlo por dentro, pieza por pieza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html.

Jueves 1 de julio de 2027, 09:00. **Gerónimo Chacín**, técnico de campo de **Metalcaja**, llega a Los Apamates con el **MX-500** que será el `BEJ00147`. Antes de encender nada lo **ancla** al piso: un cajero que se puede levantar se puede llevar entero. Después abre la bóveda con un custodio de Custodia Blindada, instala y conecta los módulos y termina con una **prueba de dispensado** con billetes de prueba.

Eleonora Urbina pregunta desde su oficina cuánto puede tardar en volver a atender si algo se daña. La respuesta depende de saber qué pieza es cuál.

> **Imagínalo así.** Un cajero es como una **tienda con caja fuerte**: arriba está el mostrador, donde se atiende y se piensa; abajo está la caja, donde vive el dinero. El dueño deja pasar a muchas personas al mostrador, pero muy pocas pueden abrir la caja.

## Arriba la computadora, abajo la caja fuerte: las dos mitades del cajero

El MX-500, como casi todos los cajeros, se divide en dos zonas con puertas distintas:

*Diagrama: **Las dos mitades.** Arriba, lo que toca el cliente, incluido el **EPP** (*Encrypting PIN Pad*, teclado cifrador), donde se marca el **PIN** (*Personal Identification Number*, número de identificación personal: la clave secreta de la tarjeta), y la computadora que coordina todo; se abre con una llave más sencilla, para cambiar papel o revisar el equipo. Abajo, detrás de acero, el dispensador, los casetes y el módulo de depósito; abrirla exige dos personas. El cable entre las dos zonas lleva las órdenes al dispensador.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html#02-diagrama-1))

- **Zona superior** (*top box*): pantalla, lector de tarjetas, teclado, impresora, cámaras y la **computadora** (una PC industrial con disco, red y puertos).
- **Zona inferior** (*safe*, bóveda): el dispensador, los casetes, el módulo que recibe billetes y el de rechazo.

La computadora del MX-500 corre **Windows 10 IoT Enterprise LTSC 2021**, una edición de Windows pensada para equipos que hacen una sola cosa y que recibe correcciones durante años. **LTSC** (*Long-Term Servicing Channel*, canal de servicio de largo plazo) significa que no cambia de funciones cada pocos meses; su soporte extendido termina el **13 de enero de 2032** según la página de ciclo de vida de Microsoft. El [capítulo 5](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html) trata qué pasa cuando ese soporte se acaba.

Esa computadora ejecuta la aplicación del cajero, que habla con el *host* de cajeros (*ATM host*, el sistema central que los maneja) y con cada aparato. La separación importa para la seguridad: quien abre la zona superior llega a una computadora; quien quiere el efectivo necesita además abrir la bóveda o engañar al dispensador (capítulos [10](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html) y [11](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html)).

Toca las piezas en el laboratorio y apuesta qué pasa con un retiro si cada una falla.

> **Laboratorio interactivo: Desarma el cajero**
>
> Toca una pieza del dibujo (o elígela en la lista). Antes de ver la respuesta, decide si un retiro con tarjeta seguiría saliendo si esa pieza se daña.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html#02-lab-1

## El dispensador: casetes, recogida de billetes, conteo, detección de dobles y el casete de rechazo

El **dispensador** (*cash dispenser*) es la máquina de contar y entregar billetes. Es la parte mecánica más delicada: billetes arrugados, húmedos o pegados son la causa habitual de sus fallas.

Los billetes viven en **casetes** (*cassettes*), cajas que se cierran con llave o sello y se cambian enteras. En el `147`:

| Casete | Billete | Capacidad | Valor lleno |
|---|---|---|---|
| **C1** | 10 | 2 200 | 22 000 |
| **C2** | 20 | 2 200 | 44 000 |
| **C3** | 20 | 2 200 | 44 000 |
| **C4** | 50 | 2 200 | 110 000 |

Hay un quinto casete, el **C5**, de rechazo y retención: recibe los billetes dobles, los dañados, los retraídos y los depósitos no aptos. No se carga con dinero.

En total caben hasta 220 000 dólares. Nunca se carga lleno por costumbre: el dinero quieto cuesta, como verá el [capítulo 9](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html). Los cuatro primeros son **reciclables**: los billetes que un cliente deposita pueden volver a salir en otro retiro ([capítulo 3](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html)).

Entregar dinero tiene siempre el mismo recorrido:

*Diagrama: **El recorrido de un billete.** El mecanismo de recogida saca un billete del casete, un sensor mide su grosor y la cuenta solo sube si es uno solo. Si son dos pegados, o el billete está dañado, se desvía al C5 y se toma otro. Los billetes buenos se apilan, se cuentan otra vez y salen juntos por la boca.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html#02-diagrama-2))

1. La **recogida** (*pick*) toma un billete del casete indicado, con rodillos o con ventosas que lo succionan.
2. El **sensor de grosor** (*thickness sensor*) comprueba que sea uno y no dos. Se llama **detección de dobles** (*double detection*): si los dos billetes pegados pasaran como uno, el cliente recibiría dinero de más.
3. Lo que no está bien va al **casete de rechazo** (*reject bin*, el C5) y no se entrega ni se descuenta del pedido: se recoge otro.
4. Los billetes aprobados se **cuentan** y se **apilan** en la zona de entrega.
5. Se abre el **obturador** (*shutter*), la tapa de la boca, y se presentan. Si el cliente no los toma, el cajero puede **retraerlos** y guardarlos (lo ve el [capítulo 6](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html)).

El cajero lleva la cuenta de cada casete. Lo que salió de los casetes debe ser igual a lo entregado más lo rechazado. Cuando no lo es, hay un faltante o un sobrante que investigar.

> **Laboratorio interactivo: El dispensador en cámara lenta**
>
> Pide un retiro de cinco billetes, decide dónde ocurre una falla y apuesta cuántos billetes saldrán de los casetes y cuántos terminarán en el C5. Luego avanza paso a paso.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html#02-lab-2

### Práctica (en la terminal): Programa un dispensador con detección de dobles

En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda como `cap02_dispensador.py`:

```
# Un dispensador de juguete: recoge, mide el grosor, rechaza y cuadra.
import random

mecanica = random.Random(147)   # lo que hace el aparato
clientes = random.Random(5)     # lo que piden los clientes
VALOR = {"C1": 10, "C2": 20, "C3": 20, "C4": 50}
casetes = {c: 2200 for c in VALOR}
entregados = {c: 0 for c in VALOR}
rechazados = {c: 0 for c in VALOR}
fallas = {"dobles": 0, "dañados": 0}

def recoger(c):
    """Saca del casete y devuelve (billetes tomados, grosor medido)."""
    r = mecanica.random()
    n = 2 if r < 0.02 else 1          # 2 %: salen dos pegados
    grosor = n * mecanica.uniform(0.95, 1.05)
    if n == 1 and r > 0.99:           # 1 %: billete dañado
        grosor = 0.6
    casetes[c] -= n
    return n, grosor

def dispensar(c, cantidad):
    buenos = 0
    while buenos < cantidad:
        n, grosor = recoger(c)
        if 0.9 <= grosor <= 1.1:
            buenos += 1
        else:
            rechazados[c] += n
            fallas["dobles" if grosor > 1.1 else "dañados"] += 1
    entregados[c] += buenos

for retiro in range(300):
    dispensar(clientes.choice(["C1", "C2", "C3", "C4"]), clientes.randint(1, 6))

print("casete  entregados  rechazados  quedan   cuadra")
for c in VALOR:
    cuadra = casetes[c] + entregados[c] + rechazados[c] == 2200
    print(f"{c:<7} {entregados[c]:>10} {rechazados[c]:>11} {casetes[c]:>7}   {cuadra}")
total = sum(entregados[c] * VALOR[c] for c in VALOR)
print(f"fallas detectadas: {fallas}; dinero entregado: {total}")
```

Ejecútalo:

```
python cap02_dispensador.py
```

1. Mira qué casete acumula más rechazos y cuántas veces hubo dobles.
2. Cambia `0.02` por `0.10` (billetes muy pegados) y vuelve a ejecutar.
3. Comenta la línea `rechazados[c] += n` y mira la columna `cuadra`.

**Qué observar:** con más dobles suben los rechazos, pero el dinero entregado sigue exacto: el cliente nunca recibe de más. Si dejas de anotar un rechazo, `cuadra` pasa a `False`: la cuenta de billetes es la que descubre errores.

## El lector de tarjetas: motorizado, de inserción breve y sin contacto

El **lector de tarjetas** (*card reader*) es la puerta de entrada de la cuenta. Hay tres formas de leer:

*Diagrama: **Tres maneras de leer una tarjeta.** El motorizado se la traga y la devuelve al final; el de inserción breve pide meterla y sacarla; el sin contacto la lee a unos centímetros por radio. Un mismo cajero puede tener más de una.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html#02-diagrama-3))

| Lector | Cómo funciona | Ventaja | Riesgo o límite |
|---|---|---|---|
| **Motorizado** (*motorized*) | un motor lleva la tarjeta hacia adentro | lee la banda mientras la mete y el chip con la tarjeta quieta | puede retenerla si el cliente no la retira |
| **De inserción breve** (*dip*) | la mano la mete y la saca | pocas piezas que se atascan | lee menos tiempo; el chip exige no sacarla |
| **Sin contacto** (*contactless*) | la tarjeta o el teléfono se acerca; usa **NFC** (*Near Field Communication*, comunicación de campo cercano) | nada que meter en una ranura | si es la única forma, algunas tarjetas no sirven |

La tarjeta trae un **chip** (*chip*, un microcircuito que responde preguntas) y a veces una **banda magnética** (*magnetic stripe*), más fácil de copiar. Cómo conversa el chip con el terminal está en [Puntos de venta, cap. 7](https://aaramirez.github.io/puntos-de-venta/07-el-dialogo-emv.html).

El `147` tiene un lector **motorizado** con chip y banda, un detector **antiskimming** (detecta aparatos pegados sobre la ranura para copiar tarjetas) y, además, un lector **sin contacto**. El *skimming* se ve en el [capítulo 10](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html).

## El teclado cifrado (EPP): por qué el PIN se cifra antes de salir del teclado

El teclado numérico no es un teclado común. El EPP es un módulo sellado que recibe las teclas y entrega el PIN **ya cifrado**. La computadora del cajero, que es la parte más fácil de atacar, **nunca ve el PIN en claro**: solo ve asteriscos para pintar la pantalla y un bloque de bytes ilegible.

> **Imagínalo así.** Es una urna con ranura. Tú escribes la clave y la urna la sella en un sobre antes de pasarlo al empleado. El empleado solo transporta el sobre.

*Diagrama: **Del dedo al banco.** El PIN nace dentro del EPP y sale cifrado. La computadora lo pasa sin poder abrirlo. Del lado del banco, el emisor lo verifica dentro de un equipo especial de cifrado (un **HSM**, *Hardware Security Module*, módulo de seguridad de *hardware*).* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html#02-diagrama-4))

El EPP es resistente a la manipulación (*tamper-resistant*): si alguien lo abre, perfora o enfría, borra sus claves y deja de funcionar, y hay que reponerlo. Los dispositivos de ingreso de PIN se aprueban con el programa **PCI PTS POI** (de *Payment Card Industry PIN Transaction Security, Point of Interaction*), y el manejo de los PIN y sus claves se rige por **PCI PIN Security**. El bloque de PIN, las claves y el HSM son tema de [Cómo funciona un banco, cap. 21](https://aaramirez.github.io/banca/21-criptografia-bancaria.html); los estándares PCI, del [cap. 22](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html).

El EPP del `147` está aprobado PCI PTS POI. Por eso cambiar un teclado no es un repuesto cualquiera: el nuevo llega sin claves y hay que cargarlas antes de que atienda.

### Práctica (en el navegador): Busca un teclado cifrado aprobado

El **PCI SSC** (*Security Standards Council*, el consejo que mantiene los estándares PCI) publica la lista de dispositivos aprobados, sin registro. Abre la [lista de dispositivos PTS aprobados](https://listings.pcisecuritystandards.org/assessors_and_solutions/pin_transaction_devices) y acepta el aviso de uso.

1. Busca el nombre de un fabricante de cajeros o de terminales que conozcas, o filtra por el tipo de aprobación **EPP**.
2. Elige una fila y anota la versión de la norma y la fecha en que vence la aprobación.
3. Compara con otra fila del mismo fabricante.

**Qué observar:** cada aprobación es de un modelo concreto, con una versión de *hardware* y de *firmware* (el programa grabado en el aparato), y **vence**. «Tiene EPP certificado» no basta: pregunta cuál modelo, cuál versión y hasta cuándo.

## Pantalla, impresora de recibos y diario, cámaras y sensores

Alrededor del dinero hay piezas que informan, dejan constancia y vigilan.

| Pieza | En el `147` | Para qué sirve |
|---|---|---|
| **Pantalla** | táctil, de 15 pulgadas, con **teclas de función** (*function keys*) a los lados | guiar la operación; las teclas sirven cuando el tacto falla |
| **Impresora de recibos** (*receipt printer*) | térmica | el comprobante del cliente |
| **Diario electrónico** (*electronic journal*) | archivo, sin papel | registro de cada paso; la prueba en un reclamo |
| **Cámaras** | tres: rostro, ranura de tarjeta y boca de billetes | investigar fraude y reclamos |
| **Audífonos** | toma para escuchar la pantalla | uso por personas ciegas |
| **Sensores** | puerta, vibración, inclinación y temperatura de la bóveda | alertar de un ataque o una avería |

El **entintado** (*ink staining*) completa la vigilancia: si alguien fuerza un casete, un dispositivo mancha los billetes de tinta, que así pierden valor para el ladrón. El Banco Central Europeo pide **no aceptar** billetes manchados de tinta, porque probablemente fueron robados.

La impresora y el diario no son lo mismo: el recibo es para el cliente y puede faltar (papel agotado) sin que el retiro se detenga. El diario es para el banco y el [capítulo 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html) muestra cuánto pesa.

## La bóveda y sus niveles de resistencia certificados

La **bóveda** (*safe*) es una caja fuerte de acero donde viven el dispensador y el efectivo. No se mide «por el grosor que parece»: hay ensayos de laboratorio. En Europa se usa la norma **EN 1143-1**, que clasifica cajas fuertes (incluidas las de cajeros) por **grados de resistencia** (*resistance grades*): en un ensayo con herramientas, el equipo de prueba intenta abrir un acceso parcial y uno total, y el grado exige una resistencia mínima. Cuanto más alto el número romano, más resiste. Su edición vigente al escribir es la de 2019.

El `147` tiene una bóveda **EN 1143-1 de grado de resistencia IV**, con entintado en los casetes y los sensores de la tabla. En Estados Unidos, **UL 291** (*Automated Teller Systems*) es la norma de referencia para cajeros; separa niveles según si el cajero atiende en horario de oficina o las 24 horas. La certificación no dice que no se pueda abrir: dice que cuesta tiempo y herramientas, y ese tiempo es lo que permite a la alarma servir.

*Diagrama: **La bóveda y lo que la rodea.** Las capas que un ladrón tiene que vencer: el anclaje al piso, el acero, los sensores que dan la alarma y la tinta que arruina el botín. Para abrirla en una visita normal hacen falta dos personas.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html#02-diagrama-5))

El **control dual** (*dual control*) es la regla de que nadie, ni el técnico, abre la bóveda solo: necesita a un segundo custodio. Así se protege el dinero y también a quien lo maneja, porque nadie puede acusarlo de haber actuado sin testigo.

La visita del jueves sigue este orden:

*Diagrama: **La instalación del `147`.** De las 09:00 en adelante, en orden. El cajero no atiende hasta que la prueba de dispensado cuadra y los billetes de prueba se retiran.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html#02-diagrama-6))

Para la prueba, Gerónimo pide 5 billetes de cada casete (C1 a C4): 20 en total. En una recogida del C3 salen dos billetes pegados: los dos van al C5 y se toma otro, que es exactamente lo que debe pasar. Al final, 20 billetes en la boca más 2 en el C5 son los 22 que salieron de los casetes. Gerónimo los retira y deja los casetes vacíos. La primera carga de dinero de verdad la trae Custodia Blindada antes de la apertura.

> **En la práctica.** Antes de pedir un técnico, di qué mitad falla: si es la de arriba (pantalla, lector, impresora, computadora), muchas veces se resuelve con un reinicio a distancia o un cambio de papel; si es la de abajo (dispensador, casetes, rechazo), casi siempre hay que ir y abrir la bóveda con dos personas. Esa diferencia cambia el tiempo de respuesta y el costo.

**Lo que te llevas:** El cajero junta dos mundos: una computadora común que se puede atacar y una caja fuerte que hay que abrir para robar; la seguridad cuida los dos.

### Pruébate

- **¿Qué hay en la zona superior y en la inferior del cajero?**
  Respuesta: Arriba, la computadora y lo que toca el cliente; abajo, en la bóveda, el dispensador, los casetes y el rechazo.
- **¿Para qué sirve la detección de dobles?**
  Respuesta: Para no entregar dos billetes pegados contando uno: se rechazan al C5 y se recoge otro.
- **¿Qué va al casete C5?**
  Respuesta: Billetes dobles o dañados, los retraídos porque el cliente no los tomó y los depósitos no aptos para reciclar.
- **¿Qué parte del cajero ve el PIN en claro?**
  Respuesta: Solo el EPP, por dentro; la computadora recibe el PIN ya cifrado.
- **¿Por qué el cambio de un EPP no es un repuesto cualquiera?**
  Respuesta: Llega sin claves y hay que cargarlas de forma segura antes de que atienda.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo mide el grosor de un billete un sensor?
   Pista: busca «banknote thickness sensor».
2. ¿Quién actualiza el firmware de un dispensador y cómo se comprueba que es auténtico?
   Pista: busca «ATM dispenser firmware update».
3. ¿Qué diferencia hay entre los ensayos de herramientas y los de explosivos en cajas fuertes?
   Pista: busca «EN 1143-1 EX».
4. ¿Qué hace un banco central con los billetes entintados que llegan de buena fe?
   Pista: busca «ink-stained banknotes».

### Para saber más

- [PCI SSC: estándar PTS POI (inglés)](https://www.pcisecuritystandards.org/standards/pts-poi/) · norma
- [PCI SSC: estándar PIN Security (inglés)](https://www.pcisecuritystandards.org/standards/pin-security/) · norma
- [BSI: EN 1143-1, cajas fuertes y cajas de cajeros (inglés)](https://knowledge.bsigroup.com/products/secure-storage-units-requirements-classification-and-methods-of-test-for-resistance-to-burglary-safes-atm-safes-strongroom-doors-and-strongrooms) · norma
- [UL 291: Automated Teller Systems (inglés)](https://www.shopulstandards.com/ProductDetail.aspx?productId=UL291) · norma
- [Banco Central Europeo: billetes manchados de tinta](https://www.ecb.europa.eu/euro/banknotes/ink-stained/html/index.es.html) · lectura
- [Microsoft: ciclo de vida de Windows 10 IoT Enterprise LTSC 2021 (inglés)](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-iot-enterprise-ltsc-2021) · documentación

---

# Depósitos y reciclaje: el cajero que recibe billetes

*Martes, 07:35. Clotilde llega con el efectivo del fin de semana de la panadería y lo mete en el cajero del centro comercial. En menos de tres minutos el aparato ha contado, ha devuelto un billete, ha retenido otro y ha abonado la cuenta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html.

Martes 6 de julio de 2027, 07:35. **Clotilde Mejías**, de la Panadería Trigo Dorado, camina tres cuadras hasta el Centro Comercial Los Apamates con el efectivo del fin de semana. En el cajero `BEJ00147` mete **1 340,00** en billetes. El aparato los cuenta, los revisa uno por uno, **devuelve un billete de 20** roto que no puede leer, **retiene uno de 50** que le parece sospechoso y muestra **1 270,00**. Ella confirma y el dinero queda acreditado en la cuenta de la panadería, la `11-0058734-2`, en el momento.

Eleonora Urbina, gerenta del canal de cajeros, quiere saber dos cosas: cómo puede el aparato confiar en un billete y qué gana el banco cuando esos billetes vuelven a salir.

> **Imagínalo así.** Es como entregarle el efectivo a un **cajero de ventanilla muy desconfiado**: cuenta delante de ti, pasa cada billete por una lámpara, separa los que no le gustan y solo cuando tú dices «sí, esa es la suma» lo apunta en tu cuenta. Lo que no le gusta no lo esconde: te dice qué hizo con ello.

## Del sobre al billete validado: la historia del depósito en el cajero

Durante mucho tiempo depositar en un cajero fue **meter un sobre**. El cliente escribía la cantidad, introducía el sobre con los billetes dentro y el aparato le daba un comprobante con lo que **él decía** haber puesto. Nadie contaba nada en ese momento. Un equipo abría los sobres después, contaba, comparaba con lo declarado y solo entonces acreditaba. Si la cuenta no coincidía, empezaba la discusión.

El paso siguiente fue el **módulo aceptador de billetes** (*bill acceptor* o *cash-in module*), que recibe los billetes sueltos, los reconoce y los suma en el acto. El banco ya no depende de lo que el cliente declara: cuenta la máquina. El tercer paso es el **reciclador** (*cash recycler*), que además vuelve a entregar esos billetes.

*Diagrama: **Del sobre al billete validado.** Arriba, el depósito en sobre: la cuenta se hace días después y el saldo espera. Abajo, el depósito de billetes sueltos: el cajero cuenta, revisa y acredita en minutos.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html#03-diagrama-1))

El MX-500 del `147` es de los del segundo y el tercer paso: **no recibe sobres ni cheques**. Acepta billetes de 1, 5, 10, 20, 50 y 100, hasta **200 billetes** por operación.

|  | Depósito en sobre | Billetes validados |
|---|---|---|
| Quién cuenta | un equipo, después | el cajero, delante del cliente |
| Qué comprueba | lo declarado contra lo encontrado | cada billete: valor, autenticidad y estado |
| Cuándo se acredita | cuando se abre y se cuenta | al confirmar |
| Disputas | «yo puse más» | menos, porque hay detalle por billete |

## El módulo de aceptación: lectura, validación de autenticidad y billetes sospechosos

El cliente pone el fajo en la **bandeja de entrada** (*input position*). El **módulo de aceptación** (*cash-in module*) separa los billetes uno a uno y cada uno recorre una pista con varios sensores. Cuáles exactamente depende del fabricante, pero la idea se repite:

- **Imagen**: cámaras o líneas de sensores que comparan el dibujo, las medidas y la posición de los elementos con los modelos de cada billete.
- **Luz ultravioleta e infrarroja** (**IR**, *infrared*): algunos elementos solo se ven, o desaparecen, bajo cierta luz. En el billete de 20 dólares, por ejemplo, el hilo de seguridad brilla en verde con luz **UV** (*ultraviolet*, ultravioleta).
- **Magnetismo**: ciertas tintas tienen propiedades magnéticas que un sensor detecta.
- **Grosor y forma**: detecta billetes pegados, doblados, con cinta adhesiva o a los que les falta un pedazo.

El resultado de cada billete se clasifica. La especificación **CEN/XFS** (*eXtensions for Financial Services*, extensiones para servicios financieros, del **CEN**, Comité Europeo de Normalización), el idioma común de los aparatos del cajero que se ve en el [capítulo 4](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html), define cuatro **niveles** de clasificación (*note levels*) que ayudan a entenderlo:

| Nivel | Qué es | Qué hace el `147` |
|---|---|---|
| **1** | no reconocido como billete | lo devuelve al cliente |
| **2** | reconocido como falso | lo retiene; no acredita |
| **3** | sospechoso de falso | lo retiene; no acredita |
| **4** | reconocido como auténtico | lo cuenta; luego se ve si está **apto** para reciclar |

El nivel 4 admite dos destinos. Un billete **apto** (*fit*) está en buen estado y puede volver a entregarse. Uno **no apto** (*unfit*) es auténtico, pero está gastado, manchado o arrugado: se acredita igual, y se guarda en el casete de rechazo, el **C5**, para salir del circuito.

*Diagrama: **El camino de un billete dentro del aceptador.** Entra, pasa por los sensores y recibe un nivel. Los ilegibles vuelven a la boca, los sospechosos se retienen y los buenos esperan en la custodia la palabra del cliente.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html#03-diagrama-2))

El billete de 20 roto de Clotilde es de nivel 1: el cajero no puede saber qué es y se lo devuelve. El de 50 es de nivel 3: parece un billete, pero algo no le cuadra. El cajero **lo retiene**, no lo suma a su cuenta y le imprime un comprobante de retención. El banco lo manda a analizar según las reglas del país; si resulta auténtico, se acredita. No se devuelve en la boca porque podría volver a circular.

Ningún sensor es perfecto. Un umbral muy estricto rechaza billetes buenos (un cliente molesto); uno muy permisivo deja pasar falsos (una pérdida). Los fabricantes actualizan los modelos cuando aparece una emisión nueva o un tipo de falsificación; esa actualización es parte del mantenimiento del parque. En la zona euro, el Banco Central Europeo exige que las máquinas que vuelven a poner billetes en circulación hayan sido probadas por los bancos centrales.

## La custodia: el cliente confirma o le devuelven los billetes

Contados los billetes, el cajero **no los guarda todavía**. Los deja en la **custodia** (*escrow*, también *intermediate stacker*, apilador intermedio), una zona donde esperan mientras la pantalla muestra el total. Es el momento más importante del depósito: el dinero ya salió de la mano del cliente, pero todavía no es del banco.

- Si el cliente **confirma**, los billetes van a sus casetes y la operación se envía a acreditar.
- Si **cancela**, o no contesta a tiempo, los billetes **vuelven a la boca** (*rollback*, marcha atrás).
- Los retenidos como sospechosos **no vuelven**, se confirme o no.

> **Imagínalo así.** La custodia es la **bandeja sobre el mostrador** donde el cajero de ventanilla apila tus billetes antes de meterlos en su cajón. Mientras están ahí, puedes decir «no, mejor no».

*Diagrama: **El depósito con custodia, paso a paso.** Los billetes van a la custodia y la pantalla pide la confirmación. Solo después de confirmar se guardan y se pide el abono al *host* de cajeros (*ATM host*, el sistema central que los maneja), que lo pasa al *core*, el sistema central de cuentas. Si el cliente cancela, vuelven los de la custodia.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html#03-diagrama-3))

La pantalla de Clotilde, a las 07:36, decía:

| Línea | Valor |
|---|---|
| Billetes aceptados | **70** (2 de 100, 8 de 50, 20 de 20, 22 de 10, 8 de 5, 10 de 1) |
| Total por acreditar | **1 270,00** |
| Billetes devueltos | 1 (no se pudo leer) |
| Billetes retenidos | 1 de 50 (en revisión) |

Ella confirma a las 07:37. La suma de todo cierra: 1 270 acreditados, más 20 devueltos, más 50 retenidos, son los **1 340** que metió. Guardar el comprobante importa: es su prueba si después pregunta por el billete retenido.

### Lo que puede fallar

El dinero está entre dos manos durante esos segundos, y por eso el módulo guarda constancia de cada paso en el **diario electrónico** (*electronic journal*). Si la luz se va con billetes en custodia, o se atascan al guardarlos, el cajero no puede fingir que no pasó nada: el **conteo** queda abierto y se resuelve con el cuadre ([capítulo 9](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html)) y el reclamo ([capítulo 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html)).

> **Laboratorio interactivo: Deposita**
>
> Arma un fajo (el que viene es distinto del de Clotilde): cuántos billetes de cada valor, cuántos rotos y cuántos sospechosos. Antes de meterlo, escribe cuánto crees que se acreditará. Después pásalo por el cajero y decide si confirmas o cancelas.
>
> Billetes que metes, por valor (auténticos). Debajo, los que van rotos y los sospechosos.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html#03-lab-1

### Práctica (en la terminal): Programa la custodia de un depósito

En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado. Usa solo la biblioteca estándar.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda como `cap03_deposito.py`:

```
# Un depósito con custodia: clasifica, muestra el total y confirma o devuelve.
from collections import Counter

RECICLABLES = {10, 20, 50}

# Cada billete: (valor, nivel XFS, apto). Nivel 1 ilegible, 3 sospechoso, 4 auténtico.
fajo = [(100, 4, True)] * 2 + [(50, 4, True)] * 8 + [(20, 4, True)] * 19 + [(20, 4, False)]
fajo += [(10, 4, True)] * 20 + [(10, 4, False)] * 2 + [(5, 4, True)] * 8 + [(1, 4, True)] * 10
fajo += [(20, 1, False), (50, 3, False)]

def clasificar(billetes):
    custodia = [b for b in billetes if b[1] == 4]
    devueltos = [b for b in billetes if b[1] == 1]
    retenidos = [b for b in billetes if b[1] in (2, 3)]
    return custodia, devueltos, retenidos

def suma(billetes):
    return sum(v for v, _, _ in billetes)

def guardar(custodia):
    casetes = Counter()
    for valor, _, apto in custodia:
        if apto and valor in RECICLABLES:
            destino = {10: "C1", 20: "C2/C3", 50: "C4"}[valor]
        else:
            destino = "C5"
        casetes[destino] += valor
    return casetes

custodia, devueltos, retenidos = clasificar(fajo)
print(f"metido {suma(fajo)}  en custodia {suma(custodia)} ({len(custodia)} billetes)")
print(f"devuelto {suma(devueltos)}  retenido {suma(retenidos)}")

respuesta = input("¿Confirmar el depósito? (s/n): ").strip().lower()
if respuesta == "s":
    casetes = guardar(custodia)
    print("guardado:", dict(sorted(casetes.items())))
    print("acreditado:", suma(custodia))
    assert sum(casetes.values()) == suma(custodia)
else:
    print("vuelven a la boca:", suma(custodia), "(lo retenido no vuelve)")
assert suma(custodia) + suma(devueltos) + suma(retenidos) == suma(fajo)
```

Ejecútalo:

```
python cap03_deposito.py
```

1. Contesta `s` y anota cuánto va a cada casete y cuánto al C5.
2. Vuelve a correrlo y contesta `n`.
3. Cambia el billete sospechoso a nivel `4` y mira qué cambia en lo acreditado.

**Qué observar:** el total siempre cierra: lo metido es igual a lo que está en custodia, más lo devuelto, más lo retenido. Al cancelar, los billetes retenidos no regresan. Y un billete auténtico pero no apto se acredita igual, aunque termina en el C5.

### Práctica (en el navegador): Mira cómo se reconoce un billete

La oficina de Estados Unidos que educa sobre su moneda publica, sin registro, los elementos de seguridad de cada denominación. Abre la [página del billete de 20 dólares](https://www.uscurrency.gov/denominations/20).

1. Busca el hilo de seguridad, la marca de agua y la tinta que cambia de color.
2. Para cada uno, piensa qué sensor del cajero podría comprobarlo y cuál necesita a una persona.
3. Abre la [página del billete de 50 dólares](https://www.uscurrency.gov/denominations/50) y compara.

**Qué observar:** un billete lleva varias señales distintas a propósito: el falsificador tiene que imitar todas y la máquina comprobar varias. Algunas, como mirarlo a contraluz, están pensadas para personas, no para una máquina.

## El reciclador: los billetes de un depósito salen en el siguiente retiro

Un cajero multifunción que solo recibe depósitos guarda los billetes en un casete aparte: allí se quedan hasta que pasa la transportadora. Un **reciclador** (*cash recycler*) hace algo distinto: los billetes **aptos** de los valores que también entrega van a los mismos casetes de los retiros y **vuelven a salir**. En el MX-500 los casetes C1 a C4 son **reciclables**; el C5 recibe lo que no se recicla.

| Billete depositado | Destino en el `147` | ¿Sale en un retiro? |
|---|---|---|
| 10 apto | C1 | sí |
| 20 apto | C2 o C3 | sí |
| 50 apto | C4 | sí |
| 10, 20 o 50 no apto | C5 | no |
| 1, 5 o 100 | C5 | no |
| sospechoso (nivel 2 o 3) | retenido en el C5 | no |

De los 1 270 de Clotilde, **47 billetes por 980** quedan listos para reciclar (20 de 10, 19 de 20 y 8 de 50) y **23 por 290** van al C5 (los de 1, 5 y 100, y tres de 10 y 20 gastados).

*Diagrama: **El ciclo del reciclaje.** El depósito de un cliente pasa por la validación y entra a los casetes; el retiro del siguiente sale de ahí. Lo que no sirve para reciclar, al C5. La transportadora ajusta lo que sobra o falta.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html#03-diagrama-4))

Para que funcione hace falta que la máquina que acepta y la que entrega **compartan casetes**. En el lenguaje XFS se llama **dispositivo compuesto** (*compound device*): el dispensador y el aceptador son dos funciones que se presentan por separado, pero son el mismo aparato por dentro.

### ¿Cuánto ahorra?

El efectivo quieto cuesta: cada dólar en el cajero no está invertido. Si parte de lo que se retira vuelve a entrar, hay que cargar menos y visitar menos. La regla es sencilla para un ciclo entre dos cargas:

$$
\text{carga necesaria} \approx \max_{k \le n} \sum_{d=1}^{k} (R_d - D_d)
$$

donde *n* son los días entre cargas, *d* numera cada día desde la carga, $R_d$ es lo que se retira ese día y $D_d$ lo que se deposita en billetes reciclables. Se suma día a día hasta el día *k* y se toma el peor acumulado. En el `147`, los depósitos reciclados devuelven en promedio un **12 %** de lo retirado. Es poco comparado con un comercio donde casi todo entra y sale, pero suma.

Cargar menos no es gratis: el reciclador es más caro de comprar y mantener, y si entran demasiados billetes se **llenan los casetes** y deja de aceptar. Cada casete admite 2 200 billetes.

> **Laboratorio interactivo: Reciclar o no**
>
> Mueve cuánto se retira y cuánto se deposita en el `147` y cuántos días pasan entre cargas. Antes de ver el resultado, apuesta cuánto ahorra al año el reciclador en dinero quieto frente a un dispensador.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html#03-lab-2

## Depósitos a cuenta propia y de terceros, y cuándo se acredita el saldo

Un cajero puede acreditar en tres situaciones distintas:

| Depósito | Cómo se identifica | Qué se cuida |
|---|---|---|
| **A cuenta propia** | con tarjeta y **PIN** (*Personal Identification Number*, la clave secreta) | que la cuenta sea del titular de la tarjeta |
| **A cuenta de un tercero** | se teclea el número y el cajero muestra el nombre, a veces recortado | que no se abone a una cuenta equivocada; límites y origen de los fondos |
| **A la cuenta de un comercio** | tarjeta de depósito o número de cuenta | identificar quién deposita para los controles |

Clotilde teclea el número de la cuenta de la panadería y confirma el nombre que aparece en la pantalla. Cuando el dinero entra por efectivo, muchos países piden además identificar a quien deposita a partir de cierto monto, por las reglas contra el lavado de dinero (tema de [Prevención de lavado](https://aaramirez.github.io/prevencion-de-lavado/temario.html)).

**¿Cuándo está disponible?** Depende del banco y de qué entró. En este curso, los billetes validados se acreditan **al momento**: el *host* de cajeros pide el abono al *core* y la panadería ve el saldo. Si el depósito fuera en sobre o en cheque, primero habría que contar o cobrar.

*Diagrama: **Cuándo aparece el saldo.** Cuanto más se puede comprobar en el momento, antes se abona. Los billetes validados, al confirmar; el sobre, cuando alguien lo abre; el cheque, cuando el banco del que lo giró paga.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html#03-diagrama-5))

El banco mantiene además su propia red de seguridad: si el abono no llega (el *host* se cae después de guardar los billetes), el depósito queda registrado en el diario y en los contadores del cajero para corregirlo en el cuadre. En el núcleo de banca, abonar y cuadrar lo trata [Core bancario, cap. 7](https://aaramirez.github.io/core-bancario/07-motor-contable.html).

## Cheques en el cajero, en una sección

Un **cheque** (*check*) no es dinero en la mano: es una orden para que otro banco pague. Los cajeros que aceptan cheques usan un módulo que los escanea, lee la línea inferior impresa con tinta magnética (**MICR**, *Magnetic Ink Character Recognition*, reconocimiento de caracteres en tinta magnética) y guarda la imagen. El cliente confirma el monto leído y el cajero devuelve o guarda el papel. El saldo no se puede usar hasta que el cheque se cobra.

En Estados Unidos, la ley *Check 21* (firmada en 2003 y en vigor desde octubre de 2004) creó el **cheque sustituto** (*substitute check*), una copia en papel hecha a partir de la imagen, que vale legalmente como el original; así los bancos pueden enviarse imágenes en lugar del papel. El MX-500 del curso **no recibe cheques**.

> **En la práctica.** Si atiendes al cliente que dice «el cajero se quedó con un billete», pide el comprobante de retención y el número de cajero, fecha y hora: el billete está identificado y en custodia del banco, no perdido. Si eres de operaciones, mira cada semana cuántos billetes devuelve o retiene cada cajero: un salto suele ser un sensor sucio antes que una ola de falsos.
>
> Si los rechazos suben de golpe en un cajero de zona comercial, mira también cómo llegan los fajos: billetes húmedos, grapados o con ligas se resuelven con un aviso en pantalla y una limpieza de sensores.

**Lo que te llevas:** Un cajero que recibe billetes se vuelve un pequeño centro de efectivo: cada billete que acepta tiene que poder probarse auténtico y cuadrar.

### Pruébate

- **¿Qué pasa con un billete que el cajero no puede reconocer?**
  Respuesta: Se devuelve al cliente por la boca; no se cuenta.
- **¿Y con uno sospechoso de falso?**
  Respuesta: Se retiene, no se acredita y queda identificado en un comprobante para que el banco lo analice.
- **¿Para qué sirve la custodia?**
  Respuesta: Para que el cliente vea el total y decida antes de que el dinero entre definitivamente al cajero.
- **¿Cuándo un billete auténtico no se recicla?**
  Respuesta: Cuando está gastado o dañado (no apto) o es de un valor que el cajero no entrega, como los de 1, 5 y 100 en el `147`.
- **¿Por qué los depósitos reducen la carga de un reciclador?**
  Respuesta: Porque parte de lo retirado vuelve a salir de billetes que ya están dentro, así que hay que llevar menos.
- **¿Cuándo aparece en la cuenta un depósito de billetes validados del `147`?**
  Respuesta: Al momento, después de que el cliente confirma.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **marca de agua** y cómo se fabrica en el papel del billete?
   Pista: busca «watermark banknote paper mould».
2. ¿Quién decide que un billete está demasiado gastado para seguir circulando?
   Pista: busca «banknote fitness standards».
3. ¿Qué hace el banco central con los billetes falsos que le envían los bancos?
   Pista: busca «counterfeit banknote reporting».
4. ¿Cómo se miden las tasas de falsa aceptación y falso rechazo de un validador de billetes?
   Pista: busca «false accept false reject rate».
5. ¿Qué es el lavado de dinero en efectivo fraccionado?
   Pista: busca «structuring cash deposits».

### Para saber más

- [CEN CWA 16926-15: módulo de aceptación de billetes en XFS 3.40 (PDF, inglés)](https://www.cencenelec.eu/media/CEN-CENELEC/AreasOfWork/CEN%20sectors/Digital%20Society/CWA%20Download%20Area/XFS/16926-15.pdf) · norma
- [Banco Central Europeo: recirculación de billetes (inglés)](https://www.ecb.europa.eu/euro/cashprof/cashhand/recycling/html/index.en.html) · lectura
- [US Currency Education Program: billete de 20 dólares (inglés)](https://www.uscurrency.gov/denominations/20) · lectura
- [Federal Reserve: preguntas sobre Check 21 (inglés)](https://www.federalreserve.gov/paymentsystems/regcc-faq-check21.htm) · lectura
- [Cómo funciona un banco, cap. 14: redes de cajeros automáticos](https://aaramirez.github.io/banca/14-cajeros-automaticos.html) · lectura

---

# CEN/XFS: un idioma común para el hardware de cualquier fabricante

*Viernes. Antes de que el cajero nuevo atienda a nadie, el equipo del banco y el técnico del fabricante le piden al dispensador que entregue billetes de mentira, que los presente, que los recoja. Hablan en un idioma que sirve para cualquier marca.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/04-xfs.html.

Viernes 2 de julio de 2027. El `BEJ00147` está anclado y armado desde ayer, pero todavía no atiende. En Los Apamates, el equipo de cajeros de Banco Ejemplo y **Gerónimo Chacín**, de Metalcaja, prueban los **proveedores de servicio** del MX-500 con la aplicación que usará el banco, antes de conectarlo. Abren el dispensador, preguntan su estado, le piden billetes de prueba, los presentan y los retiran.

Eleonora Urbina pregunta lo de fondo: «El año que viene podríamos comprar cajeros de otra marca. ¿Tendremos que reescribir la aplicación?». Este capítulo contesta.

> **Imagínalo así.** El **enchufe universal** de viaje. Tu cargador no sabe si la pared es de un hotel o de un aeropuerto: el adaptador hace que ambas parezcan iguales. La aplicación del cajero es el cargador; la capa XFS, el adaptador; cada fabricante trae su pared.

## La analogía del enchufe universal: la aplicación no sabe de qué marca es el dispensador

Cada fabricante tiene su propio motor, sus propios sensores y su propio programa para moverlos. Sin una capa común, un banco con cajeros de Metalcaja y de Cofre Digital tendría que escribir y certificar **una aplicación distinta por marca**, y cada vez que comprara otra, empezar de nuevo.

**CEN/XFS** (*eXtensions for Financial Services*, extensiones para servicios financieros) es la solución: una especificación del **CEN** (*Comité Européen de Normalisation*, Comité Europeo de Normalización), publicada como acuerdos de taller o **CWA** (*CEN Workshop Agreement*). La generación 3.x es el **CWA 16926**; los documentos de la versión 3.40 son de 2020. El [capítulo 14 de Banca](https://aaramirez.github.io/banca/14-cajeros-automaticos.html) la presenta; aquí se abre por dentro.

La aplicación pide cosas genéricas («dispensa», «imprime», «lee la tarjeta») y un programa del fabricante las traduce a motores y sensores. La aplicación multimarca del curso habla **XFS 3.x** con el MX-500; el cajero también trae XFS4IoT, que el banco todavía no usa.

## La arquitectura: aplicación, administrador XFS y proveedores de servicio de cada fabricante

Hay cuatro piezas, de arriba abajo:

| Pieza | Quién la pone | Qué hace |
|---|---|---|
| **Aplicación** (*application*) | el banco o su proveedor | decide las pantallas y pide operaciones |
| **Administrador XFS** (*XFS Manager*, al que Banca llama gestor) | una implementación del estándar en el cajero | recibe cada pedido y lo dirige al proveedor correcto |
| **Proveedor de servicio** (*Service Provider*, **SP**) | el fabricante del dispositivo | conoce el *hardware* y lo maneja |
| **Dispositivo** | el fabricante | motores, sensores, cabezales |

La aplicación no llama al proveedor: le habla al administrador con funciones llamadas la **API** (*Application Programming Interface*, interfaz de programación de aplicaciones). El administrador habla con el proveedor a través de la **SPI** (*Service Provider Interface*, interfaz del proveedor de servicio). Ambas son parte de la norma.

La aplicación no dice «dispensador de Metalcaja»; usa un **nombre lógico** (*logical service name*) que está en la configuración de Windows, por ejemplo `DISP1` (un nombre de ejemplo). La configuración indica qué programa atiende a ese nombre. Cambiar de fabricante es, en buena parte, cambiar esa configuración.

*Diagrama: **Las capas de XFS 3.x.** La aplicación pide por un nombre lógico; el administrador busca en la configuración qué proveedor lo atiende; el proveedor mueve el aparato. Solo de la segunda línea para abajo hay cosas del fabricante.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html#04-diagrama-1))

La conversación sigue un orden:

1. `WFSStartUp`: la aplicación se presenta al administrador.
2. `WFSOpen`: abre una sesión con un servicio por su nombre lógico y recibe un número de sesión.
3. `WFSRegister`: pide que le avisen de los eventos.
4. `WFSGetInfo`: pregunta (estado, capacidades, casetes) sin mover nada.
5. `WFSExecute` o `WFSAsyncExecute`: ordena algo (dispensar, imprimir).
6. `WFSLock` y `WFSUnlock`: reservan el dispositivo cuando varios programas lo comparten.
7. `WFSClose`: cierra la sesión.

La variante **asíncrona** (`WFSAsyncExecute`) devuelve enseguida un número de pedido y el resultado llega después como un **mensaje de Windows**. Así la pantalla no se congela mientras el motor trabaja. Por eso XFS 3.x está muy unido a Windows.

## Clases de dispositivo: lector, dispensador, teclado, impresora, sensores

La norma agrupa los aparatos en **clases de servicio** (*service classes*). Cada clase define sus comandos, sus respuestas y sus eventos, y por eso se llaman igual en cualquier marca.

| Clase | Significado | Aparato del `147` |
|---|---|---|
| **IDC** (*Identification Card*) | tarjetas de identificación | lector de tarjetas |
| **CDM** (*Cash Dispenser Module*) | dispensador de billetes | dispensador y casetes |
| **CIM** (*Cash-In Module*) | módulo de ingreso de efectivo | aceptador y custodia |
| **PIN** (*PIN Keypad*) | teclado del **PIN** (*Personal Identification Number*, número de identificación personal: la clave secreta) | **EPP** (*Encrypting PIN Pad*, teclado cifrador) |
| **PTR** (*Printer*) | impresora | recibos |
| **SIU** (*Sensors and Indicators Unit*) | sensores e indicadores | puertas, vibración, luces |
| **CAM** (*Camera*) | cámara | las tres cámaras |

Hay más: **TTU** (terminal de texto), **VDM** (*Vendor Dependent Mode*, el modo del técnico del fabricante), **IPM** (*Item Processing Module*, para cheques), **DEP** (depósito en sobre), **ALM** (alarmas), y lectores de códigos de barras o biométricos. Un aparato que hace varias cosas se presenta como varios servicios: el reciclador del [capítulo 3](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html) es un dispensador (CDM) y un aceptador (CIM) que comparten casetes, un **dispositivo compuesto** (*compound device*).

Ninguna máquina tiene que hacer todo. Cada clase declara sus **capacidades** (*capabilities*): si hay **apilador intermedio** (*intermediate stacker*, la zona donde esperan los billetes antes de salir), cuántos billetes se pueden entregar de una vez, si el obturador lo maneja el proveedor. Una aplicación seria **pregunta** antes de suponer.

## Comandos, respuestas y eventos: pedir un retiro y enterarse de que se atascó

Aquí está el corazón. Un proveedor contesta de dos maneras:

- La **respuesta** de cada comando, con un **código** (`WFS_SUCCESS` es «bien»; un código `WFS_ERR_…` dice qué falló).
- Los **eventos** (*events*), avisos que llegan sin que la respuesta se haya cerrado, o sin que nadie haya pedido nada.

| Tipo de evento | Prefijo | Cuándo llega |
|---|---|---|
| De ejecución | `WFS_EXEE_` | mientras corre un comando (un casete da error) |
| De servicio | `WFS_SRVE_` | cambió algo del dispositivo (el cliente tomó los billetes) |
| De usuario | `WFS_USRE_` | se pide atención (un casete quedó bajo) |
| De sistema | `WFS_SYSE_` | pasa algo del sistema (un error del *hardware* o una aplicación que se desconectó) |

Para entregar 200 con dos billetes de 50 (del C4) y cinco de 20 (del C2), la aplicación hace así:

*Diagrama: **Un retiro que sale bien.** Dispensar deja los billetes en el apilador intermedio; presentar los lleva a la boca; que el cliente los tome llega como evento, no como respuesta.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html#04-diagrama-2))

Dos comandos separan **preparar** de **entregar**: `WFS_CMD_CDM_DISPENSE` con `bPresent` en falso cuenta los billetes y los deja esperando dentro; `WFS_CMD_CDM_PRESENT` los presenta en la boca. El aviso de que la clienta los tomó es `WFS_SRVE_CDM_ITEMSTAKEN`. Si la clienta no los toma, la aplicación puede mandar `WFS_CMD_CDM_RETRACT` y los billetes se guardan dentro ([capítulo 6](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html)).

Un dispensador sin apilador intermedio ignora `bPresent` y entrega en el mismo paso: por eso preguntar las capacidades importa.

Antes de leer qué pasa cuando algo falla, pruébalo y apuesta.

> **Laboratorio interactivo: Habla con el dispensador**
>
> Manda comandos XFS a un dispensador simulado del `147`. Antes de provocar un atasco, apuesta qué código llegará. Prueba también a dispensar sin abrir la sesión o a presentar sin haber dispensado.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/04-xfs.html#04-lab-1

### Y si se atasca

El mismo pedido puede terminar de varias formas:

| Dónde falla | Qué llega | Qué sabe la aplicación |
|---|---|---|
| Al recoger de un casete | evento `WFS_EXEE_CDM_CASHUNITERROR` y respuesta `WFS_ERR_CDM_CASHUNITERROR` | qué casete falló |
| Al presentar, sin que salga nada | `WFS_ERR_CDM_PRERRORNOITEMS` | que no salió nada |
| Al presentar, con algo afuera | `WFS_ERR_CDM_PRERRORITEMS` | que al menos parte salió |
| Al presentar, sin saber | `WFS_ERR_CDM_PRERRORUNKNOWN` | **no sabe** dónde están los billetes |

El último es el difícil: la especificación advierte que puede hacer falta que una persona intervenga para cuadrar las cantidades. Ahí no hay respuesta automática que valga. El [capítulo 8](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html) sigue un caso así y el [capítulo 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html) lo resuelve.

*Diagrama: **Un atasco al presentar.** El dispensador no puede decir si los billetes quedaron dentro o fuera. La aplicación no debe adivinar: informa la duda al *host* (*ATM host*, el sistema central que maneja los cajeros), registra en el diario y deja el resto para el cuadre.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html#04-diagrama-3))

El cajero además **se entera solo** de muchas cosas: un casete por debajo de su umbral llega como `WFS_USRE_CDM_CASHUNITTHRESHOLD`. De ahí salen los avisos al centro de monitoreo.

### Práctica (en la terminal): Un proveedor de servicio de juguete con comandos y eventos

En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda como `cap04_xfs.py`:

```
# Proveedor de servicio de juguete: comandos, respuestas y eventos.
import asyncio

eventos = asyncio.Queue()

class Dispensador:
    """Los nombres imitan a CEN/XFS 3.x; no es una implementación real."""

    def __init__(self, atasco=None):
        self.atasco = atasco      # None, "recogida" o "presentacion"
        self.casetes = {"C2": 40, "C4": 20}
        self.apilador = 0

    async def dispensar(self, pedido):
        for casete, n in pedido.items():
            await asyncio.sleep(0.2)
            if self.atasco == "recogida" and casete == "C2":
                await eventos.put("WFS_EXEE_CDM_CASHUNITERROR " + casete)
                return "WFS_ERR_CDM_CASHUNITERROR"
            self.casetes[casete] -= n
            self.apilador += n
        return "WFS_SUCCESS"

    async def presentar(self):
        await asyncio.sleep(0.2)
        if not self.apilador:
            return "WFS_ERR_CDM_NOITEMS"
        if self.atasco == "presentacion":
            return "WFS_ERR_CDM_PRERRORUNKNOWN"
        await eventos.put("WFS_SRVE_CDM_ITEMSTAKEN")
        self.apilador = 0
        return "WFS_SUCCESS"

async def retiro(atasco):
    d = Dispensador(atasco)
    print(f"--- atasco: {atasco}")
    r = await d.dispensar({"C4": 2, "C2": 5})
    print("DISPENSE ->", r)
    if r == "WFS_SUCCESS":
        r = await d.presentar()
        print("PRESENT  ->", r)
    vistos = []
    while not eventos.empty():
        vistos.append(eventos.get_nowait())
        print("evento:", vistos[-1])
    if r == "WFS_SUCCESS" and "WFS_SRVE_CDM_ITEMSTAKEN" in vistos:
        print("aplicación: confirma al host que el cliente tomó el dinero")
    elif r == "WFS_SUCCESS":
        print("aplicación: presentado, sin saber si lo tomó")
    elif r == "WFS_ERR_CDM_PRERRORUNKNOWN":
        print("aplicación: no sabe si entregó; queda en duda para el cuadre")
    else:
        print(f"aplicación: informa la falla; en el apilador quedan {d.apilador}")

async def main():
    for atasco in (None, "recogida", "presentacion"):
        await retiro(atasco)

asyncio.run(main())
```

Ejecútalo:

```
python cap04_xfs.py
```

1. Compara las tres salidas: ¿en cuál la aplicación puede afirmar algo sobre el dinero?
2. Quita la línea `await eventos.put("WFS_SRVE_CDM_ITEMSTAKEN")` de `presentar`, vuelve a ejecutar y compara qué dice la aplicación en el primer caso.
3. Cambia el pedido a `{"C2": 5, "C4": 2}` y mira qué queda en el apilador si falla el C2.

**Qué observar:** el resultado no basta: el evento de error dice **qué casete** falló, y el orden en que se recogen los billetes decide cuántos quedan apilados. Si se pierde un evento, la aplicación deja de saber si el cliente tomó el dinero. En el caso de duda, lo correcto es no afirmar nada.

### Práctica (en el navegador): Lee la especificación del dispensador

La parte del CWA 16926 que trata el dispensador es un documento público del CEN. Abre [CWA 16926-5](https://www.cencenelec.eu/media/CEN-CENELEC/AreasOfWork/CEN%20sectors/Digital%20Society/CWA%20Download%20Area/XFS/16926-5.pdf) (PDF, en inglés).

1. Busca en el índice el capítulo de comandos (*Execute Commands*) y localiza `WFS_CMD_CDM_DISPENSE` y `WFS_CMD_CDM_PRESENT`.
2. Busca el texto `PRERRORUNKNOWN` y lee qué dice.
3. Busca `bPresent` y anota qué pasa si el aparato no tiene apilador intermedio.

**Qué observar:** cada comando lista sus errores posibles y los eventos que puede lanzar. Esa lista es el contrato que cumplen todas las marcas, y por eso sirve como guion de pruebas antes de aceptar un cajero.

## XFS4IoT: la versión nueva, sobre servicios web y pensada para más seguridad

**XFS4IoT** (*XFS for the Internet of Things*, XFS para el internet de las cosas) es la generación nueva, **CWA 17852**; la edición publicada en abril de 2025 recoge la revisión 2024-03. Cambia la forma de conversar:

- Cada aparato es un **servicio** al que se llega con mensajes en **JSON** (un formato de texto con datos etiquetados) sobre **WebSocket** (un canal permanente sobre la web, ver [RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455)). Ya no depende de Windows ni de una sola computadora.
- Los servicios se **descubren**: la aplicación pregunta en puertos conocidos (80 o 443 y 5846 a 5856) con `ServicePublisher.GetServices` y recibe la dirección de cada uno, del tipo `wss://equipo:puerto/xfs4iot/v1.0/nombre`.
- Los mensajes tienen cinco tipos: **`command`** (pedido), **`acknowledge`** (recibido), **`event`** (avance), **`completion`** (resultado) y **`unsolicited`** (aviso sin que nadie pidiera nada).

*Diagrama: **La misma entrega en XFS4IoT.** Antes del resultado llega un acuse de recibo, y que el cliente tome los billetes es un evento. El comando se sigue con un número de pedido, `requestId`.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html#04-diagrama-4))

Los nombres cambian a la forma `Interfaz.Comando`: `CashDispenser.Dispense`, `CashDispenser.Present`, `Common.Status`, `CardReader.…`, y eventos como `CashManagement.ItemsTakenEvent` o `CashDispenser.IncompleteDispenseEvent`. La forma de un comando, con los campos de la cabecera, es esta (los valores son de ejemplo):

```
{ "header": { "type": "command", "name": "CashDispenser.Present",
              "version": "2.0", "requestId": 17, "timeout": 30000 },
  "payload": { "position": "outDefault" } }
```

### Seguridad de extremo a extremo

La mejora de fondo es la **seguridad de extremo a extremo** (*end-to-end security*): que la orden de dispensar esté autorizada desde quien paga hasta el aparato. La idea, en palabras simples:

1. El dispensador genera un número único de un solo uso, el **nonce** (`Common.GetCommandNonce`).
2. Quien autoriza (el *host*) arma un **testigo** (*token*) que dice cuánto se puede entregar, con ese número y un **HMAC** (*Hash-based Message Authentication Code*, código de autenticación con una clave secreta; ver [RFC 2104](https://datatracker.ietf.org/doc/html/rfc2104)).
3. El comando `CashDispenser.Dispense` lleva el testigo, y **el aparato mismo** comprueba la firma y lleva la cuenta: no entrega más de lo autorizado.
4. Agotado el monto, el número se borra y el testigo ya no sirve.

*Diagrama: **Del banco al motor.** El testigo viaja por la aplicación y el proveedor sin que ninguno pueda cambiar su contenido; solo el dispensador lo comprueba contra su clave.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html#04-diagrama-5))

Los errores también lo reflejan: un testigo con HMAC incorrecto se contesta `invalidTokenHMAC`, y un número que no coincide, `invalidTokenNonce`. Un comando sensible sin testigo definido se bloquea cuando el aparato exige la protección.

Esto **no** viene gratis: hay que cargar claves en el dispensador, que el *host* sepa crear testigos y que toda la cadena los soporte. Y el estándar admite conexiones `ws://` sin cifrar además de `wss://`: hay que exigir la cifrada.

## Por qué XFS también es una superficie de ataque (los ataques lógicos están en el capítulo 11)

Un estándar que permite a cualquier programa autorizado decir «entrega billetes» es cómodo y es peligroso. En XFS 3.x, si un programa extraño logra ejecutarse en la computadora del cajero, puede abrir una sesión con el nombre lógico del dispensador y mandar el mismo comando que la aplicación legítima. **El dispensador no sabe quién pide ni si el banco aprobó algo.** Eso es el **jackpotting** (hacer que el cajero escupa billetes), y el FBI publicó en 2026 una alerta sobre el programa Ploutus, que aprovecha precisamente XFS ([la alerta](https://www.ic3.gov/CSA/2026/260219.pdf), ya citada en [Banca cap. 14](https://aaramirez.github.io/banca/14-cajeros-automaticos.html)).

Las defensas se ubican en capas:

| Capa | Defensa |
|---|---|
| Computadora | lista de programas permitidos, disco cifrado, puertos USB bloqueados, parches |
| Comunicación con el dispensador | cifrado y autenticación entre computadora y aparato |
| Autorización | testigo de extremo a extremo (donde el aparato lo soporte) |
| Físico | llaves propias en la zona superior, sensores y alarmas |

El [capítulo 11](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html) recorre cada ataque y qué defensa lo detiene. La lección para este: **quien puede hablar XFS con el dispensador puede pedirle dinero**, así que proteger esa puerta es el trabajo.

*Diagrama: **Dónde entra un programa extraño.** La aplicación legítima y el intruso usan la misma puerta: el nombre lógico del dispensador. Lo que cambia son las barreras que hay antes y después de ella.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html#04-diagrama-6))

### Cambiar de marca

La respuesta a Eleonora: con una aplicación que **pregunta las capacidades** y respeta los eventos, el cambio está en la configuración y en el proveedor de servicio; el resto, casi nada. Pero «casi» importa: cada marca tiene detalles (tiempos, apilador, límites) y **hay que probar cada combinación**, que es lo que están haciendo hoy en Los Apamates.

> **Laboratorio interactivo: Cambio de fabricante**
>
> Reemplaza el dispensador del `147` por el de otra marca. Antes de correr la prueba, apuesta si pasará. Compara una aplicación que pregunta con una que da por hecho.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/04-xfs.html#04-lab-2

> **En la práctica.** Antes de comprar cajeros pide al proveedor qué versión de XFS soporta, la lista de capacidades de cada servicio y si el dispensador admite seguridad de extremo a extremo. Si eres de operaciones y ves «error del proveedor de servicio» en un reporte, distingue entre un aparato que falló (el evento dice cuál) y un comando que la marca no soporta (un error de la integración).
>
> Un ejemplo de lo que la prueba de aceptación debe cazar: una aplicación que supone apilador intermedio y, con un modelo que entrega en el mismo paso, toma el error al presentar como un retiro fallido cuando el dinero ya salió.

**Lo que te llevas:** XFS separa la aplicación del *hardware*: por eso un banco puede tener cajeros de varias marcas con un solo *software*.

### Pruébate

- **¿Qué hace el administrador XFS?**
  Respuesta: Recibe los pedidos de la aplicación y los dirige al proveedor de servicio que atiende ese nombre lógico.
- **¿Quién escribe el proveedor de servicio?**
  Respuesta: El fabricante del dispositivo.
- **¿En qué se diferencia dispensar de presentar?**
  Respuesta: Dispensar cuenta y apila dentro; presentar lleva los billetes a la boca para que el cliente los tome.
- **¿Cómo sabe la aplicación que el cliente tomó el dinero?**
  Respuesta: Por un evento de servicio, `ITEMSTAKEN`, no por la respuesta del comando.
- **¿Qué cambia XFS4IoT respecto de XFS 3.x?**
  Respuesta: Los aparatos son servicios que hablan JSON sobre WebSocket, sin depender de Windows, y hay seguridad de extremo a extremo.
- **¿Por qué XFS es una puerta para ataques?**
  Respuesta: Porque un programa que logre ejecutarse en la computadora puede mandar al dispensador el mismo comando que la aplicación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **registro de Windows** (*registry*) donde XFS guarda su configuración?
   Pista: busca «Windows registry» en Microsoft Learn.
2. ¿Cómo llega un mensaje de Windows a la ventana de una aplicación?
   Pista: busca «Windows message queue».
3. ¿En qué se diferencia una conexión **WebSocket** de una petición web común?
   Pista: lee la introducción de la [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455).
4. ¿Por qué un HMAC necesita una clave secreta y un resumen solo no alcanza?
   Pista: busca «HMAC vs hash».
5. ¿Qué significa **certificar** una aplicación de cajero con cada marca?
   Pista: busca «ATM application certification».

### Para saber más

- [CEN CWA 16926-1: interfaz de programación y del proveedor de servicio, XFS 3.40 (PDF, inglés)](https://www.cencenelec.eu/media/CEN-CENELEC/AreasOfWork/CEN%20sectors/Digital%20Society/CWA%20Download%20Area/XFS/16926-1.pdf) · norma
- [CEN CWA 16926-5: clase del dispensador de efectivo (PDF, inglés)](https://www.cencenelec.eu/media/CEN-CENELEC/AreasOfWork/CEN%20sectors/Digital%20Society/CWA%20Download%20Area/XFS/16926-5.pdf) · norma
- [CEN CWA 17852: especificación XFS4IoT, abril de 2025 (PDF, inglés)](https://www.cencenelec.eu/media/CEN-CENELEC/AreasOfWork/CEN%20sectors/Digital%20Society/CWA%20Download%20Area/XFS/CWA17852/cwa17852_2024-03-release_2025.pdf) · norma
- [KAL: marco de código abierto para proveedores XFS4IoT (inglés)](https://github.com/KAL-ATM-Software/KAL_XFS4IoT_SP-Dev) · código
- [FBI: alerta sobre jackpotting, febrero de 2026 (PDF, inglés)](https://www.ic3.gov/CSA/2026/260219.pdf) · lectura

---

# La aplicación del cajero: estados, pantallas y quién decide

*Domingo, 22:00. El centro comercial ya cerró y el cajero 147 está quieto. Desde el banco le llegan, una tras otra, las pantallas, las tablas y los parámetros que dirán qué puede hacer a partir del lunes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html.

Domingo 4 de julio de 2027, 22:00. Al cajero **BEJ00147**, instalado el jueves en el Centro Comercial Los Apamates, el **host de cajeros** (*ATM host*, el sistema central que maneja el parque) de Banco Ejemplo le empieza a mandar su «cabeza»: las **tablas de estados**, las **pantallas** y los **parámetros**. A las 22:03 termina. Nadie fue al centro comercial: todo viajó por la red.

Esa misma semana **Zulay Briceño**, jefa de seguridad de la información, y **Eleonora Urbina**, gerenta del canal de cajeros, se sientan con otra lista: **72 cajeros** del parque siguen con un sistema operativo que ya no tiene soporte: su soporte extendido terminó. El cajero nuevo y los viejos plantean la misma pregunta de este capítulo: **¿quién decide lo que hace la máquina y quién la mantiene al día?**

El recorrido por el *hardware* está en el [capítulo 2](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html) y el idioma con que la aplicación habla con los aparatos, en el [capítulo 4](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html). Aquí subimos un piso: a la aplicación.

## Dos filosofías: el cajero que obedece al centro y el cajero que decide en local

> **Imagínalo así.** Piensa en dos empleados de ventanilla. El primero trabaja con un teléfono pegado a la oreja: la central le dicta qué preguntar, qué contestar y cuánto entregar. Si mañana cambia una norma, basta con cambiar lo que dicta la central. El segundo tiene el manual de la empresa en la cabeza: atiende, calcula y decide varias cosas solo, y consulta a la central solo lo que no puede saber. Es más ágil y puede ofrecer más, pero para cambiar su manual hay que reentrenarlo a él.

Los cajeros se diseñan de esas dos maneras:

- **Cajero manejado desde el centro** (*host-driven*, o «terminal tonto»): la aplicación no sabe qué es un retiro. Muestra la pantalla que le dicen, recoge lo que el cliente teclea, lo manda al centro y **obedece** la respuesta. La lógica de la conversación vive en el host.
- **Cajero inteligente** (*intelligent client* o *smart client*, cliente con lógica propia): la aplicación local arma la conversación (menús, validaciones, montos sugeridos, ofertas) y pide al banco servicios concretos, por ejemplo «autoriza este retiro de 200».

*Diagrama: **Las dos filosofías.** A la izquierda, el cajero que obedece: casi todo lo que decide está en el host. A la derecha, el que trae su propia lógica y solo pide servicios. En los dos casos, **el dinero sale solo si el banco del cliente lo autoriza**.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-1))

| Pregunta | Manejado desde el centro | Cliente inteligente |
|---|---|---|
| ¿Dónde está la lógica de los menús? | En el host, como tablas y pantallas | En la aplicación instalada en el cajero |
| ¿Cómo se cambia un menú? | Se vuelve a cargar la tabla o la pantalla | Se distribuye una versión nueva de *software* |
| ¿Qué pasa si no hay conexión? | No puede operar | Puede mostrar pantallas, pero sin el banco no entrega dinero |
| ¿Qué tan fácil es una función nueva y rica? | Limitado por lo que permite el protocolo | Más libre: video, pagos, trámites |
| ¿Cuánto hay que proteger en el cajero? | Menos: el cajero sabe poco | Más: el cajero sabe más |

El cajero 147 es del primer tipo: su aplicación **multimarca** habla el protocolo **NDC** (*NCR Direct Connect*, conexión directa de NCR) con el host. Muchísimos cajeros del mundo funcionan así, y por eso este capítulo le dedica más espacio. El otro modelo gana terreno donde se quiere que el cajero haga trámites y pantallas más ricas, y los dos conviven en un mismo parque.

## NDC y DDC: estados, pantallas y tablas que el *host* carga en el cajero

**NDC** y **DDC** (*Diebold Direct Connect*, su equivalente de Diebold) son los dos protocolos clásicos de cajeros manejados desde el centro. Nacieron con fabricantes concretos, pero otros los hablan por compatibilidad. Comparten la idea; los formatos de mensaje son distintos.

El host maneja el cajero con varias **tablas**:

- **Tabla de estados** (*state table*): cada renglón es un paso de la conversación. Tiene un número, un **tipo** (una letra) y unos pocos campos que dicen qué pantalla mostrar y a qué estado saltar según lo que haga el cliente.
- **Pantallas** (*screens*): cada pantalla tiene un número y un contenido (texto, posición, idioma, imagen).
- **FIT** (*Financial Institution Table*, tabla de instituciones): por el comienzo del número de la tarjeta, dice cómo tratarla, por ejemplo cómo se pide y se cifra su **PIN** (*Personal Identification Number*, número de identificación personal, la clave).
- **Parámetros de configuración**: tiempos de espera, opciones de los aparatos y el **identificador de configuración** (*configuration ID*), una marca para saber qué versión tiene cargada cada cajero.

El domingo a las 22:00 ocurre una secuencia como esta. El cajero confirma cada paso antes de recibir el siguiente.

*Diagrama: **La descarga del domingo.** El host deja el cajero fuera de servicio, carga las pantallas, los estados, la FIT y los parámetros, y lo vuelve a poner en servicio. Después de cada orden, el cajero contesta que la recibió. Los nombres de los mensajes están simplificados.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-2))

Los tipos de estado tienen letras. Los que usa un retiro, como los presenta [Cómo funciona un banco, cap. 14](https://aaramirez.github.io/banca/14-cajeros-automaticos.html), son:

| Letra | Nombre | Qué hace |
|---|---|---|
| **A** | lectura de tarjeta (*card read*) | lee la tarjeta y guarda los datos |
| **B** | ingreso de PIN (*PIN entry*) | el PIN entra por el teclado cifrado |
| **E** | selección (**FDK**, *Function Display Keys*, teclas de función junto a la pantalla) | retiro, consulta, sí o no |
| **F** | ingreso de monto (*amount entry*) | el cliente escribe cuánto |
| **I** | solicitud de transacción (*transaction request*) | manda el mensaje al host y espera |
| **J** | cierre (*close*) | devuelve la tarjeta, imprime y termina |

Hay más tipos: por ejemplo, un estado **D** prepara de antemano el código de la operación (útil en un botón de «retiro rápido») y un estado **K** decide el camino según la tarjeta usando la FIT.

Así se ve un retiro en el 147 (numeración simplificada del curso):

*Diagrama: **Los estados de un retiro en el 147.** Cada caja es un estado, con su número y su letra. Las flechas dicen a dónde se salta según lo que haga el cliente. La máquina no «sabe» de retiros: solo sigue las flechas que le cargaron.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-3))

Cada renglón de la tabla tiene, en esencia, este aspecto:

*Diagrama: **Anatomía de un renglón.** Un número, una letra de tipo y una serie de campos numéricos cuyo significado depende del tipo: una pantalla, un estado al que ir o una opción. El ejemplo es el estado del menú del 147, simplificado.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-4))

Lo interesante es lo que **no** hay en el cajero: ninguna regla que diga «si el monto supera 300, rechaza». Los montos, el límite diario y el saldo los conocen el banco y su host. Si Banco Ejemplo quiere poner un botón nuevo de «retiro rápido de 40», no hace falta tocar el cajero: se cambia la tabla en el host y se descarga. **Heriberto Sojo**, que lleva el *switch* (el programa que recibe las operaciones y decide a dónde va cada una), resume: en el producto que compraron en 2015, el host de cajeros es un módulo del mismo *switch*.

Juega con la tabla. Primero recórrela como está y después cambia a dónde lleva cada botón.

> **Laboratorio interactivo: La tabla de estados del 147**
>
> Un cajero NDC simulado (simplificado). Recorre un retiro tal como está la tabla. Luego cambia un destino o una pantalla, pulsa «Descargar al cajero» y repite. Reto: haz que el botón «Retiro rápido 40» no pregunte por el recibo. ¿Qué cambiarías?
>
> Columna «Cambios»: elige a dónde salta cada tecla o qué pantalla se muestra. Nada llega al cajero hasta que pulses «Descargar al cajero».
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-lab-1

Además de las órdenes de descarga, el host recibe del cajero dos clases de mensajes: los **mensajes de estado solicitados** (*solicited status*, la respuesta a una orden del host: «listo», «falló») y los **no solicitados** (*unsolicited status*, el aviso que el cajero manda por su cuenta: «casete casi vacío», «puerta abierta»). El [capítulo 8](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html) vive de estos segundos.

### Práctica (en la terminal): Lee una máquina de estados de una tabla

Vas a escribir un cajero en miniatura que no sabe nada de retiros: solo sigue la tabla. En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca05_estados.py`:

```
# Un cajero que solo obedece una tabla de estados (simplificado).
TABLA = {
    "000": ("A", "Inserte su tarjeta", {"tarjeta": "001"}),
    "001": ("B", "Ingrese su PIN", {"pin": "002"}),
    "002": ("E", "Elija operación: [r]etiro [c]onsulta", {"r": "003", "c": "004"}),
    "003": ("F", "Monto:", {"monto": "004"}),
    "004": ("I", "Procesando...", {"ok": "005", "no": "005"}),
    "005": ("J", "Retire su tarjeta", {}),
}

def recorrer(entradas, tabla=TABLA):
    estado = "000"
    cola = list(entradas)
    for _ in range(12):                      # corta si la tabla hace un bucle
        tipo, pantalla, saltos = tabla[estado]
        print(f"  estado {estado} {tipo}  {pantalla}")
        if not saltos:
            return
        clave = next(iter(saltos)) if len(saltos) == 1 else (cola.pop(0) if cola else None)
        if tipo == "I":
            clave = "ok"
        if clave not in saltos:
            print(f"  (no hay salida para {clave!r}: el cajero vuelve al inicio)")
            return
        estado = saltos[clave]
    print("  ¡la tabla tiene un bucle!")

print("Retiro con la tabla original")
recorrer(["r"])
nueva = dict(TABLA)
nueva["002"] = ("E", "Elija: [r]etiro [c]onsulta [q] rápido 40", {"r": "003", "c": "004", "q": "004"})
print("\nCon un botón de retiro rápido")
recorrer(["q"], nueva)
```

Ejecútalo:

```
python ca05_estados.py
```

1. Cambia el destino de `r` en el estado `002` para que vaya directo a `004` y mira qué pantalla desaparece.
2. Haz que el estado `001`, al recibir el PIN, vuelva a `000` (cambia su salto a `{"pin": "000"}`) y mira qué pasa.

**Qué observar:** el programa nunca menciona la palabra «retiro» en su lógica: todo está en la tabla. Cambiar la tabla cambia lo que vive el cliente sin cambiar el programa, y una tabla mal armada puede dejar un bucle.

## La aplicación multimarca y la del fabricante

Un banco con varias marcas de cajeros quiere **una sola aplicación**. Banco Ejemplo tiene 220: **88 de Metalcaja** (incluido el 147) y **132 de Cofre Digital**. Si cada marca tuviera su programa, cada cambio se haría dos veces y la clienta vería pantallas distintas según la máquina.

La **aplicación multimarca** (*multivendor application*) es la que corre en cajeros de varios fabricantes porque no habla con los aparatos directamente: habla con **XFS** (*eXtensions for Financial Services*, extensiones para servicios financieros, la capa estándar del [capítulo 4](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html)), y cada fabricante pone sus proveedores de servicio debajo. La **aplicación del fabricante** (o nativa) es la que el fabricante entrega con sus máquinas y suele aprovechar al máximo sus funciones.

|  | Aplicación del fabricante | Aplicación multimarca |
|---|---|---|
| Cajeros que cubre | los de esa marca | los de varias marcas |
| Funciones especiales del aparato | disponibles de inmediato | dependen de lo que exponga XFS |
| Pantallas para el cliente | las suyas | iguales en todo el parque |
| Dependencia | de un solo fabricante | del proveedor del *software* multimarca |

En la práctica hay una tercera pieza: el **software de protocolo**. La aplicación del 147 habla **NDC** hacia el host y **XFS 3.x** hacia los aparatos. El MX-500 también trae **XFS4IoT**, la generación que ofrece los aparatos como servicios por **WebSocket** (un canal permanente sobre la web), pero el banco todavía no la usa.

> **En la práctica.** Antes de comprar un cajero nuevo, pregunta si la aplicación multimarca **ya está certificada** con ese modelo y qué funciones quedan sin exponer. «Compatible con XFS» no significa que todo funcione: hay que probar cada dispositivo, como hicieron el equipo de cajeros y Gerónimo Chacín el viernes 2.

## Personalización: idiomas, pantallas, publicidad y accesibilidad para personas ciegas

Como las pantallas viajan desde el centro, personalizar es sobre todo **cargar tablas distintas**. Se puede:

- **Cambiar el idioma:** una familia de pantallas por idioma, y el estado correspondiente salta a la familia elegida (por ejemplo, desde una tecla en la bienvenida o desde la preferencia guardada de la clienta).
- **Publicidad:** pantallas de reposo, avisos en el comprobante o una oferta mientras el host contesta. La regla sana: **nunca antes de que el cliente sepa que su operación terminó** y sin estorbar el retiro de la tarjeta o el efectivo.
- **Montos sugeridos:** los botones de retiro rápido según la hora, el lugar o la cuenta.
- **Límites que se anuncian:** si el cajero cobra un recargo a tarjetas de otros bancos (en Banco Ejemplo, **2,50**), debe avisarlo y dejar cancelar antes de cobrar.

La **accesibilidad** merece su propia atención. El 147 tiene una **toma de audífonos** para personas ciegas o con baja visión: al conectar un audífono, la aplicación entra en un modo que **lee en voz alta** las pantallas, guía las teclas y protege la privacidad al no sonar en el altavoz del pasillo. Las teclas numéricas traen una marca táctil en el 5 para ubicarse, y la pantalla puede ofrecer alto contraste y letra grande. En Estados Unidos, por ejemplo, la norma de accesibilidad de 2010 exige salida de voz en los cajeros.

La trampa habitual: el modo de voz se prueba el primer día y nunca más. Cada cambio de pantallas debe probar **también** la versión hablada, porque una pantalla nueva sin guion de voz deja a una persona sola frente a una máquina muda.

## El sistema operativo y su ciclo de vida: actualizaciones, parches y el fin de soporte

Debajo de la aplicación hay una computadora con sistema operativo, muchas veces **Windows**. Esa computadora necesita **parches** (*patches*, correcciones de seguridad) igual que la de la oficina, con una diferencia: vive en un pasillo, rodeada de efectivo.

Todo sistema tiene un **ciclo de vida** (*lifecycle*): una fecha hasta la que el fabricante publica correcciones. Después de esa fecha, las vulnerabilidades nuevas quedan abiertas. Estas son las fechas publicadas por Microsoft Learn para las dos versiones del parque:

| Versión | Fin del soporte estándar | Fin del soporte extendido | En el parque (julio de 2027) |
|---|---|---|---|
| Windows 10 IoT Enterprise **LTSC 2021** | 12-1-2027 | **13-1-2032** | 148 cajeros |
| Windows 10 Enterprise **LTSB 2016** | 12-10-2021 | **13-10-2026** | 72 cajeros |

**LTSC** (*Long-Term Servicing Channel*, canal de servicio a largo plazo) y **LTSB** (*Long-Term Servicing Branch*, el nombre anterior) son versiones pensadas para equipos que no deben cambiar cada año: cajeros, equipos médicos, cajas registradoras. La edición **IoT** (*Internet of Things*, internet de las cosas) es la de aparatos dedicados y en este caso tiene soporte más largo que la edición Enterprise del mismo año. (El Windows 10 común dejó de tener soporte el 14-10-2025.)

*Diagrama: **Dos relojes distintos.** La barra de LTSB 2016 terminó el 13-10-2026 y después solo quedan las actualizaciones de seguridad extendidas de pago. La de LTSC 2021 IoT llega hasta 2032. La línea vertical marca julio de 2027.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-5))

Microsoft vende además **ESU** (*Extended Security Updates*, actualizaciones de seguridad extendidas): hasta tres años más de correcciones de seguridad para LTSB 2016, pagadas, sin mejoras ni soporte técnico. Banco Ejemplo, en este curso, **no las contrató**. Por eso el 4 de julio los 72 cajeros llevan casi nueve meses sin soporte: seguir recibiendo parches exige pagar ESU, y sin ese contrato no les llegan. El plan es **migrarlos antes del 31-12-2027**.

Eleonora pregunta lo que importa: «¿Se cae algo si no lo hago?». Zulay responde: «No se cae. Ese es el problema: sigue funcionando y nadie lo nota, hasta que alguien aprovecha una falla que en esos cajeros nadie corrigió». Mientras tanto, a esos cajeros se les suman capas: **lista blanca de programas** (solo corre lo autorizado), puertos **USB** (*Universal Serial Bus*, bus serie universal, donde se conectan memorias y otros aparatos) bloqueados, disco cifrado, red segmentada y puertas vigiladas. Reducen el riesgo, pero no reemplazan el parche. La defensa contra los ataques lógicos es el tema del [capítulo 11](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html).

Mueve las fechas y el ritmo, y mira cuántos cajeros quedan expuestos cada mes.

> **Laboratorio interactivo: Fin de soporte**
>
> Los 72 cajeros con LTSB 2016. Mueve el mes en que vence su soporte, el mes en que empiezas a migrar y cuántos cajeros migras al mes; puedes contratar ESU. Antes de mover el ritmo, anota una apuesta: ¿cuántos por mes, como mínimo, para terminar antes del 31-12-2027 si empiezas en agosto?
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-lab-2

### Práctica (en el navegador): Busca las fechas de fin de soporte en la fuente oficial

No confíes en una tabla copiada (ni en la de este capítulo): búscalas.

1. Abre la página de [ciclo de vida de Windows 10 2016 LTSB](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-2016-ltsb) en Microsoft Learn y anota la fecha de soporte extendido y las filas de ESU.
2. Abre la de [Windows 10 IoT Enterprise LTSC 2021](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-iot-enterprise-ltsc-2021) y haz lo mismo.
3. Calcula cuántos meses faltan, desde hoy, para cada una.

**Qué observar:** la tabla puede mostrar 14 (conversión desde la hora del Pacífico); el último día es el 13, como en la lista de versiones. Lo mismo pasa con el fin estándar de LTSB 2016: puede verse como 13-10-2021 y el último día es el 12. Además, el mismo nombre comercial («Windows 10») tiene fechas muy distintas según la edición; y la versión del capítulo puede haber quedado vieja: por eso se revisa la fuente antes de decidir.

## La distribución de *software* a cientos de cajeros sin visitarlos

Cambiar una pantalla es cargar una tabla. Actualizar el programa, los proveedores XFS o el sistema es otra cosa: hay que **distribuir archivos grandes** a 220 equipos, instalarlos y confirmar que arrancan. Visitar 220 cajeros para eso sería caro y lento, así que se usa un **sistema de distribución de software** (*software distribution*), a veces parte de la herramienta de gestión del parque.

Las reglas de un despliegue sano, con las cifras de ejemplo de Banco Ejemplo:

1. **Laboratorio primero:** un cajero de pruebas de cada marca.
2. **Piloto:** dos cajeros reales en lugares con técnico cerca.
3. **Olas** (*waves*): 10, después grupos de 30 a 40, de noche y fuera de horas punta.
4. **Paquete firmado:** el cajero verifica la **firma digital** (un sello que prueba de quién viene y que no cambió) antes de instalar.
5. **Ventana y reinicio:** se instala cuando no atiende a nadie y queda en servicio antes de la mañana.
6. **Vuelta atrás** (*rollback*): si no arranca o no reporta, vuelve a la versión anterior sola.
7. **Inventario:** saber, cajero por cajero, qué versión tiene. Sin inventario no hay despliegue ni respuesta a incidentes.

*Diagrama: **Un despliegue en olas.** Cada ola solo avanza si la anterior reportó bien; si falla, se detiene todo y el cajero afectado vuelve a la versión anterior.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-6))

El enlace importa. Un paquete de 1 500 MB sobre fibra a 50 Mbit/s tarda unos 4 minutos; sobre los datos móviles de respaldo de Móvil Ejemplo a 4 Mbit/s (cifra supuesta), 50 minutos. Por eso las olas se planifican con el enlace principal y no se lanzan sobre el respaldo.

> **Un caso real.** Las guías públicas de gestión de parches, como la del **NIST** (*National Institute of Standards and Technology*, instituto de normas de Estados Unidos), insisten en lo mismo: inventario, prioridad por riesgo, despliegue por fases y comprobación. Para un parque de cajeros la lección es práctica: un despliegue sin piloto ni vuelta atrás puede dejar fuera de servicio a todos a la vez, justo lo que el parche quería evitar.

**Lo que te llevas:** En el cajero clásico la inteligencia está en el centro: el *host* dice qué pantalla mostrar y la máquina obedece.

### Pruébate

- **¿Dónde está la lógica en un cajero manejado desde el centro?**
  Respuesta: En el host, que carga las tablas de estados, pantallas y parámetros; el cajero muestra, recoge y obedece.
- **¿Qué letra tiene el estado que envía la solicitud al host?**
  Respuesta: I, la solicitud de transacción.
- **¿Qué permite que una sola aplicación corra en cajeros de dos marcas?**
  Respuesta: Que hable con los aparatos a través de XFS y cada fabricante aporte sus proveedores de servicio.
- **¿Qué significa que un sistema esté sin soporte?**
  Respuesta: Que ya no recibe correcciones de seguridad (salvo ESU de pago): las fallas nuevas quedan abiertas aunque el equipo funcione.
- **¿Por qué se despliega en olas?**
  Respuesta: Para que un error afecte a pocos cajeros y se pueda detener y revertir antes de llegar a todos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **certificado digital** y quién garantiza de quién es la clave con la que se comprueba la firma de un paquete?
   Pista: busca «code signing certificate».
2. ¿Qué es una **imagen** de disco (*golden image*) y por qué se usa para reinstalar muchos equipos iguales?
   Pista: busca «golden image deployment».
3. ¿Qué protege el **cifrado de disco completo** (*full disk encryption*) y qué deja sin proteger en un equipo encendido?
   Pista: busca «full disk encryption threat model».
4. ¿Por qué un puerto USB al alcance de la mano es un riesgo en un equipo sin vigilancia?
   Pista: busca «USB autorun risk kiosk».
5. ¿Qué es una **red segmentada** y cómo impide que un equipo comprometido alcance a los demás?
   Pista: busca «network segmentation VLAN firewall».

### Para saber más

- [Ciclo de vida de Windows 10 2016 LTSB (Microsoft Learn, en inglés)](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-2016-ltsb) · referencia
- [Ciclo de vida de Windows 10 IoT Enterprise LTSC 2021 (Microsoft Learn, en inglés)](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-iot-enterprise-ltsc-2021) · referencia
- [NIST SP 800-40: planificación de la gestión de parches (en inglés)](https://csrc.nist.gov/pubs/sp/800/40/r4/final) · guía
- [Normas de accesibilidad ADA 2010, sección 707: cajeros automáticos (en inglés)](https://www.ada.gov/law-and-regs/design-standards/2010-stds/) · norma
- [XFS4IoT en GitHub (en inglés)](https://github.com/XFS4IoT/) · especificación

---

# El retiro paso a paso: de la tarjeta a los billetes

*Viernes, 17:20. Patricia retira 200 en el cajero del centro comercial. En menos de un minuto la tarjeta se lee, el PIN se cifra, el banco decide, siete billetes se cuentan y todo queda escrito. Aquí se sigue segundo a segundo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html.

Viernes 9 de julio de 2027, 17:20. **Patricia Rojas** para en el vestíbulo del Centro Comercial Los Apamates, junto a la feria de comida, y saca su débito **··2208**. Quiere **200,00**. Introduce la tarjeta en el cajero **BEJ00147**, teclea su clave, elige «retiro» y el monto. Salen la tarjeta, **2 billetes de 50 y 5 de 20**, y el comprobante. Ella guarda todo y se va.

Visto desde fuera fueron unos segundos. Visto desde dentro, hubo una conversación con el chip, un **PIN** (*Personal Identification Number*, número de identificación personal) que nunca salió en claro, una pregunta que viajó hasta el banco y volvió, un mecanismo que contó siete billetes y un registro de cada paso. La regla que gobierna todo es sencilla: **o sale el dinero y se debita la cuenta, o no pasa ninguna de las dos cosas**.

> **Imagínalo así.** Es como entregar un paquete con firma. Primero se comprueba quién lo recibe, después se anota en la planilla que va a salir, se entrega, y se confirma que la persona se lo llevó. Si algo falla en el medio, se tacha la anotación. Y si nadie puede decir si se entregó, no se inventa la respuesta: se revisa la planilla y el depósito.

*Diagrama: **El retiro de 200 de punta a punta.** Las columnas son quienes intervienen; el tiempo baja. El **host de cajeros** (*ATM host*) es el sistema central que atiende a los cajeros y el **switch**, el programa que envía cada operación a quien debe decidirla. Las flechas continuas son preguntas u órdenes y las punteadas, respuestas. El dinero no sale hasta que la respuesta vuelve desde el banco.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html#06-diagrama-1))

## Leer la tarjeta: chip, banda o sin contacto

El 147 tiene un **lector motorizado** (*motorized card reader*): traga la tarjeta, la sostiene mientras dura la operación y la devuelve. Además tiene un lector **sin contacto** (*contactless*), de esos donde basta acercar la tarjeta o el teléfono. Hay tres caminos:

- **Chip:** el cajero y el chip mantienen un **diálogo EMV** (la norma de Europay, Mastercard y Visa): se elige la aplicación por su **AID** (*Application Identifier*, identificador de la aplicación), se leen datos, y la tarjeta firma la operación con un **criptograma**, un sello calculado con su clave que no se puede copiar.
- **Banda magnética** (*magnetic stripe*): la información es fija, así que copiarla es fácil ([capítulo 10](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html)). Se usa de respaldo si el chip falla, y el banco decide si la acepta.
- **Sin contacto:** el diálogo es el mismo en versión corta; la tarjeta no entra al cajero, así que no hay nada que pueda quedar trabado.

Patricia **inserta** su débito: es el camino **chip**. El AID es `A0000000031010`, la aplicación de Visa como ejemplo público. El diálogo orden por orden, con las verificaciones del chip y el voto entre tarjeta, terminal y emisor, se explica en [Puntos de venta, cap. 7](https://aaramirez.github.io/puntos-de-venta/07-el-dialogo-emv.html). Lo que importa aquí es que un cajero **siempre pregunta al emisor en línea**: nunca entrega efectivo sin conexión.

*Diagrama: **Cómo se decide la lectura.** El cajero prefiere el chip; si no puede usarlo, el banco decide si acepta la banda o rechaza.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html#06-diagrama-2))

Además, cuando el emisor comprueba ese PIN en línea y aprueba la operación, se ponen en cero los contadores de compras sin contacto de la tarjeta: es lo que permitirá a Patricia pagar sin clave al día siguiente ([Puntos de venta, cap. 8](https://aaramirez.github.io/puntos-de-venta/08-sin-contacto.html)).

## El PIN en el teclado cifrado y el bloque que viaja

El PIN no lo teclea Patricia en la computadora del cajero, sino en el **EPP** (*Encrypting PIN Pad*, teclado cifrador del PIN): una pieza blindada que **cifra la clave antes de entregarla**. Si alguien intenta abrirla, borra sus claves.

Del teclado sale un **bloque de PIN** (*PIN block*): la clave mezclada con parte del número de tarjeta y cifrada, según la norma **ISO 9564**. La computadora solo ve ese bloque, igual que la red. En el host se **traduce** a la clave del siguiente tramo dentro de un **HSM** (*Hardware Security Module*, módulo de seguridad de hardware), y solo se comprueba en el lado del emisor, sin que nadie lo vea en claro.

*Diagrama: **Quién ve qué del PIN.** La clave existe en claro solo dentro del EPP. Los tramos siguientes la llevan cifrada y cada HSM la traduce o la verifica sin mostrarla.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html#06-diagrama-3))

El cómo de las claves, el bloque y el HSM es de [Cómo funciona un banco, cap. 21](https://aaramirez.github.io/banca/21-criptografia-bancaria.html). Aquí alcanza con esto: **ni el personal del banco ni el cajero conocen el PIN de Patricia**.

## El mensaje al *host* de cajeros y la autorización del emisor

Con el PIN tecleado y el monto elegido, el cajero manda la **solicitud de transacción** (*transaction request*) al host, por el protocolo **NDC** (*NCR Direct Connect*, conexión directa de NCR) que se explica en el [capítulo 5](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html). Lleva, simplificado: el identificador del cajero, los datos leídos de la tarjeta, el código de la operación (las teclas que eligió), el monto, el bloque de PIN y los datos del chip. El chip firmó con un **ARQC** (*Authorisation Request Cryptogram*, criptograma de solicitud de autorización) y el contador de la tarjeta (**ATC**, *Application Transaction Counter*) marca `0147`.

El host convierte eso en un mensaje **ISO 8583**, el idioma de las transacciones con tarjeta ([Cómo funciona un banco, cap. 13](https://aaramirez.github.io/banca/13-iso-8583.html)): un `0200` (pedido financiero) que viaja al *switch*. Como la tarjeta es del mismo banco (es **on-us**, «de la casa»), el *switch* la manda a **Procesadora Ejemplo**, que pregunta al motor antifraude y al sistema central de cuentas (el *core*), donde anota el débito en el **memo** (*memo posting*, el registro provisional de lo que ya salió). La respuesta es un `0210`.

| Campo | Qué es | En el retiro de Patricia |
|---|---|---|
| 0 | tipo de mensaje | `0200` |
| 2 | número de tarjeta | `4555 01•• •••• 2208` |
| 3 | código de proceso (*processing code*) | `011000`: retiro (`01`) desde la cuenta de ahorro (`10`) |
| 4 y 49 | monto y moneda | `000000020000` y `840` |
| 7 | fecha y hora de transmisión, universal | `0709212027`: 21:20:27, las 17:20:27 locales |
| 11 y 37 | **STAN** (*System Trace Audit Number*, número de traza) y **RRN** (*Retrieval Reference Number*, referencia de recuperación) | `004718` y `719021004718` |
| 18 | categoría del comercio | `6011`: entrega automática de efectivo |
| 22 | cómo se leyó la tarjeta | `051`: chip con PIN |
| 41 | identificador del terminal | `BEJ00147` |
| 43 | nombre y lugar | `CC LOS APAMATES PB` |
| 52 y 55 | bloque de PIN y datos del chip | cifrado · `ATC 0147`, ARQC |

La referencia del curso arma el RRN así: último dígito del año (`7`), día del año (`190`, el 9 de julio), hora universal (`21`) y STAN (`004718`).

El emisor comprueba tarjeta, PIN, criptograma, límites (el límite de retiro diario de la débito estándar es **500**, y el de una operación, 300), fraude y saldo, y responde `00` con la autorización **742906**. Cómo decide, pregunta por pregunta, está en [Procesadores de tarjetas, cap. 7](https://aaramirez.github.io/procesadores-de-tarjetas/07-la-autorizacion-paso-a-paso.html); el viaje por el *switch* y sus relojes, en [Switch transaccional, cap. 3](https://aaramirez.github.io/switch-transaccional/03-tiempos-y-reversos.html).

La **orden de respuesta** (*transaction reply command*) del host al cajero no dice solo «sí»: dice **a qué estado ir**, **cuántos billetes sacar de cada casete**, qué pantalla mostrar, qué imprimir, y si devolver o retener la tarjeta. La respuesta lleva además el **ARPC** (*Authorisation Response Cryptogram*, criptograma de respuesta de autorización), con el que el chip comprueba que contestó su emisor.

Antes de seguir con lo que pasa dentro del dispensador, recorre el retiro completo.

> **Laboratorio interactivo: Retiro completo**
>
> Inserta la tarjeta, teclea un PIN (el de prueba es 2468), pide un monto y sigue cada paso. A la derecha verás el estado del cajero, los mensajes con el host, los campos ISO 8583 y las líneas del diario. Antes de pedir el dinero, apuesta cuántos billetes de cada valor saldrán si pides 300.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html#06-lab-1

## Dispensar, presentar y retraer: el cliente que no toma los billetes

La mezcla de billetes la decide el host con lo que hay en cada casete. Los del 147 guardan billetes de 10 (C1), 20 (C2 y C3) y 50 (C4). En este curso la regla es que los de 50 entran a partir de 200, uno por cada 100 del monto, y el resto va en 20 (y en 10 si sobra). Para 200 son **2 de 50 del C4 y 5 de 20 del C2**.

Entregar billetes es una cadena de pasos físicos, con sensores en cada uno:

1. **Recoger** (*pick*): el dispensador saca billete por billete del casete.
2. **Comprobar:** un sensor mide el grosor; si salen dos pegados (**doble**, *double*), van al casete de rechazo C5.
3. **Apilar** los billetes buenos en una pila.
4. **Presentar** (*present*): el obturador se abre y ofrece el fajo.
5. **Confirmar** que el cliente lo tomó.
6. Si no lo toma en **30 segundos** (con pitidos de aviso), **retraer** (*retract*): el fajo vuelve adentro y va al C5.

*Diagrama: **El recorrido de los billetes.** Cada caja es un estado del dispensador y cada flecha, lo que dice un sensor. Un atasco o una pila que no se tomó no llevan al mismo lugar.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html#06-diagrama-4))

Antes de los billetes sale la **tarjeta**: la regla habitual es que el cliente retire primero la tarjeta y después el efectivo, porque quien se va con el dinero en la mano olvida el plástico. Si no la toma en el plazo, el lector la retiene.

El cajero del 147 es **reciclador** y tiene un lector de billetes. En este curso, cuando retrae un fajo lo cuenta al pasarlo al C5. Eso permite decir si volvieron todos.

## El reverso cuando el cajero no pudo entregar

Si la cuenta ya quedó debitada y el dinero no salió, hay que **deshacer**. El mensaje es el **reverso** (*reversal*), que en ISO 8583 es un `0400` (pedido) o un `0420` (**aviso**, *advice*: comunica un hecho consumado, sin pedir permiso), con su acuse `0410` o `0430`.

Antes de ver la regla, provoca las fallas y apuesta qué pasa con la cuenta.

> **Laboratorio interactivo: Falla a mitad**
>
> Elige qué se rompe, predice si la cuenta quedará debitada y si habrá reverso, y después ejecuta. Mira el reverso, la retracción y lo que queda escrito en el diario.
>
> Patricia pide 200. El banco autoriza y la cuenta queda debitada. Entonces algo falla. Predice antes de ejecutar.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html#06-lab-2

| Qué pasó | ¿Reverso automático? | Por qué |
|---|---|---|
| El banco rechazó (por ejemplo, fondos insuficientes) | No | no hubo débito |
| No llegó respuesta antes de que venza el plazo | Sí, total | el cajero no entrega; no se sabe si se debitó, y deshacer lo que no ocurrió no hace daño |
| El dispensador falló antes de presentar y **contó que no salió nada** | Sí, total | se sabe que no hubo entrega |
| Salió una parte conocida | Sí, parcial | se corrige al monto entregado (campo 95, montos de reemplazo) |
| La clienta no tomó el fajo y el 147 contó que volvió completo | Sí, total | se sabe que no se lo llevó |
| Volvió incompleto, o el sensor no puede decir cuántos salieron | **No** | queda **en duda**: lo resuelven los contadores, el diario y el cuadre |

La última fila es la más delicada: si el cajero reversara sin estar seguro, un cliente podría quedarse con parte del fajo y recibir el débito devuelto entero. Por eso los bancos prefieren **dejarlo en duda** y revisarlo con los billetes en la mano (el [capítulo 8](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html) y el [capítulo 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html) siguen un caso así). Esto precisa el resumen de [Cómo funciona un banco, cap. 14](https://aaramirez.github.io/banca/14-cajeros-automaticos.html), donde ante un atasco el centro «reversa la operación»: es así cuando el cajero sabe con seguridad cuánto salió.

*Diagrama: **Un reverso que insiste.** El host no recibe el acuse, reintenta cada 30 segundos hasta 5 veces y, si nunca llega, la operación queda en duda para el cuadre.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html#06-diagrama-5))

El plazo de los reintentos lo fija el [*switch* de Banco Ejemplo](https://aaramirez.github.io/switch-transaccional/03-tiempos-y-reversos.html). En el 147, el cajero espera la respuesta del host hasta **30 segundos**: cada reloj de afuera debe ser más largo que el de adentro.

### Práctica (en la terminal): Simula un retiro con fallas

Vas a escribir las reglas de la tabla anterior en un programa pequeño. En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca06_retiro.py`:

```
# Qué hace el host cuando un retiro no termina limpio (simplificado).
MONTO = 20000                      # en centavos

def cerrar(entregado, seguro=True, acuses_que_fallan=0):
    """entregado: centavos que el cajero sabe que salieron."""
    if not seguro:
        return "en duda: no se reversa; se resuelve en el cuadre", MONTO
    if entregado == MONTO:
        return "completado", MONTO
    falta = MONTO - entregado
    for intento in range(6):       # primer envío y 5 reintentos, cada 30 s
        if intento >= acuses_que_fallan:
            tipo = "total" if entregado == 0 else "parcial"
            return f"reverso {tipo} 0420 confirmado a los {30 * intento} s", MONTO - falta
        print(f"    t+{30 * intento:>3} s  0420 sin acuse")
    return "en duda: 5 reintentos sin acuse", MONTO

casos = [("Entrega completa", MONTO, True, 0),
         ("Falla antes de presentar, no salió nada", 0, True, 0),
         ("Salió una parte conocida (150,00)", 15000, True, 0),
         ("No se sabe cuánto salió", 0, False, 0),
         ("Falla y el enlace cae al reversar", 0, True, 9)]

for nombre, entregado, seguro, fallas in casos:
    print(nombre)
    estado, debito = cerrar(entregado, seguro, fallas)
    print(f"  {estado}\n  la cuenta queda debitada en {debito / 100:.2f}")
```

Ejecútalo:

```
python ca06_retiro.py
```

1. Cambia el último caso a `3` fallas y mira cuántos segundos tarda el reverso en entrar.
2. Agrega un caso de «retracción incompleta» y decide con qué parámetros va.

**Qué observar:** la palabra importante es `seguro`: sin certeza de cuánto salió, el programa no toca la cuenta aunque sea tentador devolver todo. Y un reverso que no recibe acuse no desaparece: termina en duda.

## El diario electrónico: la evidencia de cada operación

El **diario electrónico** (*electronic journal*, el antiguo rollo de papel pasado a archivo) es la bitácora del cajero: una línea por hecho, con hora. No guarda el PIN ni el número completo de la tarjeta. Así quedó el retiro de Patricia (formato simplificado):

```
2027-07-09 17:20:02  BEJ00147  TARJETA INSERTADA ····2208 (chip)
2027-07-09 17:20:04  APLICACION A0000000031010
2027-07-09 17:20:15  PIN INGRESADO (cifrado en el EPP)
2027-07-09 17:20:24  RETIRO AHORRO 200,00 SOLICITADO
2027-07-09 17:20:27  SOLICITUD ENVIADA  ATC 0147
2027-07-09 17:20:29  RESPUESTA 00  AUT 742906  STAN 004718  RRN 719021004718
2027-07-09 17:20:31  DISPENSA C4 2x50  C2 5x20  RECHAZADOS 0
2027-07-09 17:20:35  TARJETA DEVUELTA
2027-07-09 17:20:38  TARJETA TOMADA
2027-07-09 17:20:40  EFECTIVO PRESENTADO 7 BILLETES
2027-07-09 17:20:44  EFECTIVO TOMADO
2027-07-09 17:20:46  COMPROBANTE IMPRESO
2027-07-09 17:20:47  OPERACION TERMINADA
```

El diario se compara con los **contadores** del cajero (cuántos billetes quedan y cuántos se movieron) y, si hace falta, con el video. Para que sirva de evidencia tiene que estar **completo, con la hora correcta** y protegido contra cambios; muchos bancos lo envían al centro apenas se escribe, para que dañar el cajero no borre la historia.

### Práctica (en la terminal): Un diario que detecta cambios

Un diario en el que se puede editar una línea no prueba nada. Con la biblioteca estándar de Python vas a encadenar las líneas con un **hash** (una huella corta que cambia si el texto cambia): cada huella incluye la anterior. En la carpeta `cajeros-automaticos`, con el entorno activado, guarda esto como `ca06_diario.py`:

```
# Un diario encadenado: si alguien cambia una línea, se nota.
import hashlib

LINEAS = ["17:20:02 TARJETA INSERTADA 2208",
          "17:20:29 RESPUESTA 00 AUT 742906",
          "17:20:31 DISPENSA C4 2x50 C2 5x20",
          "17:20:44 EFECTIVO TOMADO",
          "17:20:47 OPERACION TERMINADA"]

def encadenar(lineas):
    anterior, salida = "0" * 12, []
    for linea in lineas:
        anterior = hashlib.sha256((anterior + linea).encode()).hexdigest()[:12]
        salida.append((linea, anterior))
    return salida

def verificar(diario):
    anterior = "0" * 12
    for n, (linea, huella) in enumerate(diario, 1):
        calculada = hashlib.sha256((anterior + linea).encode()).hexdigest()[:12]
        if calculada != huella:
            return f"ALTERADA en la línea {n}: {linea}"
        anterior = huella
    return "cadena intacta"

diario = encadenar(LINEAS)
for linea, huella in diario:
    print(huella, linea)
print(verificar(diario))

falso = list(diario)
falso[2] = ("17:20:31 DISPENSA C4 1x50 C2 5x20", falso[2][1])
print(verificar(falso))
```

```
python ca06_diario.py
```

1. Añade al final del programa las líneas `copia = list(diario)`, `del copia[3]` y `print(verificar(copia))` (borran la línea 4 de una copia del diario intacto) y vuelve a ejecutar.
2. Piensa qué pasaría si un intruso pudiera recalcular todas las huellas.

**Qué observar:** cambiar o quitar una línea rompe la cadena desde ese punto. Pero quien controle el equipo puede rehacer la cadena entera: por eso, además, el diario se envía fuera del cajero.

## Retiro sin tarjeta: código en la app o QR en la pantalla

Se puede sacar dinero sin plástico (*cardless withdrawal*). La idea es que la **app del banco**, donde el cliente ya se identificó, autorice el retiro:

- **Código:** en la app se pide el monto y sale un código de un solo uso (por ejemplo, de 8 dígitos, válido 15 minutos). En el cajero se elige «retiro sin tarjeta» y se teclea.
- **QR** (*Quick Response*, respuesta rápida: el cuadrado de puntos que lee una cámara): el cajero muestra un QR de una sola operación; el cliente lo escanea con la app, confirma el monto y la huella o el rostro, y el cajero entrega.

*Diagrama: **Retiro con QR.** El cajero pide un código de sesión, la app lo autoriza y el host da la orden de entregar. La tarjeta no interviene; las reglas de reverso y diario son las mismas.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html#06-diagrama-6))

Lo que se gana es que no hay banda que copiar ni plástico que robar. Lo que se abre son otros riesgos: alguien puede **convencer** al cliente de que le dicte el código, o pegar un QR falso sobre la pantalla. Se reducen con códigos de un solo uso, de vida corta, atados a un cajero y a un monto, y con una confirmación que muestre el lugar. Cómo se identifica al cliente en la app es tema de [Banca digital, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html).

> **Un caso real.** La **EAST** (*European Association for Secure Transactions*, asociación europea para transacciones seguras), que publica estadísticas de delitos contra cajeros, incluye entre ellos el **fraude de reverso de transacción** (*transaction reversal fraud*): el delincuente provoca que el cajero crea que no entregó, para que el banco devuelva el débito, y se queda con el dinero. La lección para este capítulo: un reverso automático es una promesa de que se sabe qué pasó; cuando no se sabe, el caso va a revisión.

> **En la práctica.** Ante un reclamo, pide la hora aproximada, el monto y el lugar, y busca la operación por **RRN** o **STAN** antes de revisar nada más. Con el diario a la vista, la pregunta útil es «¿qué dicen los sensores después de la respuesta?»: presentado y tomado, retraído o incierto. Lo que el cliente recuerda no basta, y lo que la cuenta muestra tampoco.

**Lo que te llevas:** Un retiro solo termina bien si el dinero salió y la cuenta se debitó, o si no pasó ninguna de las dos: el reverso y el diario cuidan esa regla.

### Pruébate

- **¿Dónde está en claro el PIN de Patricia?**
  Respuesta: Solo dentro del EPP, antes de cifrarse; después viaja como bloque cifrado y lo verifica el emisor.
- **¿Qué quiere decir `011000` en el campo 3?**
  Respuesta: Retiro de efectivo (`01`) desde una cuenta de ahorro (`10`).
- **¿Qué decide la orden de respuesta además de «aprobado»?**
  Respuesta: El estado siguiente, los billetes de cada casete, la pantalla, lo que se imprime y qué hacer con la tarjeta.
- **¿Por qué no se reversa cuando el conteo es incierto?**
  Respuesta: Porque no se sabe cuánto salió; devolver todo podría regalar dinero. Se resuelve en el cuadre.
- **¿Qué pasa si el fajo no se toma?**
  Respuesta: Tras el plazo de 30 segundos el cajero lo retrae al C5; en el 147 lo cuenta y, si volvió completo, se reversa.
- **¿Por qué el diario se envía fuera del cajero?**
  Respuesta: Para que un daño o una manipulación del equipo no borre la evidencia.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **campo** y un **mapa de bits** en un mensaje ISO 8583?
   Pista: lee el capítulo de ISO 8583 de «Cómo funciona un banco».
2. ¿Qué es la **categoría de comercio** (MCC, *Merchant Category Code*) y para qué la usan los bancos?
   Pista: busca «merchant category code 6011».
3. ¿Cómo se mantiene igual la hora de un cajero y la de los sistemas del banco, para que el diario sirva de evidencia?
   Pista: busca «NTP network time protocol».
4. ¿Qué significa **atomicidad** en una transacción y por qué se compara con «o las dos o ninguna»?
   Pista: busca «atomicidad ACID».
5. ¿Qué **formatos de bloque de PIN** define ISO 9564 y por qué hay un formato más nuevo, el 4?
   Pista: busca «ISO 9564 PIN block format 4».

### Para saber más

- [ISO 8583, resumen en Wikipedia (en inglés)](https://en.wikipedia.org/wiki/ISO_8583) · introducción
- [EMVCo: la tecnología del chip de contacto (en inglés)](https://www.emvco.com/emv-technologies/emv-contact-chip/) · introducción
- [PCI SSC: seguridad de dispositivos de ingreso de PIN, PTS POI (en inglés)](https://www.pcisecuritystandards.org/standards/pts-poi/) · norma
- [PCI SSC: PIN Security (en inglés)](https://www.pcisecuritystandards.org/standards/pin-security/) · norma
- [European Association for Secure Transactions (en inglés)](https://www.association-secure-transactions.eu/) · lectura

---

# La red de cajeros: retirar en el cajero de cualquier banco

*Sábado, 13:15. Un cliente de otro banco mete su tarjeta en el cajero de Los Apamates y sale con 60 dólares. Para que eso ocurra, su pregunta cruza tres organizaciones y el dinero se reparte dos días después.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html.

Sábado 10 de julio de 2027, 13:15. **Ovidio Tovar**, cliente de **Banco Austral**, está almorzando en la feria de comida del Centro Comercial Los Apamates y necesita efectivo. El cajero que tiene a la mano es el `BEJ00147`, de **Banco Ejemplo**. Mete su débito, teclea la clave, el **PIN** (*Personal Identification Number*, número de identificación personal), pide **60,00** y la pantalla le avisa: este cajero cobra un recargo de **2,50** por atender tarjetas de otros bancos. Acepta. Salen tres billetes de 20.

El cajero no sabe cuánto tiene Ovidio, ni si su tarjeta está bloqueada, ni siquiera quién es. Banco Ejemplo tampoco: la cuenta es de Banco Austral. Lo que sí tiene Banco Ejemplo es un camino para preguntarle, y unas reglas firmadas de antemano que dicen quién paga qué a quién. Ese camino y esas reglas son la **red de cajeros** (*ATM network*), el tema de este capítulo.

> **Imagínalo así.** Es como cambiar de operador de celular al viajar. Tu teléfono es de una empresa, pero en otra ciudad usa las antenas de otra. No firmaste nada con la dueña de las antenas: tu empresa y ella lo acordaron antes, y después se arreglan cuentas entre las dos. Tú solo ves que «funciona», y a veces un cargo de más.

## El *host* de cajeros: el centro que maneja todo el parque

Ningún cajero habla directamente con otros bancos. Todos los **220 cajeros propios** de Banco Ejemplo hablan con un solo lugar, el **host de cajeros** (*ATM host*, el sistema central que los atiende). Es un módulo del producto del **switch transaccional** (el programa que recibe las solicitudes de muchos orígenes y decide a dónde va cada una) que el banco compró en 2015.

El *host* cumple cinco oficios:

1. **Configurar**: descarga a cada cajero sus estados, pantallas y parámetros ([cap. 5](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html)).
2. **Traducir**: recibe la solicitud del cajero en el idioma **NDC** (*NCR Direct Connect*, el protocolo clásico entre el cajero y el centro) y la convierte en un mensaje **ISO 8583** (el formato de la banca para mensajes de tarjetas, explicado en [Cómo funciona un banco, cap. 13](https://aaramirez.github.io/banca/13-iso-8583.html)).
3. **Llevar la conversación**: manda al cajero la **orden de respuesta** (*transaction reply command*), que dice qué pantalla mostrar, cuántos billetes entregar de cada casete y qué imprimir.
4. **Escuchar**: recibe los **mensajes de estado no solicitados** (*unsolicited status messages*), los avisos que el cajero manda por su cuenta, como «se atascó el casete 2» ([cap. 8](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html)).
5. **Guardar la memoria**: registra qué terminal hizo qué, con qué número de operación y a qué hora.

Fíjate en lo que **no** hace: no autoriza. Cuando la tarjeta es de Banco Ejemplo, la decisión la toman **Procesadora Ejemplo** (la empresa que procesa las tarjetas del banco) y el ***core*** (el sistema central de las cuentas). Cuando es de otro banco, la toma ese banco.

*Diagrama: **Todo el parque cuelga del mismo centro.** A la izquierda, los cajeros. En el medio, el *host* de cajeros dentro del producto del *switch*, que traduce de NDC a ISO 8583. A la derecha, los tres destinos posibles de una solicitud. Debajo, el centro de monitoreo, que escucha los avisos del cajero.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html#07-diagrama-1))

Un *host* único tiene una consecuencia: si se detiene, se detienen los 220 cajeros a la vez. Por eso se protege como cualquier sistema crítico, con equipos duplicados y un segundo centro de datos. En julio de 2027 el *switch* de Banco Ejemplo, y con él su *host*, trabaja con un centro principal y uno alterno en espera; la forma en que eso cambia está en [Switch transaccional, cap. 11](https://aaramirez.github.io/switch-transaccional/11-alta-disponibilidad.html).

## Propias y ajenas: la tarjeta del banco en su cajero y la de otro banco

Antes de mandar nada, el *switch* mira los primeros dígitos de la tarjeta, el **BIN** (*Bank Identification Number*, número de identificación del banco). El de Banco Ejemplo, ficticio, es `455501`; el de Banco Austral, `466624`. Con esa consulta la operación toma uno de estos caminos:

| Caso | En inglés | ¿Quién decide? | ¿Sale del banco? |
|---|---|---|---|
| **Propia** (tarjeta de Banco Ejemplo en su cajero) | *on-us* | Procesadora Ejemplo y el *core* | No |
| **Ajena** (tarjeta de otro banco del país en un cajero de Banco Ejemplo) | *not-on-us*, *acquiring* | El otro banco, a través de **Red Enlace** | Sí, a la red del país |
| **Ajena internacional** (tarjeta emitida fuera del país) | *international* | El banco extranjero, a través de una red internacional | Sí, fuera del país |

Los papeles tienen nombre. El banco dueño del cajero es el **adquirente** (*acquirer*): recibe la operación y entrega el efectivo. El banco que emitió la tarjeta es el **emisor** (*issuer*): sabe el saldo y decide. En el retiro de Ovidio, Banco Ejemplo es adquirente y Banco Austral es emisor. En su propio cajero, con su propia tarjeta, un banco es las dos cosas a la vez.

*Diagrama: **Propia contra ajena.** Arriba, la tarjeta de casa: la solicitud no sale del banco. Abajo, la tarjeta de otro banco: la solicitud cruza Red Enlace y la decide el emisor. El cajero hace exactamente lo mismo en los dos casos.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html#07-diagrama-2))

Para el cajero, además, hay una diferencia visible: con una tarjeta ajena el *host* le ordena mostrar la **pantalla del recargo** antes de seguir. El cliente decide si acepta. Si dice que no, el cajero devuelve la tarjeta y no sale ningún mensaje a la red. Ovidio aceptó.

### El retiro de Ovidio, salto a salto

El cajero arma una solicitud con lo que recogió. Esta es una representación simplificada, no el formato real de NDC:

```
Solicitud de transacción (cajero → host)
terminal   BEJ00147
tarjeta    466624******8010
PIN        [bloque cifrado por el teclado del cajero]
operación  retiro de cuenta de ahorro
monto      60,00
recargo    2,50 (aceptado en pantalla)
```

El *host* la convierte en un mensaje financiero `0200` de ISO 8583. Estos son los campos que importan:

| Campo | Contenido | Qué dice |
|---|---|---|
| 2 | `466624******8010` | la tarjeta (se muestra enmascarada) |
| 3 | `011000` | retiro desde la cuenta de ahorro (`01`, retiro de efectivo) |
| 4 | `000000006000` | 60,00 en centavos |
| 11 | `004903` | **STAN** (*System Trace Audit Number*, número de traza), el que puso el *host* |
| 22 | `051` | la tarjeta se leyó por chip y con PIN |
| 28 | `D00000250` | la comisión del dueño del cajero: 2,50 a cargo del cliente |
| 37 | `719117004903` | **RRN** (*Retrieval Reference Number*, referencia de recuperación) |
| 41 | `BEJ00147` | el identificador del cajero |
| 49 | `840` | la moneda: dólar |

El RRN del curso se arma así: el último dígito del año (`7`), el día del año (`191`, el 10 de julio), la hora **UTC** (*Coordinated Universal Time*, el reloj mundial de referencia; las 13:15 locales son las `17`) y el STAN. El PIN viaja aparte, cifrado, en el campo 52, y los datos del chip en el 55. Cómo se cifra el PIN y por qué cada tramo lo vuelve a cifrar está en [Cómo funciona un banco, cap. 21](https://aaramirez.github.io/banca/21-criptografia-bancaria.html).

Banco Austral comprueba el PIN, el saldo y los límites, y contesta con un `0210`: respuesta `00` (aprobada) y autorización **`118254`**. El *host* convierte esa respuesta en la orden para el cajero: entregar tres billetes de 20, imprimir el recibo, devolver la tarjeta. Todo en unos pocos segundos. Si el emisor no contestara, **Red Enlace** espera **15 segundos** y puede aprobar en su nombre con topes pactados (*stand-in*, [Procesadores de tarjetas, cap. 9](https://aaramirez.github.io/procesadores-de-tarjetas/09-stand-in.html)); si el cajero sabe que no entregó, hay un reverso ([cap. 6](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html) y [Switch transaccional, cap. 3](https://aaramirez.github.io/switch-transaccional/03-tiempos-y-reversos.html)).

*Diagrama: **El retiro ajeno, paso a paso.** Las columnas son los participantes; el tiempo baja. Las flechas continuas van hacia el emisor y las punteadas son la respuesta que regresa. El paso de NDC a ISO 8583 ocurre en el *host*.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html#07-diagrama-3))

## Redes interbancarias nacionales y redes internacionales (Plus y Cirrus como ejemplos públicos)

Si cada banco tuviera que conectarse con cada otro banco, con 10 bancos harían falta 45 enlaces y 45 contratos (la cuenta es `10 × 9 / 2`). Una **red interbancaria de cajeros** (*interbank ATM network*) cambia eso por un enlace por banco: todos se conectan a un centro que sabe qué BIN es de quién.

En el caso, esa red es **Red Enlace**, un operador privado que conecta cajeros y terminales del país, usa ISO 8583, funciona a toda hora y cobra **0,40** por cada retiro que un banco atiende para otro. El cómo decide el *switch* a qué red enviar cada operación está en [Switch transaccional, cap. 2](https://aaramirez.github.io/switch-transaccional/02-enrutamiento.html), y los reglamentos, en el [cap. 4](https://aaramirez.github.io/switch-transaccional/04-redes-nacionales.html).

Para las tarjetas de fuera del país existen las **redes internacionales**. Dos ejemplos públicos:

- **Plus**, de Visa. Según la enciclopedia libre, nació en 1982 como un consorcio de bancos de Estados Unidos y Visa compró una parte en 1987.
- **Cirrus**, de Mastercard. Nació también en 1982, formada por varios bancos, y pasó a Mastercard en 1987.

El logotipo de Plus o de Cirrus en el dorso de una tarjeta y en el cajero es la promesa de que se entienden. El banco de la tarjeta se compromete a contestar, y el dueño del cajero a entregar el efectivo en moneda local. La red convierte la moneda, cobra sus tarifas y liquida entre países. Cada red fija sus reglas y sus precios, y ambos cambian con el tiempo: en este capítulo no se inventa cuánto cobran.

*Diagrama: **Dos alcances de la misma idea.** A la izquierda, la red del país: conecta a los bancos de aquí y liquida en la moneda local. A la derecha, la red internacional: conecta bancos de muchos países, convierte moneda y liquida por bancos corresponsales.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html#07-diagrama-4))

## Quién cobra: comisión de interconexión, recargo al cliente y lo que se liquida entre bancos

Hay tres cobros distintos y conviene no mezclarlos.

| Cobro | En inglés | Quién paga a quién | ¿Lo ve el cliente? |
|---|---|---|---|
| **Recargo** | *surcharge* | El cliente al dueño del cajero | Sí, antes de aceptar |
| **Comisión de interconexión** (o tarifa de intercambio) | *interchange fee* | El banco emisor al dueño del cajero | No |
| **Tarifa de la red** | *switch fee* | El banco dueño del cajero a la red | No |

El banco de Ovidio, además, puede cobrarle a él una comisión propia por usar un cajero ajeno. Eso lo decide cada emisor y queda fuera de este retiro.

Antes de ver las cuentas, haz tu apuesta.

> **Laboratorio interactivo: Retiro ajeno**
>
> Elige de quién es la tarjeta que entra al cajero 147 y apuesta cuánto gana o pierde Banco Ejemplo por la operación. Después avanza salto a salto: verás el mensaje, quién decide y, al final, cómo se reparte el dinero. Mueve las comisiones para ver cuándo atender clientes de otros bancos deja de convenir.
>

>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html#07-lab-1

Con los números del curso, el retiro de Ovidio de 60,00 queda así:

- A **Ovidio** se le debitan **62,50**: 60,00 en billetes y 2,50 de recargo.
- El **lunes 12 de julio, a las 12:00**, Red Enlace liquida en neto y **Banco Austral** paga a Banco Ejemplo **62,50 más 0,60 de intercambio**. El sábado y el domingo no hay liquidación; por eso cae en lunes.
- **Banco Ejemplo** paga **0,40** a Red Enlace.

El balance de Banco Ejemplo: recibe 63,10, entregó 60,00 en billetes y paga 0,40, así que **gana 2,70** por la operación (2,50 + 0,60 − 0,40), sin contar lo que le cuesta atenderla. Ese costo por operación en cajero es de 0,60 ([Banca digital, cap. 1](https://aaramirez.github.io/banca-digital/01-canales-digitales.html)), así que en limpio quedan unos 2,10.

El recargo y el intercambio de 0,60 son de este curso. El [cap. 14 de Banca](https://aaramirez.github.io/banca/14-cajeros-automaticos.html) cuenta el viaje al revés: el 30 de abril, Patricia, clienta de Banco Ejemplo, sacó 100 en un cajero de Banco Austral y allí pagó 2,50 de recargo. Allí el intercambio que Banco Ejemplo pagó era un valor supuesto; aquí se fija en 0,60.

*Diagrama: **Quién le paga a quién.** A la izquierda, lo que pasa el sábado: el efectivo sale del casete y el emisor descuenta de la cuenta. A la derecha, lo que pasa el lunes a las 12:00: la liquidación neta de Red Enlace, el intercambio y la tarifa de la red.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html#07-diagrama-5))

Nadie mueve dinero el sábado entre bancos: solo se anotan las obligaciones. La red suma las de todo el fin de semana y cada banco paga o cobra **una sola cifra**, la diferencia. Se llama **liquidación neta** (*net settlement*) y la cuenta del cuadre y del banco central está en [Procesadores de tarjetas, cap. 11](https://aaramirez.github.io/procesadores-de-tarjetas/11-liquidacion.html) y en [Switch transaccional, cap. 5](https://aaramirez.github.io/switch-transaccional/05-compensacion.html).

No en todos los países hay recargo. En el Reino Unido, por ejemplo, la red compartida **LINK** describe que en sus cajeros «gratuitos» el banco del cliente paga al dueño del cajero el intercambio y el usuario no paga nada en la máquina; los cajeros de pago quedan aparte. El que no recibe recargo solo vive del intercambio y del ahorro de no tener que poner sus propios cajeros en todas partes.

### Práctica (en la terminal): Reparte el dinero de un fin de semana de retiros ajenos

En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado, calcula lo que cada banco paga y cobra por una lista de retiros. Solo usa la biblioteca estándar.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca07_reparto.py`:

```
# Quién cobra por los retiros ajenos de un fin de semana. Montos en centavos.
RECARGO, INTERCAMBIO, TARIFA_RED, COSTO_OP = 250, 60, 40, 60

# (hora, emisor de la tarjeta, monto en centavos)
retiros = [("sáb 13:15", "Banco Austral", 6000),
           ("sáb 17:40", "Banco Cordillera", 10000),
           ("sáb 20:05", "Banco Austral", 3000),
           ("dom 10:30", "Banco Cordillera", 20000),
           ("dom 15:10", "Banco Austral", 8000)]

def dinero(c):
    return f"{c / 100:,.2f}".replace(",", " ").replace(".", ",")

emisor_paga, total = {}, {"efectivo": 0, "recargo": 0, "intercambio": 0, "red": 0}
for _, emisor, monto in retiros:
    emisor_paga[emisor] = emisor_paga.get(emisor, 0) + monto + RECARGO + INTERCAMBIO
    total["efectivo"] += monto
    total["recargo"] += RECARGO
    total["intercambio"] += INTERCAMBIO
    total["red"] += TARIFA_RED

print("Lo que cada emisor paga a Banco Ejemplo el lunes a las 12:00:")
for emisor, c in emisor_paga.items():
    print(f"  {emisor:18} {dinero(c):>9}")

n = len(retiros)
bruto = total["recargo"] + total["intercambio"] - total["red"]
print(f"Efectivo entregado por el cajero: {dinero(total['efectivo'])}")
print(f"Ganancia antes del costo de operar: {dinero(bruto)}")
print(f"Ganancia menos {dinero(COSTO_OP)} por operación: {dinero(bruto - n * COSTO_OP)}")
```

```
python ca07_reparto.py
```

1. Pon `RECARGO = 0`, como en un cajero «gratuito», y vuelve a ejecutar.
2. Sube `TARIFA_RED` hasta que la ganancia antes del costo sea cero.

**Qué observar:** sin recargo cada retiro deja 20 centavos antes del costo y pierde 40 después: el intercambio solo no paga la operación. Por eso la comisión de interconexión es objeto de disputa entre bancos con muchos cajeros y bancos con pocos.

## El enrutamiento en una línea

El *switch* busca el BIN en su tabla y elige el destino: `455501` va a Procesadora Ejemplo, otro banco del país va a Red Enlace y una tarjeta que no encaja en ninguna regla se rechaza con el código `92`. Todo lo demás, con sus reglas, prioridades y rutas de respaldo, está en [Switch transaccional, cap. 2](https://aaramirez.github.io/switch-transaccional/02-enrutamiento.html).

## Las comunicaciones del cajero: enlace dedicado, VPN y datos móviles de respaldo

El cajero vive conectado. Sin red no puede autorizar nada, y el cajero de este curso no entrega dinero sin preguntar. El `BEJ00147` tiene dos caminos:

- **Enlace principal**: la fibra del centro comercial, con una **VPN** (*Virtual Private Network*, red privada virtual, un túnel cifrado sobre una red que no es tuya) del tipo **IPsec** (*Internet Protocol Security*, los protocolos que cifran y autentican cada paquete) hasta el banco.
- **Respaldo**: datos móviles de **Móvil Ejemplo**, con un **APN** (*Access Point Name*, el nombre que dice al teléfono o al módem por qué puerta entrar a la red de datos) **privado**: el tráfico va del cajero a la red del banco sin pasar por internet abierta.

*Diagrama: **Dos caminos y un túnel.** La fibra del centro comercial (línea continua) y los datos móviles (línea punteada) llegan al mismo banco, y en los dos el tráfico va dentro del túnel IPsec. Debajo, la conmutación al respaldo: ① el equipo prueba la fibra, ② cuenta tres fallos, ③ pasa al móvil y ④ regresa cuando la fibra vuelve.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html#07-diagrama-6))

El *router* (el equipo que decide por dónde sale el tráfico) del cajero prueba el enlace principal cada 10 segundos. Si tres pruebas seguidas no contestan, pasa al móvil: unos 30 segundos. Cuando la fibra vuelve, regresa a ella. Un retiro que estuviera en el aire justo en ese momento puede quedarse sin respuesta, y entonces se aplica el reverso de la sección anterior.

Tres cosas hay que distinguir. El **cifrado del PIN** protege la clave de punta a punta aunque la red se escuche. La **VPN** protege todo el resto del mensaje entre el cajero y el banco. Y el monitoreo, no la red, es quien tiene que **enterarse** de que el enlace principal lleva tres días caído y el cajero vive del respaldo sin que nadie lo sepa ([cap. 8](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html)). Cómo viajan los paquetes por debajo del túnel está en [Redes de computadoras, cap. 4](https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html).

### Práctica (en la terminal): Simula el paso al enlace de respaldo

En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado, simula dos enlaces con dos servidores en tu propia máquina y corta el principal. Solo se conecta a `127.0.0.1`.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca07_respaldo.py`:

```
import asyncio

async def atender(lector, escritor):
    await lector.readline()
    escritor.write(b"00 aprobado\n")
    await escritor.drain()
    escritor.close()

async def pedir(puerto):
    lector, escritor = await asyncio.open_connection("127.0.0.1", puerto)
    escritor.write(b"0800 sigues ahi\n")
    await escritor.drain()
    respuesta = await asyncio.wait_for(lector.readline(), 1)
    escritor.close()
    return respuesta.decode().strip()

async def main():
    fibra = await asyncio.start_server(atender, "127.0.0.1", 0)
    movil = await asyncio.start_server(atender, "127.0.0.1", 0)
    puertos = {"fibra": fibra.sockets[0].getsockname()[1],
               "móvil": movil.sockets[0].getsockname()[1]}
    enlace, fallos = "fibra", 0
    for latido in range(1, 9):
        if latido == 3:
            fibra.close()                      # se corta la fibra
            await fibra.wait_closed()
            print("-- se corta la fibra --")
        try:
            r = await pedir(puertos[enlace])
            fallos = 0
            print(f"latido {latido}: {enlace:6} {r}")
        except (OSError, asyncio.TimeoutError):
            fallos += 1
            print(f"latido {latido}: {enlace:6} sin respuesta ({fallos})")
            if enlace == "fibra" and fallos == 3:
                enlace, fallos = "móvil", 0
                print("-- tres fallos: cambio al móvil --")
    movil.close()

asyncio.run(main())
```

```
python ca07_respaldo.py
```

1. Cambia el `3` de «tres fallos» por `1` y vuelve a ejecutar.
2. Calcula, con un latido cada 10 segundos, cuánto tarda el cambio en cada caso.

**Qué observar:** con un fallo como umbral el cambio es rápido, pero un microcorte bastaría para saltar al móvil sin necesidad; con tres, se pierden unos segundos a cambio de no ir y venir. Es el mismo equilibrio que aparece en el monitoreo.

## Redes compartidas: bancos que juntan sus cajeros para llegar más lejos

Poner un cajero cuesta: la máquina, el local, el enlace, la transportadora, el técnico. Un banco chico no puede cubrir un país entero; uno grande tampoco quiere cajeros vacíos. La salida es la **red compartida** (*shared ATM network*): los bancos acuerdan que sus clientes usen los cajeros de todos, con condiciones iguales o casi.

Se comparte de dos formas:

- **Interconexión**: cada banco conserva sus cajeros y su marca; la red los conecta y fija las comisiones. Es lo que hace Red Enlace en el caso.
- **Parque común**: los bancos entregan sus cajeros a una empresa que los administra todos con una sola marca.

Antes de leer el caso real, prueba qué cambia con un mapa.

> **Laboratorio interactivo: Red compartida**
>
> Tres bancos ficticios ponen cajeros en la misma ciudad de 6 por 4 km. Mira qué parte de cada clientela tiene un cajero propio a menos de la distancia que elijas, apuesta qué pasará al compartir y enciende la red.
>
> Cuadrados: cajeros. Puntos: clientes de cada banco (simulados). La ciudad mide 6 por 4 km.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html#07-lab-2

A una distancia de paseo (desde unos 400 m), el que menos cajeros tiene gana más alcance, porque los demás se los prestan. Por eso las redes compartidas suelen necesitar reglas de reparto, y a veces un regulador: si el grande recibe poco intercambio, tendrá razones para retirar cajeros que también usan los clientes de los demás.

> **Un caso real.** En los Países Bajos, ABN AMRO, ING y Rabobank crearon **Geldmaat**, una empresa conjunta que administra la mayoría de los cajeros del país. Según la asociación neerlandesa de pagos, hasta 2019 cada banco grande instalaba los suyos; en diciembre de 2025 Geldmaat tenía 3 864 cajeros para retirar billetes, y los clientes de cualquier banco del país pueden usarlos sin recargo de Geldmaat.

> **En la práctica.** Si en tu trabajo llega un reclamo de «me cobraron de más en un cajero ajeno», pregunta por los tres cobros por separado: el recargo que aceptó en la pantalla, la comisión que cobra su propio banco y el monto del retiro. Cada uno sale de un lado distinto y se discute con una organización distinta. Y si trabajas en operaciones, revisa cada mes cuántos retiros ajenos atiende cada cajero: algunos se pagan solos con ellos.

**Lo que te llevas:** un cajero vale por la red a la que está conectado: cada banco que acepta sus tarjetas es un cliente más que puede usarlo.

### Pruébate

- **¿Qué hace el *host* de cajeros que no hace el cajero?**
  Respuesta: Traduce NDC a ISO 8583, descarga la configuración, recibe los avisos y lleva la conversación; no autoriza.
- **En el retiro de Ovidio, ¿quién es el adquirente y quién el emisor?**
  Respuesta: Banco Ejemplo, dueño del cajero, es el adquirente; Banco Austral, emisor de la tarjeta, decide.
- **¿Cuánto se le debita a Ovidio y por qué?**
  Respuesta: 62,50: los 60,00 en billetes y el recargo de 2,50 que aceptó.
- **¿De dónde salen los 2,70 que gana Banco Ejemplo?**
  Respuesta: Recargo 2,50 más intercambio 0,60 menos tarifa de Red Enlace 0,40, sin contar el costo de operar.
- **¿Por qué el dinero entre bancos se mueve el lunes y no el sábado?**
  Respuesta: Red Enlace liquida en neto una vez al día a las 12:00 en la LBTR (liquidación bruta en tiempo real, *RTGS*, *Real-Time Gross Settlement*, el sistema de pagos del banco central), que solo abre en días hábiles.
- **¿Para qué sirve el APN privado del respaldo móvil?**
  Respuesta: Para que el tráfico del cajero llegue a la red del banco sin pasar por internet abierta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **conversión dinámica de moneda** (*DCC*) que a veces ofrece un cajero en el extranjero y por qué conviene mirar su tipo de cambio?
   Pista: busca «dynamic currency conversion ATM».
2. ¿Cómo se establece un túnel IPsec y qué es el protocolo **IKE**?
   Pista: busca «IKEv2 [RFC 7296](https://www.rfc-editor.org/rfc/rfc7296)».
3. ¿Qué países regulan el recargo que puede cobrar un cajero?
   Pista: busca «ATM surcharge regulation».
4. ¿Qué es una **SIM para máquinas** (*M2M*, *machine to machine*) y en qué se diferencia de la de un teléfono?
   Pista: busca «M2M SIM».

### Para saber más

- [Plus (red interbancaria), enciclopedia libre (inglés)](https://en.wikipedia.org/wiki/Plus_(interbank_network)) · lectura
- [Cirrus (red interbancaria), enciclopedia libre (inglés)](https://en.wikipedia.org/wiki/Cirrus_(interbank_network)) · lectura
- [LINK: la red de cajeros del Reino Unido, informe de principios de infraestructura financiera (PDF, inglés)](https://www.link.co.uk/media/hxodllzr/website-disclosure-2025-final-gok.pdf) · informe
- [Asociación neerlandesa de pagos: la infraestructura de cajeros y Geldmaat (inglés)](https://www.betaalvereniging.nl/en/knowledge-base/cash-payments/atm-infrastructure/) · lectura
- [RFC 4301: arquitectura de seguridad para el protocolo de internet (inglés)](https://www.rfc-editor.org/rfc/rfc4301) · norma
- [RFC 7296: intercambio de claves IKEv2 (inglés)](https://www.rfc-editor.org/rfc/rfc7296) · norma

---

# Monitoreo del parque: saber en minutos qué cajero no funciona

*Sábado, 22:46. En el cajero de Los Apamates un casete se atasca en mitad de un retiro. Nadie está frente a la pantalla del banco mirando ese cajero, y aun así alguien se entera en menos de un minuto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html.

Sábado 10 de julio de 2027, 22:46:31. **Ezequiel Soteldo**, cliente de Banco Ejemplo, pide **140,00** en el `BEJ00147`. El banco aprueba (respuesta `00`, autorización `530611`) y el cajero empieza a sacar siete billetes de 20 del casete C2. Los cuenta, pero la **recogida** del C2 (el mecanismo que toma los billetes uno por uno) se atasca al terminar. La compuerta de la boca, el **obturador** (*shutter*), no se abre. El cajero manda los billetes al casete de rechazo, el C5, y su sensor no puede confirmar cuántos cayeron.

En el **centro de monitoreo de cajeros** del banco, **Yolimar Bracho** tiene el turno de noche. A las **22:47** su pantalla muestra una alerta roja: `BEJ00147`, dispensador, conteo incierto. Ella no vio nada. Se enteró porque el cajero se lo contó.

> **Imagínalo así.** Es como la torre de control de un aeropuerto. El controlador no va al avión a preguntarle cómo está: cada aeronave informa su posición y sus problemas, y la torre mira todo a la vez. Lo que no informa es lo peligroso: un avión que deja de hablar es una alarma por sí solo.

## La analogía de la torre de control: cientos de cajeros en una pantalla

Banco Ejemplo tiene **220 cajeros propios**. Ningún equipo puede recorrerlos cada día, así que la regla es la contraria: **los cajeros informan y el centro escucha**. El **monitoreo** (*monitoring*) es el conjunto de herramientas y personas que recibe esos informes, decide qué es importante y pone a alguien a arreglarlo. En el caso se usa una herramienta del mercado y hay gente de turno a toda hora.

El camino de un aviso tiene tres tramos. El **dispositivo** (el dispensador, el lector, la impresora) le dice algo a la aplicación del cajero por medio de **XFS** (*eXtensions for Financial Services*, la capa estándar entre el *software* del cajero y el *hardware*; [cap. 4](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html)). La aplicación lo transmite al *host* de cajeros con un **mensaje de estado no solicitado** (*unsolicited status message*), en el idioma **NDC** (*NCR Direct Connect*, conexión directa de NCR, el protocolo entre el cajero y el centro): «no me lo preguntaste, pero pasó esto» ([cap. 7](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html)). Y el *host* lo entrega al monitoreo, que lo compara con lo que ya sabía y decide si levantar una alerta.

*Diagrama: **Del dispositivo a la persona.** El aviso sube del dispositivo a la aplicación por XFS, del cajero al *host* por NDC y del *host* a la pantalla del centro de monitoreo. La respuesta baja por el mismo camino: un reinicio, un cambio de configuración o la orden de dejar de usar un casete.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-1))

Hay un cuarto aviso que no es un mensaje: el **silencio**. Si el cajero deja de contestar, no puede avisar que no contesta. El *host* le pregunta periódicamente si sigue ahí, un **latido** (*heartbeat*), y si faltan varias respuestas, levanta la alerta él. Para una fibra cortada o un cajero sin energía, el silencio es la única señal. En el 147 el enlace de respaldo por datos móviles ([cap. 7](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html)) evita que un corte de la fibra del centro comercial lo calle.

## Qué informa el cajero: estado de cada dispositivo, efectivo restante, papel, puertas y conexión

El cajero no informa «estoy bien» o «estoy mal». Informa **por dispositivo**. La generación nueva de XFS, **XFS4IoT**, la pone por escrito: cada servicio responde un comando de estado y envía un evento cuando algo cambia. Estos son algunos valores que la norma define (los de la generación 3.x que usa el MX-500 expresan la misma idea con otros nombres):

| Qué se vigila | Valores de la norma | En lenguaje del día a día |
|---|---|---|
| **El dispositivo** en general | `online`, `offline`, `powerOff`, `hardwareError`, `userError`, `deviceBusy` | funciona, apagado a propósito, sin energía, roto, alguien lo está estorbando, ocupado |
| **Intento de fraude** | `fraudAttempt`, `potentialFraud` | detectó un ataque y se detuvo; sospecha y sigue |
| **Efectivo en cada casete** | `ok`, `low`, `empty`, `high`, `full` | suficiente, poco, vacío, casi lleno, lleno |
| **El dispensador como un todo** | `ok`, `attention`, `stop` | todo bien; algún casete falla pero se puede entregar; no se puede entregar |
| **Papel y tinta** | `full`, `low`, `out` | hay, queda poco, se acabó |

Aparte van las **puertas** (la superior de la computadora y la de la bóveda), los **sensores** de vibración, inclinación y temperatura, las **cámaras** y la **conexión** (qué enlace usa). En el caso, el aviso del sábado, en representación simplificada (no es el formato real de NDC; el **STAN**, *System Trace Audit Number*, es el número de traza que identifica la operación):

```
Estado no solicitado (cajero → host), sábado 10-7-2027, 22:46:52
terminal      BEJ00147
dispositivo   dispensador
falla         atasco en la recogida del casete C2
retiro        en curso, STAN 005377, conteo incierto
casetes       C1 ok, C2 fuera de servicio, C3 ok, C4 ok
```

Cuando el conteo es incierto, el cajero **no sabe si entregó**. Por eso no manda un reverso automático: devolver el dinero a la cuenta de alguien que se llevó los billetes también sería un error. La operación queda **en duda** ([Switch transaccional, cap. 3](https://aaramirez.github.io/switch-transaccional/03-tiempos-y-reversos.html)) y a Ezequiel se le han debitado 140,00. Lo resuelve el cuadre ([cap. 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html)); el monitoreo solo se asegura de que quede anotado.

*Diagrama: **Lo que el 147 cuenta de sí mismo.** Cada bloque es una fuente de avisos. En rojo, lo que se encendió el sábado a las 22:46: el dispensador y el casete C2. El resto seguía en verde.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-2))

El efectivo que informan los casetes es el que el cajero **cree** tener, a partir de sus contadores, y no el que hay dentro. La diferencia se descubre en el cuadre ([cap. 9](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html)). Del mismo modo, una impresora que dice `low` puede quedarse sin papel en un día de muchas operaciones: un umbral bien puesto avisa antes, no cuando ya no hay.

## Disponibilidad: cómo se mide y por qué un cajero encendido puede no estar sirviendo

La **disponibilidad** (*availability*) es la parte del tiempo en que el cajero hizo lo que debía hacer. Para medirla hacen falta dos decisiones: **qué horas cuentan** y **qué se considera estar fuera**.

$$
A = \frac{T_{prog} - T_{fuera}}{T_{prog}}
$$

donde $A$ es la disponibilidad, $T_{prog}$ el tiempo programado (las horas en que el cajero debe atender) y $T_{fuera}$ el tiempo, dentro de esas horas, en que no lo hizo.

El 147 atiende de 07:00 a 23:00: 16 horas al día. Si de noche está apagado con la persiana abajo, ese tiempo no cuenta en contra. El fin de semana del atasco fueron 1 920 minutos programados. El cajero estuvo fuera de servicio de 22:46 a 22:58 del sábado (12 minutos) y de 09:05 a 09:30 del domingo, con la bóveda abierta para desatascar (25 minutos): 37 minutos en total. La cuenta da 1 883 de 1 920 minutos, **98,1 %**.

Aparte quedan 127 minutos en que el cajero atendió **degradado**, sin el C2 (de 22:58 a 23:00 del sábado y de 07:00 a 09:05 del domingo). Como seguía entregando con el C1, el C3 (que también da billetes de 20) y el C4, no restan disponibilidad, pero se informan por separado.

La meta del parque es **98,5 %**. Suena alta, pero en un cajero de 16 horas permite 7,2 horas fuera al mes; en 220 cajeros, equivale a tener unos 3 apagados todo el tiempo.

El problema está en la segunda decisión. «Encendido y en línea» es fácil de medir y dice poco. Un cajero puede estar encendido y, sin embargo, no servirle a quien está enfrente:

- sin billetes de 10: quien quiera 10 o 30 no puede sacarlos con casetes de 20 y 50;
- sin papel: el que necesita el recibo se va;
- con el depósito fuera: la panadería no puede depositar;
- solo consulta: la máquina está «en servicio» y no entrega efectivo.

Ese es el patrón del capítulo: **disponible no es encendido**. Un cajero sirve si puede hacer lo que el cliente vino a hacer. La medida **que ve el cliente** reparte el tiempo por función: qué parte de las intenciones de quienes llegaron se pudo cumplir. El sábado a las 22:58, el 147 volvió a entregar efectivo **sin el C2**, con los casetes de 10 (C1), de 20 (C3) y de 50 (C4): para casi cualquier monto, el cliente no notó nada. Con dos fallas a la vez, como sin el C1 y sin el C3, la historia sería otra.

> **Laboratorio interactivo: ¿Disponible de verdad?**
>
> Apaga piezas del cajero y ajusta a qué viene la gente. Antes de comparar, apuesta qué porcentaje de las visitas podrá cumplirse. Compara esa cifra con la disponibilidad que el cajero reporta por estar encendido y conectado.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-lab-2

*Diagrama: **El fin de semana del 147, visto de dos maneras.** Arriba, lo que el cajero reporta como fuera de servicio. Debajo, qué pieza faltó. El C2 estuvo fuera desde el sábado 22:46 hasta el domingo 09:30, pero, salvo en los dos tramos fuera de servicio, el cajero siguió entregando efectivo con los otros casetes.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-3))

### Práctica (en la terminal): Calcula dos disponibilidades a partir de un registro de estados

En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado, lee un registro de estados de un día y compara la disponibilidad que reporta el cajero con la que ve un cliente que viene a depositar o a retirar con recibo.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca08_disponibilidad.py`:

```
from datetime import datetime

ABRE, CIERRA = "07:00", "23:00"
# (hora, pieza, estado): 0 falla, 1 vuelve
registro = [("09:10", "papel", 0), ("11:40", "deposito", 0), ("12:05", "papel", 1),
            ("15:00", "conexion", 0), ("15:12", "conexion", 1), ("16:30", "deposito", 1)]

def minutos(h):
    t = datetime.strptime(h, "%H:%M")
    return t.hour * 60 + t.minute

estado = {"papel": 1, "deposito": 1, "conexion": 1, "dispensador": 1}
reporta = vive = 0
ahora, total = minutos(ABRE), minutos(CIERRA) - minutos(ABRE)
for hora, pieza, valor in registro + [(CIERRA, "conexion", 1)]:
    tramo = minutos(hora) - ahora
    encendido = estado["conexion"]
    reporta += tramo * encendido
    vive += tramo * (encendido and estado["papel"] and estado["deposito"]
                     and estado["dispensador"])
    estado[pieza], ahora = valor, minutos(hora)

for nombre, m in [("Reporta (encendido y en línea)", reporta), ("Vive el cliente", vive)]:
    print(f"{nombre:32} {100 * m / total:5.1f} %  ({total - m} min fuera)")
```

```
python ca08_disponibilidad.py
```

1. Cambia la línea de «vive» para que solo exija la conexión (como un cliente que solo quiere retirar sin recibo).
2. Añade al registro una falla del dispensador, en orden de hora, por ejemplo `("18:00", "dispensador", 0)` y `("18:45", "dispensador", 1)`, y cuenta los minutos.

**Qué observar:** con el mismo registro las dos cifras difieren mucho; la de «vive el cliente» depende de qué vino a hacer. Antes de comparar dos bancos o dos proveedores hay que saber cuál de las dos definiciones usan.

## De la alerta al incidente: primer nivel a distancia, segundo nivel en sitio

Un aviso no es todavía un problema. La herramienta recibe miles de mensajes al día; **alerta** (*alert*) es el aviso que alguien debe mirar, e **incidente** (*incident*) es el problema abierto, con responsable y reloj, hasta que se cierre. Para pasar de uno a otro el monitoreo agrupa repeticiones (diez avisos de «poco papel» no son diez incidentes), ignora lo que se arregla solo y pone **prioridad** según el daño: no vale igual un atasco en una sucursal cerrada que en un centro comercial un sábado.

Después hay dos niveles de atención:

- **Primer nivel** (*first level*), a distancia: reiniciar el dispensador o la aplicación, revisar cámaras, apartar un casete, cambiar una configuración. Lo hace el operador de turno.
- **Segundo nivel** (*second level*), en sitio: el técnico del fabricante, la **transportadora** (la empresa de transporte de valores que carga los casetes), el proveedor del enlace o la seguridad del lugar.

El atasco del sábado siguió ese camino:

| Hora | Qué pasó |
|---|---|
| 22:46:31 | Ezequiel pide 140,00; la recogida del C2 se atasca al final |
| 22:47 | Alerta en el centro de monitoreo; Yolimar la toma |
| 22:55 | Yolimar reinicia el dispensador a distancia; el C2 no vuelve |
| 22:58 | El cajero vuelve a servicio **sin el C2** |
| 23:00 | El vestíbulo cierra: el cajero queda fuera de servicio por horario |
| 23:02 | Yolimar abre el incidente `INC-20270710-018` y avisa a Metalcaja |
| Domingo 07:00 | El vestíbulo abre; el 147 atiende sin el C2 |
| 08:15 | Ezequiel llama al 0800-555-0200: reclamo `RCL-2027-071104` |
| 08:40 | **Gerónimo Chacín**, técnico de Metalcaja, llega al sitio |
| 09:05 | Abre la bóveda con un custodio de Custodia Blindada (control dual); el cajero queda fuera de servicio |
| 09:30 | El C2 vuelve a servicio |

*Diagrama: **El atasco del sábado, paso a paso.** Cajero, centro de monitoreo, técnico y cliente, cada uno en su columna. Lo que ocurre a distancia se hace en minutos; lo que exige abrir la bóveda espera al técnico y a la transportadora.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-4))

Gerónimo encontró un billete roto atascado en la recogida del C2, lo sacó y lo dejó en el C5, que quedó **sellado sin contar**: contar es cosa de la transportadora, no del técnico. El técnico tampoco abre la bóveda solo: el **control dual** (*dual control*) exige dos personas, de dos organizaciones, para que nadie pueda tocar el efectivo sin testigo. El cuadre del lunes resuelve el dinero de Ezequiel ([cap. 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html)).

*Diagrama: **El ciclo de un incidente.** Un aviso puede cerrarse solo, resolverse a distancia o pasar al segundo nivel. Ningún incidente se cierra sin comprobar que la función volvió; si no volvió, regresa a la cola.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-5))

Ahora te toca estar en el turno.

> **Laboratorio interactivo: Torre de control**
>
> Un fin de semana simulado en el parque. Elige qué alerta atiendes y qué haces con ella: reiniciar a distancia, enviar técnico, pedir a la transportadora, avisar a seguridad o dejarlo programado. Cada decisión consume tiempo y cada cajero caído acumula clientes sin atender.
>
> Atiendes una alerta a la vez. Un reinicio a distancia o un aviso toma 10 minutos; el técnico llega en unas 2 horas (de 07:00 a 22:00; de noche, desde las 07:00); la transportadora de emergencia, en 6 horas. Los «clientes por hora» son los que se quedan sin atender mientras dure la falla (de 07:00 a 23:00, con el vestíbulo abierto).
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-lab-1

## Acuerdos de servicio con el fabricante, el técnico y la transportadora

El banco no arregla casi nada con sus manos. Su disponibilidad depende de terceros, y se la pide por escrito en un **acuerdo de nivel de servicio** (**SLA**, *Service Level Agreement*): qué se promete, cómo se mide y qué pasa si no se cumple. En el caso:

| Con quién | Qué promete | Cómo se mide |
|---|---|---|
| **Metalcaja** (fabricante y mantenimiento) | Técnico en sitio en **4 horas**, de 07:00 a 22:00; fuera de ese horario el plazo corre desde las 07:00 | Desde que se abre el incidente hasta que el técnico llega |
| **Custodia Blindada** (transportadora) | Carga los **lunes y jueves a las 08:00** y atiende emergencias en **6 horas** | Cumplimiento de la ventana y cuadre sin errores |
| **Centro de monitoreo** (interno) | Reconocer una alerta en 5 minutos y decidir su primer paso en 15 | Marcas de tiempo de la herramienta |

El incidente del sábado se abrió a las 23:02, fuera del horario de Metalcaja: su reloj empezó el domingo a las 07:00 y vencía a las 11:00. Gerónimo llegó a las 08:40, a tiempo. Cumplir el plazo no es lo mismo que resolver: el SLA de **llegada** no dice cuándo queda reparado, y la **disponibilidad** que ve el cliente sí.

Un buen acuerdo además dice **quién para el reloj** (si el local está cerrado y nadie abre la puerta, ¿cuenta?), qué se hace con las repeticiones (un cajero que falla tres veces por lo mismo no está arreglado) y qué penalidad o revisión se aplica. Medir con datos propios, y no solo con los del proveedor, evita discusiones.

## El tablero del parque: los indicadores que mira la gerencia

**Eleonora Urbina**, gerenta del canal de cajeros, no mira alertas. Mira el **tablero** (*dashboard*): pocas cifras, por semana o por mes, que dicen si el parque está sano. Estas son las que suelen acompañar a la disponibilidad:

| Indicador | En inglés | Qué contesta |
|---|---|---|
| Disponibilidad | *availability* | ¿qué parte del tiempo sirvió? |
| Tiempo medio entre fallas | **MTBF** (*Mean Time Between Failures*) | ¿cada cuánto se rompe? |
| Tiempo medio de reparación | **MTTR** (*Mean Time To Repair*) | ¿cuánto tarda en volver? |
| Resueltos a distancia | *remote resolution rate* | ¿cuántos no necesitaron visita? |
| Cumplimiento del SLA | *SLA compliance* | ¿cumplieron los proveedores? |
| Tiempo sin efectivo | *cash-out time* | ¿cuánto se quedó sin billetes? |

Para la semana del 5 al 11 de julio, con datos simulados, el parque dio **98,1 %**, debajo de la meta de 98,5 %. La cifra sola no dice qué hacer; partida sí:

*Diagrama: **El tablero de una semana (datos simulados).** Arriba, disponibilidad por fabricante contra la meta. Abajo, en qué se fue el tiempo fuera de servicio: el dispensador y la falta de efectivo pesan más que la conexión o el lector.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-6))

Los 88 cajeros Metalcaja dieron 98,8 % y los 132 Cofre Digital, 97,6 %, con dispensadores más viejos. Eleonora ya tiene una pregunta de negocio: ¿cuántas décimas se ganan cambiando dispensadores y cuántas pronosticando mejor el efectivo ([cap. 9](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html))? Los mismos datos que sirven para operar sirven para decidir en qué gastar.

Dos cuidados antes de celebrar un número. Un promedio del parque esconde los extremos: un 98 % puede ser unos 216 cajeros perfectos y 4 muertos toda la semana. Y un indicador que se premia se manipula: si el equipo apaga las alarmas para no abrir incidentes, la disponibilidad sube y el cliente no nota nada bueno.

### Práctica (en la terminal): Escribe las reglas de la primera respuesta

En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado, clasifica una tanda de avisos en prioridad y nivel.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca08_alertas.py`:

```
import json

AVISOS = """
{"cajero": "BEJ00061", "dispositivo": "impresora", "estado": "low", "trafico": 30}
{"cajero": "BEJ00147", "dispositivo": "dispensador", "estado": "hardwareError", "trafico": 40}
{"cajero": "BEJ00022", "dispositivo": "conexion", "estado": "respaldo", "trafico": 20}
{"cajero": "BEJ00170", "dispositivo": "puerta", "estado": "fraudAttempt", "trafico": 10}
{"cajero": "BEJ00134", "dispositivo": "aplicacion", "estado": "offline", "trafico": 25}
{"cajero": "BEJ00204", "dispositivo": "dispensador", "estado": "empty", "trafico": 15}
""".strip().splitlines()

REGLAS = {  # estado: (nivel, peso)
    "fraudAttempt": ("seguridad", 100), "hardwareError": ("remoto y, si no, técnico", 10),
    "offline": ("remoto", 8), "empty": ("transportadora", 6),
    "respaldo": ("proveedor del enlace", 2), "low": ("programar visita", 1)}

cola = []
for linea in AVISOS:
    a = json.loads(linea)
    nivel, peso = REGLAS[a["estado"]]
    cola.append((peso * a["trafico"], a["cajero"], a["estado"], nivel))

for puntos, cajero, estado, nivel in sorted(cola, reverse=True):
    print(f"{puntos:5}  {cajero}  {estado:14} -> {nivel}")
```

```
python ca08_alertas.py
```

1. Baja el peso de `fraudAttempt` a `5` y mira en qué lugar queda la puerta abierta.
2. Triplica el tráfico del `BEJ00204` y observa si cambia el orden.

**Qué observar:** la prioridad sale del daño (peso) por la gente que afecta (tráfico). Sin una regla especial para seguridad, un ataque en un cajero tranquilo quedaría detrás de un atasco en uno concurrido: por eso conviene atenderlas por fuera de la suma.

> **Un caso real.** En un banco mediano de la región, el tablero mostraba una disponibilidad alta y aun así llegaban quejas de «el cajero no daba billetes chicos». El sistema contaba como disponible cualquier cajero en línea. Al medir por función, los casetes de 10 vacíos en días de pago aparecieron como la causa principal. No hubo que comprar máquinas: se cambió la proporción de billetes en la carga y se avisó con un umbral más alto.

> **En la práctica.** Si atiendes reclamos y alguien dice «el cajero estaba encendido, pero no me dio», no descartes el caso porque «figura en línea». Pide hora y cajero: el registro muestra qué dispositivo falló. Si trabajas en operaciones, anota para cada incidente la hora de la alerta, del primer intento, de la llegada y de la recuperación: sin esas cuatro marcas no se puede discutir un SLA.

**Lo que te llevas:** disponible no es encendido: un cajero sirve si puede hacer lo que el cliente vino a hacer, y el monitoreo tiene que medir eso.

### Pruébate

- **¿Cómo se entera el centro de un cajero sin energía?**
  Respuesta: Por el silencio: faltan las respuestas al latido y el *host* levanta la alerta.
- **¿Por qué el atasco de Ezequiel no genera un reverso automático?**
  Respuesta: Porque el conteo es incierto: el cajero no sabe si entregó los billetes, así que la operación queda en duda para el cuadre.
- **¿Cuánto tiempo programado tiene el 147 en un fin de semana y cuánto estuvo fuera?**
  Respuesta: 1 920 minutos, con 37 fuera de servicio (12 el sábado y 25 el domingo, con la bóveda abierta): 98,1 %. Los 127 minutos sin el C2 se informan aparte.
- **¿Cuál es la diferencia entre alerta e incidente?**
  Respuesta: La alerta es un aviso que alguien debe mirar; el incidente es un problema abierto con responsable y reloj hasta cerrarse.
- **¿Por qué Gerónimo no abrió la bóveda solo?**
  Respuesta: Por el control dual: hace falta otra persona, en este caso un custodio de Custodia Blindada.
- **¿Por qué un 98 % de parque puede ocultar un problema grave?**
  Respuesta: Porque el promedio puede esconder cajeros muertos toda la semana entre muchos perfectos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **SNMP** y para qué se usa en el monitoreo de equipos?
   Pista: busca «SNMP network management protocol».
2. ¿Qué diferencia hay entre **SLA**, **SLO** y **SLI**?
   Pista: lee sobre *service level objectives* en el libro de SRE de Google.
3. ¿Qué es la **fatiga de alertas** y cómo se reduce?
   Pista: busca «alert fatigue monitoring».
4. ¿Qué es el mantenimiento **predictivo** en un cajero?
   Pista: busca «predictive maintenance ATM».

### Para saber más

- [CEN: especificación XFS4IoT, CWA 17852 (PDF, inglés)](https://www.cencenelec.eu/media/CEN-CENELEC/AreasOfWork/CEN%20sectors/Digital%20Society/CWA%20Download%20Area/XFS/CWA17852/cwa17852_2024-03-release_2025.pdf) · norma
- [CEN: XFS 3.x, CWA 16926 (inglés)](https://www.cencenelec.eu/areas-of-work/xfs_cwa16926_351_release) · norma
- [Google, libro SRE: monitoreo de sistemas distribuidos (inglés)](https://sre.google/sre-book/monitoring-distributed-systems/) · lectura
- [Google, libro SRE: aceptar el riesgo y medir la disponibilidad (inglés)](https://sre.google/sre-book/embracing-risk/) · lectura
- [ATM Marketplace: repensar la disponibilidad como medida de éxito (inglés)](https://www.atmmarketplace.com/articles/rethinking-atm-availability-as-a-measure-of-success-2) · artículo

---

# Abastecimiento de efectivo: ni vacío ni lleno de más

*Lunes, 08:00. Custodia Blindada llega al 147 con casetes llenos y se lleva los usados. Antes de que termine el día, Reinaldo Mogollón tiene que decir cuánto salió, cuánto quedó y cuánto hay que poner la próxima vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html.

Lunes 12 de julio de 2027, 08:00. En el vestíbulo del **Centro Comercial Los Apamates** aparecen dos personas de **Custodia Blindada**, la transportadora de valores, con un carro de **casetes** (*cassettes*, los cajones de billetes del cajero) sellados. El `BEJ00147` lleva desde el jueves a las 08:00 atendiendo un fin de semana completo, con una falla el sábado en la noche.

A pocos kilómetros, **Reinaldo Mogollón**, analista de gestión de efectivo de Banco Ejemplo, tiene tres preguntas abiertas en la pantalla: ¿alcanzó el dinero?, ¿cuadra lo que se llevan con lo que dicen los registros? y ¿cuánto se deja ahora? **Eleonora Urbina**, la gerenta del canal, le añade una cuarta: «¿Y cuánto nos cuesta que ese dinero esté ahí parado?».

## La analogía de la nevera de la casa: comprar lo justo antes de que se acabe

> **Imagínalo así.** En la nevera de una casa conviene que no falte leche, pero tampoco sirve comprar para un mes: la leche se vence y el dinero queda en el estante. Quien compra bien mira qué se consume, cuándo vuelve a comprar y qué pasa si el domingo llegan visitas. El cajero es una nevera de billetes: alguien mira cuánto sale cada día, decide cuánto meter en el próximo viaje y deja un colchón para lo que no se puede prever.

Un cajero sin billetes es un cajero que no sirve, aunque la pantalla esté encendida. Un cajero repleto es dinero del banco guardado en una caja de acero en un pasillo, sin ganar interés y expuesto a quien quiera romperla. Entre los dos extremos está el trabajo de **gestión de efectivo** (*cash management*), y empieza con un número: cuánto van a retirar.

*Diagrama: **El ciclo del efectivo.** Ocho pasos que se repiten en cada cajero, dos veces por semana en el 147: pronosticar, pedir, preparar, cargar, usar, retirar, contar y cuadrar. Lo que se aprende en el último paso alimenta el primero.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html#09-diagrama-1))

## El pronóstico de demanda: días de pago, quincenas, feriados y temporada

El **pronóstico de demanda** (*demand forecasting*) es la estimación de cuánto efectivo se va a pedir en un período. No se trata de adivinar, sino de reconocer patrones que se repiten:

- **El día de la semana.** En un centro comercial el sábado no se parece al martes.
- **El día de pago.** Con los sueldos abonados, la gente saca efectivo.
- **La quincena** (el 15 y el último día del mes) y los **feriados**, con la víspera que se llena y el día festivo que se comporta como un domingo.
- **La temporada.** Diciembre no es como marzo, y una feria o un partido cerca del cajero cambian la foto.

Para el 147, Reinaldo parte de una semana normal (cifras simuladas del curso):

*Diagrama: **Una semana del 147.** Cada barra es lo que se retira en un día normal. Viernes y sábado casi duplican al resto. En quincena, todos los valores se multiplican por 1,6.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html#09-diagrama-2))

Una semana normal suma 82 200. El 15 cae jueves en julio de 2027: ese día no se piden 9 600 sino 9 600 × 1,6 = 15 360. Un feriado se trata como un domingo (11 600), aunque caiga entre semana.

La forma más simple de pronosticar es el **promedio móvil** (*moving average*): el promedio de las últimas semanas. Es mejor el **promedio del mismo día de la semana** (el último sábado, el anterior y el anterior a ese), corregido por las reglas del calendario. Los productos del mercado y los equipos de ciencia de datos añaden modelos estadísticos o de aprendizaje automático que miran más historia y más señales. La idea de fondo es la misma, y la teoría de **cuánto pedir y cuándo** es la de los inventarios, que se ve en [Investigación de operaciones, cap. 11](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html).

Un detalle que un promedio no ve: si el cajero se quedó sin dinero el sábado a las 17:00, las ventas de ese día parecen bajas, pero es porque no pudo entregar más. Un pronóstico serio anota esos días y no los toma como demanda real.

El 147 es además **reciclador** (*cash recycler*): parte de lo que la gente deposita vuelve a salir. En promedio, los depósitos reciclados devuelven un **12 %** de lo retirado en billetes de 10, 20 y 50. Por eso lo que hay que traer es el **retiro neto**: retiros menos depósitos que se reciclan. El detalle del reciclador está en el [capítulo 3](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html).

### Práctica (en la terminal): Pronostica y decide cuánto cargar cada tres días

Vas a inventar un mes de retiros con quincenas y un feriado, pronosticar con un promedio móvil y decidir la carga cada tres días. Solo necesitas Python. En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca09_pronostico.py`:

```
# Retiros de julio de 2027 en un cajero inventado: pronostico y carga cada tres dias.
import csv
import datetime as dt
import random
import statistics

SEMANA = [9200, 8400, 8800, 9600, 16400, 18200, 11600]   # lunes a domingo
FERIADO = dt.date(2027, 7, 24)                             # feriado inventado
random.seed(9)

def demanda(dia):
    base = SEMANA[6] if dia == FERIADO else SEMANA[dia.weekday()]
    quincena = dia.day == 15 or (dia + dt.timedelta(1)).day == 1
    return round(base * (1.6 if quincena else 1) * random.uniform(0.85, 1.15), -1)

inicio = dt.date(2027, 6, 3)                               # cuatro semanas de historia
dias = [inicio + dt.timedelta(i) for i in range(59)]       # hasta el 31 de julio
reales = [demanda(d) for d in dias]

filas, errores = [], []
for i, d in enumerate(dias):
    if d.month != 7:
        continue
    pron = statistics.mean(reales[i - 7:i])                # promedio movil de 7 dias
    errores.append(reales[i] - pron)
    filas.append((d.isoformat(), "lun mar mie jue vie sab dom".split()[d.weekday()],
                  reales[i], round(pron)))

with open("ca09_julio.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.writer(f)
    w.writerow(["fecha", "dia", "real", "pronostico"])
    w.writerows(filas)

print("Error medio absoluto del promedio movil:", round(statistics.mean(map(abs, errores))))
peores = sorted(filas, key=lambda r: r[2] - r[3], reverse=True)[:5]
print("Dias con mas retiros de los previstos:")
for fecha, dia, real, pron in peores:
    print(f"  {fecha} {dia}: real {real:.0f}, previsto {pron}")

# Carga cada tres dias: la suma de los tres pronosticos, con un margen.
MARGEN = 1.20
saldo, vacios, sobrantes = 0, 0, []
for k in range(0, len(filas), 3):
    bloque = filas[k:k + 3]
    previsto = sum(r[3] for r in bloque)
    saldo = max(saldo, previsto * MARGEN)                  # se completa hasta esa cifra
    for fecha, dia, real, pron in bloque:
        if real > saldo:
            vacios += 1
        saldo = max(0, saldo - real)
    sobrantes.append(saldo)
print(f"Con margen {MARGEN}: {vacios} dia(s) sin efectivo, sobrante medio {statistics.mean(sobrantes):.0f}")
```

```
python ca09_pronostico.py
```

1. Abre `ca09_julio.csv` en una hoja de cálculo y añade una columna `real - pronostico` para ver dónde se equivoca.
2. Cambia `MARGEN` a `1.0` y a `1.5` y vuelve a ejecutar.
3. Sustituye el promedio de 7 días por el promedio del mismo día de la semana (`statistics.mean(reales[i - 28:i:7])`).

**Qué observar:** los errores grandes caen en viernes, sábado y quincena, porque un promedio de siete días mezcla días flojos y fuertes. Con margen 1,0 hay unos 6 días sin efectivo; con 1,2 queda 1; con 1,5 sigue quedando 1 (el 31, quincena) y el sobrante medio más que se duplica: más margen no arregla un pronóstico que no sabe de quincenas. Comparar con el mismo día de la semana baja el error, pero la quincena sigue necesitando una regla aparte.

## Los billetes por casete: qué denominaciones cargar y en qué proporción

Saber que se retirarán 60 000 no basta: hay que decidir **en qué billetes**. El 147 tiene cuatro casetes reciclables de 2 200 billetes cada uno: C1 de 10, C2 y C3 de 20, y C4 de 50. Además tiene el **C5**, de rechazo y retención, donde van los billetes dobles, dañados, retraídos y los depósitos no aptos (ver [capítulo 2](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html)).

El cajero tiene una **regla de mezcla** (*dispense mix*): cuántos billetes de cada casete arman un monto. Para 200, la del retiro de Patricia fueron 2 billetes de 50 y 5 de 20. Una mezcla que usa casi solo billetes de 50 ahorra espacio y agota el C4; una de billetes chicos deja contento a quien no quiere un 50, pero gasta muchos billetes. La regla se ajusta mirando cuál casete se vacía primero.

En el ciclo del jueves al lunes, el 147 entregó, en números redondos, 280 billetes de 10, 1 433 de 20 y 490 de 50. El casete que se vacía antes es el que manda la siguiente visita, aunque a los otros les quede mucho.

## La carga: casetes intercambiables o reposición en sitio, y la transportadora de valores

Hay dos maneras de poner dinero en un cajero:

| Manera | Cómo se hace | Ventaja | Precio |
|---|---|---|---|
| **Reposición en sitio** (*on-site replenishment*) | se abre la bóveda y se ponen fajos sobre los casetes que ya están | no hace falta un juego extra de casetes | más tiempo con la bóveda abierta, billetes contados en público |
| **Casetes intercambiables** (*cassette swap*) | se sacan los usados y entran otros llenos y sellados | rápido, el conteo se hace en un lugar seguro | cada cajero necesita un juego doble de casetes |

Banco Ejemplo usa casetes intercambiables. **Custodia Blindada** es una **transportadora de valores** (**CIT**, *cash-in-transit*): prepara los casetes en su **centro de efectivo**, los lleva en vehículo blindado, los cambia y cuenta lo retirado. Visita el 147 los **lunes y jueves a las 08:00**, y atiende cargas de emergencia en 6 horas.

Nadie abre la bóveda solo. La regla es el **control dual** (*dual control*): dos personas, cada una con una parte de la llave o del código, y el acta que ambas firman. Es la misma regla que aplica el técnico del [capítulo 8](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html) cuando repara el dispensador.

*Diagrama: **La visita del lunes, paso a paso.** El pedido sale de Reinaldo, los casetes se preparan sellados, Custodia Blindada abre con control dual, cambia los casetes, el cajero vuelve a servicio y el conteo de lo retirado regresa a Reinaldo.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html#09-diagrama-3))

La transportadora cobra por visita y por el seguro de lo que mueve. En Banco Ejemplo:

- Visita programada: **85,00**.
- Visita de emergencia: **240,00**.
- Seguro del transporte: **0,05 %** del monto movido.

## El cuadre: lo que se cargó, lo que salió, lo que quedó y los descuadres

El **cuadre** (*balancing* o *reconciliation*) es comparar lo que debería haber con lo que hay. La cuenta es simple y se hace **casete por casete**:

> Lo que debería quedar = cargado + depositado − dispensado − rechazado (y menos lo que se movió a mano)

Para calcularlo se usan tres fuentes que no dependen una de otra:

1. **Los contadores del cajero.** El dispensador lleva, por casete, cuántos billetes había al empezar, cuántos quedan, cuántos salieron y cuántos rechazó. En **XFS** (*eXtensions for Financial Services*, extensiones para servicios financieros: la capa que da órdenes a las piezas) esos datos se llaman `ulInitialCount`, `ulCount`, `ulDispensedCount` y `ulRejectCount` (ver [capítulo 4](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html)).
2. **El diario electrónico** (*electronic journal*), la bitácora que el cajero escribe con cada operación y cada falla ([capítulo 6](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html)).
3. **El conteo físico** de la transportadora en su centro de efectivo.

Cuando las tres coinciden, el ciclo se cierra. Cuando no, hay un **descuadre**: **sobrante** (hay más de lo que los registros dicen) o **faltante** (hay menos). Cualquiera de los dos se investiga, porque un sobrante también significa que alguien no recibió lo que se le debitó o que algo se contó mal.

*Diagrama: **Adónde va cada billete.** Lo que entra al cajero (la carga y los depósitos) solo puede salir a los clientes; el resto tiene que estar en los casetes C1 a C4 o en el C5. El cuadre compara esa cuenta con lo que se cuenta a mano.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html#09-diagrama-4))

Antes de ver el cuadre de este lunes, hazlo tú.

> **Laboratorio interactivo: El cuadre del lunes**
>
> Compara los contadores del cajero, el diario electrónico y el conteo de la transportadora y encuentra de dónde sale el descuadre. Empieza por el ciclo del 147 y luego prueba con el otro cajero.
>
> Todo en número de billetes. Calcula, para cada casete, cuántos debería haber y compáralo con el conteo de la transportadora. Después busca en el diario el motivo.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html#09-lab-2

### El cuadre del jueves 8 al lunes 12 de julio

A las 08:00 del jueves 8, la carga fue esta: **83 000** en total.

| Casete | Billetes cargados | Monto | Depositados (reciclables) | Entregados con confirmación | Rechazados al C5 | Quedan |
|---|---|---|---|---|---|---|
| C1 (10) | 500 | 5 000 | 61 | 280 | 2 | 279 |
| C2 (20) | 1 200 | 24 000 | 84 | 706 | 5 | 565 |
| C3 (20) | 1 200 | 24 000 | 97 | 727 | 4 | 566 |
| C4 (50) | 600 | 30 000 | 50 | 490 | 3 | 157 |

En el C2 hay además 7 billetes que el dispensador sacó para el retiro de Ezequiel y cuyo destino quedó sin confirmar, y 1 billete roto que el técnico retiró el domingo de la recogida. Por eso 1 200 + 84 − 706 − 5 − 7 − 1 = 565. Ningún casete pasó de 2 200 billetes ni se quedó en cero.

Los retiros según el diario, día por día:

| Día | Retiros solicitados y atendidos | Depósitos que se reciclan | Depósitos que van al C5 |
|---|---|---|---|
| jueves 8 (desde las 08:00) | 9 600 | 1 100 | 224 |
| viernes 9 | 16 400 | 1 960 | 400 |
| sábado 10 (incluye 140 en duda) | 18 200 | 2 270 | 400 |
| domingo 11 | 11 600 | 1 400 | 200 |
| lunes 12 (07:00 a 08:00) | 300 | 0 | 0 |
| **Total** | **56 100** | **6 730** | **1 224** |

De los 56 100 debitados, **55 960** se confirmaron como entregados y **140** quedaron en duda. Se depositaron 7 954 (6 730 reciclables y 1 224 que van al C5), así que los depósitos reciclados devolvieron cerca del 12 % de lo retirado.

El C5 se llenó así:

| Billete | Rechazos del dispensador | Depósitos no aptos o no reciclables | Roto del C2 (acta) | Esperados en el C5 | Contados en el C5 |
|---|---|---|---|---|---|
| 1 | 0 | 14 | 0 | 14 | 14 |
| 5 | 0 | 22 | 0 | 22 | 22 |
| 10 | 2 | 3 | 0 | 5 | 5 |
| 20 | 9 | 6 | 1 | **16** | **23** |
| 50 | 3 | 1 | 0 | 4 | 4 |
| 100 | 0 | 9 | 0 | 9 | 9 |

*Diagrama: **El cuadre en una sola figura.** Lo cargado más lo depositado menos lo entregado con confirmación da 34 994, y eso es lo que hay dentro. Los libros del banco, que dan los 140 de Ezequiel por entregados, esperaban 34 854: la diferencia son los 7 billetes de 20 de más en el C5.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html#09-diagrama-5))

La historia se lee así. El sábado a las **22:46:31**, Ezequiel Soteldo pidió 140,00. El dispensador contó 7 billetes de 20 del C2, el casete se atascó al terminar, el obturador (*shutter*, la tapa de la boca) no abrió y el cajero envió los billetes al C5 sin poder confirmar cuántos eran. Informó «error de dispensado, conteo incierto» y, como no sabía si entregó, no hubo reverso (*reversal*, la orden que deshace el débito) automático: a Ezequiel se le debitaron 140,00 ([capítulos 6](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html) y [8](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html)). El contador del C2 bajó, pero el del C5 no subió. En el conteo aparecen **7 billetes de 20 de más en el C5 (140,00)**. Todo lo demás cuadra, y el video muestra que la boca no se abrió: el dinero nunca salió de la máquina.

Reinaldo cierra el **único descuadre** del ciclo y el banco le devuelve los 140,00 a Ezequiel ese mismo lunes a las **15:20**. Cómo se resuelve el reclamo `RCL-2027-071104` está en el [capítulo 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html).

### Práctica (en la terminal): Automatiza el cuadre con un archivo CSV

Un archivo **CSV** (*Comma-Separated Values*, valores separados por comas) es una tabla en texto plano. En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca09_cuadre.py`:

```
# Cuadre del ciclo jue 8 - lun 12: esperado contra contado, casete por casete.
import csv

FILAS = [  # casete, valor, cargado, depositado, dispensado (contador), rechazado, movido a mano
    ("C1", 10, 500, 61, 280, 2, 0),
    ("C2", 20, 1200, 84, 713, 5, -1),
    ("C3", 20, 1200, 97, 727, 4, 0),
    ("C4", 50, 600, 50, 490, 3, 0),
]
CONTEO = {"C1": 279, "C2": 565, "C3": 566, "C4": 157}
C5_ESPERADO = {1: 14, 5: 22, 10: 5, 20: 16, 50: 4, 100: 9}
C5_CONTADO = {1: 14, 5: 22, 10: 5, 20: 23, 50: 4, 100: 9}

with open("ca09_cuadre.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.writer(f)
    w.writerow(["casete", "valor", "esperado", "contado", "diferencia", "importe"])
    for casete, valor, carg, dep, disp, rech, mano in FILAS:
        esperado = carg + dep - disp - rech + mano
        dif = CONTEO[casete] - esperado
        w.writerow([casete, valor, esperado, CONTEO[casete], dif, dif * valor])
    for valor, esperado in C5_ESPERADO.items():
        dif = C5_CONTADO[valor] - esperado
        w.writerow([f"C5 de {valor}", valor, esperado, C5_CONTADO[valor], dif, dif * valor])

with open("ca09_cuadre.csv", encoding="utf-8") as f:
    filas = list(csv.DictReader(f))
for r in filas:
    print(f"{r['casete']:10} esperado {r['esperado']:>5}  contado {r['contado']:>5}  diferencia {r['diferencia']:>3}")
print("Descuadre total:", sum(int(r["importe"]) for r in filas))
```

```
python ca09_cuadre.py
```

1. Cambia en `CONTEO` el C4 a `156` y vuelve a ejecutar.
2. Quita el `-1` del C2 (el billete roto movido a mano) y mira qué descuadre aparece.

**Qué observar:** con los datos reales solo sobresale el C5 en los billetes de 20, por 140. Un billete de menos en el C4 aparece como faltante de 50. Si se olvida el movimiento del técnico, el C2 parece tener un faltante de 20 que no existe: lo que se anota en el acta también es parte del cuadre.

### La carga de este lunes

Del 147 salen cinco casetes con **34 994** (33 260 en C1 a C4 y 1 734 en el C5) y entran cuatro llenos y un C5 vacío. Para decidir cuánto poner, Reinaldo suma la demanda hasta el jueves a las 08:00: el resto del lunes (8 900), el martes (8 400), el miércoles (8 800) y la primera hora del jueves (300). Son 26 400 brutos, o 23 232 netos si los depósitos devuelven el 12 %.

Como el jueves es 15, deja además un colchón para el caso de que la visita falle y haya que aguantar ese día de quincena (15 360). La carga queda así:

| Casete | Billetes | Monto |
|---|---|---|
| C1 (10) | 300 | 3 000 |
| C2 (20) | 700 | 14 000 |
| C3 (20) | 700 | 14 000 |
| C4 (50) | 400 | 20 000 |
| **Total** | **2 100** | **51 000** |

Con 51 000 alcanza para los tres días y para el jueves de quincena si no llega la visita: 41 760 brutos, unos 36 750 netos, y queda un margen de unos 14 000.

## El costo del efectivo: dinero inmovilizado, transporte y seguro

El dinero dentro del cajero es un préstamo que el banco no hace. Si el banco puede colocar su efectivo al **6 % anual**, cada día que 10 000 están en un casete cuesta 10 000 × 0,06 / 365 ≈ 1,64. Parece poco, pero son 220 cajeros: 10 000 de más en cada uno son 2,2 millones quietos y unos **132 000 al año**.

En el ciclo del 147, el efectivo que hubo dentro promedió unos 60 000 y costó unos **39,43** en los cuatro días. La visita del lunes, en cambio, costó 85,00 más 25,50 de seguro por los 51 000 que entran y 17,50 por los 34 994 que salen: **128,00**.

> **Laboratorio interactivo: Planifica la carga**
>
> Antes de mover nada, apuesta: ¿qué sale más barato en ocho semanas, una visita semanal o tres? Cambia el efectivo que se deja en cada visita, la frecuencia y la demanda real, y mira cuántos días se queda sin billetes y cuánto cuesta el dinero quieto.
>
> El 147 durante ocho semanas, desde el lunes 5 de julio de 2027, con la demanda semanal del curso (15 y último de mes ×1,6, con un azar de ±12 % que se repite igual cada vez). Costos: visita 85,00, emergencia 240,00, seguro 0,05 % de lo transportado, dinero quieto 6 % al año. Los datos son simulados.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html#09-lab-1

En este ciclo del 147, mover el dinero fue más caro que tenerlo quieto.

Comparemos una semana normal. El 147 entrega 82 200 y recupera un 12 %, así que hay que traer unos 72 336 netos. Con un colchón fijo de 20 000:

| Visitas por semana | Carga por visita (aprox.) | Dinero quieto (6 %) | Visitas | Seguro | Total |
|---|---|---|---|---|---|
| 1 | 92 340 | 64,60 | 85,00 | 56,20 | 205,80 |
| 2 | 56 170 | 43,80 | 170,00 | 76,20 | 290,00 |
| 3 | 44 110 | 36,90 | 255,00 | 96,20 | 388,10 |

Con estas tarifas, menos visitas es más barato. ¿Por qué el banco visita dos veces? Porque el cuadro no cuenta tres riesgos: la semana que se sale del pronóstico, el fin de semana largo y el ataque a un cajero con más dinero dentro ([capítulo 10](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html)). Además, con 2 200 billetes por casete no siempre cabe lo de toda una semana de quincena en la denominación que se agota. La decisión es un equilibrio entre costo de dinero, costo de visitas, riesgo de quedar vacío y riesgo de pérdida.

> **En la práctica.** Cuando un cliente diga «el cajero no tenía plata», pide el lugar, el día y la hora: la respuesta suele estar en el monitoreo y en la carga anterior. Cuando te pidan cargar «un poco más por si acaso», convierte la frase en números: cuántos días sin efectivo evita y cuánto cuesta el dinero quieto de más en todos los cajeros. Y cuando un cuadre no dé, no lo redondees: anota el descuadre, guarda diario y video, y ciérralo con la evidencia.

**Lo que te llevas:** El efectivo del cajero se planifica como inventario: el objetivo es que nunca falte y que sobre lo menos posible.

### Pruébate

- **¿Qué tres fuentes se comparan en un cuadre?**
  Respuesta: Los contadores del cajero, el diario electrónico y el conteo físico de la transportadora.
- **¿Qué es el retiro neto?**
  Respuesta: Los retiros menos los depósitos que se reciclan: lo que de verdad hay que traer.
- **¿Por qué un sobrante también se investiga?**
  Respuesta: Porque puede significar que a un cliente se le debitó dinero que no recibió, o que algo se cargó o contó mal.
- **¿Cuánto cuesta tener 10 000 quietos un año al 6 %?**
  Respuesta: 600; en 220 cajeros, 132 000.
- **¿Para qué sirve el control dual?**
  Respuesta: Para que ninguna persona sola pueda abrir la bóveda o alterar el conteo.
- **¿Qué pasa en el pronóstico con un día en que el cajero se quedó vacío?**
  Respuesta: No refleja la demanda real; hay que marcarlo para no pronosticar de menos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **costo de oportunidad** y cómo se relaciona con la tasa que cada banco usa para el dinero quieto?
   Pista: busca «opportunity cost of cash holding».
2. ¿Qué diferencia hay entre un promedio móvil y un **suavizado exponencial**?
   Pista: busca «simple exponential smoothing».
3. ¿Cómo se define el punto de reorden y el inventario de seguridad?
   Pista: busca «safety stock reorder point».
4. ¿Qué hace un banco central con los billetes que ya no son aptos para circular?
   Pista: busca «banknote fitness sorting».
5. ¿Qué reglas sigue una transportadora de valores en tu país y quién la supervisa?
   Pista: busca «regulación transporte de valores».

### Para saber más

- [Cómo funciona un banco, cap. 14: redes de cajeros automáticos](https://aaramirez.github.io/banca/14-cajeros-automaticos.html) · resumen del panorama
- [Investigación de operaciones, cap. 11: inventarios](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) · cuánto pedir y cuándo
- [Python: módulo csv (inglés)](https://docs.python.org/3/library/csv.html) · documentación
- [Python: módulo statistics (inglés)](https://docs.python.org/3/library/statistics.html) · documentación

---

# Ataques físicos: skimming, atrapadores y explosivos

*Miércoles, 06:52, con la persiana a medio subir. Un hombre pega algo sobre la ranura del 147 y algo más en el marco de la pantalla. A las 06:53 el cajero ya no acepta tarjetas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html.

Miércoles 14 de julio de 2027, 06:52. El vestíbulo del **Centro Comercial Los Apamates** abre a medias para la limpieza y el `BEJ00147` todavía no atiende (abre a las 07:00). Un hombre se acerca al cajero, pega una **boquilla falsa** con un lector de banda sobre la ranura de la tarjeta y una **microcámara** en el marco de la pantalla. A las **06:53** el detector antiskimming (*anti-skimming*, contra los copiadores de tarjetas) del lector marca «cuerpo extraño»: el cajero se pone **fuera de servicio para tarjetas** y avisa al centro de monitoreo.

**Yolimar Bracho**, operadora del turno de noche, mira la imagen de la cámara de la ranura, ve la pieza añadida y a las **06:58** llama a la seguridad del centro comercial. El hombre se va. La policía retira el aparato a las **07:20** y el 147 abre a las **08:05**, una hora tarde. **Ninguna tarjeta fue copiada**: el cajero no aceptó ninguna con el cuerpo extraño puesto. Este capítulo mira quién ataca el cajero por fuera, cómo y qué lo frena. Los ataques por dentro de la computadora son el [capítulo 11](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html).

*Diagrama: **Dónde golpea cada ataque.** La parte alta del cajero es lo que toca el cliente y ahí se roban datos y tarjetas; la boca, los billetes del cliente; la parte baja, la bóveda, donde está el efectivo del banco.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html#10-diagrama-1))

*Diagrama: **La mañana del miércoles 14.** Seis momentos entre el hombre, el cajero, el monitoreo y la policía. La defensa que ganó tiempo fue el detector, y la que cerró el caso fue alguien mirando la cámara y llamando.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html#10-diagrama-5))

## *Skimming* y *shimming*: copiar la banda o espiar el chip desde la ranura

> **Imagínalo así.** Imagina a alguien que coloca una ventanilla falsa delante de la verdadera. Tú entregas tu documento, él lo fotocopia y lo pasa a la ventanilla de atrás, que te atiende como siempre. No notas nada porque todo salió bien.

El **skimming** (copiado de la banda) es eso: un aparato delgado sobre la ranura lee la **banda magnética** mientras la tarjeta entra o sale. La banda guarda datos fijos, sin un secreto que cambie en cada uso, así que con la copia se graba otra tarjeta igual (el detalle está en [Puntos de venta, cap. 6](https://aaramirez.github.io/puntos-de-venta/06-de-la-banda-al-chip.html)).

El **shimming** (de *shim*, lámina o cuña) ataca el **chip**: se desliza una lámina finísima dentro de la ranura que escucha la conversación entre el chip y el cajero. No permite fabricar un chip igual, porque las claves no salen de la tarjeta. El riesgo está en usar lo escuchado donde se verifique mal: para eso los emisores ponen en el chip un valor de verificación distinto del de la banda (**iCVV**, *Integrated Circuit Card Verification Value*) y lo comprueban. Hay además versiones activas que **retransmiten** en tiempo real la conversación a otro terminal (un **relevo**, *relay*), que la asociación europea **EAST** (*European Association for Secure Transactions*, asociación europea para las transacciones seguras) describe entre los fraudes de terminal.

Los lectores **sin contacto** (*contactless*) ayudan: si la tarjeta no entra en ninguna ranura, no hay ranura donde copiar. No eliminan todos los riesgos, pero sí el de una lámina o una boquilla.

El daño llega días o meses después, lejos del cajero: con la banda copiada y el PIN se hacen retiros en cajeros que todavía aceptan banda, a menudo en otro país. Ese rastro se sigue en el [capítulo 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html).

## Cámaras ocultas y teclados superpuestos: robar el PIN

La copia de la banda sirve de poco sin la clave. Hay dos maneras de robar el **PIN** (*Personal Identification Number*):

| Aparato | Dónde va | Cómo se nota |
|---|---|---|
| **Microcámara** (*pinhole camera*) | en el marco de la pantalla, en un portafolletos o sobre el teclado | un orificio, una pieza que no coincide con el color o que sobresale |
| **Teclado superpuesto** (*keypad overlay*) | encima del teclado verdadero | teclas más altas o blandas, marco más grueso, bordes que se levantan |

El **EPP** (*Encrypting PIN Pad*, teclado cifrador) protege el PIN *dentro* del cajero (ver [capítulo 2](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html)), pero no puede evitar que lo vean desde arriba ni que una tapa falsa anote las teclas antes de que lleguen a él. La defensa más barata es del cliente: **cubrir la mano** al teclear.

*Diagrama: **Del cajero al retiro que la clienta no hizo.** La operación original sale normal; el robo se descubre después. Por eso detectar el aparato antes de que se use vale más que cualquier reclamo posterior.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html#10-diagrama-2))

## Atrapadores de billetes y de tarjetas: el cajero que no entrega

Un **atrapador de billetes** (*cash trapping*) es una pieza puesta delante de la boca. El cajero cuenta, debita y empuja los billetes, que quedan presos detrás. La persona cree que falló, se va y el ladrón vuelve a retirar la pieza y el fajo. Un **atrapador de tarjetas** (*card trapping*) hace lo mismo con la tarjeta, a veces con la ayuda de un «buen samaritano» que aconseja teclear el PIN de nuevo para recuperarla.

*Diagrama: **El engaño del atrapador de billetes.** El sistema hizo su trabajo: entregó y debitó. Lo que falla es que el billete nunca llega a la mano.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html#10-diagrama-3))

Si te pasa: **no te vayas** ni aceptes ayuda de un desconocido, llama al banco desde ahí (la línea de Banco Ejemplo es 0800-555-0200) y, si la tarjeta no sale, bloquéala. Para el banco, los sensores de la boca y la cámara son la evidencia: sin ellos, un atrapado se parece demasiado a un retiro normal. Cómo se resuelve el reclamo está en el [capítulo 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html).

## Ataques a la bóveda: arranque, corte y explosivos

Lo que no se roba a un cliente se busca en la bóveda, donde puede haber decenas de miles. Los tres caminos:

- **Arranque** (*rip-out*): llevarse el cajero entero, a veces con un vehículo, y abrirlo en otro sitio.
- **Corte, taladro o palanca** (*in-situ burglary*): abrir la bóveda allí mismo con herramientas.
- **Explosivos**: con gas (*gas attack*) que se enciende dentro, o con explosivos sólidos. Son rápidos y violentos: dañan el local y ponen en riesgo a quien vive o pasa cerca.

La **EAST** publica cifras de Europa. En **2025**, los ataques físicos a cajeros bajaron a **2 986** (desde 5 593 en 2024, sobre todo porque bajaron los de tipo no especificado) y los de explosivos, a **565** (desde 602). Pero las pérdidas subieron a **19 millones de euros** (desde 12), y el **71 %** de ellas fue por explosivos: **13,5 millones** (8,6 en 2024). Las pérdidas publicadas no incluyen los daños al equipo ni al edificio, que suelen superar el efectivo robado.

> **Un caso real.** El 29 de abril de 2026, Eurojust informó que una operación conjunta de autoridades de Países Bajos, Alemania y Suiza, con apoyo de Europol, desmanteló un grupo neerlandés sospechoso de más de una decena de ataques con explosivos a cajeros en Alemania y Suiza. Hubo nueve detenidos. Según el comunicado, usaban una mezcla con polvo de aluminio y, cuando los bancos de Países Bajos tomaron medidas preventivas, trasladaron su actividad a los países vecinos.

La lección: el delincuente va donde la defensa es más débil.

## Las defensas: antiskimming, lectores sin contacto, entintado de billetes, sensores y alarmas

Ninguna defensa sola alcanza. Se apilan **capas** (*defense in depth*), y cada una hace una de cuatro cosas: **avisar**, **sujetar**, **resistir** o **quitar el valor**.

| Defensa | Contra qué | Qué hace |
|---|---|---|
| **Detector antiskimming** | boquillas sobre la ranura | detecta un objeto pegado y deja de aceptar tarjetas |
| **Lector motorizado con movimiento irregular** (*jitter*) | copia de la banda | mueve la tarjeta a tirones para estropear la lectura de un aparato añadido |
| **Sin contacto y chip** | copia | la tarjeta no entra en la ranura, o lo que se copia no basta |
| **Protector del teclado** | cámaras | estorba la vista sobre el PIN |
| **Sensores de boca y cámara** | atrapadores | registran que el fajo no salió y graban |
| **Sensores de puerta, vibración, inclinación y temperatura** | corte, arranque, gas | avisan al instante al monitoreo |
| **Anclaje** | arranque | fija el cajero al piso |
| **Bóveda certificada** | corte y explosivos | resiste un tiempo definido por la norma |
| **Entintado** (*ink staining*) | arranque y explosivos | mancha los billetes si se fuerza la protección |

La **bóveda** se clasifica con la norma europea **EN 1143-1** (hay grados específicos para cajas de cajero: L y I a VIII; la marca **EX**, para los grados II a VIII, indica que además resistió un ensayo con explosivos) o con **UL 291**, de *Underwriters Laboratories* (**UL**, organismo que ensaya y certifica productos), en Estados Unidos. El 147 tiene una bóveda de **grado IV** con sensores y entintado. La certificación no promete que nadie la abra: promete que cuesta tiempo y herramientas, y ese tiempo sirve si alguien está escuchando la alarma.

El entintado merece una línea aparte. Es un **sistema inteligente de neutralización de billetes** (**IBNS**, *Intelligent Banknote Neutralisation System*): al forzar el casete, tinta (o pegamento) arruina los billetes. El Banco Central Europeo pide no aceptar billetes manchados, porque probablemente son robados. Así el ladrón se lleva papel que no puede gastar.

*Diagrama: **Las capas que protegen los billetes.** De arriba abajo, avisar, sujetar, resistir y quitar el valor. A la derecha, qué ataque se topa con cada capa.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html#10-diagrama-4))

> **Laboratorio interactivo: Capas de defensa**
>
> Activa y desactiva defensas para los 220 cajeros y calcula el año. Antes de calcular, apuesta: ¿qué defensa quita más pérdida por cada dólar que cuesta? Busca la combinación con el total (pérdida más defensas) más bajo.
>
> Los 220 cajeros de Banco Ejemplo durante un año. Frecuencias, pérdidas y precios son **inventados** para comparar combinaciones; no son estadísticas reales.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html#10-lab-2

Banco Ejemplo, como cualquier banco, no puede poner todo en todos los cajeros. Elige por riesgo: un cajero de pared en una gasolinera de carretera, aislado, pide más que uno de vestíbulo en un centro comercial con guardia.

### Práctica (en la terminal): Lee la mañana del 14 en un registro de eventos

En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca10_eventos.py`:

```
# Registro (simulado) del 147 el miercoles 14-7-2027.
import datetime as dt

EVENTOS = [
    ("06:52", "camara", "movimiento frente a la ranura"),
    ("06:53", "lector", "CUERPO_EXTRANO"),
    ("06:53", "cajero", "FUERA_DE_SERVICIO_TARJETAS"),
    ("06:58", "monitoreo", "llamada a seguridad del centro comercial"),
    ("07:00", "vestibulo", "apertura prevista"),
    ("07:20", "sitio", "aparato retirado con la policia"),
    ("08:05", "cajero", "EN_SERVICIO"),
]

def hora(t):
    return dt.datetime.strptime("2027-07-14 " + t, "%Y-%m-%d %H:%M")

def primero(texto):
    return next(hora(t) for t, _, m in EVENTOS if texto in m)

deteccion = primero("CUERPO_EXTRANO")
print("Minutos de deteccion a llamada:", (primero("llamada") - deteccion).seconds // 60)
print("Minutos sin aceptar tarjetas:", (primero("EN_SERVICIO") - deteccion).seconds // 60)
print("Minutos de atraso sobre la apertura:", (primero("EN_SERVICIO") - hora("07:00")).seconds // 60)
tarjetas = [m for _, o, m in EVENTOS if "TARJETA_INSERTADA" in m]
print("Tarjetas insertadas en la ventana:", len(tarjetas))
```

```
python ca10_eventos.py
```

1. Añade un evento `("06:52", "lector", "TARJETA_INSERTADA")` antes de la detección y piensa qué tendría que hacer el banco con esa tarjeta.
2. Cambia la llamada a las `07:15` y mira cuánto crece el tiempo hasta avisar.

**Qué observar:** cinco minutos entre la detección y la llamada, 72 minutos sin aceptar tarjetas y 65 de atraso sobre la apertura. El costo del ataque frustrado es un cajero fuera de servicio una hora; el de uno que sí copia tarjetas se cuenta en semanas. Si hubiera entrado una tarjeta antes de la detección, habría que revisarla y, ante la duda, reponerla.

## Qué puede revisar el cliente y qué revisa el personal en cada visita

Nadie necesita ser técnico para mirar antes de usar:

**El cliente**, en diez segundos: 1. ¿La ranura o el teclado se ven distintos, más gruesos, flojos o mal pegados? Tira suavemente de la boquilla: lo de fábrica no se mueve. 2. ¿Hay una cámara o un orificio raro apuntando al teclado? 3. Cubre el PIN con la otra mano. 4. Si algo no sale, no te vayas: llama al banco.

**El personal** (técnico, transportadora, guardia o empleado de la sucursal), en cada visita: - comparar el frente con una **foto de referencia** del cajero sano; - revisar ranura, teclado, boca, marco de la pantalla y folletos o publicidad cercana; - comprobar que las cámaras, los sensores y el detector antiskimming **reportan** (una defensa apagada no existe); - confirmar que el anclaje y las cerraduras están intactos y anotar la revisión.

Si hay un aparato puesto, **no se toca**: se saca el cajero de servicio, se avisa a seguridad y a la policía y se guarda el video. El aparato es evidencia.

> **Laboratorio interactivo: Encuentra el lector falso**
>
> Compara fotos simuladas de cajeros contra la referencia y encuentra las piezas que no son del fabricante. Ojo: alguna foto puede estar sana.
>
> A la izquierda, un cajero como salió de fábrica. A la derecha, la foto a revisar. Toca (o usa Tab y Enter) las piezas que no son del fabricante; si no hay ninguna, no marques nada. Luego pulsa «Comprobar». Son dibujos simulados.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html#10-lab-1

### Práctica (en el navegador): Revisa las cifras públicas

Abre el [comunicado de EAST sobre 2025](https://www.association-secure-transactions.eu/data-relay-attacks-drive-up-european-terminal-related-fraud-incidents/) y busca el apartado de ataques físicos.

1. Calcula la pérdida media por ataque con explosivos: 13,5 millones entre 565.
2. Calcula qué parte de los ataques físicos fueron no especificados en 2024 y en 2025.
3. Compara el número de ataques con las pérdidas de un año al otro.

**Qué observar:** el número total de ataques cae a la mitad y aun así las pérdidas suben: contar incidentes no dice cuánto se pierde. La media por ataque con explosivos ronda los 24 000 euros, y la publicación no incluye los daños al edificio.

> **En la práctica.** Si atiendes a alguien que dice que un cajero «tenía una pieza rara», trátalo como urgente: pide el identificador del cajero y la hora, y pásalo al centro de monitoreo. Si un cliente dice que alguien lo ayudó a recuperar su tarjeta, bloquéala sin esperar. Para quien compra o mantiene cajeros, la pregunta no es solo qué defensas trae el aparato, sino quién las mira cuando suenan.

**Lo que te llevas:** Por fuera se ataca al cliente para robar su tarjeta y su PIN; por dentro, a la bóveda: cada defensa vuelve un ataque más caro o inútil.

### Pruébate

- **¿Qué diferencia hay entre *skimming* y *shimming*?**
  Respuesta: El primero copia la banda con un lector sobre la ranura; el segundo mete una lámina que escucha al chip.
- **¿Por qué no basta el EPP para proteger el PIN?**
  Respuesta: Porque cifra lo que se teclea en él, pero no impide que una cámara lo vea o que una tapa falsa anote las teclas antes.
- **¿Qué hizo que ninguna tarjeta se copiara en el 147?**
  Respuesta: El detector antiskimming marcó el cuerpo extraño y el cajero dejó de aceptar tarjetas antes de que alguien lo usara.
- **¿Qué hace el entintado?**
  Respuesta: Mancha los billetes cuando se fuerza la protección, para que no se puedan gastar.
- **¿Qué indica la marca EX de EN 1143-1?**
  Respuesta: Que la bóveda se ensayó además contra explosivos.
- **¿Qué hace un cliente si el cajero no le entrega el dinero?**
  Respuesta: No irse, no aceptar ayuda de desconocidos y llamar al banco.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo «ve» un detector antiskimming que hay algo pegado en la ranura?
   Pista: busca «anti-skimming sensor ATM electromagnetic».
2. ¿Qué diferencia hay entre los valores de verificación de la banda, del chip y del reverso de la tarjeta?
   Pista: busca «CVV1 CVV2 iCVV».
3. ¿Qué gas usan los ataques con explosivos a cajeros y cómo lo neutraliza una bóveda?
   Pista: busca «ATM gas attack neutralisation system».
4. ¿Cómo reembolsa un banco central los billetes entintados de quien los recibió de buena fe?
   Pista: busca «ink-stained banknotes exchange ECB».
5. ¿Qué prueban exactamente los grados de resistencia de una caja fuerte?
   Pista: busca «resistance unit RU safe testing».

### Para saber más

- [EAST: comunicado con las cifras de 2025 (inglés)](https://www.association-secure-transactions.eu/data-relay-attacks-drive-up-european-terminal-related-fraud-incidents/) · informe
- [EAST: definiciones de ataques físicos a cajeros (inglés)](https://www.association-secure-transactions.eu/industry-information/terminal-physical-attack-definitions-terminology/) · referencia
- [Eurojust: nueve detenidos por ataques con explosivos a cajeros (inglés)](https://www.eurojust.europa.eu/news/nine-arrests-connected-atm-bombings-across-europe) · caso
- [Banco Central Europeo: billetes manchados de tinta (inglés)](https://www.ecb.europa.eu/euro/banknotes/ink-stained/html/index.en.html) · lectura
- [PCI SSC (Payment Card Industry Security Standards Council, consejo de normas de seguridad de las tarjetas): seguridad de dispositivos de ingreso de PIN (inglés)](https://www.pcisecuritystandards.org/standards/pts-poi/) · norma

---

# Ataques lógicos: malware, caja negra y jackpotting

*Domingo 1 de agosto de 2027, 03:12. En un cajero de una estación de servicio se abre la parte de arriba y alguien intenta que escupa billetes sin tarjeta ni banco. No lo logra. Este capítulo explica cómo funciona ese ataque, qué lo detiene y cómo se cuida un parque de 220 cajeros.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html.

Domingo 1 de agosto de 2027, 03:12. El cajero **`BEJ00188`** de Banco Ejemplo, un equipo del fabricante **Cofre Digital** en una estación de servicio de la carretera a Valle Hondo, avisa que se abrió su **puerta superior**. No hay ninguna visita de mantenimiento programada. En el centro de monitoreo, **Yolimar Bracho** mira la alerta.

Alguien abrió la parte de arriba con una llave genérica, desenchufó el cable que va de la computadora al dispensador y conectó un aparato propio. Quiere que el dispensador entregue billetes obedeciéndole a él. A las **03:19** llega la patrulla y no sale ni un billete.

No fue suerte: una medida que el banco había tomado antes bastó. Este capítulo explica cuál y por qué.

> **Imagínalo así.** Imagina un cajero humano detrás de una ventanilla. Siempre entrega dinero cuando su gerente se lo ordena. Un ladrón no rompe la caja: se cambia de voz y le habla por el intercomunicador imitando al gerente. Si el cajero entrega a cualquiera que suene parecido, está perdido. Si exige una contraseña que cambia en cada orden, la imitación no sirve. Los ataques lógicos son órdenes falsas; la defensa es saber de quién viene cada orden.

## La analogía de engañar al cajero humano con una orden falsa del gerente

Un cajero tiene dos mitades (se ve en [el *hardware*](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html)): arriba, una computadora común; abajo, una caja fuerte. Romper la caja fuerte es lento y ruidoso. Engañarla no: basta con que el dispensador crea que la orden viene de quien manda.

Un **ataque lógico** (*logical attack*) es cualquiera que no rompe la bóveda, sino que manipula las órdenes o los programas. Su resultado más visible se llama ***jackpotting*** (el «premio mayor»: hacer que el cajero entregue billetes como una máquina tragamonedas que paga sin parar). Ni la tarjeta ni la cuenta de nadie participan: la pérdida es del dueño del cajero.

Una retirada normal tiene una cadena de permisos. El cliente se identifica, el *host* (servidor central: el sistema que manda al cajero) pregunta al banco, el banco autoriza y solo entonces la aplicación ordena dispensar. Un ataque lógico mete la orden falsa en algún punto de la cadena.

*Diagrama: **Por dónde entra una orden falsa.** La cadena normal va de arriba abajo: *host*, aplicación del cajero, **XFS** (*eXtensions for Financial Services*, extensiones para servicios financieros: la capa que ordena a las piezas), dispensador. Hay tres puntos de ataque: un programa dentro de la computadora, un aparato en el cable del dispensador y un *host* falso en la red.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html#11-diagrama-1))

| Ataque | Dónde engaña | Qué necesita | Qué pierde quien lo sufre |
|---|---|---|---|
| ***Malware*** (programa malicioso) en el cajero | Dentro de la computadora, por encima de XFS | Poner un programa en el cajero | El efectivo cargado |
| **Caja negra** | En el cable, delante del dispensador | Abrir la parte superior | El efectivo cargado |
| ***Host* falso** | En la red entre el cajero y el centro | Meterse en la conexión | El efectivo de cada retiro falso |
| **Arranque ajeno** o disco extraído | En el sistema antes de que arranque | Abrir el equipo | El control del cajero |

## *Jackpotting* con *malware*: los casos públicos y cómo se instala el programa

El ***malware*** (*malicious software*) de cajeros es un programa que se cuela en la computadora y habla directo con el dispensador, sin pasar por el banco. La puerta de entrada casi nunca es un truco genial de internet: es el **acceso físico**. Alguien abre la parte superior o usa un acceso remoto mal protegido y coloca el programa.

Para entregar billetes, muchos de estos programas usan **XFS**, la capa que se explica en el [capítulo 4](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html). El FBI lo resume así: si un atacante puede dar sus propias órdenes a XFS, se salta la autorización del banco.

| Año | Caso público | Cómo entraba, a grandes rasgos | Fuente |
|---|---|---|---|
| 2013 | **Ploutus**, descubierto en México | Programa en el cajero; se manejaba con un teclado o por mensajes de texto | Mandiant |
| 2014 | **Tyupkin**, en América Latina, Europa y Asia | Acceso físico y arranque desde un disco compacto; solo respondía en horas fijas de la noche | Kaspersky e Interpol |
| 2017 | **Cutlet Maker**, un conjunto vendido en foros clandestinos | Programa que se copia al cajero; se ofrecía por unos 5 000 dólares | Kaspersky |
| 2018 | Primeros avisos de *jackpotting* en Estados Unidos | El Servicio Secreto alertó a los bancos sobre una variante de Ploutus | KrebsOnSecurity |
| 2026 | Alerta del FBI del 19 de febrero | De unos 1 900 incidentes reportados desde 2020, más de 700 fueron en 2025, con más de 20 millones de dólares perdidos | FBI |

La misma alerta describe lo más común: abrir el frente del cajero con **llaves genéricas** fáciles de conseguir y luego trabajar sobre el disco duro, quitarlo y devolverlo con el programa, o reemplazarlo por otro preparado. Por eso la primera defensa no es un programa: es saber quién abre la tapa y avisar cuando alguien la abre.

*Diagrama: **El retiro legítimo y el *jackpotting*.** A la izquierda, el retiro normal: el *host* autoriza y la aplicación ordena. A la derecha, el *malware*: ordena por su cuenta y el *host* ni se entera. Por eso el diario del cajero y los contadores del efectivo pueden no coincidir.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html#11-diagrama-2))

El ***jackpotting*** deja una señal que ayuda: los billetes salen sin que exista la transacción. El [cuadre](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html) la descubre (contadores y casetes que no coinciden), pero tarde. Un monitoreo que ve dispensados sin solicitud la descubre pronto.

## La caja negra (*black box*): hablarle directo al dispensador

La **caja negra** (*black box*) es un aparato que el atacante conecta **en lugar de la computadora**: desenchufa el cable del dispensador y le envía órdenes él mismo.

> **Laboratorio interactivo: La caja negra**
>
> Un atacante abre la parte superior del cajero y conecta un aparato al dispensador. Enciende una defensa a la vez (o varias), apuesta dónde se detendrá y suéltalo. Cifras simuladas.
>
> Cajero de vestíbulo con 30 000,00 cargados (cifra del ejercicio). El atacante necesita 3 minutos para abrir y conectar; una vez obedecido, el dispensador entrega 2 000,00 por minuto; la patrulla llega 7 minutos después de la alerta.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html#11-lab-1

Como no instala nada en el cajero, una lista de programas permitidos ni se entera.

El dispensador es, en el fondo, otra pequeña computadora con su propio programa interno (el ***firmware***). La pregunta que decide el ataque es: **¿cómo sabe quién le habla?** Si acepta cualquier mensaje bien formado, la caja negra gana. Si exige un sello que solo la computadora verdadera puede poner, pierde.

Europa los conoce bien. En mayo de 2017, una operación coordinada con Europol terminó con 27 detenidos en varios países por ataques de caja negra.

Por eso bastó en Valle Hondo: en 2026 Banco Ejemplo actualizó ese dispensador para que solo acepte órdenes **cifradas y autenticadas** de su computadora.

*Diagrama: **Caja negra contra dispensador autenticado.** Arriba, un dispensador que confía en cualquiera: entrega. Abajo, uno que exige sello cifrado y autenticado: la caja negra no tiene la clave, el dispensador rechaza cada orden y anota el intento. Es lo que pasó a las 03:12 en el `BEJ00188`.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html#11-diagrama-3))

### Práctica (en la terminal): Un dispensador que solo obedece mensajes sellados

Vas a simular el dispensador y a atacarlo con cuatro órdenes falsas, sin tocar ningún equipo real. Trabaja en la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

El sello es un **HMAC** (*Hash-based Message Authentication Code*, código de autenticación de mensaje basado en una función de resumen): un número calculado con el mensaje y una clave secreta, que nadie sin la clave puede fabricar. Guarda este programa como `ca11_dispensador.py`:

```
# Un dispensador que solo obedece mensajes sellados con HMAC y con número de orden nuevo.
import hashlib
import hmac
import json
import secrets

CLAVE = secrets.token_bytes(32)        # la comparten la computadora y el dispensador

def sellar(orden, clave):
    texto = json.dumps(orden, sort_keys=True).encode()
    return {"orden": orden, "sello": hmac.new(clave, texto, hashlib.sha256).hexdigest()}

class Dispensador:
    def __init__(self, clave):
        self.clave = clave
        self.ultimo = 0                # último número de orden aceptado
        self.billetes = 2000           # billetes de 20 en el casete
        self.rechazos = 0

    def recibir(self, mensaje):
        orden = mensaje.get("orden", {})
        texto = json.dumps(orden, sort_keys=True).encode()
        esperado = hmac.new(self.clave, texto, hashlib.sha256).hexdigest()
        if not hmac.compare_digest(esperado, str(mensaje.get("sello", ""))):
            return self.rechazar("sello incorrecto")
        if orden["numero"] <= self.ultimo:
            return self.rechazar("orden repetida")
        if orden["billetes"] > self.billetes:
            return self.rechazar("no hay tantos billetes")
        self.ultimo = orden["numero"]
        self.billetes -= orden["billetes"]
        return f"ENTREGA {orden['billetes']} billetes"

    def rechazar(self, motivo):
        self.rechazos += 1
        return "rechazada: " + motivo

dispensador = Dispensador(CLAVE)
legitima = sellar({"numero": 1, "billetes": 7}, CLAVE)

intentos = [
    ("La computadora del cajero", legitima),
    ("Caja negra sin sello", {"orden": {"numero": 2, "billetes": 2000}, "sello": ""}),
    ("Caja negra con una clave inventada",
     sellar({"numero": 2, "billetes": 40}, secrets.token_bytes(32))),
    ("Caja negra repite la orden grabada", legitima),
    ("Caja negra cambia 7 por 40 en la grabada",
     {"orden": {"numero": 1, "billetes": 40}, "sello": legitima["sello"]}),
    ("La computadora, siguiente retiro", sellar({"numero": 2, "billetes": 5}, CLAVE)),
]
for quien, mensaje in intentos:
    print(f"{quien:42} -> {dispensador.recibir(mensaje)}")
print(f"\nBilletes que quedan: {dispensador.billetes} · órdenes rechazadas: {dispensador.rechazos}")
```

Con el entorno activado:

```
python ca11_dispensador.py
```

1. Mira qué motivo recibe cada intento.
2. Borra en la clase `Dispensador` la comprobación de `orden["numero"] <= self.ultimo` y vuelve a ejecutar: ¿qué ataque pasa ahora?

**Qué observar:** solo la computadora con la clave consigue billetes. Sin el número de orden, la orden grabada se vuelve a aceptar tantas veces como se repita: sellar no basta, cada orden tiene que ser nueva. Los dispensadores reales usan su propio protocolo y guardan las claves en componentes protegidos; la idea es la misma.

## El *host* falso y los ataques a la red del cajero

El cajero obedece al **host** que le responde (ver [la aplicación del cajero](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html)). Si un atacante se interpone en la conexión y contesta «aprobado» a todo, el cajero entregará sin que el banco haya autorizado nada: es un **host falso** (*host spoofing*, suplantación del servidor central). No hace falta tocar el dispensador.

Las defensas son las de cualquier red seria:

- **Canal cifrado**: una **VPN** (*Virtual Private Network*, red privada virtual) con **IPsec** (*Internet Protocol Security*, protocolo que cifra el tráfico entre dos puntos), como la que une al cajero `BEJ00147` con el banco, o **TLS** (*Transport Layer Security*, seguridad de la capa de transporte).
- **Autenticación mutua**: el cajero comprueba que habla con su banco y el banco que habla con su cajero.
- **Mensajes con código de autenticación**: cada respuesta lleva un sello que un intruso no puede calcular.
- **Segmentación**: el cajero solo puede hablar con quien debe; nada de una red compartida con el local.

*Diagrama: **El *host* falso, sin defensa y con autenticación mutua.** Se lee de arriba abajo. En A, el intruso contesta en lugar del centro y el cajero le cree. En B, cajero y *host* se identifican y sellan sus mensajes: la respuesta del intruso no tiene sello válido y el cajero la descarta.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html#11-diagrama-6))

*Diagrama: **Las defensas se apilan.** Cada capa cubre un camino distinto. Ninguna reemplaza a otra: el disco cifrado no detiene una caja negra, y el dispensador autenticado no detiene un programa que use a la computadora verdadera.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html#11-diagrama-4))

## Arranque desde USB y discos sin cifrar

Una computadora puede arrancar desde una memoria **USB** (*Universal Serial Bus*, puerto serie universal) o un disco si nadie se lo impide. Quien arranca el cajero con su propio sistema puede leer y modificar el disco del banco sin conocer ninguna contraseña. Y si el disco no está cifrado, puede sacarlo, llevarlo a su escritorio y cambiar archivos con calma.

Dos controles cierran esto:

- **BIOS protegida** (*Basic Input/Output System*, el programa que arranca el equipo; hoy se llama **UEFI**, *Unified Extensible Firmware Interface*): arranque solo desde el disco interno, con contraseña, y **arranque seguro** (*secure boot*), que solo deja ejecutar arranques firmados.
- **Cifrado del disco completo** (*full disk encryption*): un disco extraído es un bloque de ruido sin la clave, que idealmente queda atada al equipo con un módulo de seguridad.

## Las defensas: lista blanca de programas, cifrado del disco, autenticación del dispensador, BIOS protegida y comunicación cifrada con el *host*

La **lista blanca** (*allowlisting*, a veces *whitelisting*) invierte la lógica del antivirus. En vez de buscar lo malo, permite solo lo que está en la lista aprobada; todo lo demás se bloquea, aunque sea un programa que nadie haya visto antes. En un cajero funciona muy bien, porque sus programas cambian poco.

Para saber si un archivo sigue siendo el aprobado se usa un ***hash*** (resumen criptográfico): una huella corta que cambia por completo si cambia un solo byte. El FBI recomienda exactamente eso: partir de una **imagen maestra** (*gold image*, la copia oficial de todo el software del cajero) y comparar las huellas contra ella.

### Práctica (en la terminal): Una lista blanca por huellas

Vas a crear una imagen de mentira con tres «programas» de texto, sacar sus huellas y ver qué pasa al manipularla. En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca11_lista_blanca.py`:

```
# Lista blanca por hash: solo se ejecuta lo que está en la imagen aprobada del cajero.
import hashlib
import hmac
import json
import shutil
from pathlib import Path

CARPETA = Path("ca11_imagen")
CLAVE = b"clave-de-ejemplo-del-equipo-de-cajeros"   # en la vida real no va en el programa

def huella(ruta):
    return hashlib.sha256(ruta.read_bytes()).hexdigest()

def sello(lista):
    texto = json.dumps(lista, sort_keys=True).encode()
    return hmac.new(CLAVE, texto, hashlib.sha256).hexdigest()

# 1. La imagen aprobada: tres programas de mentira (son archivos de texto).
shutil.rmtree(CARPETA, ignore_errors=True)
CARPETA.mkdir()
for nombre in ("aplicacion_cajero.exe", "proveedor_xfs.dll", "agente_monitoreo.exe"):
    (CARPETA / nombre).write_text("programa aprobado " + nombre, encoding="utf-8")
lista = {p.name: huella(p) for p in sorted(CARPETA.iterdir())}
firma = sello(lista)

def puede_ejecutar(ruta, lista, firma):
    if not hmac.compare_digest(sello(lista), firma):
        return "BLOQUEADO: la lista fue alterada"
    if ruta.name not in lista:
        return "BLOQUEADO: no está en la lista"
    if huella(ruta) != lista[ruta.name]:
        return "BLOQUEADO: el archivo cambió"
    return "permitido"

def revisar(titulo, lista, firma):
    print(f"\n{titulo}")
    for p in sorted(CARPETA.iterdir()):
        print(f"  {p.name:24} {huella(p)[:12]}  {puede_ejecutar(p, lista, firma)}")

revisar("La imagen tal como salió del taller", lista, firma)

# 2. Alguien con acceso al disco agrega un programa y cambia otro.
(CARPETA / "actualizador.exe").write_text("programa desconocido", encoding="utf-8")
(CARPETA / "proveedor_xfs.dll").write_text("proveedor modificado", encoding="utf-8")
revisar("Después de la manipulación", lista, firma)

# 3. El atacante también reescribe la lista para que todo cuadre.
lista_falsa = {p.name: huella(p) for p in sorted(CARPETA.iterdir())}
revisar("Con la lista reescrita (sin la clave no hay sello)", lista_falsa, firma)
```

Con el entorno activado:

```
python ca11_lista_blanca.py
```

1. En la parte 2 del programa, cambia `proveedor_xfs.dll` por `aplicacion_cajero.exe` y ejecuta: mira cuál queda bloqueado ahora.
2. Busca en la salida la diferencia entre «no está en la lista» y «el archivo cambió».

**Qué observar:** la huella delata el archivo cambiado, la lista deja fuera al programa nuevo y el sello con clave delata a quien reescribe la lista para esconderlo. Un sistema real no confía en una clave dentro del programa: usa firmas y el control de aplicaciones del sistema operativo.

| Control | Frena *malware* | Frena caja negra | Frena *host* falso | Frena disco extraído o USB |
|---|---|---|---|---|
| Lista blanca de programas | Sí | No | No | En parte |
| Cifrado del disco | En parte | No | No | Sí |
| Dispensador autenticado | No por sí solo | **Sí** | No | No |
| BIOS protegida y arranque seguro | En parte | No | No | Sí |
| Canal cifrado y autenticado con el *host* | No | No | Sí | No |
| Cerradura única y sensor de puerta | Retrasa y avisa | Retrasa y avisa | No | Retrasa y avisa |

La primera columna (*malware*) y la última (disco extraído o USB) tienen casillas «en parte» porque cada control tiene letra pequeña: un disco cifrado puede no ayudar si el *malware* entra con el sistema encendido, y una lista blanca deja de actuar si alguien saca el disco o arranca otro sistema. Las normas de **PCI** (*Payment Card Industry*, industria de las tarjetas de pago) para el equipo que recibe el PIN están en [Banca cap. 22](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html); la seguridad de un sistema en general, en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/05-defensas-del-sistema.html).

> **Laboratorio interactivo: Endurece el cajero**
>
> Tienes un presupuesto fijo por cajero. Elige qué controles comprar, pulsa «Atacar» y mira qué ataques lógicos quedan abiertos. Precios y efectos simulados.
>
> Presupuesto: **120 puntos** por cajero. Los precios son puntos del ejercicio, no dinero real.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html#11-lab-2

## Parches, inventario y respuesta a incidentes en un parque grande

Banco Ejemplo tiene **220 cajeros**: **88** de Metalcaja (entre ellos el `BEJ00147`) y **132** de Cofre Digital, con dispensadores más viejos. En julio de 2027, **148** usaban Windows 10 IoT Enterprise **LTSC** (*Long-Term Servicing Channel*, canal de soporte a largo plazo) 2021 y **72** Windows 10 Enterprise **LTSB** (*Long-Term Servicing Branch*, su nombre anterior) 2016, que salieron del soporte extendido el **13 de octubre de 2026**. Microsoft ofrece **ESU** (*Extended Security Updates*, actualizaciones de seguridad extendidas) de pago hasta 2029, pero Banco Ejemplo no las contrató: esos 72 no reciben parches, y el plan es migrarlos antes del 31 de diciembre de 2027. Después del intento de agosto, **Eleonora Urbina**, gerenta del canal, y **Zulay Briceño**, de seguridad de la información, aceleran el endurecimiento de esos 72. Cómo vence el soporte se ve en [la aplicación del cajero](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html).

Para cuidar un parque así hacen falta tres cosas:

- **Inventario** (*asset inventory*): qué modelo, qué versión de programa y de *firmware* tiene cada cajero. Sin eso, nadie sabe cuántos dispensadores siguen sin autenticación.
- **Parches** (*patches*, correcciones de programas): primero en un cajero de prueba, después por tandas, con vuelta atrás.
- **Respuesta a incidentes** (*incident response*): quién hace qué en los primeros minutos, escrito antes.

### La madrugada del 1 de agosto

*Diagrama: **Del sensor a la patrulla.** Lo que pasó en el `BEJ00188`, minuto a minuto. La defensa que detuvo el dinero fue el dispensador; la que trajo a la patrulla fue el sensor de la puerta.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html#11-diagrama-5))

A las 03:13 el cajero informa además que perdió al dispensador: el cable ya no está en la computadora. Yolimar deja el cajero fuera de servicio desde el centro a las 03:14 y llama a la policía a las 03:15. La patrulla llega a las 03:19.

Después viene la parte que se olvida:

1. **No tocar ni reiniciar** sin necesidad: se conservan las pruebas.
2. Guardar el **diario electrónico**, los registros y el video.
3. Comparar las huellas del sistema con la imagen maestra.
4. Cuadrar el efectivo, aunque se crea que no salió nada.
5. Revisar si otros cajeros del mismo modelo están igual de protegidos y cambiar las llaves genéricas.

Antes de dar por puesto un control, búscalo en el inventario: si nadie sabe qué dispensadores tienen el *firmware* antiguo, el control existe en el manual y no en el parque.

> **En la práctica.** Cuando un fabricante dice que un cajero es «seguro contra caja negra», pregunta tres cosas: ¿con qué se autentica el dispensador?, ¿qué pasa si la computadora y el dispensador no se han emparejado? y ¿cómo sabemos cuántos equipos del parque lo tienen activado? La última se contesta con el inventario, no con la ficha del producto.

**Lo que te llevas:** Para vaciar un cajero sin romper la bóveda hay que engañar al dispensador: la defensa es que solo obedezca órdenes autenticadas.

### Pruébate

- **¿Por qué se llama *jackpotting*?**
  Respuesta: Porque el cajero entrega billetes sin parar y sin transacción, como una máquina tragamonedas que paga.
- **¿Qué diferencia hay entre *malware* y caja negra?**
  Respuesta: El malware es un programa dentro de la computadora del cajero; la caja negra es un aparato que sustituye a la computadora y habla directo con el dispensador.
- **¿Por qué la lista blanca no detiene una caja negra?**
  Respuesta: Porque la caja negra no ejecuta nada en la computadora del cajero: se conecta al dispensador.
- **¿Qué hace que una orden grabada no sirva una segunda vez?**
  Respuesta: Cada orden lleva un número o dato nuevo que el dispensador comprueba; si ya lo usó, la rechaza.
- **¿Qué permite un disco sin cifrar?**
  Respuesta: Sacarlo o arrancar con otro sistema y cambiar archivos sin ninguna contraseña.
- **¿Por qué hay que avisar a la policía además de confiar en el dispensador?**
  Respuesta: Porque el sensor avisa que alguien está dentro: el dinero queda a salvo, pero el equipo puede dañarse y el atacante volver.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **módulo de plataforma segura** (TPM) y qué guarda?
   Pista: busca «Trusted Platform Module BitLocker».
2. ¿Qué es el **emparejamiento** (*pairing*) entre la computadora y el dispensador, y quién lo puede volver a hacer?
   Pista: busca «ATM dispenser encrypted communication pairing».
3. ¿Qué es un **SBOM** y para qué lo recomienda el FBI?
   Pista: busca «software bill of materials».
4. ¿Cómo sabe un sistema operativo si un programa está firmado?
   Pista: busca «firma de código Authenticode».
5. ¿Qué es el control de acceso **802.1X** y cómo impide que un equipo extraño se conecte a la red de un cajero?
   Pista: busca «IEEE 802.1X port-based network access control».

### Para saber más

- [Alerta del FBI sobre jackpotting con malware, 19 de febrero de 2026 (PDF, inglés)](https://www.ic3.gov/CSA/2026/260219.pdf) · alerta oficial
- [Mandiant: nueva variante de Ploutus (inglés)](https://cloud.google.com/blog/topics/threat-intelligence/new-ploutus-variant) · análisis
- [Kaspersky e Interpol: Tyupkin, 2014 (inglés)](https://usa.kaspersky.com/about/press-releases/2014_kaspersky-lab-and-interpol-discover--tyupkin--a-malware-targeting-atms) · comunicado
- [Securelist: Cutlet Maker a la venta (inglés)](https://securelist.com/atm-malware-is-being-sold-on-darknet-market/81871/) · análisis
- [KrebsOnSecurity: el primer jackpotting en Estados Unidos, 2018 (inglés)](https://krebsonsecurity.com/2018/01/first-jackpotting-attacks-hit-u-s-atms/) · noticia
- [ATM Marketplace: 27 detenidos por ataques de caja negra, 2017 (inglés)](https://www.atmmarketplace.com/news/european-authorities-round-up-27-suspects-in-atm-black-box-attacks/) · noticia
- [Microsoft Learn: control de aplicaciones en Windows (inglés)](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol) · documentación
- [Microsoft Learn: arranque seguro (inglés)](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-secure-boot) · documentación
- [Microsoft Learn: BitLocker, cifrado de disco (inglés)](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) · documentación

---

# Reclamos y fraude en cajeros: «no me salió el dinero»

*Lunes 12 de julio de 2027. Ezequiel reclamó que el cajero le debitó 140,00 y no le dio nada. Con el cuadre del lunes, el banco lo resuelve antes de las 15:30. El mismo día, otra investigación encuentra de dónde salieron cien tarjetas copiadas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html.

Lunes 12 de julio de 2027, 08:00. En Los Apamates, **Custodia Blindada** cambia los casetes del cajero `BEJ00147`. Entre ellos va el **C5**, el casete de rechazo y retención, que quedó sellado desde el domingo. **Reinaldo Mogollón**, analista de gestión de efectivo, espera su conteo.

Detrás de ese conteo hay un cliente. El sábado a las 22:46:31, **Ezequiel Soteldo** pidió **140,00** con su débito. El cajero le debitó, pero no salió ni un billete. El domingo a las 08:15 llamó a la línea 0800-555-0200 y quedó abierto el reclamo **`RCL-2027-071104`**.

> **Imagínalo así.** Es como un paquete que la empresa de envíos marca como entregado y tú no recibiste. Tu palabra sola no basta, ni la de la empresa. Deciden las pruebas: el escaneo de salida, la firma, la cámara de la puerta y el conteo del depósito. En un cajero son el diario, los contadores, el video y el cuadre.

## «No me salió el dinero»: el reclamo más común y cómo se resuelve

Un **reclamo** (*dispute* o *claim*) es la queja de un cliente sobre un cargo de su cuenta. En cajeros, el más repetido es «pedí dinero, me lo debitaron y no me lo dio», o me dio de menos.

¿Por qué pasa? Casi siempre porque la operación se quedó **en duda**. La cuenta ya se debitó, pero el cajero no pudo confirmar qué hizo con los billetes. Cuando sabe con certeza que no entregó, manda un **reverso** (*reversal*, la orden que deshace el débito, explicada en [el retiro paso a paso](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html)). Cuando no lo sabe, no lo manda: reversar a ciegas regalaría dinero a quien sí lo tomó.

Esto le ocurrió a Ezequiel. El dispensador contó sus 7 billetes de 20, la recogida del casete **C2** se atascó, el **obturador** (*shutter*, la tapa de la boca de billetes) no abrió y el cajero mandó los billetes al C5. El sensor no pudo confirmar cuántos entraron, así que informó «error de dispensado, conteo incierto». Sin reverso, a Ezequiel le quedaron debitados 140,00.

*Diagrama: **El reclamo de principio a fin.** De arriba abajo: el retiro que queda en duda, la llamada, el desatasco, el cambio de casetes, el cuadre y la devolución. Nadie decide sobre el dinero hasta que el conteo del C5 llega al banco.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html#12-diagrama-1))

El camino típico de un reclamo es este:

1. **Registrar**: número de reclamo, cajero, hora, monto y lo que dice el cliente.
2. **Reunir evidencia** antes de que se pierda (el video se sobrescribe).
3. **Esperar el cuadre** si la operación está en duda.
4. **Decidir**: devolver todo, una parte o nada, con la razón por escrito.
5. **Ajustar la cuenta** y **avisar** al cliente.

Los plazos de cada paso los fija cada país y cada banco; conviene que el cliente sepa desde la primera llamada cuándo va a tener respuesta. La persona que atiende la llamada no decide: toma bien los datos (la atención por teléfono es del curso de [Cómo funciona un call center](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html)).

## La evidencia: diario electrónico, contadores, video y el cuadre del cajero

El **diario electrónico** (*electronic journal*) es la bitácora del cajero: una línea por cada cosa que pasa, con su hora. Para la operación de Ezequiel dice, en resumen (formato simplificado, como el del [capítulo 6](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html)):

```
2027-07-10 22:46:31  BEJ00147  RETIRO 140,00 SOLICITADO  ····2047
2027-07-10 22:46:36  RESPUESTA 00  AUT 530611  STAN 005377  RRN 719202005377
2027-07-10 22:46:39  DISPENSA C2 7x20  CONTADOS 7
2027-07-10 22:46:45  FALLO DE RECOGIDA C2  OBTURADOR NO ABRE
2027-07-10 22:46:49  RETRACCION A C5  CANTIDAD SIN CONFIRMAR
2027-07-10 22:46:52  ESTADO AL HOST  ERROR DE DISPENSADO, CONTEO INCIERTO
2027-07-10 22:55:00  REINICIO REMOTO DEL DISPENSADOR  C2 NO SE RECUPERA
2027-07-10 22:58:00  EN SERVICIO SIN C2
```

El **STAN** (*System Trace Audit Number*, número de traza de la operación) y el **RRN** (*Retrieval Reference Number*, número de referencia para recuperarla) identifican la operación en todos los sistemas, como se ve en [la red de cajeros](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html).

Las otras pruebas:

- **Contadores** (*counters*): lo que el dispensador dice haber sacado de cada casete desde la última carga.
- **Cuadre** (*reconciliation*): comparar lo cargado, lo dispensado y lo que de verdad hay en los casetes (ver [abastecimiento de efectivo](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html)).
- **Video**: las cámaras del cajero ven el rostro, la ranura y la boca de billetes.
- **Acta del técnico**: qué encontró y qué movió.

*Diagrama: **Tres fuentes que se cruzan.** El diario dice qué intentó el cajero, el conteo dice dónde quedó el dinero y el video dice qué hizo la persona. Una sola fuente puede engañar; cuando las tres coinciden, el caso se cierra.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html#12-diagrama-2))

El domingo a las 08:40 llegó **Gerónimo Chacín**, técnico de Metalcaja, y a las 09:05 abrió la bóveda con un custodio de Custodia Blindada (control dual: el técnico nunca la abre solo). Sacó un billete roto atascado en la recogida del C2, lo dejó en el C5 y lo anotó en un acta. A las 09:30 el C2 volvió al servicio y el C5 quedó sellado sin contar, porque el conteo es de la transportadora.

El lunes, el conteo trae la respuesta: en el C5 hay **7 billetes de 20 de más, 140,00**, además del billete roto que ya está anotado en el acta. Reinaldo cruza diario, contadores y video: la boca de billetes **nunca se abrió**. A las **15:20** el banco le abona los 140,00 a Ezequiel.

Si la cámara hubiera estado apagada, el caso se habría resuelto igual, pero con menos seguridad. Si nadie hubiera cuadrado el cajero, no se habría resuelto.

> **Laboratorio interactivo: Investiga el reclamo**
>
> Cuatro casos de práctica (no son el de Ezequiel). Abre cada fuente de evidencia y decide: devolver todo, una parte, nada o esperar. La respuesta aparece solo cuando decides.
>
> Abre las fuentes que quieras antes de decidir.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html#12-lab-1

### Práctica (en la terminal): Cruza el diario con el cuadre

Vas a escribir la regla que decide un reclamo y aplicarla con y sin cuadre. Trabaja en la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca12_cruce.py`:

```
# Cruce de diario, contadores y cuadre para decidir sobre «no me salió el dinero».
import csv
import io

# Diario electrónico del cajero (resumido y ficticio). Montos en centavos.
DIARIO = """stan,hora,monto,resultado,boca_abierta,retirados_por_cliente
005375,22:31,6000,ok,si,si
005376,22:39,10000,ok,si,si
005377,22:46,14000,error_conteo_incierto,no,no
005378,22:59,2000,ok,si,si
"""
# Cuadre: (billetes esperados, billetes contados). Solo los billetes de 20 del C5.
CUADRE = {"C5": (16, 23)}

def decidir(fila, sobrante):
    monto = int(fila["monto"])
    if fila["resultado"] == "ok" and fila["retirados_por_cliente"] == "si":
        return "no devolver: el diario muestra que tomó los billetes"
    if sobrante is None:
        return "esperar: aún no hay cuadre"
    if fila["boca_abierta"] == "no" and sobrante == monto:
        return f"devolver {monto / 100:.2f}: la boca no abrió y sobra exactamente eso"
    return "investigar a mano: las tres fuentes no coinciden"

filas = {f["stan"]: f for f in csv.DictReader(io.StringIO(DIARIO))}
esperados, contados = CUADRE["C5"]
sobrante = (contados - esperados) * 2000            # centavos
print(f"Sobrante en el casete de rechazo: {contados - esperados} billetes = {sobrante / 100:.2f}")
for stan in ("005377", "005376"):
    f = filas[stan]
    print(f"\nReclamo sobre STAN {stan} de {int(f['monto']) / 100:.2f} a las {f['hora']}")
    print("  con cuadre:", decidir(f, sobrante))
    print("  sin cuadre:", decidir(f, None))
```

Con el entorno activado:

```
python ca12_cruce.py
```

1. Cambia el conteo del C5 de `(16, 23)` a `(16, 19)` y vuelve a ejecutar.
2. En el diario, cambia `boca_abierta` de la operación `005377` de `no` a `si`: verás que ahora la manda a «investigar a mano».

**Qué observar:** con el cuadre, la operación en duda se resuelve sola y la de las 22:39 se rechaza porque el diario muestra que tomó los billetes. Sin cuadre, la operación en duda no se puede decidir. Si el sobrante no coincide, el programa no inventa: la manda a revisión humana.

## Retiros con tarjetas clonadas: cómo se detecta un punto de compromiso

Otro reclamo suena distinto: «yo no hice esos retiros, y mi tarjeta la tengo en la cartera». Cuando llega de muchos clientes a la vez, el banco no busca un ladrón por caso: busca **qué tienen en común**.

El **punto de compromiso** (*point of compromise*, el lugar donde se copiaron los datos, a veces llamado *common point of purchase*) es el sitio por donde pasaron las tarjetas afectadas antes de que empezara el fraude. En el cajero, el culpable suele ser un **lector falso** (*skimmer*) sobre la ranura, como explica [ataques físicos](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html).

Ese mismo lunes, **Aurora Salcedo**, de antifraude, cierra un cruce. Cien tarjetas tienen retiros que sus dueños no reconocen, hechos en cajeros **del exterior que aceptan banda**, del **2 al 9 de julio**. Las cien pasaron por un mismo cajero del parque, en unos días de junio. Nadie vio los aparatos: además del lector falso, una cámara o un teclado falso capturó el PIN. Los ladrones copiaron la banda y el PIN, fabricaron plásticos y esperaron tres semanas.

*Diagrama: **Del lector falso al retiro en el exterior.** Primero se copian la banda y el PIN en junio; semanas después aparecen retiros en otro país con plásticos fabricados con esos datos. La pista no está en el retiro fraudulento, sino en lo que las tarjetas hicieron antes.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html#12-diagrama-3))

El método, sin jerga:

1. Juntar las tarjetas con fraude confirmado.
2. Listar en qué cajeros y comercios estuvo cada una en las semanas anteriores.
3. Buscar lugares que aparezcan en **todas** (o casi) y en una ventana corta.
4. Descartar los que son populares: un cajero de centro comercial aparece mucho sin ser culpable. Se compara con las tarjetas que no tienen fraude.
5. Buscar la ventana más corta que incluya a todas las afectadas.

Con el punto hallado, el banco **bloquea y repone** las otras tarjetas que pasaron por ese cajero en esos días, aunque aún no tengan fraude. Las reglas y los modelos que detectan el retiro raro antes de que ocurra son de [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html) y de [Cómo funciona un banco, cap. 23](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html). Las redes pueden además mover la pérdida hacia quien no leyó el chip, como se ve con la banda de respaldo en [Puntos de venta](https://aaramirez.github.io/puntos-de-venta/06-de-la-banda-al-chip.html).

> **Laboratorio interactivo: Punto de compromiso**
>
> Cien tarjetas con fraude y sus visitas de junio. Elige las fechas, cuenta, compara con las tarjetas sin fraude y señala el cajero y los días. Datos simulados.
>
> Barra azul: cuántas de las 100 tarjetas con fraude pasaron por el cajero en esas fechas. Marca roja: cuántas de 100 tarjetas sin fraude pasaron por él en las mismas fechas.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html#12-lab-2

### Práctica (en la terminal): Busca el cajero en común

El programa genera sus propios datos simulados: cien tarjetas, sus visitas de junio y un cajero escondido por el que todas pasaron. En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca12_punto.py`:

```
# Buscar el punto de compromiso: ¿por qué cajero pasaron todas las tarjetas con fraude?
import random
from datetime import date, timedelta

random.seed(21)
CAJEROS = ["BEJ00012", "BEJ00031", "BEJ00058", "BEJ00064", "BEJ00093", "BEJ00101"]
POPULARES = {"BEJ00031": 0.20, "BEJ00064": 0.17}     # probabilidad por día
INICIO, FIN = date(2027, 6, 1), date(2027, 6, 30)
dias = [INICIO + timedelta(days=i) for i in range((FIN - INICIO).days + 1)]

visitas = {}                                         # tarjeta -> lista de (día, cajero)
for n in range(1, 101):
    lista = [(d, c) for d in dias for c in CAJEROS
             if c != "BEJ00093" and random.random() < POPULARES.get(c, 0.03)]
    # Todas pasaron por el mismo cajero entre el 11 y el 14 de junio (lo que no sabemos aún).
    lista.append((date(2027, 6, 11) + timedelta(days=random.randrange(4)), "BEJ00093"))
    visitas[f"T-{n:03}"] = lista

def cuantas(cajero, desde, hasta):
    return sum(any(c == cajero and desde <= d <= hasta for d, c in v) for v in visitas.values())

for desde, hasta in [(1, 30), (8, 21), (11, 14), (11, 13)]:
    a, b = date(2027, 6, desde), date(2027, 6, hasta)
    print(f"\nDel {desde} al {hasta} de junio (tarjetas con fraude que pasaron, de 100)")
    for c in sorted(CAJEROS, key=lambda c: -cuantas(c, a, b)):
        print(f"  {c}  {cuantas(c, a, b):3}")
```

Con el entorno activado:

```
python ca12_punto.py
```

1. Antes de mirar el detalle, di cuál es el cajero con solo la primera tabla: ¿puedes?
2. Añade el rango `(1, 7)` a la lista y compara.

**Qué observar:** con todo junio, tres cajeros tienen casi las cien tarjetas y no se puede culpar a nadie; los cajeros populares lo parecen. Al estrechar la ventana, solo uno conserva las cien. Con un día menos se pierden tarjetas: así se acota la fecha.

## El retiro ajeno en disputa entre bancos

Cuando el cliente usa el cajero de otro banco, la evidencia la tiene un banco y el cliente está en otro. Imagina que Ovidio Tovar, el cliente de Banco Austral del [capítulo 7](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html), hubiera reclamado su retiro en el 147. Él hablaría con Banco Austral, que no tiene ni el diario ni el video: los tiene Banco Ejemplo, dueño del cajero.

*Diagrama: **La disputa entre bancos.** El emisor pregunta por la red y el dueño del cajero responde con su diario y su cuadre. Si la evidencia muestra que no entregó, el dinero vuelve por la liquidación de la red.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html#12-diagrama-4))

Cada red tiene sus reglas, plazos y códigos. Visa, por ejemplo, llama a este caso condición **13.9**, «no recibió el efectivo en un cajero», y su guía aclara que la disputa se resuelve entre el emisor y el operador del cajero con los registros de la transacción y del cuadre. El mecanismo de disputas y **contracargos** (*chargeback*, la devolución que exige el banco del cliente), con sus relojes, está en [Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html).

La lección es práctica: si el dueño del cajero guarda mal el diario o no cuadra, pierde disputas que habría ganado.

## Fraude interno: el cuadre que nunca se hace y la llave que nadie controla

No todo faltante viene de fuera. El **fraude interno** (*insider fraud*) lo comete alguien con acceso: quien carga, quien repara, quien guarda la llave o quien ajusta cuentas. Dos puertas quedan abiertas en muchos bancos:

- **El cuadre que nunca se hace.** Si nadie compara lo cargado con lo que quedó, un faltante puede repetirse meses y nadie sabrá cuándo empezó.
- **La llave que nadie controla.** Si no hay registro de quién abrió la bóveda, cualquier explicación sirve.

*Diagrama: **Que nadie haga solo todo el recorrido.** Quien carga no cuadra y quien cuadra no ajusta las cuentas solo. Las aperturas quedan registradas y los casetes viajan sellados.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html#12-diagrama-5))

Los controles son viejos y funcionan: **control dual** (*dual control*: dos personas para abrir), **segregación de funciones** (*segregation of duties*: nadie hace y revisa lo mismo), casetes con sellos numerados, cuadre en cada carga con fecha límite, registro de aperturas que llega al monitoreo y revisión de las diferencias aunque sean pequeñas.

La diferencia se investiga en la misma carga en que aparece, cuando todavía está ligada a una visita concreta: un descuadre reciente se explica; uno viejo, casi nunca.

## El cajero de mañana: menos efectivo, más funciones y la misma necesidad de evidencia

El efectivo se usa menos para muchas compras, pero no desaparece, y el cajero cambia de papel. Recicla billetes que recibe ([depósitos y reciclaje](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html)), permite retirar sin tarjeta con un código o un **QR** (*Quick Response*, respuesta rápida: el cuadro de puntos que lee la cámara del teléfono) ([el retiro paso a paso](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html)) y hace trámites que antes hacía la ventanilla.

Cada función nueva trae una pregunta vieja: si algo falla, ¿qué prueba quién tiene razón? Un retiro sin tarjeta necesita saber qué teléfono pidió el código; un depósito, qué billetes entraron. Sin diario completo, contadores y cuadre, ninguna función nueva se puede defender.

> **En la práctica.** Si atiendes a un cliente, no prometas la devolución ni la niegues: pide cajero, fecha, hora y monto, entrega el número de reclamo y di cuándo tendrá respuesta. Si trabajas en operaciones, comprueba que el video del día del reclamo se guarde antes de que se sobrescriba.

**Lo que te llevas:** En un reclamo de cajero gana la evidencia: un diario completo, contadores que cuadran y video a tiempo resuelven en minutos lo que sin ellos tarda semanas.

### Pruébate

- **¿Por qué no hubo reverso automático en el retiro de Ezequiel?**
  Respuesta: Porque el cajero no pudo confirmar cuántos billetes entraron al casete de rechazo: no sabía si había entregado o no.
- **¿Qué aporta el cuadre que el diario no aporta?**
  Respuesta: Dónde quedó el dinero de verdad, contado por otra persona.
- **¿Por qué un cajero popular puede parecer el punto de compromiso sin serlo?**
  Respuesta: Porque casi todas las tarjetas pasan por él; hay que comparar con tarjetas sin fraude y acotar fechas.
- **¿Qué hace el banco con las tarjetas expuestas sin fraude?**
  Respuesta: Las bloquea y las repone.
- **¿Quién tiene la evidencia en un retiro ajeno?**
  Respuesta: El banco dueño del cajero; el emisor se la pide por la red.
- **¿Para qué sirve el control dual?**
  Respuesta: Para que ninguna persona pueda abrir la bóveda sola.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuánto tiempo conserva un banco el video de sus cajeros y qué lo determina en tu país?
   Pista: busca la norma de tu regulador sobre conservación de imágenes.
2. ¿Qué plazo tiene tu banco para contestar un reclamo de cajero?
   Pista: mira la página de reclamos de tu regulador financiero.
3. ¿Cómo se demuestra que un video o un diario guardado no se alteró después?
   Pista: busca «chain of custody digital evidence».
4. ¿Cómo se sella un casete y cómo se detecta que alguien lo abrió?
   Pista: busca «tamper evident cassette seal».
5. ¿Qué es la prueba del chi cuadrado y cómo ayudaría a comparar un cajero popular con uno sospechoso?
   Pista: busca «common point of purchase analysis».

### Para saber más

- [Visa: guía de disputas para comercios, con la condición 13.9 de cajeros (PDF, inglés)](https://by.visa.com/dam/VCOM/global/support-legal/documents/merchants-dispute-management-guidelines.pdf) · reglas de la red
- [Cómo funciona un banco, cap. 23: detección de fraude](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html) · curso
- [Procesadores de tarjetas, cap. 12: contracargos y disputas](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html) · curso
- [European Association for Secure Transactions, delitos contra cajeros (inglés)](https://www.association-secure-transactions.eu/) · asociación
- [Documentación de Python: el módulo csv](https://docs.python.org/es/3/library/csv.html) · documentación
