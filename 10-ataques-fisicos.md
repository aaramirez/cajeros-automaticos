---
titulo: "Ataques físicos: skimming, atrapadores y explosivos"
curso: "Cajeros automáticos"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
