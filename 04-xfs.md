---
titulo: "CEN/XFS: un idioma común para el hardware de cualquier fabricante"
curso: "Cajeros automáticos"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/04-xfs.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
