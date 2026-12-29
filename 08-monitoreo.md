---
titulo: "Monitoreo del parque: saber en minutos qué cajero no funciona"
curso: "Cajeros automáticos"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Monitoreo del parque: saber en minutos qué cajero no funciona

*Sábado, 22:46. En el cajero de Los Apamates un casete se atasca en mitad de un retiro. Nadie está frente a la pantalla del banco mirando ese cajero, y aun así alguien se entera en menos de un minuto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html.

Sábado 10 de julio de 2027, 22:46:31. **Ezequiel Soteldo**, cliente de Banco Ejemplo, pide **140,00** en el `BEJ00147`. El banco aprueba (respuesta `00`, autorización `530611`) y el cajero empieza a sacar siete billetes de 20 del casete C2. Los cuenta, pero la **recogida** del C2 (el mecanismo que toma los billetes uno por uno) se atasca al terminar. La compuerta de la boca, el **obturador** (*shutter*), no se abre. El cajero manda los billetes al casete de rechazo, el C5, y su sensor no puede confirmar cuántos cayeron.

En el **centro de monitoreo de cajeros** del banco, **Yolimar Bracho** tiene el turno de noche. A las **22:47** su pantalla muestra una alerta roja: `BEJ00147`, dispensador, conteo incierto. Ella no vio nada. Se enteró porque el cajero se lo contó.

> **Imagínalo así.** Es como la torre de control de un aeropuerto. El controlador no va al avión a preguntarle cómo está: cada aeronave informa su posición y sus problemas, y la torre mira todo a la vez. Lo que no informa es lo peligroso: un avión que deja de hablar es una alarma por sí solo.

## La analogía de la torre de control: cientos de cajeros en una pantalla

Banco Ejemplo tiene **220 cajeros propios**. Ningún equipo puede recorrerlos cada día, así que la regla es la contraria: **los cajeros informan y el centro escucha**. El **monitoreo** (*monitoring*) es el conjunto de herramientas y personas que recibe esos informes, decide qué es importante y pone a alguien a arreglarlo. En el caso se usa una herramienta del mercado y hay gente de turno a toda hora.

El camino de un aviso tiene tres tramos. El **dispositivo** (el dispensador, el lector, la impresora) le dice algo a la aplicación del cajero por medio de **XFS** (*eXtensions for Financial Services*, la capa estándar entre el *software* del cajero y el *hardware*; [cap. 4](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html)). La aplicación lo transmite al *host* de cajeros con un **mensaje de estado no solicitado** (*unsolicited status message*), en el idioma **NDC** (*NCR Direct Connect*, conexión directa de NCR, el protocolo entre el cajero y el centro): «no me lo preguntaste, pero pasó esto» ([cap. 7](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html)). Y el *host* lo entrega al monitoreo, que lo compara con lo que ya sabía y decide si levantar una alerta.

*Diagrama: **Del dispositivo a la persona.** El aviso sube del dispositivo a la aplicación por XFS, del cajero al *host* por NDC y del *host* a la pantalla del centro de monitoreo. La respuesta baja por el mismo camino: un reinicio, un cambio de configuración o la orden de dejar de usar un casete.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-1))

Hay un cuarto aviso que no es un mensaje: el **silencio**. Si el cajero deja de contestar, no puede avisar que no contesta. El *host* le pregunta periódicamente si sigue ahí, un **latido** (*heartbeat*), y si faltan varias respuestas, levanta la alerta él. Para una fibra cortada o un cajero sin energía, el silencio es la única señal. En el 147 el enlace de respaldo por datos móviles ([cap. 7](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html)) evita que un corte de la fibra del centro comercial lo calle.

## Qué informa el cajero: estado de cada dispositivo, efectivo restante, papel, puertas y conexión

El cajero no informa «estoy bien» o «estoy mal». Informa **por dispositivo**. La generación nueva de XFS, **XFS4IoT**, la pone por escrito: cada servicio responde un comando de estado y envía un evento cuando algo cambia. Estos son algunos valores que la norma define (los de la generación 3.x que usa el MX-500 expresan la misma idea con otros nombres):

| Qué se vigila | Valores de la norma | En lenguaje del día a día |
|---|---|---|
| **El dispositivo** en general | `online`, `offline`, `powerOff`, `hardwareError`, `userError`, `deviceBusy` | funciona, apagado a propósito, sin energía, roto, alguien lo está estorbando, ocupado |
| **Intento de fraude** | `fraudAttempt`, `potentialFraud` | detectó un ataque y se detuvo; sospecha y sigue |
| **Efectivo en cada casete** | `ok`, `low`, `empty`, `high`, `full` | suficiente, poco, vacío, casi lleno, lleno |
| **El dispensador como un todo** | `ok`, `attention`, `stop` | todo bien; algún casete falla pero se puede entregar; no se puede entregar |
| **Papel y tinta** | `full`, `low`, `out` | hay, queda poco, se acabó |

Aparte van las **puertas** (la superior de la computadora y la de la bóveda), los **sensores** de vibración, inclinación y temperatura, las **cámaras** y la **conexión** (qué enlace usa). En el caso, el aviso del sábado, en representación simplificada (no es el formato real de NDC; el **STAN**, *System Trace Audit Number*, es el número de traza que identifica la operación):

```
Estado no solicitado (cajero → host), sábado 10-7-2027, 22:46:52
terminal      BEJ00147
dispositivo   dispensador
falla         atasco en la recogida del casete C2
retiro        en curso, STAN 005377, conteo incierto
casetes       C1 ok, C2 fuera de servicio, C3 ok, C4 ok
```

Cuando el conteo es incierto, el cajero **no sabe si entregó**. Por eso no manda un reverso automático: devolver el dinero a la cuenta de alguien que se llevó los billetes también sería un error. La operación queda **en duda** ([Switch transaccional, cap. 3](https://aaramirez.github.io/switch-transaccional/03-tiempos-y-reversos.html)) y a Ezequiel se le han debitado 140,00. Lo resuelve el cuadre ([cap. 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html)); el monitoreo solo se asegura de que quede anotado.

*Diagrama: **Lo que el 147 cuenta de sí mismo.** Cada bloque es una fuente de avisos. En rojo, lo que se encendió el sábado a las 22:46: el dispensador y el casete C2. El resto seguía en verde.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-2))

El efectivo que informan los casetes es el que el cajero **cree** tener, a partir de sus contadores, y no el que hay dentro. La diferencia se descubre en el cuadre ([cap. 9](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html)). Del mismo modo, una impresora que dice `low` puede quedarse sin papel en un día de muchas operaciones: un umbral bien puesto avisa antes, no cuando ya no hay.

## Disponibilidad: cómo se mide y por qué un cajero encendido puede no estar sirviendo

La **disponibilidad** (*availability*) es la parte del tiempo en que el cajero hizo lo que debía hacer. Para medirla hacen falta dos decisiones: **qué horas cuentan** y **qué se considera estar fuera**.

$$
A = \frac{T_{prog} - T_{fuera}}{T_{prog}}
$$

donde $A$ es la disponibilidad, $T_{prog}$ el tiempo programado (las horas en que el cajero debe atender) y $T_{fuera}$ el tiempo, dentro de esas horas, en que no lo hizo.

El 147 atiende de 07:00 a 23:00: 16 horas al día. Si de noche está apagado con la persiana abajo, ese tiempo no cuenta en contra. El fin de semana del atasco fueron 1 920 minutos programados. El cajero estuvo fuera de servicio de 22:46 a 22:58 del sábado (12 minutos) y de 09:05 a 09:30 del domingo, con la bóveda abierta para desatascar (25 minutos): 37 minutos en total. La cuenta da 1 883 de 1 920 minutos, **98,1 %**.

Aparte quedan 127 minutos en que el cajero atendió **degradado**, sin el C2 (de 22:58 a 23:00 del sábado y de 07:00 a 09:05 del domingo). Como seguía entregando con el C1, el C3 (que también da billetes de 20) y el C4, no restan disponibilidad, pero se informan por separado.

La meta del parque es **98,5 %**. Suena alta, pero en un cajero de 16 horas permite 7,2 horas fuera al mes; en 220 cajeros, equivale a tener unos 3 apagados todo el tiempo.

El problema está en la segunda decisión. «Encendido y en línea» es fácil de medir y dice poco. Un cajero puede estar encendido y, sin embargo, no servirle a quien está enfrente:

- sin billetes de 10: quien quiera 10 o 30 no puede sacarlos con casetes de 20 y 50;
- sin papel: el que necesita el recibo se va;
- con el depósito fuera: la panadería no puede depositar;
- solo consulta: la máquina está «en servicio» y no entrega efectivo.

Ese es el patrón del capítulo: **disponible no es encendido**. Un cajero sirve si puede hacer lo que el cliente vino a hacer. La medida **que ve el cliente** reparte el tiempo por función: qué parte de las intenciones de quienes llegaron se pudo cumplir. El sábado a las 22:58, el 147 volvió a entregar efectivo **sin el C2**, con los casetes de 10 (C1), de 20 (C3) y de 50 (C4): para casi cualquier monto, el cliente no notó nada. Con dos fallas a la vez, como sin el C1 y sin el C3, la historia sería otra.

> **Laboratorio interactivo: ¿Disponible de verdad?**
>
> Apaga piezas del cajero y ajusta a qué viene la gente. Antes de comparar, apuesta qué porcentaje de las visitas podrá cumplirse. Compara esa cifra con la disponibilidad que el cajero reporta por estar encendido y conectado.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-lab-2

*Diagrama: **El fin de semana del 147, visto de dos maneras.** Arriba, lo que el cajero reporta como fuera de servicio. Debajo, qué pieza faltó. El C2 estuvo fuera desde el sábado 22:46 hasta el domingo 09:30, pero, salvo en los dos tramos fuera de servicio, el cajero siguió entregando efectivo con los otros casetes.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-3))

### Práctica (en la terminal): Calcula dos disponibilidades a partir de un registro de estados

En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado, lee un registro de estados de un día y compara la disponibilidad que reporta el cajero con la que ve un cliente que viene a depositar o a retirar con recibo.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca08_disponibilidad.py`:

```
from datetime import datetime

ABRE, CIERRA = "07:00", "23:00"
# (hora, pieza, estado): 0 falla, 1 vuelve
registro = [("09:10", "papel", 0), ("11:40", "deposito", 0), ("12:05", "papel", 1),
            ("15:00", "conexion", 0), ("15:12", "conexion", 1), ("16:30", "deposito", 1)]

def minutos(h):
    t = datetime.strptime(h, "%H:%M")
    return t.hour * 60 + t.minute

estado = {"papel": 1, "deposito": 1, "conexion": 1, "dispensador": 1}
reporta = vive = 0
ahora, total = minutos(ABRE), minutos(CIERRA) - minutos(ABRE)
for hora, pieza, valor in registro + [(CIERRA, "conexion", 1)]:
    tramo = minutos(hora) - ahora
    encendido = estado["conexion"]
    reporta += tramo * encendido
    vive += tramo * (encendido and estado["papel"] and estado["deposito"]
                     and estado["dispensador"])
    estado[pieza], ahora = valor, minutos(hora)

for nombre, m in [("Reporta (encendido y en línea)", reporta), ("Vive el cliente", vive)]:
    print(f"{nombre:32} {100 * m / total:5.1f} %  ({total - m} min fuera)")
```

```
python ca08_disponibilidad.py
```

1. Cambia la línea de «vive» para que solo exija la conexión (como un cliente que solo quiere retirar sin recibo).
2. Añade al registro una falla del dispensador, en orden de hora, por ejemplo `("18:00", "dispensador", 0)` y `("18:45", "dispensador", 1)`, y cuenta los minutos.

**Qué observar:** con el mismo registro las dos cifras difieren mucho; la de «vive el cliente» depende de qué vino a hacer. Antes de comparar dos bancos o dos proveedores hay que saber cuál de las dos definiciones usan.

## De la alerta al incidente: primer nivel a distancia, segundo nivel en sitio

Un aviso no es todavía un problema. La herramienta recibe miles de mensajes al día; **alerta** (*alert*) es el aviso que alguien debe mirar, e **incidente** (*incident*) es el problema abierto, con responsable y reloj, hasta que se cierre. Para pasar de uno a otro el monitoreo agrupa repeticiones (diez avisos de «poco papel» no son diez incidentes), ignora lo que se arregla solo y pone **prioridad** según el daño: no vale igual un atasco en una sucursal cerrada que en un centro comercial un sábado.

Después hay dos niveles de atención:

- **Primer nivel** (*first level*), a distancia: reiniciar el dispensador o la aplicación, revisar cámaras, apartar un casete, cambiar una configuración. Lo hace el operador de turno.
- **Segundo nivel** (*second level*), en sitio: el técnico del fabricante, la **transportadora** (la empresa de transporte de valores que carga los casetes), el proveedor del enlace o la seguridad del lugar.

El atasco del sábado siguió ese camino:

| Hora | Qué pasó |
|---|---|
| 22:46:31 | Ezequiel pide 140,00; la recogida del C2 se atasca al final |
| 22:47 | Alerta en el centro de monitoreo; Yolimar la toma |
| 22:55 | Yolimar reinicia el dispensador a distancia; el C2 no vuelve |
| 22:58 | El cajero vuelve a servicio **sin el C2** |
| 23:00 | El vestíbulo cierra: el cajero queda fuera de servicio por horario |
| 23:02 | Yolimar abre el incidente `INC-20270710-018` y avisa a Metalcaja |
| Domingo 07:00 | El vestíbulo abre; el 147 atiende sin el C2 |
| 08:15 | Ezequiel llama al 0800-555-0200: reclamo `RCL-2027-071104` |
| 08:40 | **Gerónimo Chacín**, técnico de Metalcaja, llega al sitio |
| 09:05 | Abre la bóveda con un custodio de Custodia Blindada (control dual); el cajero queda fuera de servicio |
| 09:30 | El C2 vuelve a servicio |

*Diagrama: **El atasco del sábado, paso a paso.** Cajero, centro de monitoreo, técnico y cliente, cada uno en su columna. Lo que ocurre a distancia se hace en minutos; lo que exige abrir la bóveda espera al técnico y a la transportadora.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-4))

Gerónimo encontró un billete roto atascado en la recogida del C2, lo sacó y lo dejó en el C5, que quedó **sellado sin contar**: contar es cosa de la transportadora, no del técnico. El técnico tampoco abre la bóveda solo: el **control dual** (*dual control*) exige dos personas, de dos organizaciones, para que nadie pueda tocar el efectivo sin testigo. El cuadre del lunes resuelve el dinero de Ezequiel ([cap. 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html)).

*Diagrama: **El ciclo de un incidente.** Un aviso puede cerrarse solo, resolverse a distancia o pasar al segundo nivel. Ningún incidente se cierra sin comprobar que la función volvió; si no volvió, regresa a la cola.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-5))

Ahora te toca estar en el turno.

> **Laboratorio interactivo: Torre de control**
>
> Un fin de semana simulado en el parque. Elige qué alerta atiendes y qué haces con ella: reiniciar a distancia, enviar técnico, pedir a la transportadora, avisar a seguridad o dejarlo programado. Cada decisión consume tiempo y cada cajero caído acumula clientes sin atender.
>
> Atiendes una alerta a la vez. Un reinicio a distancia o un aviso toma 10 minutos; el técnico llega en unas 2 horas (de 07:00 a 22:00; de noche, desde las 07:00); la transportadora de emergencia, en 6 horas. Los «clientes por hora» son los que se quedan sin atender mientras dure la falla (de 07:00 a 23:00, con el vestíbulo abierto).
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-lab-1

## Acuerdos de servicio con el fabricante, el técnico y la transportadora

El banco no arregla casi nada con sus manos. Su disponibilidad depende de terceros, y se la pide por escrito en un **acuerdo de nivel de servicio** (**SLA**, *Service Level Agreement*): qué se promete, cómo se mide y qué pasa si no se cumple. En el caso:

| Con quién | Qué promete | Cómo se mide |
|---|---|---|
| **Metalcaja** (fabricante y mantenimiento) | Técnico en sitio en **4 horas**, de 07:00 a 22:00; fuera de ese horario el plazo corre desde las 07:00 | Desde que se abre el incidente hasta que el técnico llega |
| **Custodia Blindada** (transportadora) | Carga los **lunes y jueves a las 08:00** y atiende emergencias en **6 horas** | Cumplimiento de la ventana y cuadre sin errores |
| **Centro de monitoreo** (interno) | Reconocer una alerta en 5 minutos y decidir su primer paso en 15 | Marcas de tiempo de la herramienta |

El incidente del sábado se abrió a las 23:02, fuera del horario de Metalcaja: su reloj empezó el domingo a las 07:00 y vencía a las 11:00. Gerónimo llegó a las 08:40, a tiempo. Cumplir el plazo no es lo mismo que resolver: el SLA de **llegada** no dice cuándo queda reparado, y la **disponibilidad** que ve el cliente sí.

Un buen acuerdo además dice **quién para el reloj** (si el local está cerrado y nadie abre la puerta, ¿cuenta?), qué se hace con las repeticiones (un cajero que falla tres veces por lo mismo no está arreglado) y qué penalidad o revisión se aplica. Medir con datos propios, y no solo con los del proveedor, evita discusiones.

## El tablero del parque: los indicadores que mira la gerencia

**Eleonora Urbina**, gerenta del canal de cajeros, no mira alertas. Mira el **tablero** (*dashboard*): pocas cifras, por semana o por mes, que dicen si el parque está sano. Estas son las que suelen acompañar a la disponibilidad:

| Indicador | En inglés | Qué contesta |
|---|---|---|
| Disponibilidad | *availability* | ¿qué parte del tiempo sirvió? |
| Tiempo medio entre fallas | **MTBF** (*Mean Time Between Failures*) | ¿cada cuánto se rompe? |
| Tiempo medio de reparación | **MTTR** (*Mean Time To Repair*) | ¿cuánto tarda en volver? |
| Resueltos a distancia | *remote resolution rate* | ¿cuántos no necesitaron visita? |
| Cumplimiento del SLA | *SLA compliance* | ¿cumplieron los proveedores? |
| Tiempo sin efectivo | *cash-out time* | ¿cuánto se quedó sin billetes? |

Para la semana del 5 al 11 de julio, con datos simulados, el parque dio **98,1 %**, debajo de la meta de 98,5 %. La cifra sola no dice qué hacer; partida sí:

*Diagrama: **El tablero de una semana (datos simulados).** Arriba, disponibilidad por fabricante contra la meta. Abajo, en qué se fue el tiempo fuera de servicio: el dispensador y la falta de efectivo pesan más que la conexión o el lector.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html#08-diagrama-6))

Los 88 cajeros Metalcaja dieron 98,8 % y los 132 Cofre Digital, 97,6 %, con dispensadores más viejos. Eleonora ya tiene una pregunta de negocio: ¿cuántas décimas se ganan cambiando dispensadores y cuántas pronosticando mejor el efectivo ([cap. 9](https://aaramirez.github.io/cajeros-automaticos/09-abastecimiento-de-efectivo.html))? Los mismos datos que sirven para operar sirven para decidir en qué gastar.

Dos cuidados antes de celebrar un número. Un promedio del parque esconde los extremos: un 98 % puede ser unos 216 cajeros perfectos y 4 muertos toda la semana. Y un indicador que se premia se manipula: si el equipo apaga las alarmas para no abrir incidentes, la disponibilidad sube y el cliente no nota nada bueno.

### Práctica (en la terminal): Escribe las reglas de la primera respuesta

En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), con el entorno activado, clasifica una tanda de avisos en prioridad y nivel.

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca08_alertas.py`:

```
import json

AVISOS = """
{"cajero": "BEJ00061", "dispositivo": "impresora", "estado": "low", "trafico": 30}
{"cajero": "BEJ00147", "dispositivo": "dispensador", "estado": "hardwareError", "trafico": 40}
{"cajero": "BEJ00022", "dispositivo": "conexion", "estado": "respaldo", "trafico": 20}
{"cajero": "BEJ00170", "dispositivo": "puerta", "estado": "fraudAttempt", "trafico": 10}
{"cajero": "BEJ00134", "dispositivo": "aplicacion", "estado": "offline", "trafico": 25}
{"cajero": "BEJ00204", "dispositivo": "dispensador", "estado": "empty", "trafico": 15}
""".strip().splitlines()

REGLAS = {  # estado: (nivel, peso)
    "fraudAttempt": ("seguridad", 100), "hardwareError": ("remoto y, si no, técnico", 10),
    "offline": ("remoto", 8), "empty": ("transportadora", 6),
    "respaldo": ("proveedor del enlace", 2), "low": ("programar visita", 1)}

cola = []
for linea in AVISOS:
    a = json.loads(linea)
    nivel, peso = REGLAS[a["estado"]]
    cola.append((peso * a["trafico"], a["cajero"], a["estado"], nivel))

for puntos, cajero, estado, nivel in sorted(cola, reverse=True):
    print(f"{puntos:5}  {cajero}  {estado:14} -> {nivel}")
```

```
python ca08_alertas.py
```

1. Baja el peso de `fraudAttempt` a `5` y mira en qué lugar queda la puerta abierta.
2. Triplica el tráfico del `BEJ00204` y observa si cambia el orden.

**Qué observar:** la prioridad sale del daño (peso) por la gente que afecta (tráfico). Sin una regla especial para seguridad, un ataque en un cajero tranquilo quedaría detrás de un atasco en uno concurrido: por eso conviene atenderlas por fuera de la suma.

> **Un caso real.** En un banco mediano de la región, el tablero mostraba una disponibilidad alta y aun así llegaban quejas de «el cajero no daba billetes chicos». El sistema contaba como disponible cualquier cajero en línea. Al medir por función, los casetes de 10 vacíos en días de pago aparecieron como la causa principal. No hubo que comprar máquinas: se cambió la proporción de billetes en la carga y se avisó con un umbral más alto.

> **En la práctica.** Si atiendes reclamos y alguien dice «el cajero estaba encendido, pero no me dio», no descartes el caso porque «figura en línea». Pide hora y cajero: el registro muestra qué dispositivo falló. Si trabajas en operaciones, anota para cada incidente la hora de la alerta, del primer intento, de la llegada y de la recuperación: sin esas cuatro marcas no se puede discutir un SLA.

**Lo que te llevas:** disponible no es encendido: un cajero sirve si puede hacer lo que el cliente vino a hacer, y el monitoreo tiene que medir eso.

### Pruébate

- **¿Cómo se entera el centro de un cajero sin energía?**
  Respuesta: Por el silencio: faltan las respuestas al latido y el *host* levanta la alerta.
- **¿Por qué el atasco de Ezequiel no genera un reverso automático?**
  Respuesta: Porque el conteo es incierto: el cajero no sabe si entregó los billetes, así que la operación queda en duda para el cuadre.
- **¿Cuánto tiempo programado tiene el 147 en un fin de semana y cuánto estuvo fuera?**
  Respuesta: 1 920 minutos, con 37 fuera de servicio (12 el sábado y 25 el domingo, con la bóveda abierta): 98,1 %. Los 127 minutos sin el C2 se informan aparte.
- **¿Cuál es la diferencia entre alerta e incidente?**
  Respuesta: La alerta es un aviso que alguien debe mirar; el incidente es un problema abierto con responsable y reloj hasta cerrarse.
- **¿Por qué Gerónimo no abrió la bóveda solo?**
  Respuesta: Por el control dual: hace falta otra persona, en este caso un custodio de Custodia Blindada.
- **¿Por qué un 98 % de parque puede ocultar un problema grave?**
  Respuesta: Porque el promedio puede esconder cajeros muertos toda la semana entre muchos perfectos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **SNMP** y para qué se usa en el monitoreo de equipos?
   Pista: busca «SNMP network management protocol».
2. ¿Qué diferencia hay entre **SLA**, **SLO** y **SLI**?
   Pista: lee sobre *service level objectives* en el libro de SRE de Google.
3. ¿Qué es la **fatiga de alertas** y cómo se reduce?
   Pista: busca «alert fatigue monitoring».
4. ¿Qué es el mantenimiento **predictivo** en un cajero?
   Pista: busca «predictive maintenance ATM».

### Para saber más

- [CEN: especificación XFS4IoT, CWA 17852 (PDF, inglés)](https://www.cencenelec.eu/media/CEN-CENELEC/AreasOfWork/CEN%20sectors/Digital%20Society/CWA%20Download%20Area/XFS/CWA17852/cwa17852_2024-03-release_2025.pdf) · norma
- [CEN: XFS 3.x, CWA 16926 (inglés)](https://www.cencenelec.eu/areas-of-work/xfs_cwa16926_351_release) · norma
- [Google, libro SRE: monitoreo de sistemas distribuidos (inglés)](https://sre.google/sre-book/monitoring-distributed-systems/) · lectura
- [Google, libro SRE: aceptar el riesgo y medir la disponibilidad (inglés)](https://sre.google/sre-book/embracing-risk/) · lectura
- [ATM Marketplace: repensar la disponibilidad como medida de éxito (inglés)](https://www.atmmarketplace.com/articles/rethinking-atm-availability-as-a-measure-of-success-2) · artículo
