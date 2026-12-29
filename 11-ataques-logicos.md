---
titulo: "Ataques lógicos: malware, caja negra y jackpotting"
curso: "Cajeros automáticos"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
