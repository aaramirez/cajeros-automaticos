---
titulo: "El hardware: computadora, dispensador y caja fuerte"
curso: "Cajeros automáticos"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
