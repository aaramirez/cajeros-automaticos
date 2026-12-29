---
titulo: "Depósitos y reciclaje: el cajero que recibe billetes"
curso: "Cajeros automáticos"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
