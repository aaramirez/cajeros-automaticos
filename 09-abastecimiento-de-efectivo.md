---
titulo: "Abastecimiento de efectivo: ni vacío ni lleno de más"
curso: "Cajeros automáticos"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
