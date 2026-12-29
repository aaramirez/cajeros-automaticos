---
titulo: "La red de cajeros: retirar en el cajero de cualquier banco"
curso: "Cajeros automáticos"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
