---
titulo: "Reclamos y fraude en cajeros: «no me salió el dinero»"
curso: "Cajeros automáticos"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
