---
titulo: "El retiro paso a paso: de la tarjeta a los billetes"
curso: "Cajeros automáticos"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
