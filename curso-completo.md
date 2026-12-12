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
